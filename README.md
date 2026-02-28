# Taurio Releases

Public release artifacts and auto-update endpoint for [Taurio](https://taurio.dev) – a local development environment manager for Windows.

## Download

Go to [Releases](https://github.com/version-two/taurio-releases/releases/latest) and download the `.exe` installer.

## Auto-Update

Taurio includes a built-in auto-updater. The app checks this repository for new versions on startup and installs updates automatically. The update endpoint is:

```
https://github.com/version-two/taurio-releases/releases/latest/download/latest.json
```

## Verification

Each release includes a signed `.nsis.zip.sig` file. The updater verifies signatures automatically before applying updates.

## License

Taurio is proprietary software. See the installer license agreement for details.
