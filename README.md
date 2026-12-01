# Mayadyn CLI

`mayadyn` is the command-line client for [Mayadyn](https://mayadyn.com):
connect your Oracle Cloud and Google Cloud accounts, run machines and
deploy apps from your terminal or scripts.

This repository holds the released binaries only. Documentation:
<https://docs.mayadyn.com/guide/cli/>. Report problems to ops@mayadyn.com.

## Install

Download the archive for your system from the
[latest release](https://github.com/mayadyn/cli/releases/latest), check it
against `SHA256SUMS`, and put `mayadyn` on your `PATH`.

| System | File |
|---|---|
| Linux, x86-64 | `mayadyn_linux_amd64.tar.gz` |
| Linux, ARM64 | `mayadyn_linux_arm64.tar.gz` |
| macOS, Apple silicon | `mayadyn_darwin_arm64.tar.gz` |
| macOS, Intel | `mayadyn_darwin_amd64.tar.gz` |
| Windows, x86-64 | `mayadyn_windows_amd64.zip` |

### Linux and macOS

```sh
f=mayadyn_linux_amd64.tar.gz        # pick yours from the table
curl -fsSLO https://github.com/mayadyn/cli/releases/latest/download/$f
curl -fsSLO https://github.com/mayadyn/cli/releases/latest/download/SHA256SUMS
grep " $f\$" SHA256SUMS | sha256sum -c -     # macOS: | shasum -a 256 -c -
tar -xzf $f mayadyn && sudo install mayadyn /usr/local/bin/
mayadyn version
```

The binaries are not signed by Apple. If macOS refuses to open
`mayadyn`, run `xattr -d com.apple.quarantine /usr/local/bin/mayadyn`
after checking the checksum.

### Windows (PowerShell)

```powershell
$f = "mayadyn_windows_amd64.zip"
Invoke-WebRequest "https://github.com/mayadyn/cli/releases/latest/download/$f" -OutFile $f
Invoke-WebRequest "https://github.com/mayadyn/cli/releases/latest/download/SHA256SUMS" -OutFile SHA256SUMS
(Get-FileHash $f -Algorithm SHA256).Hash.ToLower()   # must match the line for $f in SHA256SUMS
Expand-Archive $f -DestinationPath "$env:LOCALAPPDATA\mayadyn"
# add %LOCALAPPDATA%\mayadyn to your PATH, then:
mayadyn version
```

## Sign in

Create an API token in the console (**API tokens**), then:

```sh
mayadyn login --token myd_...
mayadyn whoami
```

The CLI talks to `https://console.mayadyn.com` unless you pass `--url`.
The login is saved in your user config folder (`~/.config/mayadyn/config.json`
on Linux); `MAYADYN_TOKEN` and `MAYADYN_URL` override it.
