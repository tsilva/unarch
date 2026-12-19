<p align="center">
  <img src="https://raw.githubusercontent.com/tsilva/unarch/main/logo.png" alt="unarch" width="420" />
  <br />
  <!-- repo-tagline:start -->
  <strong>📦 Extract nested archives from entire directory trees 🔓</strong>
  <!-- repo-tagline:end -->
</p>

<p align="center">
  <a href="https://github.com/tsilva/unarch/actions/workflows/ci.yml?query=branch%3Amain"><img src="https://img.shields.io/github/actions/workflow/status/tsilva/unarch/ci.yml?branch=main&amp;label=CI" alt="CI workflow status on main" /></a>
  <a href="https://pypi.org/project/unarch/"><img src="https://img.shields.io/pypi/v/unarch?label=PyPI" alt="Latest unarch version on PyPI" /></a>
  <a href="https://github.com/tsilva/unarch/blob/main/pyproject.toml"><img src="https://img.shields.io/badge/Python-%E2%89%A53.10-blue" alt="Python 3.10 or newer" /></a>
  <a href="https://github.com/tsilva/unarch/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue" alt="MIT license" /></a>
</p>

Unarch finds archives throughout a directory tree and extracts each into its own folder. It handles ZIP, 7z, tar, RAR and single-file compression formats. RAR also requires the `unrar` executable.

## Preview an extraction

With Python 3.10 or later and uv, replace the path below with the folder to scan.

```sh
uv tool install unarch
unarch --dry-run /path/to/search
```

Check the list before writing any files. To extract those archives, run `unarch /path/to/search`. By default, each destination sits beside its archive and takes its name without the extension.

Unarch checks member paths before writing and skips 7z symbolic links. Use `--output-dir` to keep extracted folders under a separate directory.

[Supported extensions, passwords and Python examples](https://github.com/tsilva/unarch/blob/main/docs/guide.md)

## License

[MIT License](https://github.com/tsilva/unarch/blob/main/LICENSE).
