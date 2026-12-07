# ObsLite Arch Linux Repository

Unofficial Pacman repository for [ObsLite](https://github.com/25Dark25/ObsLite) (`obs-lite`).

## Cara Install (untuk User Arch / EndeavourOS / CachyOS / Manjaro)

1. Tambahkan repo ini ke `/etc/pacman.conf`:
   ```ini
   [obslite]
   SigLevel = Optional TrustAll
   Server = https://jaweed3.github.io/obslite-arch/x86_64
   ```
2. Sync dan install:
   ```bash
   sudo pacman -Syu obs-lite
   ```

*(Opsional)* Untuk encoding hardware (VA-API / NVENC) atau x264 software, pastikan plugin GStreamer tambahan terinstall:
```bash
sudo pacman -S gst-plugins-bad gst-plugins-ugly
```

## Cara Setup Hosting di GitHub (untuk Maintainer)

1. Buat repo baru di GitHub (misalnya `obslite-arch`), lalu push isi folder ini ke branch `main`.
2. Buka **Settings → Pages** di repo GitHub kamu, lalu pada **Build and deployment → Source**, pilih **GitHub Actions**.
3. Workflow `.github/workflows/build-repo.yml` akan otomatis build paket `.pkg.tar.zst`, membuat database `obslite.db`, dan men-deploy ke GitHub Pages.
4. Untuk update ke versi ObsLite baru: edit `pkgver` di `PKGBUILD` lalu push (atau jalankan workflow secara manual lewat tab **Actions → Run workflow**).
