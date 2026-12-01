# httpwall-bin for Arch Linux

The PKGBUILD of the HTTPWall script (the static release build, x86_64 and aarch64). makepkg downloads the release
tarball from get.httpwall.com and checks its SHA-256 before it builds the package.

```sh
git clone https://github.com/httpwall/arch httpwall-arch
cd httpwall-arch
makepkg -si
sudo systemctl enable --now httpwall-firewall httpwall
```

HTTPWall listens on no port until a `[[site]]` is in `/etc/httpwall/httpwall.toml`. Install guide:
https://httpwall.com/

The script is freeware under its EULA (`/usr/share/doc/httpwall/EULA.md`).
