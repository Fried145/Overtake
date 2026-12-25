Overtake
Sends Edge shortcuts, Windows Search web results, Widgets and `microsoft-edge:` links to your browser
(Opera GX if installed, otherwise your default, or any you choose). Edge itself is not modified.
Use
Run `Overtake.exe` (Windows 10/11, 64-bit). On About, click Install on this PC.
Check the destination browser on Overview and turn redirection on.
To start it with Windows: Redirection > Engine > Start with Windows > Apply.
The exe is not code-signed, so Windows SmartScreen may warn about an unknown publisher.
Antivirus tools may also flag an app that watches and closes other processes.
Limits
Edge can sometimes open before Overtake stops it.
Copilot, Bing Chat and pages inside Windows panels are not redirected.
Some Windows 11 taskbar and Start pins cannot be edited.
Privacy
Nothing is sent anywhere, except that an update check asks GitHub for the latest release. The activity log stays on your PC and records only site addresses
unless you turn on Log full addresses (which includes search queries).
Remove
About > Undo changes, then delete `%LOCALAPPDATA%\Programs\Overtake` and `%LOCALAPPDATA%\EdgeToOperaGX`.
Publish an update
Raise `<Version>` in `Overtake.csproj`, then run `publish.cmd`.
On GitHub, create a release tagged `v` plus that version (for example `v2.3.0`).
Attach `dist\Overtake.exe` (keep that name) and publish the release.
Build
Install the .NET 10 SDK and double-click `publish.cmd`. The result is `dist\Overtake.exe`.
