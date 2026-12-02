# Maintainer: kalex3 <me@kalex.dev>

pkgname=wireguard-tools-wg
pkgver=1.0.20260223
pkgrel=1
pkgdesc='WireGuard configuration tool'
arch=('x86_64')
url='https://www.wireguard.com/'
license=('GPL-2.0-only')
depends=('glibc')
conflicts=('wireguard-tools')
options=('!debug')
source=("https://git.zx2c4.com/wireguard-tools/snapshot/wireguard-tools-${pkgver}.tar.xz")
sha256sums=('af459827b80bfd31b83b08077f4b5843acb7d18ad9a33a2ef532d3090f291fbf')

build() {
	make -C "wireguard-tools-${pkgver}/src" \
		WIREGUARD_TOOLS_VERSION="${pkgver}"
}

package() {
	# WITH_WGQUICK defaults to yes when /usr/bin/bash exists.
	make -C "wireguard-tools-${pkgver}/src" \
		DESTDIR="${pkgdir}" \
		WITH_BASHCOMPLETION=yes \
		WITH_WGQUICK=no \
		WITH_SYSTEMDUNITS=no \
		WIREGUARD_TOOLS_VERSION="${pkgver}" \
		install
}
