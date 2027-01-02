# EzFrames Plugin — Releases

Download and auto-update assets for the EzFrames plugin for Adobe After Effects.

- **Windows:** `EzFramesPluginInstaller-vX.Y.Z.exe`
- **macOS (Apple silicon):** `EzFrames-X.Y.Z.pkg`

Get the plugin, the setup guide and support at **https://ezframes-app.com**. Once installed, the plugin checks for and installs updates on its own.

## Verifying a download

Each release lists its installer's SHA-256. On Windows:

```
Get-FileHash .\EzFramesPluginInstaller-v<version>.exe
```

Updates are delivered through a release manifest signed with an offline key pinned in the plugin, and every downloaded file is checked against the SHA-256 recorded in that signed manifest.

## Third-party software

Open-source components ship with the license and notice files required by their licenses, alongside the release assets that contain them.
