# Aurono Atlas: releases

This repository holds the downloads for [Aurono Atlas](https://auronolabs.com): one release bundle per version, its checksum and its release notes. There is no source code here.

> **Aurono Atlas is in beta.** Each release is published as a pre-release. Expect rough edges, and please send what you find to [eppo@auronolabs.com](mailto:eppo@auronolabs.com).

## What Atlas is

Aurono Atlas gives you one overview of your full crypto portfolio: what is on your exchanges and what is in your own wallets, in euros, day by day. Atlas only reads. Your coins stay where they are. Atlas runs on your own machine. There is no Aurono account and no cloud: your trades, balances and API keys never leave your computer.

What it answers:

- **Am I playing with house money?** One number on Home: what your portfolio is worth against what you put in. Each coin shows whether you've already taken out more than you paid, are in profit, at break even or at a loss.
- **How did I get here?** A chart of your portfolio's value over time, next to what you deposited and next to simply holding Bitcoin. Each coin has its own page with its price, your cost, how much you held and the days you bought or sold.
- **What did I do against the market?** Home shows, by month or by week, whether you bought or sold on balance while the market rose or fell, and how your deposits compared with your own target.
- **What do I tell the tax office?** A Dutch Box 3 overview: your holdings on 1 January, deposits, withdrawals and rewards received in the year, with a CSV for your accountant. This report is in concept while the Dutch wealth tax is being redefined; check it with your tax advisor.

Atlas is honest about what it doesn't know. Losses show as losses, a sync that partly failed says so, and a trade it can't place is listed for you to sort out instead of being guessed.

### Where your data comes from

| Source | How |
|---|---|
| Bitvavo | API key (read only) for your full history and live balances, or a CSV export |
| Kraken | API key (read only) for your full history and live balances, or a CSV export |
| KuCoin | CSV export |
| Your own Bitcoin, Ethereum and Solana wallets | Public address only, never a private key or seed phrase |

Atlas only connects to the exchanges you add, to public price services (Bitvavo, Kraken, CoinGecko) and, for wallets, to public blockchain services (mempool.space, a public Ethereum node and Solana's public endpoint). It doesn't send your data anywhere.

### Three tiers

| Tier | For |
|---|---|
| **Atlas Light** | Your exchanges |
| **Atlas Complete** | Your exchanges and your own wallets |
| **Atlas Household** | All of that, plus trades and transfers you make for other people, kept apart from your own |

Without a license Atlas runs as Light. Beta testers start on Light and move up one tier at a time.

## Install

You need a Mac with Apple silicon (M1 or newer) and macOS 13 or later. Nothing else: Atlas brings its own Python, and the install doesn't need Homebrew, Node or an internet connection.

1. Open the [latest release](https://github.com/Aurono-Labs/aurono-atlas-releases/releases) and download both files:
   - `aurono-atlas-<version>-darwin-arm64.tar.gz`, the release bundle
   - `aurono-atlas-<version>-darwin-arm64.tar.gz.sha256`, its checksum
2. Open Terminal in the folder you downloaded them to (usually `cd ~/Downloads`) and check the download:
   ```bash
   shasum -a 256 -c aurono-atlas-<version>-darwin-arm64.tar.gz.sha256
   ```
   It should say `OK`. If it doesn't, download again and don't install.
3. Unpack it and run the installer:
   ```bash
   tar -xzf aurono-atlas-<version>-darwin-arm64.tar.gz
   cd aurono-atlas-<version>-darwin-arm64
   ./install-mac.sh
   ```
4. Atlas opens in your browser at http://127.0.0.1:8421. Connect an exchange with a read-only API key, or import a CSV export, to load your history.

Replace `<version>` with the version you downloaded, for example `0.1.6-beta`. No `sudo` and no administrator password are needed.

**Where things go.** Atlas installs into `~/.aurono-atlas/`, with your data in `~/.aurono-atlas/data/`. API keys go into your Mac's Keychain, never into a file. Atlas starts by itself when you log in, and comes back on its own if it stops unexpectedly.

### Updating

Download the newer release and run its `install-mac.sh` the same way. Your data, API keys and license stay. If the new version doesn't start, the installer puts the previous one back and tells you so.

Atlas doesn't check for updates itself. To hear about new releases, choose **Watch → Custom → Releases** at the top of this page.

### Stop, start or remove

| To | Run |
|---|---|
| Stop Atlas (it starts again at your next login) | `launchctl bootout gui/$(id -u)/com.auronolabs.atlas` |
| Start it again | `launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.auronolabs.atlas.plist` |
| Remove Atlas | `~/.aurono-atlas/code/uninstall-mac.sh` |

Removing Atlas keeps your data folder and your Keychain entries, so a later install picks up where you left off. The uninstaller tells you where they are if you want to delete them too.

## What's in a release

| File | Purpose |
|---|---|
| `aurono-atlas-X.Y.Z-darwin-arm64.tar.gz` | The release bundle for a Mac with Apple silicon: the app, its own Python and the install script. |
| `aurono-atlas-X.Y.Z-darwin-arm64.tar.gz.sha256` | SHA-256 checksum of the bundle. Check it with `shasum -a 256 -c` before installing. |

> **About the "Source code" downloads.** GitHub adds "Source code (zip)" and "Source code (tar.gz)" to every release. Here they only contain this README. Use the `aurono-atlas-*.tar.gz` file to install.

Atlas's source code is kept in a separate, private repository. This one only holds the release files and their notes.
