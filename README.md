# Unwrap: The Fastest Possible Decompression

Unwrap expands archives on macOS using the full speed of your system. It opens archives in place of Archive Utility, and a command-line
tool, `unwrap`, that does the same in a terminal. Every decompressor in it is written in Swift, and it's several
times faster than the tools it replaces.

- **Opens nearly everything:** ZIP, 7z (Zstandard, Brotli and LZ4 included), RAR (every version from 1.5 to RAR5,
  multi-volume and solid), StuffIt (`.sit`, `.sitx`, and self-extracting `.sea`), Compact Pro (`.cpt`), LHA (`.lzh`,
  `.lha`), Microsoft cabinets (`.cab`), Debian and RPM packages (`.deb`, `.rpm`), macOS installer packages (`.pkg`,
  `.mpkg`: to look inside and extract, never to install), Outlook's `winmail.dat`, Apple Archive (`.aar`), Apple
  Encrypted Archive (`.aea`), Xcode's `.xip`, XAR (`.xar`), tar, cpio, `ar`, single compressed files (`.gz`, `.bz2`,
  `.xz`, `.zst`, `.lzma`, `.lz`, `.br`, …), and classic Mac formats (MacBinary, BinHex, uuencode, AppleSingle). That
  goes for ZIPs as old as PKZIP 1's, and for tars with sparse files, whose empty space stays empty on disk.
- **Split archives too:** `.7z.001`, `.zip.001`, ZIP's `.z01`, and any other archive cut into numbered parts.
- **100% Swift decompression.** No zlib, libarchive, libcompression, unrar, or 7-Zip code: every codec is Swift. That
  covers DEFLATE and Deflate64, bzip2, LZMA, LZMA2, xz and lzip, Zstandard, Brotli, LZ4, LZFSE and LZVN, LZBITMAP,
  LZRAVEN, PPMd, RAR5 and RAR 1.5 to 4.x (with RAR's audio and filters), StuffIt's methods (Arsenic, method 13,
  StuffIt X's Cyanide, Iron, Darkhorse and Brimstone, and the older ones), LHA's methods, cabinets' LZX and Quantum, LZW,
  and the filters. Encryption and checksums are Swift too: AES, ZipCrypto, RAR's and StuffIt's older ciphers, SHA-1,
  SHA-2, HMAC, PBKDF2, P-256 and CRCs. A few one-line C headers expose single ARM instructions Swift can't name (NEON
  table lookups, CRC32, AES rounds); everything around them is Swift.
- **Built for speed:** archives are decoded on every core, in many formats even a single large file, written to disk in parallel,
  and checked as they stream.
- **Looks before it expands:** an inspector shows what's inside an archive, previews files with Quick Look, and extracts just
  what you choose.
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
outline and search. Select files or folders to extract only those, drag them into the Finder, or press Space to look at a file
with Quick Look. Only what you ask for is extracted. The toolbar can be rearranged and can show icons, text, or both (View →
Customize Toolbar…). Finder's context menu has both, Expand with Unwrap and Inspect with Unwrap.

Settings:

- **General:** whether opening an archive expands or inspects it; reveal expanded items in the Finder; keep or drop the
  archive's quarantine, and its dates; whether scrolling zooms or moves the inspector's map.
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

Measured on a Mac Studio (M3 Ultra, 24 performance and 8 efficiency cores, internal SSD), macOS 27.3.1, with Unwrap 1.7.
Each tool extracted the same archive into a new, empty folder. `unwrap` expanded it beside the archive, as the app does.
Times are wall-clock seconds for the whole process, including opening the archive: the mean of 4 to 20 runs of `unwrap` and
2 to 20 of the others, fewer where one takes seconds (Xcode: 3 of `unwrap`, 1 of the others), half of them in the opposite order,
with every archive already in memory when its tool started. `unwrap` uses every core, and so do the tools that can. Each ran with
its default settings, but for macOS's `tar`: by default it compresses files again that were stored compressed, which takes it
up to a second longer, so it ran with `--nopreserveHFSCompression`.

### Xcode

Xcode 27.3's release-candidate archives: 167,526 items in the `.xip` (9.6 GB written) and 167,552 in the `.aea`
(10.4 GB).

| Archive | Unwrap (app) | Archive Utility¹ | `unwrap` | Apple's tool |
|---|---:|---:|---:|---:|
| `Xcode_27.3_Release_Candidate.xip` (2.1 GB) | **11.0 s** | 53.8 s | **10.3 s** | `xip --expand` 50.5 s (4.9×) |
| `Xcode_27.3_Release_Candidate.aea` (2.2 GB) | **8.0 s** | 72.2 s | **7.0 s** | `aa extract` 42.5 s (6.1×) |

The app's times are the faster of two, from the launch until it quits, by `open -W` with every setting at its default.
That includes the second it waits before quitting. Unwrap logs the expansion alone: 9.2 s for the `.xip` and 6.6 s for the
`.aea`. ¹ Measured the same way on macOS 27.2.1, with Unwrap 1.2.

Two other tools are fast by doing less. `unxip` takes 22.2 s for the `.xip`, without checking it or setting the files' dates. `xaea`
expands the `.aea` without dates, attributes, or the quarantine, in three times the memory: 5.9 to 6.6 s in four runs in turn with
`unwrap`'s 6.4 to 7.0. Without the quarantine, `unwrap --no-quarantine` takes 5.5 to 5.8.

### The app, format by format

Unwrap 1.7's own time for each expansion, as the app logs it (the expansion alone, without the launch), the fastest
of three or more. Unlike the tools' tables, each archive was read from the disk, not from memory.

The same macOS SDK as the next section (6,649 files, folders and links, 91 MB uncompressed), in every format the
app reads:

| Format | Archive | App |
|---|---:|---:|
| ZIP (`ditto -c -k`) | 19.4 MB | 0.17 s |
| ZIP (Info-ZIP `zip -r -y`) | 19.4 MB | 0.16 s |
| 7z (LZMA2) | 8.8 MB | 0.23 s |
| Apple Archive (LZFSE) | 14.4 MB | 0.16 s |
| cpio.gz (`.cpgz`) | 14.9 MB | 0.17 s |
| tar | 101.7 MB | 0.16 s |
| tar.gz | 15.3 MB | 0.16 s |
| tar.bz2 | 11.5 MB | 0.18 s |
| tar.xz | 9.1 MB | 0.20 s |
| tar.lzma | 8.9 MB | 0.24 s |
| tar.zst | 9.1 MB | 0.18 s |
| tar.lz4 | 17.7 MB | 0.16 s |
| tar.lzfse | 14.5 MB | 0.17 s |
| tar.Z (LZW) | 27.3 MB | 0.21 s |
| tar.br (Brotli) | 9.8 MB | 0.18 s |
| tar.lz (lzip) | 8.9 MB | 0.25 s |
| XAR (gzip) | 17.9 MB | 0.17 s |

And larger or harder archives:

| Archive | Written | App |
|---|---:|---:|
| 7z, one file (54 MB) | 4.8 GB | 0.73 s |
| 7z, one file, 7-Zip's default settings (666 MB) | 2.1 GB | 1.47 s |
| RAR5 solid, RAR 7's algorithm (189 MB) | 1.8 GB | 0.90 s |
| RAR5, 7 volumes, 6,714 files (640 MB) | 2.66 GB | 0.73 s |
| RAR 4, 29,210 files and folders (266 MB) | 945 MB | 1.24 s |
| RAR 4, PPMd, 3,922 files and folders (101 MB) | 156 MB | 0.16 s |
| RAR 4, 13 large files (636 MB) | 6.86 GB | 2.68 s |
| 7z, 4,040 small files, solid (1.2 MB) | 8.2 MB | 0.09 s |
| 7z, PPMd (1.4 MB) | 4.6 MB | 0.22 s |

Small archives (a few MB, any ZIP or 7z method, MacBinary, BinHex, uuencode, AppleSingle) take 2–40 ms.

### One tree, every format

A macOS SDK: 6,649 files, folders and links, 91 MB uncompressed.

| Format | Archive | `unwrap` | Usual tool | Fastest other | Faster |
|---|---:|---:|---|---|---:|
| ZIP | 19.4 MB | **0.21 s** | `ditto -x -k` 1.71 s; `unzip` 1.10 s | `ripunzip`¹ 0.50 s | 2.4–8.0× |
| 7z (LZMA2) | 8.8 MB | **0.25 s** | `7zz x` 0.83 s |  | 3.3× |
| 7z (Zstandard) | 13.9 MB | **0.20 s** | `7zz-zstd x` 0.63 s |  | 3.1× |
| 7z (Brotli) | 13.8 MB | **0.20 s** | `7zz-zstd x` 0.62 s |  | 3.1× |
| 7z (LZ4) | 17.9 MB | **0.20 s** | `7zz-zstd x` 0.61 s |  | 3.1× |
| 7z in 2 parts (`.001`) | 8.8 MB | **0.24 s** | `7zz x` 0.78 s; `unar` 1.16 s |  | 3.3–4.9× |
| ZIP in 4 parts (`.001`) | 19.4 MB | **0.19 s** | `7zz x` 0.83 s; `unar` 1.04 s |  | 4.5–5.6× |
| ZIP in 4 parts (`.z01`) | 19.4 MB | **0.19 s** | `7zz x` 0.80 s |  | 4.3× |
| Apple Archive (LZFSE) | 14.4 MB | **0.21 s** | `aa extract` 1.08 s |  | 5.1× |
| XAR (gzip) | 17.9 MB | **0.23 s** | `xar -xf` 1.44 s | `7zz x` 0.89 s | 3.8–6.2× |
| tar.gz | 15.3 MB | **0.22 s** | `tar -xf` 0.66 s | `pigz \| gtar` 0.55 s | 2.5–3.0× |
| tar.bz2 | 11.5 MB | **0.23 s** | `tar -xf` 1.61 s | `lbzip2 \| gtar` 0.57 s | 2.5–7.0× |
| tar.xz | 9.1 MB | **0.26 s** | `tar -xf` 0.97 s | `gtar -xf` 0.55 s | 2.1–3.7× |
| tar.zst | 9.1 MB | **0.24 s** | `tar -xf` 0.66 s | `gtar -xf` 0.55 s | 2.3–2.8× |
| tar.br (Brotli) | 9.8 MB | **0.22 s** | `brotli \| gtar` 0.61 s |  | 2.7× |
| tar.lz (lzip) | 8.9 MB | **0.27 s** | `plzip \| gtar` 0.67 s | `xz \| gtar` 0.64 s | 2.4–2.5× |

¹ It writes symbolic links as files.

### Large archives

| Archive | Written | `unwrap` | `7zz x` | `unrar x` | `unar` |
|---|---:|---:|---:|---:|---:|
| 7z, one file (54 MB) | 4.8 GB | **0.73 s** | 1.12 s |  |  |
| 7z, one file, 7-Zip's default settings (666 MB) | 2.1 GB | **0.85 s** | 1.16 s |  |  |
| RAR5 solid, RAR 7's algorithm (189 MB) | 1.8 GB | **0.92 s** |  | 1.21 s | 3.82 s |
| RAR5, 7 volumes, 6,714 files (640 MB) | 2.66 GB | **0.43 s**¹ |  | 7.82 s | 11.9 s |
| RAR 4, 29,210 files and folders (266 MB) | 945 MB | **1.41 s** | 5.40 s² | 6.30 s | 9.06 s |
| RAR 4, 3,720 files and folders (99 MB) | 298 MB | **0.12 s** | 1.18 s² | 1.42 s | 2.06 s |
| RAR 4, PPMd, 3,922 files and folders (101 MB) | 156 MB | **0.11 s** | 1.82 s² | 2.26 s | 2.63 s |
| RAR 4, 13 large files (636 MB) | 6.86 GB | **2.65 s** | 7.66 s² | 7.65 s | 12.4 s |

¹ The volumes are read in parallel; slower when they aren't in memory yet. ² 7-Zip built with its RAR codecs; Homebrew's
`7zz` has none.

Most of what any of these tools writes is still in memory when it exits; the disk catches up afterwards.

### One compressed file

The Silesia corpus as one file of 212 MB, and 2.1 GB of Xcode's platforms by `xz -9`, against each format's own tool and the fastest others.

| Format | `unwrap` | Others |
|---|---:|---|
| `.gz` | **0.066 s** | `rapidgzip` 0.090 s; `libdeflate-gunzip` 0.19 s; `gzip` 0.22 s; `pigz` 0.25 s |
| `.bz2` | **0.060 s** | `lbzip2` 0.14 s; `7zz` 1.67 s; `bzip2` 3.39 s |
| `.xz` | **0.19 s** | `7zz` 0.23 s; `xz` 0.38 s |
| `.xz` (`xz -9`, 665 MB) | **1.34 s** | `7zz` 1.57 s; `xz` 2.68 s |
| `.zst` | **0.14 s** | `zstd` 0.16 s |
| `.zst`, by `pzstd` | **0.042 s** | `pzstd` 0.048 s; `zstd` 0.15 s |
| `.lz4` | 0.047 s | `lz4` 0.050 s |
| `.br` | **0.27 s** | `brotli` 0.33 s |
| `.lz` | **0.15 s** | `plzip` 0.36 s; `xz` 1.64 s |

### Packages, cabinets, LHA, and others

| Archive | `unwrap` | Usual tool | Others |
|---|---:|---:|---|
| `.deb`, golang-1.22-src (19.7 MB) | **0.35 s** | `dpkg-deb -R` 1.00 s | |
| `.deb`, linux-headers-6.8 (13.6 MB) | **0.53 s** | `dpkg-deb -R` 1.42 s | |
| `.rpm`, git-core 2.44 (4.7 MB) | **0.022 s** | `rpm2cpio \| bsdcpio` 0.15 s | `bsdtar` 0.039 s |
| `.pkg`, 63 files and folders (1.3 MB) | **0.010 s** | `pkgutil --expand-full` 0.024 s | |
| `.pkg`, three packages in one (1.3 MB) | **0.013 s** | `pkgutil --expand-full` 0.037 s | |
| `.cab`, LZX, 4 files (33.8 MB, 89 MB written) | **0.12 s** | `cabextract` 0.31 s | `7zz` 0.20 s, `bsdtar` 0.35 s, `unar` 0.44 s |
| `.cab`, MSZIP, 4 files (31.4 MB, 89 MB written) | **0.086 s** | `cabextract` 0.26 s | `unar` 0.12 s, `bsdtar` 0.12 s, `7zz` 0.27 s |
| `.cab`, 10,000 small files (4.5 MB) | **0.22 s** | `cabextract` 0.94 s | `7zz` 0.71 s, `bsdtar` 0.78 s, `unar` 0.86 s |
| `.cab`, LZX, a DirectX library (3.3 MB) | **0.013 s** | `cabextract` 0.023 s | `bsdtar` 0.014 s, `unar` 0.017 s, `7zz` 0.026 s |
| `.lzh`, `-lh5-` (30.8 MB, 88 MB written) | **0.075 s** | `lha` 1.13 s | `bsdtar` 0.39 s, `7zz` 0.46 s, `unar` 0.65 s |
| `.lzh`, `-lh5-`, 2,000 small files (3.6 MB) | **0.056 s** | `lha` 0.36 s | `bsdtar` 0.22 s, `7zz` 0.22 s, `unar` 0.31 s |
| tar with sparse files (21.0 MB, 20 MB of data in 95 MB) | **0.070 s** | `tar -xf` 0.10 s | `gtar` 0.20 s |
| `winmail.dat`, 1 attachment (52.4 MB) | **0.016 s** | `tnef` 0.045 s | |
| `winmail.dat`, 2,000 attachments (1.3 MB) | **0.040 s** | `tnef` 0.12 s | |
| Compact Pro (201 KB) | **0.006 s** | `unar` 0.012 s | |
| ZIP, Implode (9.5 MB) | **0.044 s** | `unzip` 0.13 s | `7zz` 0.12 s, `unar` 0.14 s |
| ZIP, Shrink (10.6 MB) | **0.029 s** | `unzip` 0.20 s | `7zz` 0.14 s |

For an archive of a few megabytes, starting the program is most of the time; that's where `bsdtar` is level. Archives of a
few kilobytes take `unwrap` 4–6 ms, nearly all of it starting, and small C tools such as `tnef` and `unzip` 2–5 ms. The
sparse files' empty space stays empty on disk: `tar` and `gtar` fill most of it in, and `7zz`, which is
faster (0.055 s), all of it.

### StuffIt

StuffIt archives are small, so these times are mostly starting up and writing; `unar` is the usual tool.

| Archive | Written | `unwrap` | `unar` |
|---|---:|---:|---:|
| StuffIt X, 20 files (6.8 MB) | 10.8 MB | **0.32 s** | 1.02 s |
| StuffIt X, 56 files and folders (861 KB) | 2.6 MB | **0.082 s** | 0.13 s |
| StuffIt 5, 12 files and folders (543 KB) | 1.3 MB | **0.013 s** | 0.060 s |
| StuffIt 1.5–4.5, 19 files and folders (491 KB) | 1.5 MB | **0.008 s** | 0.022 s |

`7zz` ran with `-snld20`, without which 7-Zip refuses the SDK's relative symbolic links. The XAR is the SDK packed by
`xar -cf` (its default, gzip). Tool versions: 7-Zip 26.07 (26.06 for RAR), 7-Zip-zstd 26.05, UnRAR 7.30 beta 2, unar 1.10.7,
bsdtar 3.5.3 for the tars and libarchive 3.8.12's for the rest, cabextract 1.12, lhasa 0.6.0, tnef 1.5.0, GNU tar 1.35, dpkg
1.23.12, rpm 6.1.1, ripunzip 2.0.4, unxip 3.3, xaea 0.3.2, rapidgzip 0.17.0, libdeflate 1.27, pigz 2.8, lbzip2 2.5, plzip 1.13,
zstd 1.6.0, brotli 1.2.1, xz 5.8.5, and macOS 27.3.1's own `tar`, `ditto`, `unzip`, `gzip`, `aa`, `xar`, `pkgutil`, and `xip`.
