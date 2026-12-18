# fProject downloads

Built files only, no source. Every file is on the [latest release](https://github.com/funniiboi/fprojectdownloads/releases/latest).

## macOS (13.3 or later, Apple silicon and Intel)

Paste into Terminal and press return:

```sh
curl -L https://github.com/funniiboi/fprojectdownloads/releases/latest/download/fProject-mac.pkg -o /tmp/fProject.pkg && open -W /tmp/fProject.pkg && open /Applications/fProject.app
```

The installer puts fProject in Applications. (macOS blocks installers that a browser downloads; Terminal doesn't trigger that.)

## Windows (10 version 1809 or later, x64)

[fProject-windows-setup.exe](https://github.com/funniiboi/fprojectdownloads/releases/latest/download/fProject-windows-setup.exe).
Windows may warn on the first run: choose More info, then Run anyway.
No installer: [fProject-windows-portable.zip](https://github.com/funniiboi/fprojectdownloads/releases/latest/download/fProject-windows-portable.zip).

## Linux (x86_64, glibc 2.35 or later: Ubuntu 22.04, Debian 12, Fedora 36 and later)

Paste into a terminal and press enter:

```sh
curl -L https://github.com/funniiboi/fprojectdownloads/releases/latest/download/fProject-linux-x86_64.tar.gz | tar -xz -C /tmp && /tmp/fProject/fProject
```

fProject installs itself for your user (`~/.local/share/fProject`) and adds itself to your applications menu.
It needs ALSA, fontconfig and freetype, which every desktop has.
