# stream-videos

[![CI](https://github.com/venfriti/home-library/actions/workflows/ci.yml/badge.svg)](https://github.com/venfriti/home-library/actions/workflows/ci.yml)

A personal video streaming server and native client monorepo: one Go binary, running as a Windows
service, serving a local media library (LAN, direct-play, never transcoded)
and a cloud library (Cloudflare R2, HLS-transcoded via ffmpeg) behind a
single-user login. Everything — server, HTML/CSS/JS, templates — lives in
[main.go](main.go).

![Movie detail page](docs/screenshots/detail-preview.jpg)

## Architecture

| Component | Stack | Role |
|---|---|---|
| [`main.go`](main.go) | Go 1.25 (Windows SCM service) | Direct-play HTTP range & WebDAV LAN server, Cloudflare R2 HLS transcoding, TMDB/LLM metadata cache, ffmpeg audio/subtitle track enforcement, PGS OCR |
| [`windows/`](windows/README.md) | C# / .NET 10 WPF + libVLC | Native desktop player bypassing browser `<video>` codec limits (AC3/EAC3/DTS/TrueHD/FLAC) with DPAPI-encrypted credential storage |
| [`androidtv/`](androidtv/) | Kotlin / Jetpack Compose | Native Android TV client sharing `/api/progress`, playlists, and server discovery |

## Build & Verification

```bash
# Go server static analysis and Windows binary build (works cross-platform)
GOOS=windows GOARCH=amd64 go vet ./...
GOOS=windows GOARCH=amd64 go build -o stream.exe .

# Native Windows WPF player (requires .NET 10 SDK on Windows)
dotnet build windows/StreamVideosPlayer/StreamVideosPlayer.csproj -c Release
```

## Selected Merged PRs

**PR:** [`venfriti/home-library#2`](https://github.com/venfriti/home-library/pull/2) — Remove unreachable statement after blocking `select {}` in foreground `serve` CLI handler
- **Root Cause:** Enabling `GOOS=windows go vet ./...` caught unreachable code at `main.go:12181`, where `_ = srv` appeared after an unconditional blocking `select {}` in `case "serve"`.
- **Integration Point:** Replaced `srv := startServer()` + trailing `_ = srv` directly in `main()`'s foreground CLI branch (`_ = startServer()`) rather than suppressing `go vet`'s `unreachable` analyzer in CI.
- **Blast Radius:** Audited the Windows SCM service path (`runAsService`), HTTP/WebDAV handlers, R2 HLS pipeline, and native clients; change is isolated to foreground `stream serve` startup with identical blocking behavior.
- **Verification:** Passes `Go Server (vet & Windows build)` (`go mod verify`, `GOOS=windows go vet`, `go build`, `go test -c`) and `Windows WPF Client (.NET 10 build)` in GitHub Actions on `master`.

**PR:** [`venfriti/home-library#1`](https://github.com/venfriti/home-library/pull/1) — Add cross-OS Go/WPF GitHub Actions CI pipeline and surface architecture docs
- **Root Cause:** The multi-runtime monorepo lacked automated merge gates catching Windows-specific Go API regressions (`golang.org/x/sys/windows/svc`), module checksum drift, or `.NET 10` WPF build breaks before merging to `master`.
- **Integration Point:** Added `.github/workflows/ci.yml` splitting `GOOS=windows` Go vet/build onto fast `ubuntu-latest` runners while dedicating `windows-latest` to the `net10.0-windows` WPF Release build with Go and NuGet caching.
- **Blast Radius:** Zero runtime edits to `main.go`, `windows/`, or `androidtv/`; runs with least-privilege `contents: read` permissions.
- **Verification:** Both jobs (`Go Server` and `Windows WPF Client`) run automatically on every push and pull request and are enforced via `master` branch protection.

## Running it

```
stream setup       # interactive: sets the login password, R2/TMDB/etc keys in config.json
stream install      # registers the Windows service (run as Administrator)
net start stream    # or: Start-Service stream
stream uninstall     # removes the service (run as Administrator)
stream serve         # run in the foreground instead of as a service, for local testing
```

`config.json` sits next to the executable and is never committed (see
`.gitignore`) — it holds the login password hash, R2 credentials, the TMDB
API key, and local paths (library folders, watch folder, ffmpeg/yt-dlp
binaries).

### Deploying a new build

The service holds its binary open while running, so a rebuild has to stop the
service first:

```powershell
go build -o stream.new.exe .
# stop the service, swap stream.exe, restart it (needs elevation) — see
# swap.ps1 pattern used throughout this project's history for the exact
# stop/copy/poll/restart sequence.
```

## What it does

- **Local library** — walks the configured folders (`local_library_folders`
  in config.json), serves video files directly over the LAN with range
  support, no transcoding. TMDB + a local LLM identify each file (title,
  year, season/episode) and the result is cached in `local_meta.json`, keyed
  by the file's path so re-downloads and renames still resolve correctly.
- **Cloud library** — files uploaded to R2 get ffmpeg-transcoded to HLS in
  the background, with per-file processing state polled by the client.
- **Audio/subtitle enforcement** — every local file is probed once
  (`AudioCheckVer`, bumped to force a re-check) and, if needed, remuxed
  (stream copy, no re-encode) so an English audio and subtitle track are both
  physically first and flagged default — the two signals real playback
  hardware actually looks at. A title whose TMDB `original_language` is
  Japanese keeps its Japanese track instead of being forced to an English
  dub; English subtitles are still the default either way. A file that's
  still mid-download (see `isFileStable`/`looksIncomplete`) is left alone
  until its size and header both settle, rather than being probed prematurely
  or marked permanently checked on a false failure.
- **Extras** — a movie's bonus material and a season's own Featurettes
  folder are both recognized (by hand for a movie via `local_meta.json`'s
  `is_extra`/`main_key`; automatically for a TV season, from the folder's own
  naming — see `markShowFeaturettes`) and shown under that movie or that
  season rather than cluttering the wall as unidentified files.
- **PGS subtitle OCR** — a Blu-ray rip's subtitle track is usually a bitmap
  (PGS), not text, so ffmpeg can't just re-encode it the way it can a real
  SRT/ASS stream (see `textSubtitleCodecs`). When there's no text subtitle to
  fall back to, [PgsToSrt](https://github.com/Tentacule/PgsToSrt) OCRs the
  PGS track into a real WebVTT once per file (`PGSOCRVer`, gated the same way
  as the audio check), so it plays back through the same `<track>` element
  and CC toggle as everything else. Needs `pgstosrt_path` set in config.json,
  the .NET 8.0 runtime installed, and an `eng.traineddata` file (from
  [tessdata_best](https://github.com/tesseract-ocr/tessdata_best)) in a
  `tessdata` folder next to PgsToSrt.exe; unset, this is skipped entirely.
- **Torrent search/download** — Jackett search, qBittorrent download,
  optional auto-sort of finished downloads into the library.
- **Music videos** — yt-dlp-based search and download, artist/title parsed
  from the filename rather than an external lookup (see memory: no iTunes
  lookup).
- **Watch history & resume** — keyed by content identity (TMDB id, or
  normalized filename for unmatched files) rather than file path, so
  re-downloaded or renamed files still resume from where you left off.
- **Playlists** — user-created, composed cover art from member thumbnails.
- **FileDrop** — shares a session cookie with a configured external
  FileDrop instance so both apps see the same logged-in session.

## Data files

`local_meta.json` is tracked in git — it's the enrichment cache, and some of
its entries carry hand-corrected fields (title, tmdb id, season/episode,
is_extra/main_key) that a bulk enrichment pass must never overwrite; any
schema-changing or bulk-touching change to it should be backed up first (see
`metadata-backups/`, itself gitignored). `playlists.json`, `watch_history.json`
and `playback_progress.json` are local runtime state and are not committed.
