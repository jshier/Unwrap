# Unwrap: The Fastest Possible Decompression

Unwrap expands archives on macOS using the full speed of your system. It opens archives in place of Archive Utility, and a command-line
tool, `unwrap`, that does the same in a terminal. Every decompressor in it is written in Swift, and it's several
times faster than the tools it replaces.

- **Opens nearly everything:** ZIP, 7z (Zstandard, Brotli and LZ4 included), RAR (every version from 1.5 to RAR5,
  multi-volume and solid), StuffIt (`.sit`, `.sitx`, and self-extracting `.sea`), LHA (`.lzh`, `.lha`), Microsoft
  cabinets (`.cab`), Debian and RPM packages (`.deb`, `.rpm`), Apple Archive (`.aar`), Apple Encrypted Archive (`.aea`),
  Xcode's `.xip`, XAR (`.xar`), tar, cpio, `ar`, single compressed files (`.gz`, `.bz2`, `.xz`, `.zst`, `.lzma`, `.lz`,
  `.br`, …), and classic Mac formats (MacBinary, BinHex, uuencode, AppleSingle).
- **Split archives too:** `.7z.001`, `.zip.001`, ZIP's `.z01`, and any other archive cut into numbered parts.
- **100% Swift decompression.** No zlib, libarchive, libcompression, unrar, or 7-Zip code: every codec is Swift. That
  covers DEFLATE and Deflate64, bzip2, LZMA, LZMA2, xz and lzip, Zstandard, Brotli, LZ4, LZFSE and LZVN, LZBITMAP,
  LZRAVEN, PPMd, RAR5 and RAR 1.5 to 4.x (with RAR's audio and filters), StuffIt's methods (Arsenic, method 13,
  StuffIt X's Cyanide, Iron, Darkhorse and Brimstone, and the older ones), LHA's methods, cabinets' LZX and Quantum, LZW,
  and the filters. Encryption and checksums are Swift too: AES, ZipCrypto, RAR's and StuffIt's older ciphers, SHA-1,
  SHA-2, HMAC, PBKDF2, P-256 and CRCs. A few one-line C headers expose single ARM instructions Swift can't name (NEON
  table lookups, CRC32, AES rounds); everything around them is Swift.
- **Built for speed:** archives are decoded on every core, written to disk in parallel, and checked as they stream.
- **Looks before it expands:** an inspector shows what's inside an archive, and extracts just what you choose.
- **Careful with your files:** nothing is written outside the destination. An expansion that fails or is stopped
  removes what it made. Items keep their permissions, dates, extended attributes, resource forks, and Finder
  information, and the archive's quarantine is passed on, as Archive Utility does. Damage
  is reported, down to a missing part of a split archive.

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
in a folder named after the archive. Open several at once, and small ones don't wait behind a large one. For a split
archive, open its first part, or a split ZIP's `.zip`. Unwrap shows progress while it works, asks for a password when an
archive needs one, and quits when it's done.

**Inspect** an archive to see what's inside without expanding it: a map of every file, sized by its bytes, with an
outline and search. Select files or folders and extract only those. Finder's context menu has both, Expand with Unwrap
and Inspect with Unwrap.

Settings:

- **General:** whether opening an archive expands or inspects it; reveal expanded items in the Finder; keep or drop the
  archive's quarantine; whether scrolling zooms or moves the inspector's map.
- **Compression:** how expanded files are stored (APFS compression, as `ditto` and Archive Utility do for `.xip`).
- **Command Line:** install the `unwrap` tool that's inside the app. This puts a link in `/usr/local/bin`, asking for
  an administrator's password if needed.

## The `unwrap` command-line tool

`unwrap` is the app's engine in a terminal: the same formats, the same results, the same speed. It also opens the archives
inside Windows programs (`.exe`): self-extracting RAR, ZIP and LHA archives, and installers that hold a cabinet.

```sh
unwrap Archive.zip                     # expand beside the archive, as the app does
unwrap A.zip B.7z C.rar                # several at once
unwrap extract -d Folder Archive.7z    # extract into a folder
unwrap Photos.part1.rar                # a multi-volume set, from any of its volumes
unwrap list -l Archive.rar             # list the entries (-j: as JSON)
unwrap cat Archive.zip -- notes.txt    # print an entry; extract, list, and test take names after -- too
unwrap test Xcode.xip                  # verify everything, write nothing
unwrap info Package.deb                # what the archive is
unwrap --help                          # every command (unwrap help COMMAND: its options)
```

It also handles passwords (`--password`, `--password-file`, or a prompt), every Apple Encrypted Archive profile
(keys, recipients' private keys, signatures), and Ctrl-C: a stopped extraction cleans up after itself. Exit status
is 0 on success, 1 on a failure, 64 on a usage error, and 130 when interrupted.

Install it with Homebrew (above), from the app's Settings, or by copying it out of `unwrap-cli-VERSION.zip`.

## Performance

Measured on a Mac Studio (M3 Ultra, 24 performance and 8 efficiency cores, internal SSD), macOS 27.3.1, with Unwrap 1.4.
Each tool extracted the same archive into a new, empty folder. `unwrap` expanded it beside the archive, as the app does.
Times are wall-clock seconds for the whole process, including opening the archive: the mean of 10 runs (5 for RAR 4, 3 for
Xcode), half of them in the opposite order, with every archive already in memory when its tool started. Each tool ran
with its default settings, and `unwrap` uses every core.

### Xcode

Xcode 27.3's release-candidate archives: 167,526 items in the `.xip` (9.6 GB written) and 167,552 in the `.aea`
(10.4 GB).

| Archive | Unwrap (app) | Archive Utility¹ | `unwrap` | `xip --expand` |
|---|---:|---:|---:|---:|
| `Xcode_27.3_Release_Candidate.xip` (2.1 GB) | **11.3 s** | 53.8 s | **11.0 s** | 49.6 s (4.5×) |
| `Xcode_27.3_Release_Candidate.aea` (2.2 GB) | **9.3 s** | 72.2 s | **8.5 s** | |

The app's times are the fastest of three, from the launch until it quits, by `open -W` with every setting at its default.
That includes the second it waits before quitting. Unwrap logs the expansion alone: 9.9 s for the `.xip` and 8.1 s for the
`.aea`. ¹ Measured the same way on macOS 27.2.1, with Unwrap 1.2.

### The app, format by format

Unwrap 1.4's own time for each expansion, as the app logs it (the expansion alone, without the launch), the fastest
of three. Unlike the tools' tables, each archive was read from the disk, not from memory.

The same macOS SDK as the next section (6,649 files, folders and links, 91 MB uncompressed), in every format the
app reads:

| Format | Archive | App |
|---|---:|---:|
| ZIP (`ditto -c -k`) | 19.4 MB | 0.17 s |
| ZIP (Info-ZIP `zip -r -y`) | 19.4 MB | 0.17 s |
| 7z (LZMA2) | 8.8 MB | 0.26 s |
| Apple Archive (LZFSE) | 14.4 MB | 0.16 s |
| cpio.gz (`.cpgz`) | 14.9 MB | 0.17 s |
| tar | 101.7 MB | 0.16 s |
| tar.gz | 15.3 MB | 0.16 s |
| tar.bz2 | 11.5 MB | 0.17 s |
| tar.xz | 9.1 MB | 0.22 s |
| tar.lzma | 8.9 MB | 0.25 s |
| tar.zst | 9.1 MB | 0.17 s |
| tar.lz4 | 17.7 MB | 0.18 s |
| tar.lzfse | 14.5 MB | 0.17 s |
| tar.Z (LZW) | 27.3 MB | 0.21 s |
| tar.br (Brotli) | 9.8 MB | 0.18 s |
| tar.lz (lzip) | 8.9 MB | 0.25 s |
| XAR (gzip) | 17.9 MB | 0.19 s |

And larger or harder archives:

| Archive | Written | App |
|---|---:|---:|
| 7z, one file (54 MB) | 4.8 GB | 0.85 s |
| RAR5 solid, RAR 7's algorithm (189 MB) | 1.8 GB | 0.97 s |
| RAR5, 7 volumes, 6,714 files (640 MB) | 2.66 GB | 0.71 s |
| RAR 4, 29,210 files and folders (266 MB) | 945 MB | 1.22 s |
| RAR 4, PPMd, 3,922 files and folders (101 MB) | 156 MB | 0.16 s |
| RAR 4, 13 large files (636 MB) | 6.86 GB | 2.73 s |
| 7z, 4,040 small files, solid (1.2 MB) | 8.2 MB | 0.10 s |
| 7z, PPMd (1.4 MB) | 4.6 MB | 0.23 s |

Small archives (a few MB, any ZIP or 7z method, MacBinary, BinHex, uuencode, AppleSingle) take 2–40 ms.

### One tree, every format

A macOS SDK: 6,649 files, folders and links, 91 MB uncompressed.

| Format | Archive | `unwrap` | Usual tool | Faster |
|---|---:|---:|---|---:|
| ZIP | 19.4 MB | **0.18 s** | `ditto -x -k` 1.64 s; `unzip` 1.07 s | 6.1–9.3× |
| 7z (LZMA2) | 8.8 MB | **0.25 s** | `7zz x` 0.78 s | 3.1× |
| 7z (Zstandard) | 13.9 MB | **0.17 s** | `7zz-zstd x` 0.57 s | 3.3× |
| 7z (Brotli) | 13.8 MB | **0.17 s** | `7zz-zstd x` 0.56 s | 3.4× |
| 7z (LZ4) | 17.9 MB | **0.17 s** | `7zz-zstd x` 0.56 s | 3.4× |
| 7z in 2 parts (`.001`) | 8.8 MB | **0.24 s** | `7zz x` 0.76 s; `unar` 1.11 s | 3.1–4.6× |
| ZIP in 4 parts (`.001`) | 19.4 MB | **0.16 s** | `7zz x` 0.73 s; `unar` 1.01 s | 4.5–6.3× |
| ZIP in 4 parts (`.z01`) | 19.4 MB | **0.16 s** | `7zz x` 0.75 s | 4.6× |
| Apple Archive (LZFSE) | 14.4 MB | **0.17 s** | `aa extract` 1.03 s | 6.2× |
| XAR (gzip) | 17.9 MB | **0.19 s** | `xar -xf` 1.44 s | 7.4× |
| tar.gz | 15.3 MB | **0.17 s** | `bsdtar -xf` 1.64 s | 9.4× |
| tar.bz2 | 11.5 MB | **0.18 s** | `bsdtar -xf` 2.66 s | 15× |
| tar.xz | 9.1 MB | **0.22 s** | `bsdtar -xf` 1.96 s | 8.8× |
| tar.zst | 9.1 MB | **0.16 s** | `zstd -dc \| bsdtar -xf -` 1.64 s | 10× |
| tar.br (Brotli) | 9.8 MB | **0.17 s** | `brotli -dc \| bsdtar -xf -` 1.66 s | 9.8× |
| tar.lz (lzip) | 8.9 MB | **0.26 s** | `xz --format=lzip -dc \| bsdtar -xf -` 1.63 s | 6.3× |

### Large archives

| Archive | Written | `unwrap` | `7zz x` | `unrar x` | `unar` |
|---|---:|---:|---:|---:|---:|
| 7z, one file (54 MB) | 4.8 GB | **0.95 s** | 1.27 s | | |
| RAR5 solid, RAR 7's algorithm (189 MB) | 1.8 GB | **1.00 s** | | 1.29 s | 4.01 s |
| RAR5, 7 volumes, 6,714 files (640 MB) | 2.66 GB | **0.46 s**¹ | | 7.56 s | 12.12 s |
| RAR 4, 29,210 files and folders (266 MB) | 945 MB | **0.99 s** | 5.47 s² | 6.08 s | 9.16 s |
| RAR 4, 3,720 files and folders (99 MB) | 298 MB | **0.13 s** | 1.21 s² | 1.45 s | 2.09 s |
| RAR 4, PPMd, 3,922 files and folders (101 MB) | 156 MB | **0.11 s** | 1.84 s² | 2.29 s | 2.67 s |
| RAR 4, 13 large files (636 MB) | 6.86 GB | **2.73 s** | 8.08 s² | 7.95 s | 12.80 s |

¹ The volumes are read in parallel; 0.76 s when they aren't in memory yet. ² 7-Zip built with its RAR codecs; Homebrew's
`7zz` has none.

Most of what any of these tools writes is still in memory when it exits; the disk catches up afterwards.

### Packages, cabinets, and LHA

| Archive | `unwrap` | Usual tool | Others |
|---|---:|---:|---|
| `.deb`, golang-1.22-src (19.7 MB) | **0.30 s** | `dpkg-deb -R` 1.00 s | |
| `.deb`, linux-headers-6.8 (13.6 MB) | **0.43 s** | `dpkg-deb -R` 1.44 s | |
| `.rpm`, git-core 2.44 (4.7 MB) | **0.025 s** | `rpm2cpio \| bsdcpio` 0.15 s | `bsdtar` 0.038 s |
| `.cab`, LZX, 4 files (33.8 MB, 89 MB written) | **0.13 s** | `cabextract` 0.31 s | `7zz` 0.21 s, `bsdtar` 0.41 s, `unar` 0.45 s |
| `.cab`, MSZIP, 4 files (31.4 MB, 89 MB written) | **0.10 s** | `cabextract` 0.26 s | `unar` 0.13 s, `bsdtar` 0.13 s, `7zz` 0.26 s |
| `.cab`, 10,000 small files (4.5 MB) | **0.20 s** | `cabextract` 0.88 s | `7zz` 0.70 s, `bsdtar` 0.74 s, `unar` 0.84 s |
| `.cab`, LZX, a DirectX library (3.3 MB) | 0.018 s | `cabextract` 0.023 s | **`bsdtar` 0.014 s**, `unar` 0.018 s, `7zz` 0.027 s |
| `.lzh`, `-lh5-` (30.8 MB, 88 MB written) | **0.08 s** | `lha` 1.16 s | `bsdtar` 0.40 s, `7zz` 0.46 s, `unar` 0.68 s |
| `.lzh`, `-lh5-`, 2,000 small files (3.6 MB) | **0.05 s** | `lha` 0.33 s | `7zz` 0.21 s, `bsdtar` 0.22 s, `unar` 0.29 s |

For an archive of a few megabytes, starting the program is most of the time; that's where `bsdtar` is ahead.

### StuffIt

StuffIt archives are small, so these times are mostly starting up and writing; `unar` is the usual tool.

| Archive | Written | `unwrap` | `unar` |
|---|---:|---:|---:|
| StuffIt X, 20 files (6.8 MB) | 10.8 MB | **0.31 s** | 1.05 s |
| StuffIt X, 56 files and folders (861 KB) | 2.6 MB | **0.09 s** | 0.14 s |
| StuffIt 5, 12 files and folders (543 KB) | 1.3 MB | **0.015 s** | 0.056 s |
| StuffIt 1.5–4.5, 19 files and folders (491 KB) | 1.5 MB | **0.010 s** | 0.020 s |

`7zz` ran with `-snld20`, without which 7-Zip refuses the SDK's relative symbolic links. The XAR is the SDK packed by
`xar -cf` (its default, gzip); no `lzip` was installed, so `xz` decoded the lzip file. Tool versions: 7-Zip 26.06,
7-Zip-zstd 26.05, UnRAR 7.30 beta 2, unar 1.10.7, bsdtar 3.5.3 for the tars and libarchive 3.8.11's for packages,
cabinets and LHA, cabextract 1.12, lhasa 0.6.0, dpkg 1.23.12, rpm 6.1.1, zstd 1.6.0, brotli 1.2.1, xz 5.8.5, and macOS
27.3.1's own `ditto`, `unzip`, `aa`, `xar`, and `xip`.
