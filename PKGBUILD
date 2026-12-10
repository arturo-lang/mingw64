# Maintainer: Arturo Programming Language <https://github.com/arturo-lang>

_realname=arturo
pkgbase=mingw-w64-${_realname}
pkgname=${MINGW_PACKAGE_PREFIX}-${_realname}
pkgver=0.11.0
pkgrel=1
pkgdesc="Simple, expressive & portable programming language for efficient scripting. (mingw-w64)"
arch=('any')
mingw_arch=('ucrt64')
url="https://arturo-lang.io/"
msys2_repository_url="https://github.com/arturo-lang/arturo"
license=("spdx:MIT")
# everything else (big numbers, TLS, SQLite) is compiled in; so is PCRE,
# but MSYS2's Nim has its own name for it & always looks for the DLL
depends=(
  "${MINGW_PACKAGE_PREFIX}-cc-libs"
  "${MINGW_PACKAGE_PREFIX}-pcre"
)
makedepends=(
  "${MINGW_PACKAGE_PREFIX}-cc"
  "${MINGW_PACKAGE_PREFIX}-nim"
)

source=("https://github.com/arturo-lang/arturo/archive/v${pkgver}/${_realname}-${pkgver}.tar.gz")
sha256sums=('TODO')

build() {
  declare -a extra_config
  if check_option "debug" "n"; then
    extra_config+=("--release")
  else
    extra_config+=("--debug")
  fi

  cd "${srcdir}/${_realname}-${pkgver}"
  nim build.nims "${extra_config[@]}" --log
}

package() {
  install -d "${pkgdir}"${MINGW_PREFIX}/bin
  cp "${srcdir}"/${_realname}-${pkgver}/bin/*.exe "${pkgdir}"${MINGW_PREFIX}/bin/

  install -Dm644 "${srcdir}"/${_realname}-${pkgver}/LICENSE \
    "${pkgdir}"${MINGW_PREFIX}/share/licenses/${_realname}/LICENSE
}
