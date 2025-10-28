pkgname=python-pygdbmi
pkgver=0.11.0.0
pkgrel=1
pkgdesc="Parse gdb machine interface output with Python"
arch=('x86_64')
url="https://github.com/cs01/pygdbmi"
license=('MIT')
depends=('python')
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(https://github.com/cs01/pygdbmi/archive/v${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(5c52a37211d55eeeaf5c06eacc8e8d49e9dacfd36a526d3534b4a5d5f5ee94d9)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
