---
title: "Principal-Level Onboarding Guide"
description: "Architectural philosophy and core invariants for senior contributors."
---

# Principal-Level Onboarding Guide

Welcome to LazyWinAdmin v1.3.0 (2026 Edition). This guide covers the architectural decisions and invariants that govern the codebase.

---

## Core invariant: UI thread ownership

The WPF dispatcher thread must **never block**. Every remote operation (CIM, Graph, AD, Exchange) runs in a `Start-ThreadJob` background thread. Results travel back to the UI thread exclusively through:

1. `Register-ObjectEvent` handler → enqueues into `$state.SyncHash.UIQueue`
2. `DispatcherTimer` (50 ms, UI thread) → dequeues and writes to controls

No handler ever touches a WPF control directly. This eliminates all cross-thread marshal exceptions and WPF re-entrancy issues.

```mermaid
sequenceDiagram
    participant UI as WPF UI Thread
    participant TJ as Start-ThreadJob
    participant EV as Register-ObjectEvent
    participant Q  as ConcurrentQueue[UIQueue]

    UI->>TJ: Button click → new background job
    TJ-->>EV: StateChanged (Completed / Failed)
    EV->>Q:  Enqueue(result)
    Note over UI: DispatcherTimer fires every 50 ms
    UI->>Q:  TryDequeue
    Q-->>UI: result
    UI->>UI: Update ListView / TextBox / Label
```

Why not `Dispatcher.InvokeAsync` from the event handler? Earlier versions did this and it worked until runspace/closure conditions in PS 7+ caused intermittent deadlocks. The queue approach is strictly safer: the event handler is stateless, and only the DispatcherTimer writes to WPF objects.

---

## Architecture overview

```mermaid
graph TD
    subgraph Presentation["Presentation — WPF UI Thread"]
        XAML[MainView.xaml]
        Handlers[Button handlers\nStart-LazyWinAdmin.ps1]
        Timer[DispatcherTimer 50 ms]
    end

    subgraph Infrastructure["Infrastructure"]
        State[LazyWinAdminState]
        Queue[ConcurrentQueue UIQueue]
        Pool[RunspacePool 1–5]
    end

    subgraph Logic["Business Logic — Background Threads"]
        CIM[CIM functions\nPrivate/]
        Graph[Graph / Az functions\nPrivate/]
        AD[AD / Exchange functions\nPrivate/]
    end

    Handlers --> State
    Handlers --> Pool
    Pool --> Logic
    Logic --> Queue
    Timer --> Queue
    Timer --> XAML

    style Presentation fill:#161b22,stroke:#30363d,color:#e6edf3
    style Infrastructure fill:#161b22,stroke:#30363d,color:#e6edf3
    style Logic fill:#161b22,stroke:#30363d,color:#e6edf3
```

---

## Key abstractions

### `LazyWinAdminState` (`Classes/ApplicationState.ps1`)

Single source of truth for the application lifecycle:

| Property | Type | Purpose |
|---|---|---|
| `SyncHash` | `[hashtable]::Synchronized` | Thread-safe bag: `CloudConnected`, `ExchangeConnected`, `IsBusy`, `UIQueue`, `Logs` |
| `SyncHash.UIQueue` | `ConcurrentQueue[object]` | One-way channel from background threads to the UI timer |
| `RunspacePool` | `RunspacePool(1,5)` | Backing pool for `Start-ThreadJob` |
| `CimSessions` | `[hashtable]::Synchronized` | Cache of open CIM sessions by `ComputerName` |

### Pre-flight guards

Three scriptblocks checked at the top of every handler before a job is dispatched:

| Guard | Blocks when |
|---|---|
| `$RequireComputerName` | `txtComputerName.Text` is empty |
| `$RequireCloudSession` | `$state.SyncHash.CloudConnected -eq $false` |
| `$RequireExchangeSession` | `$state.SyncHash.ExchangeConnected -eq $false` |

Guards write a message to the output box and `return` — no thread job is started.

---

## CIM local routing (critical)

`Get-CimInstance -ComputerName localhost` in PowerShell 7+ routes through WSMan even for the local machine. Without WinRM this stalls for ~30 s per call, saturates the 5-slot thread pool, and freezes the UI.

All 10+ CIM functions detect a local target:

```powershell
$isLocal = $ComputerName -iin @('localhost', '127.0.0.1', $env:COMPUTERNAME)
$params  = @{ ClassName = 'Win32_Service' }
if (-not $isLocal) { $params.ComputerName = $ComputerName }
Get-CimInstance @params
```

This must be preserved in any new CIM-based function.

---

## Dependency rationale

| Dependency | Purpose | Replaces |
|---|---|---|
| WPF / XAML | DPI-aware, declarative vector UI | WinForms |
| `Start-ThreadJob` | Inbox in PS 7.4+, no extra module | Custom runspace management |
| CIM cmdlets | WS-Man based, cross-platform ready | `Get-WmiObject` (removed in PS 7) |
| Microsoft Graph SDK | Entra ID, Intune | MSOL, AzureAD (deprecated) |
| StdRegProv (CIM) | Software inventory without MSI side-effects | `Win32_Product` |
| Pester v5 | Structured test runner with `BeforeAll`/`Mock` | Manual verification |

---

## References

- `LazyWinAdminModule/Classes/ApplicationState.ps1`
- `LazyWinAdminModule/Public/Start-LazyWinAdmin.ps1`
- `LazyWinAdminModule/UI/MainView.xaml`
- `LazyWinAdminModule/Private/` (24 functions)
- [Architecture Deep Dive](architecture-deep-dive) (detailed patterns + diagrams)
