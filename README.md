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

Each GitHub release has the Arch package and the wg binary for that version.
