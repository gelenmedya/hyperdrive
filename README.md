# hyperdrive

hyperdrive is the cloud add-on of [rustyfiles](https://github.com/gelenmedya/rustyfiles), the file manager for Windows. It opens
Google Drive, OneDrive, Dropbox and the many other clouds [rclone](https://rclone.org) knows as folders in rustyfiles' tabs, and
shows uploads and downloads in rustyfiles' Status Center.

## Install

rustyfiles › Settings › Add-ons › hyperdrive › **Install**. Then turn on **Show hyperdrive accounts**, add an account, and pick it
in the sidebar.

## How it works

- **rclone does the cloud work.** Each hyperdrive release carries rclone's own Windows build for each processor (x64 and ARM64),
  unchanged. The release workflow takes it from downloads.rclone.org only after checking rclone's SHA256SUMS and its signature
  with rclone's release signing key; the rclone version of a release is in `rclone.txt`. rustyfiles installs a release only when
  its SHA-256 is the one pinned in rustyfiles' add-on list.
- **Nothing is reachable from outside.** rustyfiles starts `rclone rcd` on `127.0.0.1` with a random port, user and password, and
  talks to it through rclone's remote control API. Folders are listed and files are moved through it, off rustyfiles' interface
  thread.
- **Your accounts stay in rclone's own configuration.** rustyfiles never keeps your cloud passwords or tokens. Removing hyperdrive
  leaves the rclone configuration in place, so the accounts are still there if you install it again.
- **Mounting as a drive** is offered only when [WinFsp](https://winfsp.dev) is installed. hyperdrive never asks for administrator
  rights.

## Code

hyperdrive's side is part of rustyfiles: `crates/rf-app/src/hyperdrive.rs` and `crates/rf-app/src/hyperdrive/`. Problems and ideas
are welcome as [rustyfiles issues](https://github.com/gelenmedya/rustyfiles/issues) or on the
[rustyfiles Discord](https://discord.gg/rustyfiles).

## Releases

A tag `vX.Y.Z` (matching `VERSION`) builds `hyperdrive-X.Y.Z-x64.zip` and `hyperdrive-X.Y.Z-arm64.zip` with
`.github/workflows/release.yml` and publishes them with their SHA-256. A new rclone means a new hyperdrive version: change
`rclone.txt`, raise `VERSION`, tag.

## Third-party code

[rclone](https://github.com/rclone/rclone) is MIT licensed, by Nick Craig-Wood and the rclone contributors. Its source is not part of
this repository: the release zips carry its official build and its licence (`RCLONE-LICENSE.txt`), and it runs as a program of
its own.

## Licence

MIT, see [LICENSE](LICENSE).
