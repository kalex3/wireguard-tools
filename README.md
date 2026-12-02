Split packaging of extra/wireguard-tools. The wireguard-tools package
depends on both split packages and ships no files of its own.

wireguard-tools-wg:

- /usr/bin/wg
- man page
- bash completion

wireguard-tools-wg-quick:

- /usr/bin/wg-quick
- man page
- bash completion
- wg-quick@.service and wg-quick.target
- /etc/wireguard

The contrib examples are not included. These packaging files are 0BSD.
wireguard-tools itself stays GPL-2.0-only.

pkgrel is 2, so this installs over extra/wireguard-tools 1.0.20260223-1.
A later upstream pkgver in extra will conflict on /usr/bin/wg until this
repo is rebuilt; hold the package with IgnorePkg if you need that.

    git clone https://github.com/kalex3/wireguard-tools.git
    cd wireguard-tools
    makepkg -si

Prebuilt packages for this version are attached to the GitHub release.
Install all three in one transaction:

    sudo pacman -U wireguard-tools-1.0.20260223-2-any.pkg.tar.zst wireguard-tools-wg-1.0.20260223-2-x86_64.pkg.tar.zst wireguard-tools-wg-quick-1.0.20260223-2-x86_64.pkg.tar.zst
