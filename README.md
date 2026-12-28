# fProject downloads

**A very early test version.** Expect faults, and keep copies of the songs that matter to you.

Built files only, no source. Every file is on the [latest release](https://github.com/funniiboi/fprojectdownloads/releases/latest).

## macOS (11 or later, Apple silicon and Intel)

Paste into Terminal and press return:

```sh
d=$(mktemp -d) && curl -L https://github.com/funniiboi/fprojectdownloads/releases/latest/download/fProject-mac.tar.xz | tar -xJ -C "$d" && open "$d/fProject.app" --args --setup
```

fProject opens its setup window and puts itself in Applications. (macOS blocks apps that a browser downloads; Terminal doesn't trigger that.)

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
