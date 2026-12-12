# Unwrap: The Fastest Possible Decompression

Unwrap expands archives on macOS using the full speed of your system. It opens archives in place of Archive Utility, and a command-line
tool, `unwrap`, that does the same in a terminal. Every decompressor in it is written in Swift, and it's several
times faster than the tools it replaces.

- **Opens nearly everything:** ZIP, 7z, RAR (RAR5, multi-volume and solid), Apple Archive (`.aar`), Apple Encrypted
  Archive (`.aea`), Xcode's `.xip`, tar, cpio, single compressed files (`.gz`, `.bz2`, `.xz`, `.zst`, `.lzma`, …),
  and classic Mac formats (MacBinary, BinHex, uuencode, AppleSingle).
- **100% Swift decompression.** No zlib, libarchive, libcompression, or 7-Zip code: every codec is Swift. That
  covers DEFLATE and Deflate64, bzip2, LZMA, LZMA2 and xz, Zstandard, LZ4, LZFSE and LZVN, LZBITMAP, LZRAVEN, PPMd,
  RAR5, LZW, and the filters. Encryption and checksums are Swift too: AES, ZipCrypto, SHA-2, HMAC, PBKDF2, P-256 and
  CRCs. A few one-line C headers expose single ARM instructions Swift can't name (NEON table lookups, CRC32, AES
  rounds); everything around them is Swift.
- **Built for speed:** archives are decoded on every core, written to disk in parallel, and checked as they stream.
- **Careful with your files:** nothing is written outside the destination. An expansion that fails or is stopped
  removes what it made. Items keep their permissions, dates, extended attributes, resource forks, and Finder
  information, and the archive's quarantine is passed on, as Archive Utility does.

Requires macOS 27.2 or later on Apple silicon.

## Install

With [Homebrew](https://brew.sh), install the app, the command-line tool, or both:

```sh
brew install --cask jshier/tap/unwrap-app   # Unwrap.app
brew install --cask jshier/tap/unwrap       # the unwrap command-line tool
```

Or download `Unwrap-VERSION.zip` (the app) or `unwrap-cli-VERSION.zip` (the tool) from
[Releases](https://github.com/jshier/Unwrap/releases). Both are signed with a Developer ID and notarized by Apple.

## The app

Double-click an archive, or make Unwrap the default app for archives (Get Info → Open With → Change All…). Unwrap
expands each archive beside itself, as Archive Utility does. A single top-level item comes out as it is, and several go
in a folder named after the archive. It shows progress while it works, asks for a password when an archive needs one,
and quits when it's done.

Settings:

- **General:** reveal expanded items in the Finder; keep or drop the archive's quarantine.
- **Compression:** how expanded files are stored (APFS compression, as `ditto` and Archive Utility do for `.xip`).
- **Command Line:** install the `unwrap` tool that's inside the app. This puts a link in `/usr/local/bin`, asking for
  an administrator's password if needed.

## The `unwrap` command-line tool

`unwrap` is the app's engine in a terminal: the same formats, the same results, the same speed.

```sh
unwrap Archive.zip                 # expand beside the archive, as the app does
unwrap -d Folder Archive.7z        # extract into a folder
unwrap Photos.part1.rar            # a multi-volume set, from any of its volumes
unwrap -l Archive.rar              # list the entries
unwrap -t Xcode.xip                # verify everything, write nothing
unwrap --progress Big.tar.zst      # show progress
unwrap --help                      # every option
```

It also handles passwords (`--password`, `--password-file`, or a prompt), every Apple Encrypted Archive profile
(keys, recipients' private keys, signatures), and Ctrl-C: a stopped extraction cleans up after itself. Exit status
is 0 on success, 1 on a failure, 64 on a usage error, and 130 when interrupted.

Install it with Homebrew (above), from the app's Settings, or by copying it out of `unwrap-cli-VERSION.zip`.

## Performance

Measured on a Mac Studio (M3 Ultra, 24 performance and 8 efficiency cores, internal SSD), macOS 27.2.1. The Xcode
table and the command-line tables are from the current build: Unwrap 1.1.1, plus a fix that runs the command-line
tool's work at user-initiated priority, as the app's always ran. Each tool extracted the same archive into a new, empty
folder. `unwrap` expanded it beside the archive, as the app does. The tools ran interleaved, each round in a new
order, and each table shows the fastest round of 3–5. Times are wall-clock seconds for the whole process, including
opening the archive. Each tool ran with its default settings, and `unwrap` uses every core.

### Xcode

Xcode 27.3's release-candidate archives: 167,526 items in the `.xip` (9.6 GB written) and 167,552 in the `.aea`
(10.4 GB).

| Archive | Unwrap (app) | Archive Utility | `unwrap` | `xip --expand` |
|---|---:|---:|---:|---:|
| `Xcode_27.3_Release_Candidate.xip` (2.1 GB) | **12.9 s** | 55.6 s (4.3×) | **12.0 s** | 51.0 s (4.2×) |
| `Xcode_27.3_Release_Candidate.aea` (2.2 GB) | **12.0 s** | 74.2 s (6.2×) | **11.0 s** | |

The two apps ran interleaved, three times each, opened by `open -W` with every setting at its default. Their times
run from the launch until the app quits. That includes Unwrap's launch and the second it waits before quitting. Unwrap
logs the expansion alone: 11.4 s for the `.xip` and 10.6 s for the `.aea`. `unwrap`'s time is its whole process.

### The app, format by format

Unwrap 1.1.1's own time for each expansion, as the app logs it (the expansion alone, without the launch), the fastest
of three.

The same macOS SDK as the next section (6,649 files, folders and links, 91 MB uncompressed), in every format the
app reads:

| Format | Archive | App |
|---|---:|---:|
| ZIP (`ditto -c -k`) | 19.4 MB | 0.18 s |
| ZIP (Info-ZIP `zip -r -y`) | 19.4 MB | 0.18 s |
| 7z (LZMA2) | 8.8 MB | 0.25 s |
| Apple Archive (LZFSE) | 14.4 MB | 0.18 s |
| cpio.gz (`.cpgz`) | 14.9 MB | 0.17 s |
| tar | 101.7 MB | 0.19 s |
| tar.gz | 15.3 MB | 0.16 s |
| tar.bz2 | 11.5 MB | 0.17 s |
| tar.xz | 9.1 MB | 0.23 s |
| tar.lzma | 8.9 MB | 0.27 s |
| tar.zst | 9.1 MB | 0.18 s |
| tar.lz4 | 17.7 MB | 0.17 s |
| tar.lzfse | 14.5 MB | 0.16 s |
| tar.Z (LZW) | 27.3 MB | 0.20 s |

And larger or harder archives:

| Archive | Written | App |
|---|---:|---:|
| 7z, one file (54 MB) | 4.8 GB | 0.82 s |
| RAR5 solid, RAR 7's algorithm (189 MB) | 1.8 GB | 1.08 s |
| RAR5, 7 volumes, 6,714 files (640 MB) | 2.66 GB | 1.40 s |
| 7z, 4,040 small files, solid (1.2 MB) | 8.2 MB | 0.10 s |
| 7z, PPMd (1.4 MB) | 4.6 MB | 0.28 s |

Small archives (a few MB, any ZIP or 7z method, MacBinary, BinHex, uuencode, AppleSingle) take 2–60 ms.

### One tree, every format

A macOS SDK: 6,649 files, folders and links, 91 MB uncompressed.

| Format | Archive | `unwrap` | Usual tool | Faster |
|---|---:|---:|---|---:|
| ZIP | 19.4 MB | **0.20 s** | `ditto -x -k` 1.55 s; `unzip` 1.11 s | 5.6–7.8× |
| 7z (LZMA2) | 8.8 MB | **0.28 s** | `7zz x` 0.77 s | 2.8× |
| Apple Archive (LZFSE) | 14.4 MB | **0.22 s** | `aa extract` 1.37 s | 6.2× |
| tar.gz | 15.3 MB | **0.24 s** | `bsdtar -xf` 1.69 s | 7.0× |
| tar.bz2 | 11.5 MB | **0.21 s** | `bsdtar -xf` 2.63 s | 13× |
| tar.xz | 9.1 MB | **0.26 s** | `bsdtar -xf` 1.97 s | 7.6× |
| tar.zst | 9.1 MB | **0.24 s** | `zstd -dc \| bsdtar -xf -` 1.67 s | 7.0× |

### Large archives

| Archive | Written | `unwrap` | `7zz x` | `unrar x` | `unar` |
|---|---:|---:|---:|---:|---:|
| 7z, one file (54 MB) | 4.8 GB | **0.94 s** | 1.03 s | | |
| RAR5 solid, RAR 7's algorithm (189 MB) | 1.8 GB | **1.06 s** | | 1.23 s | 3.91 s |
| RAR5, 7 volumes, 6,714 files (640 MB) | 2.66 GB | **1.22 s**¹ | | 7.64 s | 12.18 s |

¹ The volumes are read in parallel.

Most of what any of these tools writes is still in memory when it exits; the disk catches up afterwards.

`7zz` ran with `-snld20`, without which 7-Zip refuses the SDK's relative symbolic links. Tool versions: 7-Zip 26.06, UnRAR 7.30 beta 2, unar 1.10.7, bsdtar 3.5.3 (libarchive 3.7.4), zstd 1.6.0, and
macOS 27.2.1's own `ditto`, `unzip`, `aa`, and `xip`.
