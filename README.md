# aur

Own PKGBUILDs — packages the AUR has in the wrong flavour or not at all.
One directory per package, with the `.SRCINFO` makepkg generates.

## Packages

- `tokyonight-gtk-theme-storm-git` — the Tokyo Night GTK theme built for
  the Storm variant only (`--tweaks storm`, dark, default accent) plus the
  Tokyonight-Dark icons. The AUR's `tokyonight-gtk-theme-git` builds the
  installer's defaults, which is the Night palette. Installs
  `/usr/share/themes/Tokyonight-Dark-Storm` and
  `/usr/share/icons/Tokyonight-Dark`; the dotfiles name both in `[gtk]`
  of `.chezmoidata.toml`.

## Using

Build and install one with yay, which pulls the dependencies from the
repositories and the AUR and installs makedepends (sassc for the theme)
on the way. `-B` alone only builds; `-i` installs the package too:

    yay -Bi ~/src/personal/aur/<package>

The dotfiles' fish has `aur -S <package>` for the same (a bare
`aur <package>` works too), with completion over the directories here.

Nothing is left in this checkout by a build. The dotfiles install a
user-level `~/.config/pacman/makepkg.conf` that, for a build started
anywhere under this repository, sends makepkg's work to
`~/.cache/makepkg`: the upstream clone to `sources/` (`SRCDEST`), the
build tree to `build/` (`BUILDDIR`), the package to `packages/`
(`PKGDEST`). `yay -Sc` does not know that directory; `aur -Sc` cleans it
the same way, keeping the upstream clones the PKGBUILDs here still name.
Without the file makepkg leaves `src/`, `pkg/`, the clone and the package
next to the PKGBUILD; `.gitignore` covers them.

yay treats the directory as a git checkout and runs `git reset --hard
HEAD` in it before building, so the repository needs at least one commit
— and every uncommitted change to a tracked file here is gone the moment
a build starts: commit before building.

Each package directory has a `.nvchecker.toml` that reports the upstream
version the way `pkgver=` spells it; for a `-git` package that is
`r<count>.<sha>` computed from the clone makepkg keeps in
`~/.cache/makepkg/sources`, so it needs one build first. Run it in the
package directory and compare with the PKGBUILD:

    nvchecker -c .nvchecker.toml --logger json | jq -r .version

(`pkgctl version check` refuses `cmd` sources, so it is nvchecker itself
here.) To bump: put that version into `pkgver=`, regenerate the
metadata so the two agree, then build:

    makepkg --printsrcinfo > .SRCINFO
