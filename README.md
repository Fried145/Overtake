# Overtake

Points existing Microsoft Edge shortcuts at Opera GX, reversibly. Edge itself is not touched.

## Build
1. Install the .NET 10 SDK (x64) on Windows 10/11.
2. In this folder run:

       dotnet publish -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true

3. Run `bin\Release\net10.0-windows\win-x64\publish\Overtake.exe`.
   Keep it in a permanent folder. On ARM PCs use `win-arm64`.

## Use
Click **Redirect all**, or select shortcuts first to change only those. **Restore** works the same way.
"All users" shortcuts prompt for administrator permission; the rest do not.

## How Edge shortcuts work, and the limits
| Location | What it is | Reliability |
|---|---|---|
| Desktop | A `.lnk`, per user or in Public Desktop | Good |
| Start Menu list | A `.lnk`, per user or in ProgramData | Good |
| Windows 11 Start pins | Stored by Windows by app ID, not as a file you can edit | Follows the Start Menu entry at best; test it |
| Taskbar pin | A `.lnk` in `User Pinned\TaskBar`, plus private registry data owned by Explorer | Best effort; test it |

The app edits only the `.lnk`, never the registry pin data. The shortcut keeps Edge's app ID, so
Opera GX windows may appear as a separate taskbar button. The clean alternative for the taskbar
is to unpin Edge, pin Opera GX and drag it to the same position (Win+number then matches).

Not affected: links opened by Windows Search, Widgets and similar (`microsoft-edge:` links),
the default browser setting, and anything that starts `msedge.exe` directly.

Edge updates or repairs can rewrite shortcuts. The app then shows "reverted to Edge"; redirect again.

## Backups
- Your shortcuts: `%LOCALAPPDATA%\EdgeToOperaGX`
- All-users shortcuts: `%ProgramData%\EdgeToOperaGX`

Restore all redirects before deleting these folders. A `.lnk.bak` file can also be restored by hand:
copy it over the shortcut (the `.json` beside it names the path).

## Test checklist
1. Redirect the Desktop shortcut, open it, check its icon and hotkey.
2. Restore it and confirm Edge opens.
3. Repeat for Start Menu and Taskbar; sign out and in, then test again.

## Edge Redirection engine
Turn it on in the app. It is the same exe run with `--engine`: a tray process that watches for new
`msedge.exe` processes, reads their command line, ends the ones it redirects and opens your browser.
No administrator rights, no hooks, and Edge's files and updates are untouched.
It is a race: Edge may sometimes flash or open the page anyway.

- Startup adds one value, `EdgeToOperaGX`, under `HKCU\...\CurrentVersion\Run`.
- Settings and log: `%LOCALAPPDATA%\EdgeToOperaGX`.
- Exit the tray icon before rebuilding or moving the exe, then click Repair.
- Remove: Restore Windows, then Restore all shortcuts, then delete the app and its data folders.

Not included: a second (registry hook) mode, per-application exclusions, a separate installer.

## Tests to run (none have been run yet)
| Test | How | Result |
|---|---|---|
| Edge-specific link | Test redirection button, or Win+R `microsoft-edge:https://example.com` | |
| Windows Search | Win key, type, open a web result | |
| Widgets / News | Open a story from Win+W | |
| Bing URL and replacement | Search with Replace Bing on | |
| Special characters | Search `C# & 100% + café` | |
| Disable | Switch off; links should open in Edge again | |
| Reboot | Start with Windows on, restart, check the tray icon | |

On EEA PCs, making Opera GX the default browser is enough for Windows Search (see the Windows Search page).

## Themes
Selecting a theme previews it everywhere. **Apply theme** saves it to `%LOCALAPPDATA%\EdgeToOperaGX\theme.txt`. Windows message boxes are not themed.

Data folders keep the name `EdgeToOperaGX`, so earlier settings and shortcut backups still apply.
