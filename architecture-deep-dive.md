---
title: "Architecture Deep Dive"
description: "Async pattern, state management, dispatcher threading, and module layout."
---

# Architecture Deep Dive

A low-level technical analysis of the LazyWinAdmin v1.3.0 module.

---

## Module layout

```
LazyWinAdminModule/
├── LazyWinAdminModule.psd1     # Manifest — v1.3.0, requires PS 7.4+
├── LazyWinAdminModule.psm1     # Root — dot-sources all Private/ and Public/ files
├── Classes/
│   └── ApplicationState.ps1   # LazyWinAdminState class
├── Private/                   # 24 private functions
├── Public/
│   └── Start-LazyWinAdmin.ps1 # WPF window + all button handlers
├── UI/
│   └── MainView.xaml          # WPF layout (11 tabs)
└── Tests/
    ├── Integrity.Tests.ps1
    ├── Functions.Tests.ps1
    └── Run-Tests.ps1
```

---

## WPF & XAML loading

The UI is declared in `MainView.xaml`. At runtime `Start-LazyWinAdmin.ps1` loads it with:

```powershell
Add-Type -AssemblyName PresentationFramework
$xaml      = Get-Content "$PSScriptRoot\..\UI\MainView.xaml" -Raw
$xmlReader = [System.Xml.XmlNodeReader]::new([xml]$xaml)
$window    = [System.Windows.Markup.XamlReader]::Load($xmlReader)
```

Controls are then retrieved by name:

```powershell
$btnGetServices = $window.FindName('btnGetServices')
```

This keeps the XAML designer-friendly: layout can change without touching PowerShell logic.

---

## Async execution pattern

All button handlers dispatch work to background threads so the WPF UI thread never blocks.
The pattern has three parts:

### 1 — Start-ThreadJob (background)

```powershell
$job = Start-ThreadJob -ScriptBlock {
    param($computer)
    . "$using:PSScriptRoot\..\Private\Get-ComputerService.ps1"
    Get-ComputerService -ComputerName $computer
} -ArgumentList $txtComputerName.Text
```

`Start-ThreadJob` is inbox in PowerShell 7.4+ — no extra module required.
The initialization script dot-sources the private function so it is available inside the job runspace.

### 2 — Register-ObjectEvent (completion hook)

```powershell
Register-ObjectEvent -InputObject $job -EventName StateChanged -Action {
    if ($Event.Sender.State -in 'Completed','Failed') {
        $result = Receive-Job $Event.Sender -ErrorInfo
        $state.SyncHash.UIQueue.Enqueue($result)
        Remove-Job $Event.Sender -Force
    }
}
```

The event handler **only enqueues** — it never touches WPF controls.
This is critical: WPF controls can only be written from the thread that created them.

### 3 — DispatcherTimer (UI drain, 50 ms tick)

```powershell
$timer = [System.Windows.Threading.DispatcherTimer]::new()
$timer.Interval = [TimeSpan]::FromMilliseconds(50)
$timer.Add_Tick({
    $item = $null
    while ($state.SyncHash.UIQueue.TryDequeue([ref]$item)) {
        # $item is the result — update ListView, TextBox, etc.
        $lvServices.ItemsSource = $item
    }
})
$timer.Start()
```

The timer runs on the **WPF dispatcher thread**, so it can safely write to any control.

### Why this pattern?

Earlier versions used `Dispatcher.InvokeAsync([action]{…})` called from inside `Register-ObjectEvent` handlers. Under certain runspace/closure conditions in PowerShell 7+ this caused:
- Cross-thread marshal exceptions
- Deadlocks when closures captured variables across runspace boundaries

The `ConcurrentQueue` + `DispatcherTimer` approach avoids all of that: event handlers never touch WPF objects; the timer is the only code that modifies the UI.

```mermaid
sequenceDiagram
    participant UI as WPF UI Thread
    participant TJ as Start-ThreadJob
    participant EV as Register-ObjectEvent
    participant Q  as ConcurrentQueue

    UI->>TJ: Button click → new job
    TJ-->>EV: StateChanged (Completed)
    EV->>Q: Enqueue(result)
    Note over UI: DispatcherTimer tick (50 ms)
    UI->>Q: TryDequeue
    Q-->>UI: result
    UI->>UI: Update controls
```

---

## State management — LazyWinAdminState

All shared state lives in a single `LazyWinAdminState` instance (`$state`):

| Property | Type | Purpose |
|---|---|---|
| `SyncHash` | `[hashtable]::Synchronized` | Thread-safe bag — `CloudConnected`, `ExchangeConnected`, `IsBusy`, `UIQueue`, `Logs` |
| `SyncHash.UIQueue` | `ConcurrentQueue[object]` | Results from background jobs, drained by the DispatcherTimer |
| `RunspacePool` | `RunspacePool` | Pool (1–5) backing `Start-ThreadJob` |
| `CimSessions` | `[hashtable]::Synchronized` | Cache of open CIM sessions keyed by ComputerName |

`SyncHash` is a `[hashtable]::Synchronized` wrapper so all runspaces can read/write it without locks.

---

## Local CIM routing

In PowerShell 7+, `Get-CimInstance -ComputerName localhost` routes through WSMan (WinRM) even for the local machine. If WinRM is not running the job stalls for the full connection timeout (~30 s), can exhaust the 5-slot thread pool, and freezes the UI.

Every CIM-based private function detects a local target and omits `-ComputerName`:

```powershell
$isLocal = $ComputerName -iin @('localhost', '127.0.0.1', $env:COMPUTERNAME)
$params  = @{ ClassName = 'Win32_Service' }
if (-not $isLocal) { $params.ComputerName = $ComputerName }
Get-CimInstance @params
```

The `-iin` comparison is case-insensitive.

---

## Service control — Invoke-CimMethod -Query

`Invoke-ComputerServiceControl` (new in v1.3.0) uses `Invoke-CimMethod -Query` rather than `-InputObject`:

```powershell
# Good — -Query is a [string], Pester can mock without a real CimInstance
Invoke-CimMethod -Query "SELECT * FROM Win32_Service WHERE Name='$ServiceName'" `
                 -MethodName 'StartService'

# Avoid — -InputObject requires [CimInstance]; breaks unit tests with PSCustomObject mocks
Invoke-CimMethod -InputObject $svc -MethodName 'StartService'
```

This makes the function fully unit-testable with Pester mocks that return `PSCustomObject`.

---

## Pre-flight guards

Before any async job is dispatched, the relevant guard scriptblock is evaluated:

```powershell
$RequireComputerName   = { ... } # blocks if txtComputerName is empty
$RequireCloudSession   = { ... } # blocks if $state.SyncHash.CloudConnected -eq $false
$RequireExchangeSession = { ... } # blocks if $state.SyncHash.ExchangeConnected -eq $false
```

Guards write a friendly message to the output box and `return` — no thread job is started.

---

## CIM vs WMI

| Feature | Legacy (`Get-WmiObject`) | Modern (`Get-CimInstance`) |
|---|---|---|
| Protocol | DCOM / RPC (dynamic ports) | WS-Man (TCP 5985 / 5986) |
| Firewall | Complex, dynamic port ranges | Single predictable port |
| Performance | Blocking, synchronous | Sessions, faster serialization |
| `Win32_Product` | Triggers MSI repair on query | Avoided entirely — use StdRegProv |
| PowerShell 7 | Removed | Default |

`Win32_Product` is never used in this codebase. Software inventory uses StdRegProv registry enumeration (`HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\…`) which is read-only and has no side effects.
