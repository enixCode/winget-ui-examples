# winget-ui examples

Drop-in profile examples for **[enixCode/winget-ui](https://github.com/enixCode/winget-ui)**, a single-file PowerShell installer for Windows.

## Profiles

| File | Description |
|---|---|
| [`minimal.json`](minimal.json) | Bare essentials (Git, 7-Zip, Terminal, VS Code, browser) |
| [`dev-frontend.json`](dev-frontend.json) | Node, pnpm, Bun, dev-edition browser, Figma |
| [`dev-backend.json`](dev-backend.json) | Docker, lazygit, DBeaver, fzf/ripgrep/fd/jq |

## Use them

### From the menu

Launch `winget-ui.ps1`, press `S`, paste `enixCode/winget-ui-examples`. Profiles appear in your menu on the next refresh.

### From the CLI

```powershell
winget-ui.ps1 --add enixCode/winget-ui-examples
winget-ui.ps1                                   # the 3 profiles now show up
winget-ui.ps1 --update                          # pull updates later
```

## Customize

These examples live at the root of this repo (flat layout). Fork it, edit the JSON, then add **your fork** instead:

```powershell
winget-ui.ps1 --add <your-github-handle>/winget-ui-examples
```

## Profile format

See **[CUSTOM-CONFIGS.md](https://github.com/enixCode/winget-ui/blob/main/CUSTOM-CONFIGS.md)** in the main repo for the full schema reference, including custom shell commands and repository layout conventions.

Quick reference:

```json
{
  "name": "Profile name shown in the menu",
  "description": "...",
  "packageGroups": {
    "Group label": [
      { "name": "Display name", "id": "Winget.Package.Id", "selected": true }
    ]
  }
}
```

Find package IDs with `winget search <name>`.

## License

MIT
