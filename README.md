# Nitrux Update Tool System OTA Build | [![License](https://img.shields.io/badge/License-BSD_3--Clause-blue.svg)](https://opensource.org/licenses/BSD-3-Clause)

<p align="center">
  <img width="128" height="128" src="https://raw.githubusercontent.com/Nitrux/luv-icon-theme/master/Luv/apps/64/nx-software-updater.svg">
</p>

Nitrux Update Tool System OTA Build is a utility that creates OTA archives (SquashFS archives) for the [Nitrux Update Tool System](https://github.com/Nitrux/nuts-cpp) using package lists and package database archives generated during the build process of the Nitrux ISO files.

> [!WARNING]
> We intended the Nitrux Update Tool System to work exclusively in Nitrux OS; using the archives this utility creates in other distributions will break them or render them unusable. Please do not open issues regarding this use case; they will be closed.

### Runtime Requirements

```
apt
squashfs
zstd
```

# Installation

To install we recommend using `pipx`.

## Single-user

```
pipx install git+https://github.com/Nitrux/ota-tooling.git
```

> [!WARNING]
> pipx will install `ota-tooling` to `$HOME/.local/bin`, run `pipx ensurepath` to add this directory to `$PATH`.


## System-wide

```
sudo pipx install --global git+https://github.com/Nitrux/ota-tooling.git
```

# Uninstallation

To uninstall, do the following.

## Single-user

```
pipx uninstall ota-tooling
```


## System-wide

```
sudo pipx uninstall --global ota-tooling
```

# Usage

See [OTA targets](docs/ota-targets.md) for package selection and architecture-specific signed metadata.

### Commands:

**Compare**: `ota-build compare`
- Compares two package lists and write the result lists.

**Download**: `ota-build download`
- Download packages from a list.

**Create**: `ota-build create`
- Create an OTA-style SquashFS archive.
  -  `create` writes the SquashFS archive plus `.contents` and `.sha256sum` files next to it.

### Options:

```sh
--output-dir:
    where compare/download outputs are written.
--var-db-old / --var-db-new:
    use tarballs for better package transition detection.
```

# Licensing

The license for this repository and its contents is **BSD-3-Clause**.

# Issues

If you find problems with the contents of this repository, please create an issue and use the **🐞 Bug report** template.

## Submitting a bug report

Before submitting a bug, you should look at the [existing bug reports](https://github.com/Nitrux/ota-tooling/issues) to verify that no one has reported the bug already.

©2026 Nitrux Latinoamericana S.C.
