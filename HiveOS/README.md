# Ikeago NeuralBlock RTX 20/30/40/50 beta 0.2.0-beta5.0 POOL ONLY

## What changed in beta 5.0

This build keeps the forward attention improvement from 4.9 and stores intermediate results more compactly in the S6 CUDA kernels. It resets the CUDA stream before uploading model state or bound sums.

If the pool rejects a submitted block and leaves that job spent for 30 seconds without replacement work, the miner reconnects. A stop instruction, a new transfer or a replacement job cancels this timeout. Normal waits for a job use the existing pool behavior. Low RAM mode also drops older model references on mining connections that do not need verification history.

On Linux or WSL2, stop with Ctrl+C or SIGTERM. After mining stops, the last cooperating reader asks Linux to release cached token and mask pages even if a background audit is still finishing. The files stay on disk. A forced stop, another reader or a RAM-backed filesystem can prevent reclamation. Windows may take longer to show the change.

## Automatic training data setup

Direct launches and `./auto` now check the two pinned mainnet files at startup. With no `--data` or with `--data lanes`, the miner looks in the current folder's `lanes`, then `/var/lib/ikeagoneu/lanes`, then `lanes` beside the binary. Complete pairs take priority over partial sets. A fresh install downloads to the current folder's `lanes` or the persistent HiveOS directory under HiveOS. The flight sheet uses the persistent directory explicitly. Any other explicit path selects that directory alone.

Allow 25 GiB free on a Linux filesystem. Install bash, coreutils, curl, zstd and util-linux (flock). Run `./nb-miner-gpu --prepare-lanes` to check or download without mining. Use `NB_OFFLINE_LANES=1` to prevent lane downloads. If verification fails, inspect the reported file or choose a fresh directory. Existing files are never replaced. Self-tests and planning do not fetch training data.

[ikeagoneu-0.2.0_beta5.0.tar.gz](https://github.com/ikeago/neuralblock-pool-miner/releases/download/v0.2.0-beta5.0/ikeagoneu-0.2.0_beta5.0.tar.gz) · [Ikeago-Verify-HiveOS-beta5.0.zip](https://github.com/ikeago/neuralblock-pool-miner/releases/download/v0.2.0-beta5.0/Ikeago-Verify-HiveOS-beta5.0.zip)

Per-device tuning now tests a shortlist for desktop RTX 3070 Ti, 3090, 4070 Ti, 4070 Ti SUPER and 5080 cards. It checks free VRAM and repeats the test before changing settings.

[简体中文](README.zh-CN.md)

## HiveOS test build

**Not yet tested on a physical HiveOS rig.** Rector pool only, mandatory 2% developer fee on active mining time, plus any pool fees. Verify the signature below first. Save the previous flight sheet and start with one idle GPU.

Use Ubuntu 22.04 based HiveOS x86-64, a CUDA 13 capable NVIDIA driver, Python 3.10, Bash, curl, zstd, sha256sum and at least 25 GiB free. First start downloads and verifies the training data. Later starts verify and reuse `/var/lib/ikeagoneu/lanes` across miner updates. A failed check stops startup and leaves existing files untouched.

Choose Custom miner on the flight sheet. The installation URL must point directly over HTTPS to the verified archive named `ikeagoneu-0.2.0_beta5.0.tar.gz`. The verification ZIP and release page cannot be used as installation URLs. Verify the signature separately before trusting a download.

For a private test without a URL, verify the signature first, then extract the archive under `/hive/miners/custom/` on a test rig with no existing `ikeagoneu` directory. Check `sha256sum -c SHA256SUMS` inside the new directory before launch. Leave the installation URL blank if your HiveOS client permits a preinstalled custom miner. If the dashboard requires a URL, use the same verified archive on a trusted HTTPS host. Do not point the flight sheet at the standard Linux package.

| Field | Value |
|---|---|
| Miner name | `ikeagoneu` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` |
| Pool URL | `pool.neuralblockco.fun:7400` |
| Password | Leave blank |
| Extra config for first test | `--lang en --devices 0` |

Use a public NEU payout address only. Worker names allow 1–64 ASCII letters, digits, underscores and hyphens. Remove `--devices 0` to use all cards or select PCI-ordered indices with `--devices 0,2`. Leave CUDA_VISIBLE_DEVICES unset. Supported extras include `--lang en`, `--lang zh-CN`, `--lang auto`, `--low-ram`, `--workers` (1–4), `--batch` (1–32) and `--reserve-mib`. The auto launcher tunes by default unless explicit workers, batch or low-RAM mode are selected.

Hive shows attempts per second as H/s. Recorded and rejected share counters appear only with pool receipts. Shares not kept are separate in logs. Stats expire after 40 seconds. Allow for the first download, verification and tuning before enabling the HiveOS watchdog. Set a generous startup delay. The miner reconnects after pool disconnects and leaves process restarts to HiveOS. Logs go to `/var/log/miner/ikeagoneu/ikeagoneu.log`. Restore the previous flight sheet if the test fails.

The remaining sections cover standalone CLI use. Do not launch another instance while the flight sheet is active.

**Mandatory 2% developer fee based on active mining time.** This unofficial beta automatically runs the fee schedule whenever you mine. Pool fees are separate. Use only a public payout address. Never enter a private key or seed phrase.

Linux x86-64 and WSL2 with a supported NVIDIA RTX GPU (SM 75, 80, 86, 89 or 120), glibc 2.35 or newer and a CUDA 13 capable driver. Mining is restricted to `pool.neuralblockco.fun:7400`.

[简体中文安装和使用指南](README.zh-CN.md) · [All releases](https://github.com/ikeago/neuralblock-pool-miner/releases)

## Language

Beta 4.6 detects Simplified Chinese using the first nonempty value of `LC_ALL`, `LC_MESSAGES` and `LANG`. Chinese (China, Singapore and Hans) selects Simplified Chinese. Other locales default to English. Use `--lang zh-CN`, `--lang en` or `--lang auto` with either executable. If software parses your status lines, use `--lang en`. Diagnostic traces, external driver messages and some low-level errors may remain in English.

```sh
./nb-miner-gpu --lang zh-CN --help
./auto --lang en --plan
```

## Update notices

The miner checks https://pool.neuralblockco.fun/api/miner-version/ikeago after connecting and once per hour. This sends the miner name and version. When the pool advertises worker reporting, the miner also sends your existing public address and worker name, selected GPU models, CUDA-visible VRAM per GPU, Linux-visible system RAM and platform (Linux or WSL2) to the same pool over HTTPS. Memory values are in MiB, with zero for unavailable readings. WSL2 reports guest RAM. The system value may exceed container limits. No private keys, serial numbers or hostnames are requested. The pool can see your public IP.

Set `NB_NO_UPDATE_CHECK=1` before launch to disable both notices and reporting. The mandatory 2% fee remains unchanged. No files are downloaded or installed by the update checker. Missing support or a failed check does not stop mining. Only newer releases trigger a message, once per version per run. Use the fixed GitHub releases page and verify signatures yourself.

## Hardware and memory

Earlier compatibility tests ran on desktop RTX 2060 (6 and 12 GB), 2080 Ti (11 GB and modified 22 GB), 3050 (6 GB), 3090, 4060 Ti (8 GB) and 4090 cards. Seven ran for an hour. The 4090 completed a 30-minute benchmark. Those measurements exclude the public fee and reporting features. This package is NVIDIA only. Laptop GPUs and 4 GB cards remain unverified.

System memory is separate from VRAM. Peak resident memory approached 15 GiB on some test hosts. Leave additional space for the OS and the developer connection. On constrained hosts try the optional auto wrapper with --workers 1 for the allocator defaults and automatic batch sizing.

## Optional low RAM mode

**Experimental and off by default.** Start with one GPU and monitor memory across several model changes. A 16 GiB machine may still run out of memory.

Add `--low-ram` to a single miner process. Start with one GPU and one worker. Add devices in the same process only after checking free memory, swap and audit results through a job change and a developer fee window.

```sh
NB_TRACE_MEMORY=1 ./auto --low-ram --devices 0,1 --workers 1 --data /var/lib/ikeagoneu/lanes --user YOUR_PUBLIC_ADDRESS.rig1
```

Use `--devices 0` for one card or `--devices 0,1,2` for three. The GPU list requires no spaces. Separate processes keep separate working buffers.

The flag enables the existing lean caches and serializes device preparation, model uploads and background reference audits across devices. The developer connection can reuse verified data when identifiers match. Independent job and payout accounting remain in place. The helper also limits allocator arenas. With this flag the helper uses one worker per device by default. Add `--autotune` explicitly without `--workers` or `--batch` to opt into tuning.

The miner checks available RAM and cgroup v2 headroom before each primary download. It uses up to two simultaneous parts when at least 4 GiB is available and one otherwise. Developer downloads use one part at a time. Direct frame transfers may still require temporary memory. This is not a hard memory cap.

Initialization and job changes may take longer. Audits still check results, but busy auditors can skip more samples. Watch the per-device counters. Keep the default settings if audit coverage falls too far. The three-card 16 GiB configuration has not been validated on hardware.

## Legacy low-memory setting

Start with one GPU and preserve your previous build for rollback. After following the verification and setup instructions below, try

```sh
NB_LOW_RAM=1 NB_TRACE_MEMORY=1 ./nb-miner-gpu --devices 0 --workers 1 --batch 1 --node pool.neuralblockco.fun:7400 --data /var/lib/ikeagoneu/lanes --user YOUR_PUBLIC_ADDRESS.rig1
```

The RTX 5060 Ti passthrough setup with a 13 GiB service limit remains unverified. Stop if memory continues growing toward the limit or if audits fail.

Low RAM mode receives weights without the unused momentum arrays and keeps up to three historical/current models and two nonempty bound sums. Jobs and in-flight checks can retain additional data. Eviction can lead to more downloads. Verification replies now release completed work sooner and send one chunk at a time.

Optional Linux cgroup v2 capture from a separate terminal outside the service, replacing PID with the miner process number

    python3 watch-memory.py PID > memory.csv

The helper writes counters locally and does not upload them. It samples every five seconds and stops on process exit. The cgroup totals include all processes in that group. Check parent limits too. Blank fields are unavailable. For support share only counters and approximate times of model changes, verifier activity, fee preparation and any OOM event. Never send wallet files, private keys or service credentials.

## How the fee works

* The primary connection stays open. The miner counts elapsed time in completed primary GPU attempts, counting overlapping devices once. After 49 active minutes it requests work separately from `pool.neuralblockco.fun:7400` under the following public developer payout address with a generated worker suffix.
  
  `neu1q3w58as074kwy0f0f3mfdtjakymtksyemqnw68vcztna4ja8xxdms25d68f`
* The developer connection goes to the same pool. The pool sees the public source IP. Preparing a second session can require substantial extra network traffic and host RAM. Leave several GiB of additional memory free. The primary account name is not sent on this connection.
* The helper allows up to 120 seconds for compatible work. Primary mining continues while it waits. A matching job opens a 60-second window for starting developer batches. A final batch can finish after the window. The developer session receives the shares and any blocks it finds. Your primary shares and blocks remain yours under the pool rules.
* If the jobs differ in parent, model, dataset, binding or other checked fields, or the developer session stops, the user keeps the available work. Missed time is waived. No fee debt is written to disk. Active user time is checkpointed every five active seconds and at normal shutdown in $XDG_STATE_HOME/ikeago-neuralblock (default ~/.local/state/ikeago-neuralblock). The timer is per user and sorted CUDA device selection. Use a private Linux directory with mode 0700. A second process with the same selection is refused. Abrupt shutdown can lose recent work time. Interrupted windows are waived. A malformed timer stops startup and a runtime write failure suspends fee windows with a warning. The percentage concerns mining time, not individual payouts or an exact fraction of earnings.
* Startup, connection preparation and the window are reported in the terminal. Device speed includes both routes. The main share and block counters show only the primary connection. This beta has no live fee payout validation. Run it on a test rig first and verify both sides independently before wider deployment.

## Verify the release

Download the miner archive and matching verification ZIP from the same HiveOS test build. Extract only the ZIP first. Compare the public key fingerprint with your trusted value `be2c0f66e569ef892dbea5195d03951506a94f2325ba43bdf64f91790a2dfbec`. Check the archive signature before extracting or executing the miner.

```sh
sha256sum Ikeago.pem
openssl dgst -sha256 -verify Ikeago.pem -signature Ikeago.sig ikeagoneu-0.2.0_beta5.0.tar.gz
```

Continue only on **Verified OK**. Extract into a new directory, change to the extracted folder and keep your previous miner and flight sheet for rollback.

## Manual startup and missing training files

The flight sheet downloads and verifies training files automatically. For manual troubleshooting, stop the flight sheet miner first. Check for 25 GiB of free space and verify the archive signature before using the installed files. Stop if any command fails.

```sh
cd /hive/miners/custom/ikeagoneu
sha256sum -c SHA256SUMS
nvidia-smi
./nb-miner-gpu --selftest --devices 0
mkdir -p /var/lib/ikeagoneu
./nb-miner-gpu --prepare-lanes --data /var/lib/ikeagoneu/lanes
```

If you see “cannot load the lane files”, check the absolute path below. The self-test exits when finished. Resume the flight sheet or run the manual command below, one at a time.

## Reading the counters

Share counts persist across primary reconnects and reset on process restart. Developer sessions stay separate.

- `shares_sent` counts completed writes. Failed writes appear in `share_write_errors`.
- On compatible servers, `server_recorded` counts newly recorded shares. `not_kept` and `rejected_shares` are separate.
- `unconfirmed` counts submissions without a matching receipt. If the pool sends no receipts, all submissions remain unconfirmed.
- `accepted` and `rejected` refer to blocks. Check pool records for actual credit.

## Pool

Replace the entire example account name with your public mainnet payout address followed by a dot and your worker name. Confirm the endpoint, terms and minimum payout with the pool operator. The example uses the same pool as the developer connection. This edition only connects to pool.neuralblockco.fun:7400. Other pool endpoints, solo and regtest are disabled. Confirm your payout address before launch.

```sh
./nb-miner-gpu --node pool.neuralblockco.fun:7400 --data /var/lib/ikeagoneu/lanes --user YOUR_PUBLIC_ADDRESS.rig1
```

Use Ctrl+C to stop. This archive installs no service. Preserve the existing miner separately for rollback.

## Tuning and limits

* Run ./auto in place of ./nb-miner-gpu for per-device tuning. It detects low host memory on Linux and cgroup v2, sets allocator defaults in low RAM mode, and requests tuning unless you specify workers, batch or a diagnostic option. For explicit tuning use ./nb-miner-gpu --autotune --data /var/lib/ikeagoneu/lanes --user YOUR_PUBLIC_ADDRESS.rig1 with no manual batch or worker count. Settings last for this process. Use --autotune --plan to preview.
* NB_LOW_VRAM=1 adds headroom. NB_DOWNLOAD_PARTS accepts 1 through 8 for parallel model downloads (default 4, maximum 4 with NB_LOW_RAM=1). NB_TRACE_TRANSFERS=1 and NB_TRACE_MEMORY=1 add diagnostic output. Keep logs private.
* The planner includes bound sum memory and verifier workspace headroom. Optional pool replay can be unavailable on smaller devices. Mining audits and winning nonce checks still apply.

* Default batch ceilings scale with free device memory in GiB. Below 4 use 1, below 8 use 2, below 12 use 4, below 16 use 8, below 24 use 16, and otherwise use 32. The actual job can reduce these further. Override with --batch 1 for a conservative test. Select cards with --devices 0,1. Use --reserve-mib 1024 to leave additional headroom.
* --vram-table estimates S6 sizing without mining. --plan uses available memory. Neither includes every runtime allocation or guarantees performance. A batch of zero in the plan means insufficient free memory. At startup look for weight transfers and dataset diagnostics before troubleshooting a zero rate.
* For limited host RAM, prefix the mining command with NB_LOW_RAM=1. Audits remain enabled. This may cost throughput. Stop on repeated failures, missing training data or growing memory use.
* Validation is incomplete across board variants and laptops. Verify local temperatures, sustained work, accepted shares and payout accounting before deployment. No overclock, fan or power changes.

On single-GPU WSL2, when available, the lower of NVIDIA SMI and CUDA free memory is used at launch. Multi-GPU WSL2 falls back to CUDA. Close competing jobs first. A manual reserve can leave room for display use. Check the release notes for live test status. It has not been qualified for production or tested end to end on every GPU model.
