pkgname=python-gi-docgen
pkgver=2025.5
pkgrel=2
pkgdesc="Documentation generator for GObject-based libraries"
arch=('x86_64')
url="https://gitlab.gnome.org/GNOME/gi-docgen"
license=(
    'Apache-2.0'
    'GPL-3.0-or-later'
)
depends=(
    'python'
    'python-jinja2'
    'python-markdown'
    'python-markupsafe'
    'python-packaging'
    'python-pygments'
    'python-typogrify'
)
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(https://gitlab.gnome.org/GNOME/gi-docgen/-/archive/${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(59ed7cc43c7cb016f9fbe5a51a7284549247eed0de32b73d3cb8ac7dfb155830)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer --destdir=${pkgdir} dist/*.whl
}
