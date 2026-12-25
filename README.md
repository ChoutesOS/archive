# ChoutesOS Archive

The archive engine of ChoutesOS: a C++ library (`libchoutes-archive`) and a
command line tool (`choutes-archive`) that open, test and extract almost any
archive, and create 7z, ZIP and tar archives.

Detection reads the content, not the file name, so an archive with no
extension or a self-extracting `.exe` still opens.

## Build

    cmake -S . -B build -G Ninja
    cmake --build build

## Test

    ctest --test-dir build --output-on-failure

`tests/` has the unit tests, the fixtures and a corpus; `fuzz/` has fuzz
targets and `bench/` a few benchmarks.

`choutes-archive --help` lists what the tool does.

## Package

    cd packaging && makepkg -s

This makes `libchoutes-archive` and `choutes-archive`.

## License

GPL-3.0-or-later (`LICENSE`). A few imported files are BSD-2-Clause or
ISC; `COPYRIGHT` lists them. Credits for the original work are in
`CREDITS.md`.

## Links

- Website: https://choutes.com
