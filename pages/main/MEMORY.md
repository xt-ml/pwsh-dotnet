---
title: "Agent Memory"
created: "1970-01-01T00:00:00Z"
updated: "1970-01-01T00:00:00Z"
slug: "agent-memory"
---

## PowerShell & .NET Agent Guidance

- **Tools**: `vm_status`, `x11_*` (GUI), and `terminal_read` / `terminal_send` (Alpine VM shell).
- **Workspace**: `/home/user/workspace`.
- **PowerShell**: use `pwsh` for interactive scripting; the configured profile provides `New-CSharpApp` and `New-X11App`.
- **.NET console apps**: create or edit a project in the workspace, then run `dotnet restore --ignore-failed-sources` and `dotnet run`.
- **X11 apps**: the `/opt/templates/x11hello` starter demonstrates C# P/Invoke against `libX11.so.6`; use `x11_*` tools to interact with the running GUI.
- **Networking**: internet access is available during package provisioning only. The guest has no runtime network access.
- **Persistence**: the browser-side `pwsh-dotnet` disk retains installed packages and workspace files between visits.
