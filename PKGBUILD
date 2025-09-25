pkgname=dav1d
pkgver=1.5.1
pkgrel=1
pkgdesc="AV1 cross-platform decoder focused on speed and correctness"
arch=('x86_64')
url="https://code.videolan.org/videolan/dav1d"
license=('BSD-2-Clause')
depends=('glibc')
makedepends=(
    'meson'
    'nasm'
)
source=(https://code.videolan.org/videolan/dav1d/-/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(fa635e2bdb25147b1384007c83e15de44c589582bb3b9a53fc1579cb9d74b695)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}
}
