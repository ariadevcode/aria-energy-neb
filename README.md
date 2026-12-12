# Aria Energy NEB

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" alt="Aria Energy NEB, the NEB miner of AriaPool" width="100%">
</picture>

**The NEB miner of AriaPool. NVIDIA GPU and x86-64 CPU, Windows 10 and 11.**

[AriaPool NEB](https://pool.ariabrain.com/neb.html) | [Discord](https://discord.gg/Vtfj4hNA8y) | Windows 64-bit | binaries only

Aria Energy NEB mines NEB (nebhash), the proof of work where every attempt is one training step of the chain's
neural networks. It is developed by the AriaPool team. This repository publishes the Windows builds. The Linux and
HiveOS builds are on the [AriaPool NEB page](https://pool.ariabrain.com/neb.html).

## Table of contents
- [Highlights](#highlights)
- [Download](#download)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [AriaPool NEB endpoints](#ariapool-neb-endpoints)
- [Other NEB pools](#other-neb-pools)
- [Main options](#main-options)
- [Dev fee](#dev-fee)
- [Verifying a download](#verifying-a-download)
- [Troubleshooting](#troubleshooting)
- [Support](#support)
- [License](#license)

## Highlights
- **Made for the upgraded NEB network.** Since block 30420 the network needs version 4.1.0 or newer. Version 4.4.0
  has a faster engine for the combined attempts on RTX 30 and RTX 50 series and runs it on every GPU of a rig, in one
  miner. It also fixes a lost block at every start on some GPUs.
- **NEB sky search, off by default.** With `--sky http://sky.neuralenginebyte.org`, the CPU also helps the NEB team look
  through telescope images for stars whose light dips at regular times, at low priority: the speed of the GPUs does not move.
- **Two miners, one download.** `aria-energy-neb-gpu.exe` for NVIDIA GPUs, `aria-energy-neb.exe` for x86-64 CPUs.
- **Checked at every start.** Each engine is checked against the reference when the miner starts, and every share
  found on the GPU is checked again on the CPU before it is sent.
- **Nothing to install.** The programs carry their runtime. The GPU miner only needs the NVIDIA driver.
- **Stays connected.** When the connection to the pool drops or stays silent, the miner opens it again by itself and
  keeps its GPUs ready in the meantime.
- **Encrypted connection.** TLS to the pool with `--tls` or a `stratum+tls://` address.

## Download
| File | Content |
|---|---|
| `aria-energy-neb-v<version>-windows-x86_64.zip` | both miners, `run.bat`, `neb-datasets.bin`, README, LICENSE |
| `SHA256SUMS.txt` | SHA-256 checksum of the archive |

The files are in the [releases](../../releases) of this repository.

## Requirements
- Windows 10 version 1803 or newer, or Windows 11, 64-bit.
- GPU miner: an NVIDIA GeForce card from the RTX 20 series to the RTX 50 series, with the NVIDIA driver 580 or newer.
- CPU miner: any x86-64 processor.
- `neb-datasets.bin` next to the miners. It holds the datasets the main network trains on: use the file of the same
  release.

## Quick start
1. Download the archive and `SHA256SUMS.txt` from the [releases](../../releases), check the archive (see
   [Verifying a download](#verifying-a-download)) and unzip it.
2. Edit `run.bat` (right click, Edit) and put your NEB address (neb1...) in `ADDRESS`.
3. Double-click `run.bat` to mine with the GPUs, or run `run.bat cpu` in a command prompt to mine with the CPU.

Or directly, in a command prompt or PowerShell opened in the folder of the miner:
```
.\aria-energy-neb-gpu.exe -u YOUR_NEB_ADDRESS -w rig1
.\aria-energy-neb.exe -u YOUR_NEB_ADDRESS -w rig1
```
Without `-o`, the miners connect to AriaPool NEB, `neb.ariabrain.com:3370`.

## AriaPool NEB endpoints
Every endpoint leads to the same pool and the same balance.

| Region | Pool | Solo |
|---|---|---|
| Main | `neb.ariabrain.com:3370` | `neb.ariabrain.com:3371` |
| Asia (Hong Kong) | `hk.neb.ariabrain.com:3370` | `hk.neb.ariabrain.com:3371` |
| Asia (Hong Kong), TLS | `stratum+tls://hk.neb.ariabrain.com:443` | `stratum+tls://hk.neb.ariabrain.com:8443` |
| Asia (Singapore) | `sg.neb.ariabrain.com:3370` | `sg.neb.ariabrain.com:3371` |
| Asia (Singapore), TLS | `stratum+tls://sg.neb.ariabrain.com:443` | `stratum+tls://sg.neb.ariabrain.com:8443` |

Live stats, blocks and payments: https://pool.ariabrain.com/neb.html

## Other NEB pools
The GPU miner also works on the NEB pools that use the standard NEB pool protocol. Give the pool with `-o`, your
login there with `-u` (your NEB address, or your account name on that pool, followed by `.worker` if you like) and
`-p` if the pool asks for a password. The miner finds the protocol of the pool by itself, and `--protocol neb-pool`
or `--protocol aria` sets it by hand.

## Main options
GPU miner:
```
-o, --pool <host:port>     pool (default neb.ariabrain.com:3370)
    --tls                  encrypted connection to the pool (same as -o stratum+tls://host:port)
-u, --user <address>       your NEB payout address (neb1...), or address.worker
-p, --pass <password>      password sent to the pool (default x)
-w, --worker <name>        worker name (default: the part after the dot in -u, else the computer name)
    --protocol <p>         auto (default), aria (AriaPool and solo nodes) or neb-pool (other NEB pools)
-d, --devices <list>       GPUs to use, e.g. 0,1 (default: all)
    --dataset <file>       neb-datasets.bin (default: next to the miner)
    --scan-ms <n>          duration of one GPU scan in ms (default 100)
    --stats-file <file>    JSON stats every 10 s
    --no-color             plain output
    --verify               check every GPU kernel against the reference and exit
    --sky <url>            also run the NEB sky search on the CPU, e.g. --sky http://sky.neuralenginebyte.org
    --sky-threads <n>      CPU threads of the sky search (default 1)
    --sky-light            leave out the batches of full-frame images (hundreds of MB to download each)
```
CPU miner:
```
-o, --pool <host:port>     pool (default neb.ariabrain.com:3370)
    --tls                  encrypted connection to the pool
-u, --user <address>       your NEB payout address (neb1...)
-w, --worker <name>        worker name (default: computer name)
-t, --threads <n>          mining threads (default: all)
    --stats-file <file>    JSON stats every 10 s
    --no-color             plain output
    --verify               check the CPU engine against the reference and exit
```
The README of the archive lists every option.

## Dev fee
1 % of mining time: one minute every 100 minutes.

## Verifying a download
In PowerShell, in the folder of the download:
```
Get-FileHash -Algorithm SHA256 .\aria-energy-neb-v<version>-windows-x86_64.zip
```
Or in a command prompt:
```
certutil -hashfile aria-energy-neb-v<version>-windows-x86_64.zip SHA256
```
The result must be the value written in `SHA256SUMS.txt`. A checksum only proves that the file is the one that was
published: download only from the releases of this repository or from the AriaPool NEB page.

## Troubleshooting
- **Antivirus warning.** Some antivirus programs report every miner as unwanted software. Check the checksum of the
  archive before you allow it.
- **No NVIDIA GPU found.** Install the NVIDIA driver 580 or newer.
- **The desktop feels slower while mining.** A GPU that drives your screen also draws the desktop. The miner keeps
  every GPU launch short (about 100 ms) so that Windows never resets the card.
- **Another program needs GPU memory.** On RTX 30, 40 and 50 series the miner uses the free memory of the card for a
  table of exact results and keeps 256 MiB free. Do not run another program on the same GPU, or leave more memory
  free with a line in `run.bat`, before the line of the miner: `set ARIA_NEB_ENERGY_TRIPLE_RESERVE_MB=1024` (MiB to
  keep free) or `set ARIA_NEB_ENERGY_TRIPLE_MB=0` (no table).
- **The miner starts again by itself.** When its GPUs cannot be opened, it starts a new copy of itself in the same
  window, 5 times at most, then stops with exit code 3. Closing the window, Ctrl-C or ending the task in the Task
  Manager stops both.

## Support
- [Aria DevCode Discord](https://discord.gg/Vtfj4hNA8y)
- [AriaPool NEB](https://pool.ariabrain.com/neb.html): live stats, blocks, payments

## License
These miners contain code released under the Apache License 2.0, included in [LICENSE](LICENSE).
