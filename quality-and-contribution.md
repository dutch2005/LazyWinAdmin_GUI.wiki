---
title: "Quality & Contribution"
description: "Test suite, coding conventions, and how to contribute."
---

# Quality & Contribution

---

## Test suite

All logic is covered by **Pester v5** unit tests. There are no integration tests that require live machines, WinRM, or cloud accounts — every function is tested with mocked dependencies.

**Current state: 228 tests, 0 failures.**

### Running the tests

```powershell
# Summary (auto-installs Pester 5+ if missing)
pwsh -NoProfile -File .\LazyWinAdminModule\Tests\Run-Tests.ps1

# Detailed output
pwsh -NoProfile -File .\LazyWinAdminModule\Tests\Run-Tests.ps1 -Output Detailed

# Single suite
pwsh -NoProfile -File .\LazyWinAdminModule\Tests\Run-Tests.ps1 -Suite Integrity
pwsh -NoProfile -File .\LazyWinAdminModule\Tests\Run-Tests.ps1 -Suite Functions
```

### Test structure

| File | What it covers |
|---|---|
| `Integrity.Tests.ps1` | Module manifest, file structure, XAML validity, ApplicationState class |
| `Functions.Tests.ps1` | All 24 private functions — parameter validation, logic, error paths, local routing |

### Example: service control tests

`Invoke-ComputerServiceControl` (v1.3.0) ships with 16 dedicated tests.
Key pattern — use `Mock` on `Invoke-CimMethod` and assert on the output string with `-Match`:

```powershell
Describe 'Invoke-ComputerServiceControl' {
    Context 'Start action succeeds' {
        BeforeAll {
            Mock Get-CimInstance { [PSCustomObject]@{ Name = 'spooler' } }
            Mock Invoke-CimMethod { [PSCustomObject]@{ ReturnValue = 0 } }
        }
        It 'Returns [OK] message' {
            $r = Invoke-ComputerServiceControl -ComputerName 'SRV01' `
                     -ServiceName 'spooler' -Action Start
            $r | Should -Match '^\[OK\].*spooler.*Started'
        }
    }
}
```

> **Why `-Match` instead of `-BeLike`?**
> PowerShell's `-like` treats `[OK]` as a character class (matching a single char O or K), not a literal string.
> Use regex `-Match` with `\[OK\]` to assert on the exact bracket syntax.

### Mocking `Invoke-CimMethod`

Functions that call `Invoke-CimMethod -InputObject [CimInstance]` cannot be mocked with `PSCustomObject` — the parameter type constraint rejects it before Pester can intercept.
All service-control CIM calls use `-Query [string]` instead, which has no type constraint:

```powershell
# Mockable
Invoke-CimMethod -Query "SELECT * FROM Win32_Service WHERE Name='spooler'" -MethodName 'StartService'
```

---

## Coding conventions

### Private functions

- One function per file, filename = function name + `.ps1`
- `[CmdletBinding()]` on every function
- `$isLocal` pattern for all CIM functions (see [Architecture Deep Dive](architecture-deep-dive))
- Return strings prefixed with `[OK]`, `[!]`, or `Error:` for uniform output box handling
- No stack traces, credential values, or exception detail in return strings

### UI handlers (Start-LazyWinAdmin.ps1)

- Every handler starts with the relevant pre-flight guard (`$RequireComputerName`, `$RequireCloudSession`, `$RequireExchangeSession`)
- Background work is dispatched via `Start-ThreadJob` with an `-InitializationScript` that dot-sources the required private function
- `Register-ObjectEvent` enqueues results into `$state.SyncHash.UIQueue`
- The `DispatcherTimer` (50 ms) drains the queue on the UI thread

### XAML (MainView.xaml)

- Control names follow `lv` (ListView), `btn` (Button), `txt` (TextBox), `lbl` (Label), `cb` (CheckBox/ComboBox) prefixes
- All layout uses `Grid` — avoid `StackPanel` for anything that needs scrolling or resizing
- Keep XAML free of code-behind logic; all event wiring happens in PowerShell

---

## Contribution workflow

1. **Fork** `dutch2005/LazyWinAdmin_GUI` and create a feature branch from `master`
   (e.g. `feat/my-new-tab`)
2. **Add the private function** in `LazyWinAdminModule/Private/MyFunction.ps1`
3. **Write tests** in `Functions.Tests.ps1` — cover parameter validation, happy path, error path, and local routing
4. **Wire the UI** — add XAML controls to `MainView.xaml`, register handlers in `Start-LazyWinAdmin.ps1`
5. **Run the full test suite** — `pwsh -File .\LazyWinAdminModule\Tests\Run-Tests.ps1`
6. **Update README.md** and the relevant wiki page(s)
7. Open a pull request against `dutch2005/LazyWinAdmin_GUI` `master`

> If you intend to contribute back to `lazywinadmin/LazyWinAdmin_GUI` (the upstream), note that the fork's history diverges from the upstream's `master`. Open a separate PR there using the bridge-branch approach described in the PR #8 description.

---

*Thank you for helping keep LazyWinAdmin modernized and stable.*
