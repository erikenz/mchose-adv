# Maintainer: erikenz <erikenz@users.noreply.github.com>
#
# Release-driven packaging: pkgver tracks the VERSION in the Makefile and the
# release notes of the matching version, and the source is the GitHub tag archive.
# After tagging vX.Y.Z, run `updpkgsums` in this directory to fill in the real
# sha256 for that tag (the AUR does not accept 'SKIP' for tarball sources),
# then bump pkgrel back to 1 if the version changed.
#
pkgname=mchose-adv
pkgver=0.2.0
pkgrel=1
pkgdesc="Userspace bridge for MCHOSE hall-effect keyboard advanced keys (SOCD/RS/DKS) on Linux"
arch=('x86_64' 'aarch64')
url="https://github.com/erikenz/mchose-adv"
license=('MIT')
depends=('glibc')
makedepends=('gcc')
provides=('mchose-adv')
conflicts=()
backup=('etc/udev/rules.d/70-mchose-adv.rules')

source=("$pkgname-$pkgver.tar.gz::$url/archive/refs/tags/v$pkgver.tar.gz")
sha256sums=('SKIP')

build() {
    cd "$pkgname-$pkgver"
    make
}

check() {
    cd "$pkgname-$pkgver"
    make test
}

package() {
    cd "$pkgname-$pkgver"

    install -Dm755 mchose-adv \
        "$pkgdir/usr/bin/mchose-adv"

    # udev rule for hidraw access; systemd user unit is enabled per-user, not
    # globally, so it goes to /usr/lib/systemd/user.
    install -Dm644 packaging/70-mchose-adv.rules \
        "$pkgdir/etc/udev/rules.d/70-mchose-adv.rules"
    install -Dm644 packaging/mchose-adv.service \
        "$pkgdir/usr/lib/systemd/user/mchose-adv.service"

    install -Dm644 LICENSE \
        "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
    install -Dm644 README.md \
        "$pkgdir/usr/share/doc/$pkgname/README.md"
    install -Dm644 docs/PROTOCOL.md \
        "$pkgdir/usr/share/doc/$pkgname/PROTOCOL.md"
}
