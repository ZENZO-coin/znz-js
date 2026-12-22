![znz-js JavaScript SDK](assets/zenzo-wallet-desktop-app-banner.png)

# znz-js: The ZENZO JavaScript SDK for ZNZ Transactions

A pure Node.js library for ZNZ transactions, on-chain scripts, contracts and signature verification. The downloads below are the companion ZENZO desktop wallet.

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


## What this repository does
znz-js (ZNZ.js) is the ZENZO SDK: a pure Node.js library for the ZNZ coin. It builds transactions, creates on-chain scripts and contracts, and signs and verifies data, all without a full node, an RPC connection or extra cryptography packages. The library exposes two main objects. ZNZ.wallet generates a wallet and derives a public key from a private key, with the `generateWallet` and `pubFromPriv` functions. ZNZ.signer signs data and verifies a signature, with the `sign` and `verify` functions. The wallet scripts module builds transactions and the scripts behind them, and small helpers handle variable-length integers and the other utilities a transaction needs. The code is plain JavaScript arranged in a few short files, so it is easy to read and to audit. The library began as the internal wallet system of the ZENZO Electron lightwallet, and it is now published for any developer who wants ZNZ handling inside a Node.js tool. The project is released under the MIT license. The library keeps every dependency inside the repository: no native add-ons, no RPC client and no external cryptography package. That makes it small enough to read in one sitting and easy to run in a test suite, a script or a server process. The wallet module covers key generation and public key derivation, the signer module covers message signing and verification, and the transaction scripts cover the structure of a ZNZ transfer. Together they give an application the pieces of a wallet without the weight of a full node.

## Who uses it
JavaScript and Node.js developers use znz-js when an app needs to create an address, assemble a transaction or check a signature without running a node. That covers a shop backend that watches payments, a bot that builds transfers, a game tool that handles keys offline, and a test suite that checks signatures without the network. Exchanges and service desks use libraries like this to verify that a signed message came from the right key. ZENZO Forge sits in the same ecosystem and connects crafting and transfers to the wallet; the <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-forge-guide.md">ZENZO Forge guide</a> shows the app side. For a general tour of the wallet the library supports, read the <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-core-wallet-explained.md">ZENZO Core wallet explainer</a>. Builders who are new to the coin can start with the <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/what-is-zenzo.md">guide to what ZENZO is</a>. The repository suits three kinds of work: a backend that needs to recognise its own addresses and check incoming signatures, a tool that assembles transactions offline before a wallet broadcasts them, and a test harness that proves a signature verifies without touching the network. The library also serves as a readable reference for how a ZNZ transaction is put together.

## Setup
1. Install a current Node.js release on your computer.
2. Get the repository onto your machine and open a terminal in its folder.
3. Require the library from your script and reach the modules through the main export.
4. Create a wallet in a test environment first with `ZNZ.wallet.generateWallet`.
5. Derive a public key from a private key with `ZNZ.wallet.pubFromPriv`.
6. Sign data with `ZNZ.signer.sign` and check it with `ZNZ.signer.verify`.

Run the tests in `tests.js` with Node.js before you change the library. Keep private keys in the wallet or a secure store, never in a repository or a log line. The library never needs recovery words typed into a service. If you change the library, run the tests again and check that the wallet, transaction and signer modules still agree on the same data.

## Contents
| Path | Purpose |
| --- | --- |
| `index.js` | Library entry point that exposes the modules |
| `scripts/wallet.js` | Wallet generation and public key derivation |
| `scripts/bitTrx.js` | Transaction building and serialisation |
| `scripts/sign.js` | Signing and signature verification |
| `scripts/util.js` | Shared helpers for buffers, hashing and encoding |
| `scripts/varuint.js` | Variable-length integer encoding for transactions |
| `tests.js` | Tests for the wallet, transaction and signer modules |

## Documentation and license
The repository code is the reference for each module, and the <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-sdk-developer-guide.md">ZENZO SDK developer guide</a> walks through the library in plain words. Coins settle on the ZENZO network through the <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-core-wallet-explained.md">ZENZO Core wallet</a>, whose <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current release</a> carries the network connection and the signing tools for everyday use. The ZENZO SDK is released under the MIT license; the repository license file holds the full text. Each module is short and commented, so the source itself is the best reference for exact behaviour, and the tests show the expected inputs and outputs. A minimal integration needs one script file that requires the library, generates or loads a key pair, builds a transaction and checks the signature before broadcast. The rest of the project is listed on the [ZENZO profile](https://github.com/ZENZO-coin/ZENZO-coin) and the [ZENZO Core Wallet README](https://github.com/ZENZO-coin/ZENZO-Core-Wallet).
