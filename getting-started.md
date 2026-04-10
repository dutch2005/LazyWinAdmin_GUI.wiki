---
title: "Getting Started"
description: "Installation, requirements, and launching the GUI — v1.3.0."
---

# Getting Started

## Requirements

| Requirement | Details |
|---|---|
| PowerShell | 7.4 or newer |
| OS | Windows 10 / 11 / Server 2019+ |
| .NET | Included with PS 7.4+ |
| Microsoft Graph (cloud features) | `Microsoft.Graph.Authentication`, `.Users`, `.Groups`, `.DeviceManagement` |
| Azure (cloud features) | `Az.Accounts`, `Az.ResourceGraph` |
| Exchange Online (optional) | `ExchangeOnlineManagement` — required for Exchange tab |
| RSAT (optional) | `Rsat.ActiveDirectory` — required for Active Directory tab |

> **WinRM note:** WinRM is only required when targeting *remote* machines. For the local machine, all CIM functions detect `localhost` and omit `-ComputerName`, bypassing WinRM entirely.

## Installation

```powershell
# 1. Clone the repository
git clone https://github.com/dutch2005/LazyWinAdmin_GUI.git
cd LazyWinAdmin_GUI

# 2. Install required PowerShell modules (first time only)
Install-Module Microsoft.Graph.Authentication, Microsoft.Graph.Users, `
    Microsoft.Graph.Groups, Microsoft.Graph.DeviceManagement, `
    Az.Accounts, Az.ResourceGraph -Scope CurrentUser

# 3. Optional: Exchange Online tab
Install-Module ExchangeOnlineManagement -Scope CurrentUser

# 4. Import and launch
Import-Module .\LazyWinAdminModule\LazyWinAdminModule.psd1 -Force
Start-LazyWinAdmin
```

## What you'll see

The GUI opens with **11 tabs**:

| Tab | What it does | Requires |
|---|---|---|
| System & Network | Ping (WinRM port 5985), Uptime, Enable/Disable RDP | Computer name |
| Services | List, filter, Start/Stop/Restart, Export CSV | Computer name |
| Software Inventory | Installed software via StdRegProv, filter, Export CSV | Computer name |
| Hardware Inventory | Model, CPU, RAM, OS, motherboard, disks | Computer name + Admin |
| Network | Adapters, IPs, MAC, DHCP, gateway, Export CSV | Computer name |
| Identity — Local | Local users and groups | Computer name |
| Identity — Entra ID | Entra ID users/groups via Microsoft Graph | Cloud auth |
| Identity — Active Directory | AD computers, users, groups via RSAT | RSAT module |
| Governance & Compliance | Intune devices, Intune Scripts, Azure Resources | Cloud auth |
| Device Compliance | Check/remediate local settings (no network required) | — |
| Exchange | View/mirror/grant mailbox permissions | Exchange connection |
| Registry | Read/write/delete registry values | Computer name |
| Cloud Auth | Sign in via Microsoft Graph (interactive or service principal) | — |

## Admin elevation

The status bar always shows your elevation level:

- **`Administrator` (green)** — full functionality
- **`(!) Standard User` (amber)** — hardware inventory, RDP toggle, and registry writes to HKLM will fail

Click **Restart as Admin** in the status bar to relaunch elevated.

## Running the tests

```powershell
# Full suite (auto-installs Pester 5+ if missing)
pwsh -NoProfile -File .\LazyWinAdminModule\Tests\Run-Tests.ps1

# Detailed output
pwsh -NoProfile -File .\LazyWinAdminModule\Tests\Run-Tests.ps1 -Output Detailed

# Single suite
pwsh -NoProfile -File .\LazyWinAdminModule\Tests\Run-Tests.ps1 -Suite Integrity
```

**Expected: 228 tests, 0 failures.**

## v1.3.0 new features

- **Service Start / Stop / Restart** — select a service in the list then click the action button
- **Export CSV** — on Services, Software, Network, Intune Devices, and Mailbox Permissions tabs
- **Result count labels** — shows `"N item(s)"` after each query on all major list views
- **Status bar clock** — live `HH:mm:ss` in the status bar
- **Copy Row to Clipboard** — right-click any row in any list view

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Services/Hardware show no data on localhost | WinRM not running | Not needed for localhost — all local CIM calls bypass WinRM. Check if running as admin. |
| "Cloud authentication required" message | Not signed in | Use Cloud Auth tab to sign in with Microsoft |
| Registry write fails | Not elevated | Use Restart as Admin button in status bar |
| Exchange tab buttons are greyed / blocked | Exchange not connected | Use Exchange › Connection tab to sign in |
| AD tab returns no data | RSAT not installed | `Get-WindowsCapability -Name Rsat.ActiveDirectory* -Online \| Add-WindowsCapability -Online` |
