```PKGBUILD
# Maintainer: Shengyu Zhang <la@archlinuxcn.org>
# Contributor (original): Guo Yunhe <guoyunhebrave@gmail.com>
# Patch: Steven Yang <minstrike520@gmail.com>
pkgname=fontweak
pkgver=1.3.1.patch.0
pkgrel=1
pkgdesc="GUI front-end of fontconfig"
arch=(any)
url="https://github.com/minstrike520/${pkgname}"
license=('GPL3')
groups=()
depends=('java-runtime')
makedepends=('java-environment' 'apache-ant')
optdepends=()
provides=()
conflicts=()
replaces=()
backup=()
options=()
changelog=
source=("https://github.com/minstrike520/${pkgname}/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz")
noextract=()
sha256sums=('2a5fa8406e02295a1b54d2d03633968b5dab3a646ca993e88d534a8e72a2b7fc')

build() {
    cd ${srcdir}/${pkgname}-${pkgver}
    ant jar
}

package() {
    cd ${srcdir}/${pkgname}-${pkgver}

    mkdir -p ${pkgdir}/usr/bin
    cat > ${pkgdir}/usr/bin/${pkgname} << EOF
#!/bin/sh
exec java -jar "/usr/share/${pkgname}/${pkgname}.jar"
EOF
    chmod 0755 ${pkgdir}/usr/bin/${pkgname}

    install -D -m664 dist/${pkgname}.jar ${pkgdir}/usr/share/${pkgname}/${pkgname}.jar
    install -D -m664 icon.svg ${pkgdir}/usr/share/pixmaps/${pkgname}.svg
    install -D -m664 ${pkgname}.desktop ${pkgdir}/usr/share/applications/${pkgname}.desktop
}
```