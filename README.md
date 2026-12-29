<p align="center">
  <img src="https://raw.githubusercontent.com/ChoutesOS/.profile/main/assets/banner.png" alt="ChoutesOS" width="100%">
</p>

<p align="center">
  <a href="https://choutes.com">Website</a> &nbsp;&middot;&nbsp;
  <a href="https://choutes.com/download.html">Download</a> &nbsp;&middot;&nbsp;
  <a href="https://help.choutes.com">Help Center</a> &nbsp;&middot;&nbsp;
  <a href="https://blog.choutes.com">News</a> &nbsp;&middot;&nbsp;
  <a href="https://discord.gg/nYdsKv7Fra">Discord</a> &nbsp;&middot;&nbsp;
  <a href="https://www.youtube.com/@ChoutesOS">YouTube</a> &nbsp;&middot;&nbsp;
  <a href="https://www.facebook.com/ChoutesOS">Facebook</a> &nbsp;&middot;&nbsp;
  <a href="https://www.tiktok.com/@choutesproject">TikTok</a> &nbsp;&middot;&nbsp;
  <a href="https://choutes.com/donate.html">Donate</a>
</p>

# ChoutesOS Archive

The archive engine of ChoutesOS: a C++ library (`libchoutes-archive`) and a command line tool (`choutes-archive`) that open, test and extract almost any archive, and create 7z, ZIP and tar archives. Files uses it to open and make archives.

Detection reads the content, not the file name, so an archive with no extension or a self-extracting `.exe` still opens. `choutes-archive --help` lists what the tool does.

## Build

```
cmake -S . -B build -G Ninja
cmake --build build
```

## Test

```
ctest --test-dir build --output-on-failure
```

`tests/` has the unit tests, fixtures and a test corpus, `fuzz/` the fuzz targets and `bench/` a few benchmarks.

## Package

```
cd packaging && makepkg -s
```

This makes `libchoutes-archive` and `choutes-archive`.

## Help and bug reports

Ask on the [ChoutesOS Discord server](https://discord.gg/nYdsKv7Fra) or open an issue in this repository. To report a security problem, follow the [security policy](https://github.com/ChoutesOS/.profile/blob/main/SECURITY.md). You can also write to me at [admin@choutes.com](mailto:admin@choutes.com).

## License

GPL-3.0-or-later ([LICENSE](LICENSE)). A few imported files are BSD-2-Clause or ISC; [COPYRIGHT](COPYRIGHT) lists them. Credits for the original work are in [CREDITS.md](CREDITS.md).

---

<sub>ChoutesOS is developed by Wafiq (Choutes Project) in Malaysia. The ChoutesOS name, logo and artwork are not covered by the license of this repository.</sub>
