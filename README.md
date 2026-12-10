# unchess

**Stockfish’s best move, drawn on your chessboard.**

unchess reads the board on your screen, asks Stockfish on your own PC and draws the best move as an arrow. Made for study and for games against the computer.

**[Download for Windows](https://github.com/blnkDev/unchess-releases/releases/latest/download/unchess.exe)** · [Website](https://playunchess.vercel.app) · [All releases](https://github.com/blnkDev/unchess-releases/releases)

---

## Why is this repo empty?

On purpose. unchess is closed source, so there is no code to browse here. This repo only does two jobs:

- **Hosts the downloads.** Every version of `unchess.exe` lives in the [Releases](https://github.com/blnkDev/unchess-releases/releases) tab, with its release notes.
- **Powers updates.** On launch, unchess looks at the latest release here to see if there is a newer version.

If you came for the app, the button above is all you need.

## Install

1. Download `unchess.exe`. It is portable: nothing to install.
2. Run it. On first launch it offers to download the official Stockfish engine (about 40 MB). That is the only time it needs internet.
3. Pick a source in the app and press **Iniciar**.

**Windows says “unrecognized app”?** The file is not code-signed yet, so SmartScreen warns about it. Choose **More info**, then **Run anyway**.

## Check the download (optional)

Each release shows a SHA-256 next to the file. To compare it with yours, run this in PowerShell from the folder of the download:

```powershell
certutil -hashfile unchess.exe SHA256
```

The two values should match exactly.

## Updates

unchess updates itself. When a new version is out, it asks before doing anything. If you say yes, it downloads the new file, checks it against the SHA-256 published here and restarts. If you say no, it only asks again for a newer version.

## Requirements

- Windows 10 or 11 (64-bit)
- Internet once, to download Stockfish

## Credits

By **unmorvid😈** and **blxnk**.

The chess engine is [Stockfish](https://stockfishchess.org), licensed GPLv3. unchess does not bundle it: the app downloads the official release for you.
