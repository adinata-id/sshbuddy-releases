# sshbuddy releases

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/sshbuddy-horizontal-dark.svg">
  <img alt="sshbuddy" src="images/sshbuddy-horizontal.svg" width="320">
</picture>

sshbuddy is a desktop SSH client for Windows and Linux. This repository holds its release
downloads, bug reports, and feature requests. It has no source code: sshbuddy is free to use and is
distributed without its source, so pull requests are not accepted.

macOS packaging and CI are deferred for now and are not available in v0.3.0.

## Requirements

- **Windows:** Windows 10 (version 1903 or newer) or Windows 11, 64-bit (`x64`), with Direct3D 11
  graphics.
- **macOS:** Not available in v0.3.0; macOS packaging and CI are deferred.
- **Linux:** 64-bit (`x86_64`) with glibc 2.35 or newer (Ubuntu 22.04+, Fedora 35+, Arch Linux),
  X11 or Wayland, and a Vulkan driver.

## Install

### Windows

Download `sshbuddy-<version>-windows-x86_64-setup.exe` from the latest release and run it.

The installer is per-user and needs no administrator rights. It installs to
`%LOCALAPPDATA%\Programs\sshbuddy`, adds **sshbuddy** to the Start Menu, and offers an optional
Desktop shortcut. Uninstall it from Windows *Installed apps* (Settings → Apps → Installed apps).

Upgrades keep your Vault and settings in `%APPDATA%\sshbuddy`; uninstalling sshbuddy does not
remove that folder. Logs are in `%LOCALAPPDATA%\sshbuddy\state`.

### macOS

macOS packages are deferred and are not available in v0.3.0. No `.dmg` assets are published in
this release, and there are no macOS install instructions to follow yet.

### Linux

Each release provides:

- Debian/Ubuntu: `sshbuddy-<version>-linux-x86_64.deb`
  ```sh
  sudo apt install ./sshbuddy-<version>-linux-x86_64.deb
  ```
- Fedora/RHEL: `sshbuddy-<version>-linux-x86_64.rpm`
  ```sh
  sudo dnf install ./sshbuddy-<version>-linux-x86_64.rpm
  ```
- Portable AppImage: `sshbuddy-<version>-linux-x86_64.AppImage`
  ```sh
  chmod +x sshbuddy-<version>-linux-x86_64.AppImage
  ./sshbuddy-<version>-linux-x86_64.AppImage
  ```
- Tarball: `sshbuddy-<version>-linux-x86_64.tar.gz`
  ```sh
  tar -xzf sshbuddy-<version>-linux-x86_64.tar.gz
  cd sshbuddy-<version>-linux-x86_64
  sudo install -Dm755 sshbuddy /usr/local/bin/sshbuddy
  ```
- Arch Linux / Omarchy (AUR): `sshbuddy-bin`
  ```sh
  yay -S sshbuddy-bin
  # or: paru -S sshbuddy-bin
  ```

The Vault lives in `$XDG_DATA_HOME/sshbuddy` (default `~/.local/share/sshbuddy`), settings in
`$XDG_CONFIG_HOME/sshbuddy` (default `~/.config/sshbuddy`), and logs in
`$XDG_STATE_HOME/sshbuddy` (default `~/.local/state/sshbuddy`). The Vault key is kept in the
system keyring through Secret Service, or protected by your Master Password when no keyring is
available.

## Windows SmartScreen

The Windows installer is not Authenticode-signed yet, so Windows Defender SmartScreen may show
*Windows protected your PC* the first time you run it. Choose **More info** → **Run anyway** to
continue. Verify the download first (below) so you know it came from this repository.

## Verify your download

Each release has `SHA256SUMS` and `SHA256SUMS.sig`, signed with the key below. The public
signing key (an OpenSSH Ed25519 key):

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIA/HwQ6C12W03KxPb6NftpFPKFrPvZPVI+z+5wkIFBys sshbuddy-release
```

### Windows PowerShell

Windows 10 and 11 include `ssh-keygen` and `Get-FileHash`. In the folder with the downloaded
files:

```powershell
Set-Content -NoNewline -Path allowed_signers -Value "sshbuddy-release ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIA/HwQ6C12W03KxPb6NftpFPKFrPvZPVI+z+5wkIFBys sshbuddy-release`n"
cmd /c "ssh-keygen -Y verify -f allowed_signers -I sshbuddy-release -n sshbuddy-release -s SHA256SUMS.sig < SHA256SUMS"
Get-FileHash sshbuddy-<version>-windows-x86_64-setup.exe -Algorithm SHA256
```

`ssh-keygen` prints `Good "sshbuddy-release" signature ...` when the signature is valid. Compare
the `Get-FileHash` value with the installer's line in `SHA256SUMS` (hex digits are
case-insensitive).

### Linux

Linux includes `ssh-keygen` and `sha256sum`. In the folder with the downloaded files:

```sh
printf 'sshbuddy-release %s\n' "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIA/HwQ6C12W03KxPb6NftpFPKFrPvZPVI+z+5wkIFBys sshbuddy-release" > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I sshbuddy-release -n sshbuddy-release \
  -s SHA256SUMS.sig < SHA256SUMS
```

If `ssh-keygen` prints `Good "sshbuddy-release" signature ...`, check the downloaded file
against `SHA256SUMS`:

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Bugs & feature requests

- **Bug report:** Open an issue and choose **Bug report**. Briefly describe what happened and how to reproduce it. Do not paste passwords, keys, or the contents of your Vault — the log never holds a secret, so it is safe to attach:
  - Windows: `%LOCALAPPDATA%\sshbuddy\state\sshbuddy.log`
  - Linux: `$XDG_STATE_HOME/sshbuddy/sshbuddy.log` (default `~/.local/state/sshbuddy/sshbuddy.log`)
- **Feature request:** Open an issue and choose **Feature request** to suggest a new feature or improvement.
- **Security issue:** Do not open a public issue; see [SECURITY.md](SECURITY.md).
