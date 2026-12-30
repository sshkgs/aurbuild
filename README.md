# aurbuild

A simple GitHub Actions workflow that builds a single AUR package in a CachyOS container and uploads the resulting package to a GitHub Release.

Packages are built with `-march=x86-64-v4`, so they require a CPU with AVX-512 support. Check with:

```shell
/lib/ld-linux-x86-64.so.2 --help | grep x86-64-v4
```

The output should show `x86-64-v4 (supported, searched)`.

## Usage

1. Go to the **Actions** tab and select **Build AUR package**.
2. Click **Run workflow** and enter the name of the AUR package you want to build.
3. When the workflow finishes, the built package is available from the release tagged with the package name.

Running the workflow again for the same package replaces the previous release assets, so each release always contains only the latest build.

## Limitations

- Only one package can be built per run.
- Packages whose dependencies are only available in the AUR cannot be built, because `makepkg -s` can only resolve dependencies from the official repositories.

## Disclaimer

This is a personal, unofficial project. It is not affiliated with Arch Linux, CachyOS, or the upstream projects of the packages it builds. The packages themselves are distributed under their own licenses; see each package's PKGBUILD and upstream repository for details. Use the built packages at your own risk.
