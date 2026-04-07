# DNDC Model — Binary Releases

> Compiled binaries of the **DNDC (DeNitrification-DeComposition) biogeochemistry model**
> with full-featured regional simulation. Source code is maintained privately;
> this repository hosts only the official compiled releases.

## Downloads

Pre-built executables for the latest release are attached to each
[GitHub Release](https://github.com/sativa/DNDC-CLI-releases/releases/latest).

| Platform | Architecture | Archive |
|---|---|---|
| Linux (Ubuntu 22.04 / glibc 2.35+) | x86_64 | `DNDC_Linux_Ubuntu22.tar.gz` |
| Linux (CentOS Stream 9 / glibc 2.34+) | x86_64 | `DNDC_Linux_CentOS_Stream9.zip` |
| macOS (11.0+) | arm64 (Apple Silicon) | `DNDC_macOS_arm64.tar.gz` |
| Windows (10 / 11) | x86_64 | `DNDC_Windows_x64.zip` |

## Quick start

```bash
# Linux
tar -xzf DNDC_Linux_Ubuntu22.tar.gz
cd main.dist
./DNDC --help
```

```bash
# macOS (the first launch will be blocked by Gatekeeper — see "macOS notes" below)
tar -xzf DNDC_macOS_arm64.tar.gz
cd main.dist
./DNDC --help
```

## What's in the archive

```
main.dist/
├── DNDC                  ← main executable
├── dndclib.so            ← native model library
├── dndcconfig/           ← runtime configuration files
│   ├── N_Process.ini
│   └── Sensitivity.ini
├── Library/              ← bundled crop / GIS reference data
└── *.so / *.dist-info/   ← bundled Python runtime + libraries
```

## macOS notes

The macOS binary is **not notarized**. On first launch you will see
*"DNDC cannot be opened because the developer cannot be verified"*.
Workarounds:

```bash
# Option 1: clear quarantine attribute (recommended)
xattr -dr com.apple.quarantine main.dist/

# Option 2: right-click → Open from Finder, then click "Open" in the dialog
```

## License

The DNDC binary distribution is released under an **Academic Use License**:
free for academic research, teaching, and non-commercial scientific evaluation;
commercial use requires a separate written license from the copyright holder.
See [`LICENSE`](./LICENSE) for the full terms.

This release bundles many third-party open-source libraries, each under its
own permissive license (BSD/MIT/Apache/MPL) or LGPL.
See [`NOTICE`](./NOTICE) for the complete attribution list and special
notices for LGPL (GEOS) and GPL-with-GCC-RLE (libgfortran/libquadmath)
components.

## Citation

If you use DNDC in academic work, please cite the associated publication.
Citation information will be added here once the relevant peer-reviewed
paper is published. In the meantime, please reference this release URL
and tag.

## Source code

The model source code is maintained in a **private repository**. This
release-only repository contains compiled artifacts and documentation.

For collaboration, bug reports, or commercial licensing, contact:
**zhangfeng#lzu.edu.cn** *(replace `#` with `@` — obfuscated to deter scrapers)*

## Reporting issues

- **Runtime bugs / crashes**: open an issue at
  https://github.com/sativa/DNDC-CLI-releases/issues
  Please include: platform, archive filename, command line, and full traceback.
- **Security issues**: email **zhangfeng#lzu.edu.cn** (replace `#` with `@`)
  privately — do not file public issues.

## Changelog

See [GitHub Releases](https://github.com/sativa/DNDC-CLI-releases/releases)
for per-version release notes.
