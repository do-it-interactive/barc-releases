# Maintainer: Do It Interactive <contact@doitinteractive.uz>
pkgname=barc
pkgver=0.2.4.13
pkgrel=1
pkgdesc="Graphical GTK4 archive manager and solid-block inspector for .bn archives"
arch=('x86_64')
url="https://github.com/do-it-interactive/barc-releases"
license=('LicenseRef-proprietary')
depends=('gtk4' 'libadwaita' 'glib2' 'hicolor-icon-theme' 'shared-mime-info' 'desktop-file-utils')
install=barc.install
options=('!debug' '!strip')
source=("${url}/releases/download/v${pkgver}/barc-0.2.4.13-1-x86_64-release.tar.zst")
sha256sums=('2d1ee007e370bfe48682c79f917cf95f976fcf786efd00f26fa94209e914bcc7')

package() {
  bsdtar -xf "${srcdir}/barc-0.2.4.13-1-x86_64.pkg.tar.zst" -C "${pkgdir}" --exclude='.BUILDINFO' --exclude='.INSTALL' --exclude='.MTREE' --exclude='.PKGINFO'
}
