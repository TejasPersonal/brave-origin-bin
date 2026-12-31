# brave-origin-bin (patched)

Local copy of the AUR `brave-origin-bin` package with a fix so installed PWA `.desktop` entries point to `/usr/bin/brave-origin` instead of `/opt/brave-origin-bin/brave-origin` and properly load `~/.config/brave-origin-flags.conf`.

## What's patched
1. **`brave-origin-bin.sh`** — exports `CHROME_WRAPPER="/usr/bin/brave-origin"` before `exec`.
2. **`PKGBUILD` (`package()`)** — patches `/opt/brave-origin-bin/brave-origin` so it:
   - preserves an existing `CHROME_WRAPPER` instead of overwriting it, and
   - resolves `HERE` from `$0` instead of `$CHROME_WRAPPER` (otherwise it tries to execute `/usr/bin/brave`).
   - sets `brave-origin-bin.sh`'s `sha256sums` entry to `'SKIP'`.
3. **Renamed package to `brave-origin-patched-bin`** (with `provides`/`conflicts` for `brave-origin-bin` and `brave-origin`) while keeping `/usr/bin/brave-origin` and `/opt/brave-origin-bin` unchanged, so `IgnorePkg` is not needed.

## First-time setup after cloning
```bash
git clone https://github.com/TejasPersonal/brave-origin-bin.git
cd brave-origin-bin

# Point origin to AUR (for pulling updates) and keep GitHub as pushRemote
git remote rename origin github
git remote add origin https://aur.archlinux.org/brave-origin-bin.git
git fetch origin
git branch --set-upstream-to=origin/master master
git config branch.master.pushRemote github
```

## Commands

- **`git pull`** — pulls the latest `brave-origin-bin` release from AUR (`origin`) and merges it with this repo's patch.
- **`git push`** — backs up the current branch to GitHub (`github`).
- **`makepkg -si`** — builds the package, installs missing dependencies (`-s`), and installs `brave-origin-patched-bin` (`-i`).
- **`./clean`** — deletes cached `*.zip`, `*.pkg.tar.*`, `src/`, and `pkg/` files in this folder.

## Flags config
Put one flag per line in `~/.config/brave-origin-flags.conf`.
