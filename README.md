# blas-aocl

Arch Linux split `PKGBUILD` that provides system-wide `BLAS` / `CBLAS` / `LAPACK` / `LAPACKE` (`LP64` and `ILP64`) via AMD Optimizing CPU Libraries (AOCL) 6.0+.

This repository continues from the orphaned AUR [`blas-aocl`](https://aur.archlinux.org/packages/blas-aocl) package (`1:1-1`) and updates all symlink targets and dependency constraints for AOCL 6.0+'s `MT` directory layout (`/opt/aocl/{gcc,aocc}/MT/{lib,include}_{LP64,ILP64}`).

## Split Packages

| Package | Depends | Provides / Conflicts | Targets |
| --- | --- | --- | --- |
| `blas-aocl-gcc` | `aocl-gcc>=6.0` | `blas`, `cblas`, `lapack`, `lapacke` | `/opt/aocl/gcc/MT/{lib,include}_LP64` |
| `blas64-aocl-gcc` | `aocl-gcc>=6.0` | `blas64`, `cblas64`, `lapack64`, `lapacke64` | `/opt/aocl/gcc/MT/lib_ILP64` |
| `blas-aocl-aocc` | `aocl-aocc>=6.0` | `blas`, `cblas`, `lapack`, `lapacke` | `/opt/aocl/aocc/MT/{lib,include}_LP64` |
| `blas64-aocl-aocc` | `aocl-aocc>=6.0` | `blas64`, `cblas64`, `lapack64`, `lapacke64` | `/opt/aocl/aocc/MT/lib_ILP64` |

## Build & Install

1. Install `aocl-gcc>=6.0` (or `aocl-aocc>=6.0`) from the AUR first.
2. Build the split packages without auto-installing all of them at once (do **not** use `makepkg -si`, because `blas-aocl-gcc` and `blas-aocl-aocc` conflict with each other):

   ```bash
   git clone https://github.com/zoisythe/blas-aocl.git
   cd blas-aocl
   makepkg -s
   ```

3. Install the variant(s) you want with `pacman -U`:

   ```bash
   # GCC LP64 (standard 32-bit integer BLAS/LAPACK)
   sudo pacman -U blas-aocl-gcc-*.pkg.tar.*

   # Optionally also install GCC ILP64 (64-bit integer BLAS64/LAPACK64)
   sudo pacman -U blas64-aocl-gcc-*.pkg.tar.*
   ```

## Notes

- **AUR-compatible Git history**: The `master` branch starts from upstream AUR `https://aur.archlinux.org/blas-aocl.git` (`56a68e7`), with the `PKGBUILD` and `.SRCINFO` update isolated in its own commit so it can be cleanly reviewed (`git diff upstream/master`), cherry-picked, or fast-forwarded back to the AUR.
- **No `/etc/ld.so.conf.d/` entry needed**: `blas-aocl-gcc` exposes BLAS/CBLAS/LAPACK/LAPACKE directly in `/usr/lib/` and `/usr/include/` without adding `/opt/aocl/gcc/MT/lib_LP64/` to `/etc/ld.so.conf.d/` (which in `aocl-gcc` 6.0.1 triggers an `ldconfig` non-symlink warning on `libblis.so.6` and overrides system `libfftw3`).
