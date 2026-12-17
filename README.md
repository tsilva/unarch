<p align="center">
  <img src="https://raw.githubusercontent.com/tsilva/unarch/main/logo.png" alt="unarch" width="420" />
  <br />
  <!-- repo-tagline:start -->
  <strong>📦 Extract nested archives from entire directory trees 🔓</strong>
  <!-- repo-tagline:end -->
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
