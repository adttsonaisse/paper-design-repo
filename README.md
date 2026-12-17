# paper-design-repo

Repository `pacman` custom untuk Arch Linux yang berisi paket **`paper-design-bin`** (repack dari paket `.deb` Linux `x64` resmi [paper.design](https://paper.design/downloads)).

Paket ini dibuat dengan membongkar langsung `.deb` resmi dari APT repository Paper (`https://download.paper.design/apt`) menjadi `.pkg.tar.zst` tanpa kompilasi ulang, lengkap dengan symlink `/usr/bin/paper-desktop` dan `/usr/bin/paper-design`, file `.desktop`, ikon `hicolor`, serta referensi lisensi Terms of Service.

Satu workflow GitHub Actions berjalan setiap 4 jam (dan bisa dipicu manual lewat **Actions -> Build & publish paper-design-repo -> Run workflow**):

1. cek rilis stable terbaru upstream lewat indeks APT resmi (`https://download.paper.design/apt/dists/stable/main/binary-amd64/Packages`);
2. kalau versi atau SHA-256 `.deb` berubah (atau asset/DB belum terbit), perbarui `pkgver`, `pkgrel`, `source`, dan `sha256sums` di `PKGBUILD`;
3. build di container `archlinux:base-devel` sebagai user non-root;
4. buat database `pacman` dengan `repo-add`;
5. ubah symlink `.db` dan `.files` jadi file biasa (GitHub Releases tidak menyimpan symlink);
6. upload paket + database ke **satu tag tetap bernama `repo`**;
7. commit `PKGBUILD` ke branch `main`.

Karena tag-nya tetap, URL di `pacman.conf` tidak pernah berubah.

## Install

### 1. Tambahkan repo ke `/etc/pacman.conf`

Taruh di bagian bawah `/etc/pacman.conf`:

```ini
[paper-design-repo]
SigLevel = Optional TrustAll
Server = https://github.com/adttsonaisse/paper-design-repo/releases/download/repo
```

`SigLevel = Optional TrustAll` diperlukan karena database dan paket di repo ini tidak ditandatangani dengan kunci PGP.

### 2. Sinkronkan database dan install

```bash
sudo pacman -Syu paper-design-bin
```

> Hindari menjalankan `pacman -Sy` diikuti `pacman -S <paket>` secara terpisah dalam jangka panjang karena berisiko menyebabkan *partial upgrade*. Memakai `pacman -Syu` sekali jalan lebih aman.

### 3. Jalankan

```bash
paper-design
```

Atau `paper-desktop`, maupun lewat menu aplikasi (`Paper`).

Paket ini hanya tersedia untuk arsitektur `x86_64`.

## Update

Workflow terjadwal otomatis mengecek rilis baru setiap 4 jam. Untuk memperbarui paket di sistem kamu:

```bash
sudo pacman -Syu
```

## Build Lokal

Kalau ingin mencoba build paket secara manual di Arch Linux:

```bash
makepkg --noconfirm --clean --nodeps
```
