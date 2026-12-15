# Woodcoin Core

Woodcoin Core is a Bitcoin Core–based full node and wallet for the Woodcoin (LOG) network. This repository is the integration and staging tree for that client. The port includes SegWit support.

The port uses Woodcoin's double Skein proof of work, the `prime256v1` ECDSA curve, and the harmonic block reward schedule that gives Woodcoin its logarithmic supply growth.

## Build and contribute

This branch's build notes target OpenSSL 1.1. For OpenSSL 1.0.x, see [woodcore-openssl-1.0](https://github.com/funkshelper/woodcore-openssl-1.0).

- [Build on Unix](doc/build-unix.md)
- [Build on macOS](doc/build-osx.md)
- [Build for Windows](doc/build-windows.md)
- [Contributing](CONTRIBUTING.md) and [developer notes](doc/developer-notes.md)

## Project resources

- [Woodcoin.info](https://woodcoin.info/), the Woodcoin (LOG) resource hub
- [Twigchain](https://twigchain.com/), a Woodcoin block explorer
- [Woodcoin whitepaper on viXra](https://vixra.org/abs/1602.0033)
- [Original BitcoinTalk announcement and discussion](https://bitcointalk.org/index.php?topic=831003.0)

## Elsewhere in the project

- [Woodcoin](https://github.com/funkshelper/woodcoin) contains the long-running full node and Qt wallet.
- [woodcoin-dot-org](https://github.com/funkshelper/woodcoin-dot-org) contains earlier project website files.
- [Woodcoin.org](https://woodcoin.org/) is the project website.
- [Woodcoin-minimal](https://github.com/funkshelper/woodcoin-minimal) and [Fo-Realz-Woodcoin](https://github.com/funkshelper/fo-realz-woodcoin) are other client repositories.

Dedicated to Sipa, Nullc, and Coblee, with thanks to the Bitcoin Core developers.
