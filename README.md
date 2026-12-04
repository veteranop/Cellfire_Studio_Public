# Cellfire RF Studio

Public releases for Cellfire RF Studio — professional RF propagation analysis software.

## Download

Find the latest Windows installer under [Releases](../../releases). The public download URL is:

```
https://github.com/veteranop/Cellfire_Studio_Public/releases/latest/download/CellfireRFStudio-Setup.exe
```

## Release naming contract (do not break the download link)

`https://cellfire.io/downloads` points at the URL above, so **every** release must ship an asset
named exactly `CellfireRFStudio-Setup.exe`. GitHub's `releases/latest/download/<name>` path resolves
by asset name, not by a stored alias: a differently-named asset (e.g. `CellfireRFStudio-win-x64.exe`)
returns 404 for every visitor even though the release exists.

- Keep this repository **public** — anonymous download URLs on a private repo always 404.
- On each release, upload the installer as `CellfireRFStudio-Setup.exe`.
- After publishing, verify anonymously (no auth): `curl -sIL -o /dev/null -w '%{http_code}\n'` on the
  URL above must end in `200` with `Content-Disposition: attachment; filename=CellfireRFStudio-Setup.exe`.

## macOS

No macOS build is published yet. The macOS button on the downloads page is a "Coming Soon"
placeholder — do not add a macOS asset name here until a real build is validated on hardware.
