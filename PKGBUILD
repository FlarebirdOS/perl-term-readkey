pkgname=perl-term-readkey
pkgver=2.38
pkgrel=1
pkgdesc="Provides simple control over terminal driver modes"
arch=('x86_64')
url="https://search.cpan.org/~jstowe/TermReadKey"
license=('Artistic-1.0-Perl OR GPL-1.0+')
depends=(
    'glibc'
    'perl'
)
options=('!emptydirs')
source=(https://cpan.metacpan.org/authors/id/J/JS/JSTOWE/TermReadKey-${pkgver}.tar.gz)
sha256sums=(5a645878dc570ac33661581fbb090ff24ebce17d43ea53fd22e105a856a47290)

build() {
    cd TermReadKey-${pkgver}

    perl Makefile.PL

    make
}

package() {
    cd TermReadKey-${pkgver}

    make DESTDIR=${pkgdir} install
}
