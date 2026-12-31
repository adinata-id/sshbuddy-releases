# sshbuddy releases

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/sshbuddy-horizontal-dark.svg">
  <img alt="sshbuddy" src="images/sshbuddy-horizontal.svg" width="320">
</picture>

sshbuddy is a desktop SSH client for Windows. This repository holds its release downloads,
bug reports, and feature requests. It has no source code: sshbuddy is free to use and is
distributed without its source, so pull requests are not accepted.

## Requirements

Windows 10 (version 1903 or newer) or Windows 11, 64-bit, with Direct3D 11 graphics.

## Install

Download `sshbuddy-<version>-windows-x86_64-setup.exe` from the latest release and run it.

The installer is per-user and needs no administrator rights. It installs to
`%LOCALAPPDATA%\Programs\sshbuddy`, adds **sshbuddy** to the Start Menu, and offers an optional
Desktop shortcut. Uninstall it from Windows *Installed apps* (Settings → Apps → Installed apps).

Upgrades keep your Vault and settings in `%APPDATA%\sshbuddy`; uninstalling sshbuddy does not
remove that folder.

## Windows SmartScreen

The installer is not Authenticode-signed yet, so Windows Defender SmartScreen may show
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

### Git Bash or WSL

```sh
printf 'sshbuddy-release %s\n' "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIA/HwQ6C12W03KxPb6NftpFPKFrPvZPVI+z+5wkIFBys sshbuddy-release" > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I sshbuddy-release -n sshbuddy-release \
  -s SHA256SUMS.sig < SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
```

## Bugs & feature requests

- **Bug report:** Open an issue and choose **Bug report**. Briefly describe what happened and how to reproduce it. Do not paste passwords, keys, or the contents of your Vault — the log at `%LOCALAPPDATA%\sshbuddy\state\sshbuddy.log` never holds a secret, so it is safe to attach.
- **Feature request:** Open an issue and choose **Feature request** to suggest a new feature or improvement.
- **Security issue:** Do not open a public issue; see [SECURITY.md](SECURITY.md).
