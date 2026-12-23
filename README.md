# hyperdrive

hyperdrive is the cloud add-on of [rustyfiles](https://github.com/gelenmedya/rustyfiles), the file manager for Windows. It opens
Google Drive, OneDrive, Dropbox and the many other clouds [rclone](https://rclone.org) knows as folders in rustyfiles' tabs, and
shows uploads and downloads in rustyfiles' Status Center.

## Install

rustyfiles › Settings › Add-ons › hyperdrive › **Install**. Then turn on **Show hyperdrive accounts**, add an account, and pick it
in the sidebar.

## How it works

- **rclone does the cloud work.** Installing hyperdrive downloads rclone from rclone.org, the official Windows build for your
  processor (x64 or ARM64). rustyfiles keeps the file only when its SHA-256 is the one pinned in its add-on list.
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

## Third-party code

[rclone](https://github.com/rclone/rclone) is MIT licensed, by Nick Craig-Wood and the rclone contributors. It is not part of this
repository: it is downloaded from rclone.org when you install hyperdrive and runs as a program of its own.

## Licence

MIT, see [LICENSE](LICENSE).
