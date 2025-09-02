pkgname=hidapi
pkgver=0.15.0
pkgrel=1
pkgdesc="Simple library for communicating with USB and Bluetooth HID devices"
arch=('x86_64')
url="https://github.com/libusb/hidapi"
license=(
    'GPL-3.0-only'
    'BSD-3-Clause'
)
depends=('systemd-libs')
makedepends=(
    'cmake'
    'libusb'
)
source=(https://github.com/libusb/hidapi/archive/${pkgname}-${pkgver}/${pkgname}-${pkgname}-${pkgver}.tar.gz)
sha256sums=(5d84dec684c27b97b921d2f3b73218cb773cf4ea915caee317ac8fc73cef8136)

build() {
    cd ${pkgname}-${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
