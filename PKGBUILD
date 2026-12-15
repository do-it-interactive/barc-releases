# Maintainer: Abdurauf Salimov <DecuBan@users.noreply.github.com>
pkgname=barc-bin
pkgver=0.3.7.41
pkgrel=1
pkgdesc="Native GTK4 and libadwaita archive manager and solid-stream inspector for binarc (.bn)"
arch=('x86_64')
url="https://github.com/do-it-interactive/barc-releases"
license=('LicenseRef-Proprietary')
depends=('gtk4' 'libadwaita' 'hicolor-icon-theme' 'shared-mime-info')
install=barc.install
provides=('barc')
conflicts=('barc' 'barc-git')
options=('!strip' '!debug')
source=("https://github.com/do-it-interactive/barc-releases/releases/download/v0.3.7.41/barc-bin-0.3.7.41-1-x86_64-arch.tar.zst")
sha256sums=('08e0beee29e055ba65c5d4497b05fcd0c34a142d7d295a17bf84d2529a518d19')

package() {
  local dist_dir="$srcdir/barc-${pkgver}-linux-x86_64"
  install -Dm755 "$dist_dir/bin/barc" "$pkgdir/usr/bin/barc"
  install -Dm644 "$dist_dir/share/licenses/barc/LICENSE" "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
  install -Dm644 "$dist_dir/share/applications/org.binarc.barc.desktop" "$pkgdir/usr/share/applications/org.binarc.barc.desktop"
  install -Dm644 "$dist_dir/share/icons/hicolor/scalable/apps/org.binarc.barc.svg" "$pkgdir/usr/share/icons/hicolor/scalable/apps/org.binarc.barc.svg"
  install -Dm644 "$dist_dir/share/icons/hicolor/symbolic/apps/org.binarc.barc-symbolic.svg" "$pkgdir/usr/share/icons/hicolor/symbolic/apps/org.binarc.barc-symbolic.svg"
  install -Dm644 "$dist_dir/share/mime/packages/org.binarc.barc.xml" "$pkgdir/usr/share/mime/packages/org.binarc.barc.xml"
  install -Dm644 "$dist_dir/share/metainfo/org.binarc.barc.metainfo.xml" "$pkgdir/usr/share/metainfo/org.binarc.barc.metainfo.xml"
  if [ -d "$dist_dir/share/locale" ]; then
    install -dm755 "$pkgdir/usr/share"
    cp -a "$dist_dir/share/locale" "$pkgdir/usr/share/"
  fi
}
