pkgname=python-gi-docgen
pkgver=2025.4
pkgrel=1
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
sha256sums=(960827bc69fe6697b6f3f50b4511ecbf1239b2f91902858559c44a17b64144ae)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer --destdir=${pkgdir} dist/*.whl
}
