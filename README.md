# Symfony Rust for PIE

This repository lets [PIE](https://github.com/php/pie) install the experimental `symfony_rust` extension. It only contains the package description. The [source code](https://github.com/taciclei/symfony/tree/rust-v0.3.0/rust) is in `taciclei/symfony`, a personal fork that is not a release of the Symfony project.

**The extension does nothing with the official Symfony packages.** An application must also use the Symfony packages of the same version from that fork.

## Requirements

- PHP 8.5, with or without threads, not a debug build
- Linux on x86_64 or arm64 with glibc 2.35 or newer, such as Debian 12 or Ubuntu 22.04
- PIE

There is no archive for Alpine, macOS or Windows.

## Install

1. Install the extension. PIE also enables it in the configuration of PHP:

   ```sh
   pie repository:add vcs https://github.com/taciclei/symfony-rust
   pie install taciclei/symfony-rust:0.3.0
   ```

   PIE asks for your password if it needs more rights. In a script without a terminal, run each `pie` command with `sudo`.

   GitHub allows 60 anonymous API calls per hour for each address, which shared CI machines often exceed. The [test of this repository](.github/workflows/install.yml) shows how to give PIE a token with `COMPOSER_AUTH`.

2. Check that PHP loads it, then restart PHP-FPM or FrankenPHP:

   ```sh
   php --ri symfony_rust
   ```

3. Install the [Symfony packages](https://github.com/taciclei/symfony/blob/rust-v0.3.0/rust/PACKAGE.md#symfony-packages) of the tag `rust-v0.3.0` in the application.

Upgrade the extension and the Symfony packages together.

## Remove

```sh
pie uninstall taciclei/symfony-rust
```

Symfony then uses its PHP code.

## Gains and limits

The [performance report](https://github.com/taciclei/symfony/blob/rust-v0.3.0/rust/PERFORMANCE.md) lists all measurements, including the slower cases. The [release notes](https://github.com/taciclei/symfony/releases/tag/rust-v0.3.0) give the main limits. An error in the extension can stop the PHP process.

The archives of each release are identical to those of `taciclei/symfony`.
