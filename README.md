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

## Install
```bash
makepkg -si
```

## Update (pull from AUR → back up to GitHub → rebuild & install)
```bash
git pull && git push && makepkg -si
```

## Clean makepkg cache
```bash
rm -rf -- *.zip *.pkg.tar.* src/ pkg/
```

## Flags config
Put one flag per line in `~/.config/brave-origin-flags.conf`.
