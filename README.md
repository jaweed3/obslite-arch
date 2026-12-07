# ObsLite Arch Linux Repository

Unofficial Pacman repository for [ObsLite](https://github.com/25Dark25/ObsLite) (`obs-lite`).

## Installation (Arch / EndeavourOS / CachyOS / Manjaro)

1. Add this repository to `/etc/pacman.conf`:
   ```ini
   [obslite]
   SigLevel = Optional TrustAll
   Server = https://jaweed3.github.io/obslite-arch/x86_64
   ```
2. Sync databases and install `obs-lite`:
   ```bash
   sudo pacman -Syu obs-lite
   ```

*(Optional)* For hardware H.264 encoding (VA-API / NVENC) or software x264 encoding, install the extra GStreamer plugins:
```bash
sudo pacman -S gst-plugins-bad gst-plugins-ugly
```

## Building Manually from `PKGBUILD`

```bash
git clone https://github.com/jaweed3/obslite-arch.git
cd obslite-arch
makepkg -si
```

## Maintainer Notes

1. GitHub Pages is configured with **Build and deployment → Source: GitHub Actions**.
2. `.github/workflows/build-repo.yml` automatically builds `.pkg.tar.zst`, generates `obslite.db` via `repo-add`, and deploys to GitHub Pages whenever `PKGBUILD` or the workflow changes.
3. To release a new ObsLite version, update `pkgver` in `PKGBUILD` and push to `main` (or trigger the workflow manually via **Actions → Run workflow**).
