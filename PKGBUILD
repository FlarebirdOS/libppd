pkgname=libppd
pkgver=2.1.1
pkgrel=1
pkgdesc="OpenPrinting - the legacy support library for PPD files"
arch=('x86_64')
url="https://github.com/OpenPrinting/libppd"
license=('Apache-2.0 WITH LLVM-exception')
depends=(
    'gcc-libs'
    'glibc'
    'libcups'
    'libcupsfilters'
    'zlib'
)
makedepends=('ghostscript')
source=(https://github.com/OpenPrinting/libppd/releases/download/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=('3fa341cc03964046d2bf6b161d80c1b4b2e20609f38d860bcaa11cb70c1285e4')

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        --with-cups-rundir=/run/cups
        --disable-ppdc-utils
        --disable-mutool
        --docdir=/usr/share/doc/${pkgname}-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
