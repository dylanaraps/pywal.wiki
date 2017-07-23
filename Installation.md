## Table of Contents

- **[Requirements](#requirements)**
    - [Dependencies](#dependencies)
    - [Terminal Emulator](#terminal-emulator)
- **[Installation](#installation)**
    - [Pip install](#pip-install)
    - [Manual/Git install](#manualgit-install)
    - [OS/Distro Packages](#osdistro-packages)
        - [Arch Linux](#arch-linux)


## Requirements

### Dependencies

- `linux`
- `python 3.6+`
- `imagemagick`
    - Colorscheme generation.
- `xfce`, `gnome`, `cinnamon`, `mate`
    - Desktop wallpaper setting.
- `feh`, `nitrogen`, `bgs`, `hsetroot`, `habak`
    - Universal wallpaper setting.


### Terminal Emulator

To use `wal` your terminal emulator must support a special type of escape sequence. The command below can be used as a test to see if `wal` will work with your setup.

Run the command below, does the background color of your terminal become red?

```sh
printf "%b" "\033]11;#ff0000\007"
```

If your terminal's background color is now red, your terminal should work with `wal`.


**Terminals that DON'T work with `wal`.**

- Konsole. [#24](https://github.com/dylanaraps/pywal/issues/24)
- Alacritty. [#37](https://github.com/dylanaraps/pywal/issues/37)
- Iterm. [#48](https://github.com/dylanaraps/pywal/issues/48)
- Hyper.
- Terminal.app.
- Terminology. [#50](https://github.com/dylanaraps/pywal/issues/50)


## Installation

### Pip install

```sh
pip install pywal
```


### Manual/Git install

```sh
git clone https://github.com/dylanaraps/pywal
cd pywal
pip install .
```


### OS/Distro Packages

#### Arch Linux

`pywal` is available on the AUR as `python-pywal`.