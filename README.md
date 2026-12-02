wireguard-tools-wg packages only the wg tool from wireguard-tools:

- /usr/bin/wg
- man page
- bash completion

wg-quick, its systemd units, and the contrib examples are not included.
The package conflicts with extra/wireguard-tools. These packaging files
are 0BSD. wg itself stays GPL-2.0-only.

    git clone https://github.com/kalex3/wireguard-tools.git
    cd wireguard-tools
    makepkg -si

A prebuilt package is attached to the GitHub release:

    sudo pacman -U wireguard-tools-wg-1.0.20260223-1-x86_64.pkg.tar.zst
