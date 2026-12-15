# Maintainer: adttsonaisse <adttsonaisse@users.noreply.github.com>
# Repack dari .deb resmi upstream (open-pencil/open-pencil). Tidak memakai debtap dan tidak build dari source.

pkgname=open-pencil-bin
pkgver=0.18.0
pkgrel=1
pkgdesc='AI-native design editor and open-source Figma alternative (repack dari .deb resmi OpenPencil)'
arch=('x86_64')
url='https://github.com/open-pencil/open-pencil'
license=('MIT')
provides=('open-pencil' 'openpencil')
conflicts=('open-pencil' 'openpencil' 'open-pencil-appimage' 'openpencil-bin' 'openpencil-appimage')
depends=(
  'cairo'
  'dbus'
  'fontconfig'
  'gcc-libs'
  'gdk-pixbuf2'
  'glib2'
  'glib-networking'
  'glibc'
  'gtk3'
  'hicolor-icon-theme'
  'libsoup3'
  'webkit2gtk-4.1'
  'xdg-utils'
)
optdepends=(
  'gst-plugins-good: pemutaran audio dan video di WebKitGTK'
  'gst-plugins-bad: dukungan codec media tambahan'
  'libsecret: penyimpanan kredensial melalui Secret Service'
)
options=('!strip' '!debug')
noextract=("OpenPencil_${pkgver}_amd64.deb")
source=(
  "OpenPencil_${pkgver}_amd64.deb::https://github.com/open-pencil/open-pencil/releases/download/v${pkgver}/OpenPencil_${pkgver}_amd64.deb"
  "${pkgname}-${pkgver}-LICENSE::https://raw.githubusercontent.com/open-pencil/open-pencil/v${pkgver}/LICENSE"
)
sha256sums=(
  'c2b24f0c690f9b7fdb7d8619e1c348b4d98c34392a5fb176f01ae481e9f077da'
  '38ac54d3b48ccb6b3c0044b37bec1d75c21c3dc38b34a5a8c52a3cea34ba514b'
)

_deb="OpenPencil_${pkgver}_amd64.deb"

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

  # Semua direktori bisa dibaca/dilalui
  find "$pkgdir" -type d -exec chmod 755 {} +

  # File yang di .deb memang ber-execute bit: pertahankan execute bit-nya
  find "$pkgdir" -type f -perm /111 -exec chmod a+x {} +

  # Shared library ikut perlu +x supaya dlopen bekerja
  find "$pkgdir" -type f \( -name '*.so' -o -name '*.so.*' \) -exec chmod a+x {} +

  # .desktop, metainfo, dokumentasi, dan aset ikon tidak boleh executable
  find "$pkgdir" -type f \( -name '*.desktop' -o -name '*.png' -o -name '*.svg' -o -name '*.json' -o -name '*.ico' -o -name '*.xml' -o -name '*.md' \) -exec chmod 644 {} +

  # Entry point di /usr/bin wajib executable
  if [[ -d "$pkgdir/usr/bin" ]]; then
    find "$pkgdir/usr/bin" -type f -exec chmod 755 {} +
  fi

  # Symlink huruf kecil supaya nyaman dijalankan dari terminal
  if [[ -f "$pkgdir/usr/bin/OpenPencil" ]]; then
    ln -sfn OpenPencil "$pkgdir/usr/bin/open-pencil"
    ln -sfn OpenPencil "$pkgdir/usr/bin/openpencil"
  else
    echo 'Binary /usr/bin/OpenPencil tidak ditemukan di dalam paket' >&2
    return 1
  fi

  # Pastikan semua file tidak world/group writable
  find "$pkgdir" ! -type l -exec chmod go-w {} +

  # Pasang lisensi MIT upstream
  install -Dm644 "${pkgname}-${pkgver}-LICENSE" "$pkgdir/usr/share/licenses/${pkgname}/LICENSE"
}
