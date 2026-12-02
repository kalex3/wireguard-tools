# Maintainer: kalex3 <me@kalex.dev>

pkgbase=wireguard-tools
pkgname=(wireguard-tools wireguard-tools-wg wireguard-tools-wg-quick)
pkgver=1.0.20260223
pkgrel=2
arch=('x86_64')
url='https://www.wireguard.com/'
license=('GPL-2.0-only')
options=('!debug')
source=("https://git.zx2c4.com/${pkgbase}/snapshot/${pkgbase}-${pkgver}.tar.xz")
sha256sums=('af459827b80bfd31b83b08077f4b5843acb7d18ad9a33a2ef532d3090f291fbf')

build() {
	make -C "${pkgbase}-${pkgver}/src" \
		WIREGUARD_TOOLS_VERSION="${pkgver}"
	make -C "${pkgbase}-${pkgver}/src" \
		DESTDIR="${srcdir}/dest" \
		WITH_BASHCOMPLETION=yes \
		WITH_WGQUICK=yes \
		WITH_SYSTEMDUNITS=yes \
		WIREGUARD_TOOLS_VERSION="${pkgver}" \
		install
}

package_wireguard-tools() {
	pkgdesc='next generation secure network tunnel - tools for configuration'
	depends=('wireguard-tools-wg' 'wireguard-tools-wg-quick')
	arch=('any')
}

package_wireguard-tools-wg() {
	pkgdesc='WireGuard configuration tool'
	depends=('glibc')

	cd "${srcdir}/dest"
	install -Dm755 usr/bin/wg -t "${pkgdir}/usr/bin"
	install -Dm644 usr/share/man/man8/wg.8 -t "${pkgdir}/usr/share/man/man8"
	install -Dm644 usr/share/bash-completion/completions/wg \
		-t "${pkgdir}/usr/share/bash-completion/completions"
}

package_wireguard-tools-wg-quick() {
	pkgdesc='WireGuard configuration script'
	depends=('bash' 'wireguard-tools-wg')
	optdepends=('openresolv: for DNS functionality'
	            'sudo: elevate privileges')

	cd "${srcdir}/dest"
	install -Dm755 usr/bin/wg-quick -t "${pkgdir}/usr/bin"
	install -Dm644 usr/share/man/man8/wg-quick.8 -t "${pkgdir}/usr/share/man/man8"
	install -Dm644 usr/share/bash-completion/completions/wg-quick \
		-t "${pkgdir}/usr/share/bash-completion/completions"
	install -Dm644 usr/lib/systemd/system/wg-quick@.service \
		-t "${pkgdir}/usr/lib/systemd/system"
	install -Dm644 usr/lib/systemd/system/wg-quick.target \
		-t "${pkgdir}/usr/lib/systemd/system"
	install -dm700 "${pkgdir}/etc/wireguard"
}
