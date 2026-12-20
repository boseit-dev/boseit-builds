# Boseit Games builds

Official release files for the free games by [Boseit Games](https://boseitgames.vercel.app), an independent game studio.
Each game's official website picks the right file for your computer and has the system requirements, install steps and support.

| Game | What it is | Official website | Showcase | Platforms |
|---|---|---|---|---|
| Grand Apex | Formula-style racing game | [grandapex.vercel.app](https://grandapex.vercel.app) | [grand-apex-game](https://github.com/boseit-dev/grand-apex-game) | Windows, macOS, Linux |
| CookFaster | Chaotic co-op cooking game for 1 to 10 players | [cookfaster.vercel.app](https://cookfaster.vercel.app) | [cookfaster-game](https://github.com/boseit-dev/cookfaster-game) | Windows, macOS |
| DISPATCH 911 | Emergency dispatch simulator | [dispatch911.vercel.app](https://dispatch911.vercel.app) | [dispatch-911-game](https://github.com/boseit-dev/dispatch-911-game) | Windows, macOS (Apple silicon) |
| Night Shift | First-person convenience-store horror game | [nightshiftgame.vercel.app](https://nightshiftgame.vercel.app) | [night-shift-game](https://github.com/boseit-dev/night-shift-game) | Windows, macOS |
| RIGSMITH | PC building and repair simulator | [rigsmithgame.vercel.app](https://rigsmithgame.vercel.app) | [rigsmith-game](https://github.com/boseit-dev/rigsmith-game) | Windows, macOS |
| Lantern & Loaf | Cosy magical bakery adventure | [lanternandloaf.vercel.app](https://lanternandloaf.vercel.app) | [lantern-and-loaf-game](https://github.com/boseit-dev/lantern-and-loaf-game) | Windows, macOS |

Releases are tagged `<game>-<version>`, for example `grand-apex-1.8.8`. Each release lists its changes. Installed games update themselves when a new version is published here.

## Installing

The builds aren't code-signed or notarised, so Windows and macOS show a warning the first time you open them. That means there's no publisher certificate, not that a problem was found.

- **macOS:** move the app to Applications, open it once, then go to System Settings > Privacy & Security and click Open Anyway.
- **Windows:** if SmartScreen shows "Windows protected your PC", click More info, then Run anyway.

## Checking a download

GitHub shows a SHA-256 checksum next to every file on the release page, and each game's website lists them too. To check a file:

- **macOS:** `shasum -a 256 <file>`
- **Windows (PowerShell):** `Get-FileHash <file> -Algorithm SHA256`

## Support

[Boseit Games support page](https://boseitgames.vercel.app/support) · Trailers: [Boseit Studio on YouTube](https://www.youtube.com/@BoseitStudio) · Also on [itch.io](https://boseit.itch.io)
