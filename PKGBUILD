pkgname=sddm-kcm
pkgver=6.5.0
pkgrel=1
pkgdesc="KDE Config Module for SDDM"
arch=('x86_64')
url="https://kde.org/plasma-desktop"
license=('LGPL-2.0-or-later')
groups=('plasma')
depends=(
    'gcc-libs'
    'glibc'
    'karchive'
    'kauth'
    'kcmutils'
    'kconfig'
    'kcoreaddons'
    'ki18n'
    'kio'
    'kirigami'
    'knewstuff'
    'kservice'
    'kwidgetsaddons'
    'qt6-qtbase'
    'qt6-qtdeclarative'
    'sddm'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'kdoctools'
)
source=(https://download.kde.org/stable/plasma/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(71f330c6c890a7b2c07188aa9c777c6ab66f4cb1dbab894fd212a4891e9f4528)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
