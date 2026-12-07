# ObsLite Arch Linux Repository

Unofficial GPG-signed Pacman repository for [ObsLite](https://github.com/25Dark25/ObsLite) (`obs-lite`).

## Installation (Arch / EndeavourOS / CachyOS / Manjaro)

1. Download, verify, and trust the repository signing key:
   ```bash
   curl -fsSL https://jaweed3.github.io/obslite-arch/obslite.asc -o obslite.asc
   gpg --show-keys obslite.asc
   ```
   Verify that the fingerprint matches:
   ```text
   6CB9AA04E847DC2E23F57DCA0FAF8A54D6502D1F
   ```
   Then import and locally sign it with `pacman-key`:
   ```bash
   sudo pacman-key --add obslite.asc
   sudo pacman-key --lsign-key 6CB9AA04E847DC2E23F57DCA0FAF8A54D6502D1F
   rm obslite.asc
   ```

2. Add this repository to `/etc/pacman.conf`:
   ```ini
   [obslite]
   SigLevel = Required
   Server = https://jaweed3.github.io/obslite-arch/x86_64
   ```

3. Sync databases and install `obs-lite`:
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
2. `.github/workflows/build-repo.yml` automatically builds `.pkg.tar.zst`, signs both the package and the `obslite.db` repository database with GPG (`secrets.GPG_PRIVATE_KEY`), and deploys to GitHub Pages.
3. To release a new ObsLite version, update `pkgver` in `PKGBUILD` and push to `main` (or trigger the workflow manually via **Actions → Run workflow**).
