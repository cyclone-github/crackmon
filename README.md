[![Readme Card](https://github-readme-stats-fast.vercel.app/api/pin/?username=cyclone-github&repo=crackmon&theme=gruvbox)](https://github.com/cyclone-github/crackmon/)

[![GitHub issues](https://img.shields.io/github/issues/cyclone-github/crackmon.svg)](https://github.com/cyclone-github/crackmon/issues)
[![License](https://img.shields.io/github/license/cyclone-github/crackmon.svg)](LICENSE)
[![GitHub release](https://img.shields.io/github/release/cyclone-github/crackmon.svg)](https://github.com/cyclone-github/crackmon/releases)
[![Go Reference](https://pkg.go.dev/badge/github.com/cyclone-github/crackmon.svg)](https://pkg.go.dev/github.com/cyclone-github/crackmon)
[![CI](https://github.com/cyclone-github/crackmon/actions/workflows/deps-ci.yml/badge.svg?branch=main)](https://github.com/cyclone-github/crackmon/actions/workflows/deps-ci.yml)

# crackmon - Cyclone's Crack Monitor

Hashcat and mdxfind wrapper tool written in Go to automatically stop the current attack if the cumulative average crack rate drops below a user-defined threshold.

Crackmon monitors the output of hashcat or mdxfind and evaluates the average number of recovered hashes per minute after a configurable minimum runtime.

Developed on Debian 13 Linux and tested on Debian 12/13 and Windows 11 Terminal.

Crackmon v0.3.0 added beta support for mdxfind.

## Installation

Crackmon can be downloaded as a ready-to-use executable or compiled from source code using Go.

### Option 1: Download the latest release (recommended for most users)

Download: https://github.com/cyclone-github/crackmon/releases/latest

### Option 2: Install the latest stable release using Go

If you have Go installed, the following command will automatically download, compile and install the latest stable release of crackmon.

```bash
go install -trimpath -ldflags="-s -w" github.com/cyclone-github/crackmon@latest
```

### Option 3: Install the latest development version using Go

If you want the newest features and improvements before they are officially released, use the following command to download, compile and install crackmon directly from the repository's main branch.

```bash
go install -trimpath -ldflags="-s -w" github.com/cyclone-github/crackmon@main
```

### Features:

- Hashcat and mdxfind wrapper
- Automatic crack rate monitoring
- Configurable minimum attack runtime
- Configurable cumulative average cracks-per-minute threshold
- Automatic termination of low-performing attacks
- Automatic detection of hashcat or mdxfind
- Debug output for troubleshooting
- Linux and Windows support

### Usage Examples:

Default settings: minimum runtime of 1 minute and a cumulative average threshold of 1 crack per minute.

| Usage | Command Line |
|---|---|
| Run hashcat with default settings | `./crackmon ./hashcat {hashcat args}` |
| Run mdxfind with default settings | `./crackmon ./mdxfind {mdxfind args}` |
| Run hashcat with a minimum runtime of 5 minutes and a threshold of 100 cracks per minute | `./crackmon -t 5 -c 100 ./hashcat {hashcat args}` |
| Run mdxfind with a minimum runtime of 5 minutes and a threshold of 100 cracks per minute | `./crackmon -t 5 -c 100 ./mdxfind {mdxfind args}` |
| Enable debug output | `./crackmon -debug ./hashcat {hashcat args}` |
| Display version information | `./crackmon -version` |
| Display help menu | `./crackmon -help` |

Crackmon flags must be specified before the hashcat or mdxfind executable. All subsequent arguments are passed to the selected program.

Hashcat commands must include an output file using `-o`, such as `-o founds.txt`.

### Supported Options:

| Flag | Description |
|---|---|
| -t | Minimum runtime in minutes (default: 1; range: 1-100000) |
| -c | Cumulative average cracks-per-minute threshold (default: 1; range: 1-100000) |
| -debug | Enable debug output |
| -help | Displays help menu |
| -version | Displays version information |

### Supported Hashcat Attack Modes:

| Mode | Description | Support |
|---|---|---|
| -a 0 | Straight | Supported |
| -a 1 | Combination | Supported |
| -a 3 | Mask | Partial |
| -a 6 | Hybrid wordlist + mask | Partial |
| -a 7 | Hybrid mask + wordlist | Partial |
| -a 9 | Association | Supported |

### Unsupported Hashcat Flags:

| Flag | Description |
|---|---|
| -i / --increment | Incremental mask attacks |
| --status-json | JSON-formatted status output |

### Notes:

- Crackmon is designed primarily for hashcat attack modes `-a 0`, `-a 1` and `-a 9`.
- Attack modes `-a 3`, `-a 6` and `-a 7` are partially supported.
- Hashcat mask files and incremental attacks are not currently supported due to how hashcat handles sessions when running incremental attacks or mask files.
- Crackmon automatically adds `--status` and `--advice-disable` to hashcat commands if they are not already specified.
- The `--status-json` flag is automatically removed since crackmon parses hashcat's standard status output.
- Crackmon v0.3.0 added beta support for mdxfind.
- The crack rate threshold is based on the cumulative average number of cracks per minute, not the instantaneous hash rate.

### Troubleshooting:

For troubleshooting, run crackmon with the `-debug` flag:

```bash
./crackmon -debug ./hashcat {hashcat args}
```

Debug output includes:

- Executed command
- Minimum runtime
- Crack rate threshold
- Detected operating system
- Detected runner
- Attack status
- Stdout status
- Recovered hashes
- Cumulative average crack rate

### Compile from source:

If you want the latest features and improvements, you can compile crackmon directly from source code.

Requirements:

- Git
- Go (see [go.mod](go.mod) for the minimum required Go version)

Clone the repository:

```bash
git clone https://github.com/cyclone-github/crackmon.git
cd crackmon
```

Compile the binary:

```bash
go build -trimpath -ldflags="-s -w" .
```

To compile and install the binary to your Go binary directory:

```bash
go install -trimpath -ldflags="-s -w" .
```

Compile from source code how-to:

- https://github.com/cyclone-github/scripts/blob/main/intro_to_go.txt

### Changelog:

- https://github.com/cyclone-github/crackmon/blob/main/CHANGELOG.md

### Related Projects:

- [hashgen](https://github.com/cyclone-github/hashgen) - High-performance hash generator written in Go
- [hashes.com-escrow-tool](https://github.com/cyclone-github/hashes.com-escrow-tool) - Hashes.com API escrow tool
- [spider](https://github.com/cyclone-github/spider) - Web crawler and local wordlist processor
- [pcfg-go](https://github.com/cyclone-github/pcfg-go) - High-performance PCFG password generator and trainer written in pure Go
- [wordlist](https://github.com/cyclone-github/wordlist) - Cyclone's wordlist collection
- [rules](https://github.com/cyclone-github/rules) - Collection of hashcat rulesets

### References:

- Hashcat official website: https://hashcat.net/hashcat/
- Hashcat GitHub: https://github.com/hashcat/hashcat
- MDXfind official website: https://mdxfind.com/
- MDXfind GitHub: https://github.com/Cynosureprime/mdxfind

### Credits:

- Crackmon was written by cyclone in Go.
- Original idea from avgdrop: https://launchpad.net/avgdrop

### License:

GNU General Public License v2.0.

See [LICENSE](LICENSE) for licensing information.

If you found crackmon to be helpful, please consider giving this repository a star!
