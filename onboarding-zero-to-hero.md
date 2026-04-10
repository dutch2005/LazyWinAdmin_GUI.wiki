---
title: "Zero-to-Hero Contributor Guide"
description: "Step-by-step guide for contributors new to WPF and module development."
---

# Zero-to-Hero Contributor Guide

Welcome! This guide takes you from first clone to submitting your first feature.

---

## Prerequisites

- PowerShell 7.4 or newer
- Windows 10 / 11 / Server 2019+
- Git

> WinRM is only required when targeting *remote* machines. For localhost, all CIM calls bypass WinRM automatically.

---

## Environment setup

```powershell
# 1. Clone
git clone https://github.com/dutch2005/LazyWinAdmin_GUI.git
cd LazyWinAdmin_GUI

# 2. Install required modules (first time only)
Install-Module Microsoft.Graph.Authentication, Microsoft.Graph.Users, `
    Microsoft.Graph.Groups, Microsoft.Graph.DeviceManagement, `
    Az.Accounts, Az.ResourceGraph -Scope CurrentUser

# 3. Optional: Exchange tab
Install-Module ExchangeOnlineManagement -Scope CurrentUser

# 4. Import and launch
Import-Module .\LazyWinAdminModule\LazyWinAdminModule.psd1 -Force
Start-LazyWinAdmin
```

---

## Project structure

```
LazyWinAdminModule/
├── LazyWinAdminModule.psd1     # Module manifest (version, dependencies)
├── LazyWinAdminModule.psm1     # Root — dot-sources Private/ and Public/
├── Classes/
│   └── ApplicationState.ps1   # Global state class ($state)
├── Private/                   # All business logic functions (24 files)
├── Public/
│   └── Start-LazyWinAdmin.ps1 # WPF window + all button handlers
├── UI/
│   └── MainView.xaml          # WPF layout
└── Tests/
    ├── Integrity.Tests.ps1
    ├── Functions.Tests.ps1
    └── Run-Tests.ps1
```

**Rule of thumb:**
- Business logic (CIM, Graph, AD, Exchange) → `Private/`
- UI layout changes → `UI/MainView.xaml`
- Event wiring → `Public/Start-LazyWinAdmin.ps1`

---

## Running the tests

Always run tests before and after making changes:

```powershell
pwsh -NoProfile -File .\LazyWinAdminModule\Tests\Run-Tests.ps1
```

Expected: **228 tests, 0 failures.**

---

## How to add a new feature

### Step 1 — Write the private function

Create `LazyWinAdminModule/Private/Get-MyFeature.ps1`:

```powershell
function Get-MyFeature {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)] [string] $ComputerName
    )
    # Detect localhost so we skip WinRM on local queries
    $isLocal = $ComputerName -iin @('localhost', '127.0.0.1', $env:COMPUTERNAME)
    try {
        $params = @{ ClassName = 'Win32_SomeClass'; ErrorAction = 'Stop' }
        if (-not $isLocal) { $params.ComputerName = $ComputerName }
        $data = Get-CimInstance @params
        return $data
    }
    catch { return "Error: $($_.Exception.Message)" }
}
```

### Step 2 — Write a Pester test

Add a `Describe` block in `LazyWinAdminModule/Tests/Functions.Tests.ps1`:

```powershell
Describe 'Get-MyFeature' {
    BeforeAll {
        . "$PSScriptRoot\..\Private\Get-MyFeature.ps1"
    }

    Context 'Returns data' {
        BeforeAll {
            Mock Get-CimInstance { [PSCustomObject]@{ Name = 'Test' } }
        }
        It 'Returns a result object' {
            $r = Get-MyFeature -ComputerName 'SRV01'
            $r.Name | Should -Be 'Test'
        }
    }

    Context 'Local routing — omits -ComputerName for localhost' {
        BeforeAll {
            $script:capturedParams = $null
            Mock Get-CimInstance {
                $script:capturedParams = $PSBoundParameters
                [PSCustomObject]@{ Name = 'Local' }
            }
        }
        It 'Does not pass -ComputerName when target is localhost' {
            Get-MyFeature -ComputerName 'localhost' | Out-Null
            $script:capturedParams.Keys | Should -Not -Contain 'ComputerName'
        }
    }
}
```

### Step 3 — Add a control in MainView.xaml

Find the appropriate `<TabItem>` in `UI/MainView.xaml` and add a Button and ListView:

```xml
<Button x:Name="btnGetMyFeature" Content="Get Data" Margin="4"/>
<ListView x:Name="lvMyFeature" Grid.Row="2">
    <ListView.View>
        <GridView>
            <GridViewColumn Header="Name" DisplayMemberBinding="{Binding Name}" Width="200"/>
        </GridView>
    </ListView.View>
</ListView>
```

### Step 4 — Wire the handler in Start-LazyWinAdmin.ps1

After the existing `FindName` block, add:

```powershell
$btnGetMyFeature = $window.FindName('btnGetMyFeature')
$lvMyFeature     = $window.FindName('lvMyFeature')
```

Then add the click handler using the same async pattern as all other buttons:

```powershell
$btnGetMyFeature.Add_Click({
    & $RequireComputerName; if (-not $?) { return }

    $target = $txtComputerName.Text
    $job = Start-ThreadJob -ScriptBlock {
        param($c)
        . "$using:PSScriptRoot\..\Private\Get-MyFeature.ps1"
        Get-MyFeature -ComputerName $c
    } -ArgumentList $target

    Register-ObjectEvent -InputObject $job -EventName StateChanged -Action {
        if ($Event.Sender.State -in 'Completed','Failed') {
            $r = Receive-Job $Event.Sender -ErrorInfo
            $state.SyncHash.UIQueue.Enqueue(@{ Target = 'MyFeature'; Data = $r })
            Remove-Job $Event.Sender -Force
        }
    } | Out-Null
})
```

In the DispatcherTimer `Add_Tick` block, add a case for your new result:

```powershell
if ($item.Target -eq 'MyFeature') {
    $lvMyFeature.ItemsSource = $item.Data
}
```

### Step 5 — Run all tests

```powershell
pwsh -NoProfile -File .\LazyWinAdminModule\Tests\Run-Tests.ps1
```

All 228+ tests must pass before opening a PR.

---

## Development workflow

```mermaid
graph LR
    A[Create feature branch] --> B[Write Private function]
    B --> C[Write Pester tests]
    C --> D[Update MainView.xaml]
    D --> E[Wire handler in Start-LazyWinAdmin.ps1]
    E --> F[Run full test suite]
    F --> G[Update README.md]
    G --> H[Open PR against master]

    style A fill:#2d333b,stroke:#6d5dfc,color:#e6edf3
    style B fill:#2d333b,stroke:#6d5dfc,color:#e6edf3
    style C fill:#2d333b,stroke:#6d5dfc,color:#e6edf3
    style D fill:#2d333b,stroke:#6d5dfc,color:#e6edf3
    style E fill:#2d333b,stroke:#6d5dfc,color:#e6edf3
    style F fill:#2d333b,stroke:#6d5dfc,color:#e6edf3
    style G fill:#2d333b,stroke:#6d5dfc,color:#e6edf3
    style H fill:#2d333b,stroke:#6d5dfc,color:#e6edf3
```

---

## Glossary

| Term | Meaning |
|---|---|
| `$state` | The `LazyWinAdminState` instance — shared across all handlers |
| `SyncHash` | Thread-safe hashtable inside `$state` for cross-thread data |
| `UIQueue` | `ConcurrentQueue` drained by the DispatcherTimer on the UI thread |
| `DispatcherTimer` | Timer running on the WPF thread — the only code that writes to controls |
| `Start-ThreadJob` | PS 7.4+ inbox cmdlet — runs a scriptblock on a background thread |
| `$isLocal` | Boolean in CIM functions — `$true` when target is localhost/127.0.0.1/`$env:COMPUTERNAME` |
| Pre-flight guard | `$RequireComputerName` / `$RequireCloudSession` — checked before dispatching a job |
