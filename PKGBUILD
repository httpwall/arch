# Maintainer: HTTPWall <hello@httpwall.com>
# Arch Linux package httpwall-bin: the static release build. Built with makepkg from this repository.
pkgname=httpwall-bin
pkgver=0.1.0
pkgrel=1
pkgdesc="HTTPWall L7 protection script: WAF, bot checks, flood defense"
arch=('x86_64' 'aarch64')
url="https://httpwall.com/"
license=('LicenseRef-HTTPWall-Freeware')
provides=('httpwall')
conflicts=('httpwall')
backup=()
# The release binaries are stripped already and must stay unmodified (EULA): no strip, no debug package.
options=('!strip' '!debug')
install=httpwall.install
source_x86_64=("https://get.httpwall.com/releases/0.1.0/httpwall-0.1.0-linux-amd64.tar.gz")
source_aarch64=("https://get.httpwall.com/releases/0.1.0/httpwall-0.1.0-linux-arm64.tar.gz")
sha256sums_x86_64=('ba377bac2e373266ebf4addd07d3aab2343a4c01113268ba3793cd9c29a13587')
sha256sums_aarch64=('077c9d0cc17ae0fe670b15505de3470146cdb21de7b27addc398818b4893ba02')

package() {
  local dir
  dir=$(find "$srcdir" -maxdepth 1 -type d -name 'httpwall-*-linux-*' | head -1)
  cp -a "$dir/usr" "$pkgdir/"
  # The dnf plugin is for RPM systems only.
  rm -rf "$pkgdir/usr/lib/httpwall/dnf"
  install -Dm0644 "$dir/usr/share/doc/httpwall/EULA.md" "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
  install -Dm0644 "$dir/service/systemd/httpwall.service" "$pkgdir/usr/lib/systemd/system/httpwall.service"
  install -Dm0644 "$dir/service/systemd/httpwall-firewall.service" "$pkgdir/usr/lib/systemd/system/httpwall-firewall.service"
  install -Dm0644 "$dir/service/systemd/httpwall.tmpfiles" "$pkgdir/usr/lib/tmpfiles.d/httpwall.conf"
  install -Dm0644 "$dir/service/systemd/httpwall.sysusers" "$pkgdir/usr/lib/sysusers.d/httpwall.conf"
  install -d "$pkgdir/usr/bin"
  ln -sf /usr/lib/httpwall/bin/httpwall "$pkgdir/usr/bin/httpwall"
}
