# Maintainer: adttsonaisse <adttsonaisse@users.noreply.github.com>
# Repack dari .deb resmi upstream (paper.design / ToDesktop APT). Tidak memakai debtap dan tidak build dari source.

pkgname=paper-design-bin
pkgver=0.5.20
pkgrel=2
pkgdesc='Paper — modern design tool (repack dari .deb resmi paper.design)'
arch=('x86_64')
url='https://paper.design'
license=('LicenseRef-Paper-ToS')
provides=('paper-design' 'paper-desktop')
conflicts=('paper-design' 'paper-desktop' 'paper-desktop-bin' 'paper-desktop-appimage' 'paper-design-appimage')
depends=(
  'alsa-lib'
  'at-spi2-core'
  'gtk3'
  'hicolor-icon-theme'
  'libcups'
  'libdrm'
  'libnotify'
  'libsecret'
  'libxss'
  'libxtst'
  'mesa'
  'nss'
  'util-linux-libs'
  'xdg-utils'
)
optdepends=(
  'libappindicator-gtk3: dukungan ikon system tray'
)
options=('!strip' '!debug')
_deb="paper-desktop-${pkgver}-${pkgrel}-amd64.deb"
noextract=("${_deb}")
source=(
  "${_deb}::https://download.paper.design/apt/paper-desktop-0.5.20-build-261216k8c31fnyo-amd64.deb"
  'LICENSE'
)
sha256sums=(
  '81f3c2a4666597cbff7280db91e7908ab720d1fbc0220c2e50a30d5f515b58e2'
  '07a7a14aa9e7bab11ecd257f19fec606d3411e2743979fa18d8ee79c66fdbbdb'
)

prepare() {
  cd "$srcdir"

  # File .deb adalah arsip ar. Keluarkan control.tar.* dan data.tar.*
  bsdtar -xf "$_deb"
}

package() {
  cd "$srcdir"

  if ! compgen -G 'data.tar.*' > /dev/null; then
    echo 'data.tar.* tidak ditemukan setelah ekstraksi .deb' >&2
    return 1
  fi

  # Isi data.tar.* langsung diekstrak ke pkgdir dengan ownership root:root
  bsdtar --no-same-owner -xf data.tar.* -C "$pkgdir"
  chown -Rh 0:0 "$pkgdir"

  if [[ ! -f "$pkgdir/opt/Paper/paper-desktop" ]]; then
    echo 'Binary /opt/Paper/paper-desktop tidak ditemukan setelah ekstraksi .deb' >&2
    return 1
  fi

  # Normalisasi izin direktori & file tanpa mengikuti symlink
  find "$pkgdir" -type d -exec chmod 755 {} +
  find "$pkgdir" -type f -perm /111 -exec chmod a+x {} +
  find "$pkgdir" -type f \( -name '*.so' -o -name '*.so.*' -o -name '*.node' \) -exec chmod a+x {} +
  find "$pkgdir" -type f \( -name '*.desktop' -o -name '*.png' -o -name '*.svg' -o -name '*.json' -o -name '*.ico' -o -name '*.xml' -o -name '*.md' \) -exec chmod 644 {} +

  chmod 755 "$pkgdir/opt/Paper/paper-desktop"

  # Arch Linux mendukung unprivileged user namespaces secara default,
  # jadi chrome-sandbox cukup 0755 (tanpa SUID).
  if [[ -f "$pkgdir/opt/Paper/chrome-sandbox" ]]; then
    chmod 755 "$pkgdir/opt/Paper/chrome-sandbox"
  fi

  # Wrapper CLI di /usr/bin (hindari /usr/bin/paper karena konflik dengan libpaper)
  # Wrapper ini menggantikan perintah /bin/sh -c '...' di .desktop upstream yang
  # melanggar spesifikasi FreeDesktop dan membuat xdg-open gagal membuka URL paper://.
  install -Dm755 /dev/stdin "$pkgdir/usr/bin/paper-desktop" <<'EOF'
#!/bin/sh
if unshare -Ur true 2>/dev/null; then
  exec /opt/Paper/paper-desktop "$@"
else
  exec /opt/Paper/paper-desktop --no-sandbox "$@"
fi
EOF
  ln -sfn paper-desktop "$pkgdir/usr/bin/paper-design"

  # Perbaiki Exec pada .desktop agar valid secara FreeDesktop & kompatibel dengan xdg-open
  if [[ -f "$pkgdir/usr/share/applications/paper-desktop.desktop" ]]; then
    sed -i 's|^Exec=.*|Exec=paper-desktop %U|' "$pkgdir/usr/share/applications/paper-desktop.desktop"
  fi

  # Pastikan semua file tidak world/group writable
  find "$pkgdir" ! -type l -exec chmod go-w {} +

  # Pasang referensi lisensi upstream
  install -Dm644 "$srcdir/LICENSE" "$pkgdir/usr/share/licenses/${pkgname}/LICENSE"
}
