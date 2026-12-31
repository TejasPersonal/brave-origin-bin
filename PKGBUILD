# Maintainer: brave <aur-release@brave.com>

pkgname=brave-origin-patched-bin
_pkgname=brave-origin-bin
pkgver=1.101.68
pkgrel=1
epoch=1
pkgdesc='The minimalist browser from the makers of Brave (binary release).'
arch=(x86_64 aarch64)
url=https://brave.com/origin/download
license=('MPL2')
depends=(alsa-lib gtk3 libxss nss ttf-font)
optdepends=('cups: Printer support'
	'libgnome-keyring: Enable GNOME keyring support'
	'libnotify: Native notification support')
provides=("$_pkgname" "${_pkgname%-bin}")
conflicts=("$_pkgname" "${_pkgname%-bin}")
options=(!strip)
source=($_pkgname.sh "${_pkgname%-bin}.desktop")
source_x86_64=("${_pkgname}-${pkgver}-x86_64.zip::https://github.com/brave/brave-browser/releases/download/v${pkgver}/brave-origin-${pkgver}-linux-amd64.zip")
source_aarch64=("${_pkgname}-${pkgver}-aarch64.zip::https://github.com/brave/brave-browser/releases/download/v${pkgver}/brave-origin-${pkgver}-linux-arm64.zip")

noextract=("${_pkgname}-${pkgver}-x86_64.zip" "${_pkgname}-${pkgver}-aarch64.zip")
sha256sums=('SKIP'
            'c70bc71c696b6764247070375ae111bd76c8bad9c7bda4d46e03975b95571a8a')
sha256sums_x86_64=('32ceec792f30572b810dd1d7976fa3039e01117ec94e25af6a665c211812177f')
sha256sums_aarch64=('6bf9123fa6b429cef6dd0b69594961c9a9e607ee23cc2372ece61305ee01e533')

prepare() {
	mkdir -p brave
	bsdtar -xf "$_pkgname-$pkgver-$CARCH.zip" -C brave
	chmod +x brave/brave
}

package() {
	install -dm0755 "$pkgdir/opt"
	cp -a brave "$pkgdir/opt/$_pkgname"
	sed -i -e 's|export CHROME_WRAPPER="`readlink -f "\$0"`"|export CHROME_WRAPPER="${CHROME_WRAPPER:-$(readlink -f "$0")}"|' \
		-e 's|HERE="`dirname "\$CHROME_WRAPPER"`"|HERE="$(dirname "$(readlink -f "$0")")"|' \
		"$pkgdir/opt/$_pkgname/brave-origin"
	chmod 4755 "$pkgdir/opt/$_pkgname/chrome-sandbox"
	install -Dm0755 "$_pkgname.sh" "$pkgdir/usr/bin/${_pkgname%-bin}"
	install -Dm0644 -t "$pkgdir/usr/share/applications/" "${_pkgname%-bin}.desktop"
	install -Dm0644 -t "$pkgdir/usr/share/licenses/$pkgname/" brave/LICENSE
	pushd "$pkgdir/usr/"
	for size in 16x16 24x24 32x32 48x48 64x64 128x128 256x256; do
		install -Dm0644 "$pkgdir/opt/$_pkgname/product_logo_${size/x*/}.png" \
			"share/icons/hicolor/$size/apps/brave-origin.png"
	done
}
