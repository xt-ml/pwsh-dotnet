# [PowerShell & .NET WebVM kiosk](https://xt-ml.github.io/pwsh-dotnet/)

[![ShadowClaw](https://img.shields.io/badge/Github-xt--ml%2Fshadow--claw-red.svg)](https://github.com/xt-ml/shadow-claw)
[![pwsh-dotnet](https://img.shields.io/badge/Github-xt--ml%2Fpwsh--dotnet-green.svg)](https://github.com/xt-ml/pwsh-dotnet)
[![Ask DeepWiki](https://img.shields.io/badge/DeepWiki-xt--ml%2Fpwsh--dotnet-blue.svg)](https://deepwiki.com/xt-ml/pwsh-dotnet)

[![pwsh-dotnet](pages/resources/assets/screenshots/pwsh-dotnet-screenshot.png)](https://xt-ml.github.io/pwsh-dotnet/)

PowerShell 7 and the .NET 10 SDK run as native applications in an Alpine Linux virtual machine in the browser, using [ShadowClaw](https://github.com/xt-ml/shadow-claw) and Unkernel. The planned deployment is [xt-ml.github.io/pwsh-dotnet](https://xt-ml.github.io/pwsh-dotnet/).

## Starting and using the kiosk

The first start installs PowerShell, .NET, and the starter projects; this can take several minutes. The starting screen reports provisioning progress and logs. After the recipe's health-check timeout, **Open ShadowClaw** is available while startup continues.

The kiosk has a frameless X11 canvas. Tap or pull down the top-center handle (or drag it to any screen edge) for keyboard, full screen, and **Open ShadowClaw** controls. From the fallback page, select **Launch PowerShell & .NET** to return to the starting screen or the running window. `?kiosk=0` also opens ShadowClaw.

The VM disk is persistent browser storage under the `pwsh-dotnet` namespace, so later starts normally reuse installed packages, templates, and workspace files. Clearing browser data or resetting the disk removes that storage. Package networking is enabled during provisioning and disabled for guest runtime.

## PowerShell and .NET

The terminal starts PowerShell 7 in `/home/user/workspace`. The configured profile provides:

- `New-CSharpApp [Name]` to create a .NET console project in the workspace.
- `New-X11App [Name]` to copy the C# X11 starter project into the workspace.

The console template is built during provisioning. The X11 starter in `/opt/templates/x11hello` demonstrates C# P/Invoke against `libX11.so.6`; use the `x11_*` tools to interact with its window.

## Configuration and build

- [`shadow-claw.config.json`](shadow-claw.config.json) configures the kiosk, X11 tools, PWA identity, theme, persistent disk, and network policy.
- [`.well-known/recipes/pwsh-dotnet.recipe.json`](.well-known/recipes/pwsh-dotnet.recipe.json) declares the Alpine packages, starter projects, entrypoint, and X11 health check.
- [`pages/main/index.html`](pages/main/index.html) is the fallback page and kiosk launch link.
- [`pages/main/MEMORY.md`](pages/main/MEMORY.md) provides concise workspace and tool guidance for agents.
- [`pages/main/theme.css`](pages/main/theme.css) and [`pages/resources/`](pages/resources/) contain the theme, PWA assets, and site metadata.

With the ShadowClaw CLI installed, validate the recipe and build for GitHub Pages:

```bash
shadow-claw recipe validate ./.well-known/recipes/pwsh-dotnet.recipe.json
shadow-claw build --prod \
  --origin https://xt-ml.github.io/pwsh-dotnet/ \
  --base-path /pwsh-dotnet/
```

The default build output is `dist/public/`. Deploy that directory to the `/pwsh-dotnet/` GitHub Pages site.
