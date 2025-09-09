pkgname=xorg-font-bh-ttf
pkgver=1.0.4
pkgrel=1
pkgdesc="X.org Luxi Truetype fonts"
arch=('x86_64')
url="https://xorg.freedesktop.org/"
license=('MIT')
groups=('xorg-fonts' 'xorg')
depends=('xorg-mkfontscale')
makedepends=(
    'xorg-font-util'
    'xorg-util-macros'
)
source=(https://www.x.org/pub/individual/font/${pkgname#*-}-${pkgver}.tar.xz)
sha256sums=(85a5f90d00c48c2b06fd125ea8adbc8b8ee97429e3075081c8710926efec3a56)

build() {
    cd ${pkgname#*-}-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname#*-}-${pkgver}

    make DESTDIR=${pkgdir} install

    rm -f ${pkgdir}/usr/share/fonts/X11/TTF/fonts.*
}
