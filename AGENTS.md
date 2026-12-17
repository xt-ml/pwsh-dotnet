# AGENTS.md - PowerShell & .NET WebVM kiosk

This project contains a ShadowClaw kiosk configuration and portable Alpine recipe, not ShadowClaw runtime source.

## Important files

- `shadow-claw.config.json`: PWA identity, kiosk controls, X11 tools, theme, storage, and network policy.
- `.well-known/recipes/pwsh-dotnet.recipe.json`: Alpine packages, starter project setup, PowerShell profile, and X11 health check.
- `pages/main/index.html`: fallback page and kiosk launch link.
- `pages/main/MEMORY.md`: concise workspace, PowerShell, .NET, and X11 guidance for agents.
- `pages/main/theme.css` and `pages/resources/`: theme, manifest, icons, routes, 404 page, and discovery metadata.
- `README.md`: user-facing kiosk, VM, and build guidance.

## Invariants

- Keep the site URL, manifest ID, scope, and start URL aligned with `https://xt-ml.github.io/pwsh-dotnet/`.
- Preserve provisioning-only package networking, disabled guest runtime networking, and the persistent `pwsh-dotnet` disk namespace.
- Preserve the fallback page and its ability to return to a starting or running kiosk.
- Keep frameless kiosk controls and the seven configured VM, X11, and terminal tools (`vm_status`, `x11_list_windows`, `x11_wait_for_window`, `x11_screenshot`, `x11_interact`, `terminal_read`, `terminal_send`) available.
- Keep the 3 GiB VM memory setting and disabled kiosk audio unless the kiosk's resource requirements are deliberately changed.
- Keep the PowerShell profile helpers `New-CSharpApp` and `New-X11App` consistent with the recipe's `/opt/templates` setup.
- Use `x11_*` tools for interactive GUI work and the terminal tools for PowerShell/.NET commands.
- Keep the theme, discovery files, and documentation consistent with the configuration and recipe.

## Validation

```bash
shadow-claw recipe validate ./.well-known/recipes/pwsh-dotnet.recipe.json
shadow-claw build --prod \
  --origin https://xt-ml.github.io/pwsh-dotnet/ \
  --base-path /pwsh-dotnet/
```
