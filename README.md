# Peerflix ES — a Kino plugin

Movies and series in **Spanish and English** (Spanish first, Castilian) from torrent sources, through the
[Peerflix](https://config.peerflix.mov) Stremio addon, with the catalog from TMDB. It needs Kino 0.9.66 or newer.

Peerflix answers with torrents (no debrid account needed), so everything opens in the **Torcino** app, which plays the
torrent while it downloads (and converts what the device cannot open).

## You need the Torcino app

Download it here: **<https://github.com/torcino/torcino/releases/latest>**

Kino can also offer to download it for you: the first time you play a torrent, Kino asks to install Torcino (it downloads
the universal APK from that release and checks its sha256 before handing it to Android's installer). The sha256 pinned in
this plugin's manifest is for `torcino-0.1.1-universal.apk`.

On a computer (Kino for Windows, Linux or macOS) the manifest's `desktop` entry names the matching Torcino package from release `v0.1.2` (`torcino-0.1.2-windows.zip`, `-linux.zip`, `-macos.zip`); Kino downloads it, checks its sha256 and keeps it, and runs it as a background process that ends when idle.

## Install the plugin in Kino

Plugins → **+** → type the repository address (`owner/repo`) → accept. Settings:

| Setting | What it does |
| --- | --- |
| Audio language | *Spanish and English, Spanish first* (default), *Spanish only* or *All languages* (also French, Italian…). Peerflix flags each torrent with its audio language; Latin American flags and "castellano" / "latino" in the name count as Spanish. |
| **With Torcino**: Maximum quality, Maximum size | A torrent plays while it downloads, so Torcino gets a light one with many seeders: within these limits (1080p and 8 GB by default). If nothing fits, the smallest is offered. |

## What to expect

- Most of the Spanish audio is **Castilian** (Spain). Series have far fewer torrents than movies.
- The Home is the same as Torcino HD's: fourteen TMDB rows, each browsable with "Ver más".

## How it picks for Torcino

1. Spanish audio first, then torrents within the quality and size limits, most seeders first, then the better picture, then the smaller file.
2. The best one is handed to Torcino; the next four are offered as copies in Kino's copies menu.
3. A season pack keeps the right file (`so=<index>` in the magnet, including 0), and the trackers are the ones Peerflix gives.

## Develop

```
node --test test/plugin.test.mjs    # offline: a fake Peerflix, no network
node sdk/validate.mjs .             # the manifest, as Kino checks it
```

`sdk/` is the Kino SDK kit at apiVersion 42 (Kino 1.1.0). Developer mode pushes this plugin to a device over adb: `node sdk/dev.mjs push .` (add `--watch` to push on every save). An SDK MCP server for AI assistants is in `sdk/mcp/README.md`.

`sdk/` and `contract.json` are Kino's open test kit (Apache-2.0). Use this plugin with content you have the right to watch.
