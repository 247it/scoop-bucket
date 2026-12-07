# Scoop bucket for Switch Config App

[![Tests](https://github.com/247it/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/247it/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/247it/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/247it/scoop-bucket/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) bucket of 247-IT. It contains
[Switch Config App](https://switchconfig.app/en/), a Windows desktop program
for managing network switches from many vendors: discovery, ports, VLANs,
topology, MAC search and configuration backups.

## Install

```pwsh
scoop bucket add 247it https://github.com/247it/scoop-bucket
scoop install 247it/switchconfigapp
```

Update with `scoop update switchconfigapp`, remove with
`scoop uninstall switchconfigapp`.

## Notes

- Without a license key the app runs as the Free edition (up to 5 switches,
  full feature set, no time limit).
- Inventory, credentials and license are stored in `%APPDATA%\SwitchConfigTool`
  and are kept on update and uninstall.
- Requires Windows 10 (version 1809 or later), Windows 11 or Windows Server
  2016 or later, 64-bit.
- Scoop unpacks the installer into its own folder; there is no entry under
  "Apps & features". The regular installer is available at
  <https://switchconfig.app/en/>.

New versions are picked up automatically from the
[releases](https://github.com/247it/switchconfig-releases/releases).

## License

The manifests in this repository are released under the terms in
[LICENSE](LICENSE). Switch Config App itself is proprietary software; see the
[terms](https://switchconfig.app/en/terms).
