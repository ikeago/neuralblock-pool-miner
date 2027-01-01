# Ikeago NeuralBlock RTX 20/30/40/50 · beta5.0 矿池专版

## Beta 5.0 更新内容

保留 4.9 的前向注意力优化，S6 CUDA 内核采用更紧凑的中间结果存储方式。在上传模型状态或绑定和之前重置 CUDA 流。

如果矿池拒绝提交的区块，当前任务已无法继续挖矿，且 30 秒内未收到替代任务，矿工会重新连接。收到停止指令、开始新传输或安装替代任务时将取消该计时。正常等待任务时不使用这一超时机制。在低内存模式下，无需保留验证历史的挖矿连接还会释放过期模型引用。

在 Linux 或 WSL2 上，请使用 Ctrl+C 或 SIGTERM 正常退出。停止挖矿后，即使后台验证尚未完成，最后一个配合加锁的矿工也会请求 Linux 回收训练数据和掩码占用的缓存页，磁盘文件会保留。强制退出、其他读取进程或内存文件系统可能会影响回收，Windows 的内存显示可能稍后才更新。

## 自动准备训练数据

直接启动和使用 `./auto` 都会校验两个固定版本的主网文件。省略 `--data` 或使用 `--data lanes` 时，依次检查当前目录的 `lanes`、`/var/lib/ikeagoneu/lanes` 和程序旁的 `lanes`，优先选择文件齐全的目录。首次下载默认使用当前目录的 `lanes`，HiveOS 使用持久化目录。飞行表直接指定该目录。指定其他路径时只使用该路径。

请在 Linux 文件系统保留 25 GiB 空间并安装 bash、coreutils、curl、zstd 和 util-linux（flock）。单独运行 `./nb-miner-gpu --prepare-lanes` 可校验或下载数据，不启动挖矿。设置 `NB_OFFLINE_LANES=1` 可禁止下载训练数据。校验失败时请检查对应文件或选择新目录，程序不会覆盖已有文件。自检和调优预览不会下载训练数据。

[ikeagoneu-0.2.0_beta5.0.tar.gz](https://github.com/ikeago/neuralblock-pool-miner/releases/download/v0.2.0-beta5.0/ikeagoneu-0.2.0_beta5.0.tar.gz) · [Ikeago-Verify-HiveOS-beta5.0.zip](https://github.com/ikeago/neuralblock-pool-miner/releases/download/v0.2.0-beta5.0/Ikeago-Verify-HiveOS-beta5.0.zip)

新版逐卡调优支持桌面版 RTX 3070 Ti、3090、4070 Ti、4070 Ti SUPER 和 5080。系统会检查显存并重复测试候选配置。若提升不足则保留原设置。

[English](README.md)

## HiveOS 测试版

**尚未在真实 HiveOS 矿机上验证。** 仅支持 Rector 矿池，按有效挖矿时间强制收取 2% 开发者费，矿池费用另计。先按下方步骤验证签名。请保留原飞行表，先用一张空闲显卡测试。

需要基于 Ubuntu 22.04 的 x86-64 HiveOS、支持 CUDA 13 的 NVIDIA 驱动、Python 3.10、Bash、curl、zstd、sha256sum 和至少 25 GiB 可用空间。首次启动会下载并校验训练数据。后续启动会重新校验并复用 `/var/lib/ikeagoneu/lanes`，无需重复下载。校验失败时程序停止，不自动覆盖现有文件。

在飞行表中创建自定义矿工。安装地址必须是已验证的同一份压缩包的 HTTPS 直链，文件名须为 `ikeagoneu-0.2.0_beta5.0.tar.gz`。不要填写验证 ZIP 或网页链接。HiveOS 自动安装不会代替手动验签。

离线测试时，先验证签名，确认测试矿机没有同名的 `ikeagoneu` 目录，再解压到 `/hive/miners/custom/`。进入新目录，执行 `sha256sum -c SHA256SUMS`，全部通过后再启动。如果 HiveOS 支持预装的自定义矿工，安装地址可留空。如果面板要求填写网址，请将同一份已验证的压缩包放在可信的 HTTPS 服务器上。不要使用普通 Linux 版安装包。

| 字段 | 填写内容 |
|---|---|
| 矿工名称 | `ikeagoneu` |
| 钱包及矿机名模板 | `%WAL%.%WORKER_NAME%` |
| 矿池地址 | `pool.neuralblockco.fun:7400` |
| 密码 | 留空 |
| 额外配置（首次测试） | `--lang zh-CN --devices 0` |

钱包只填 NEU 公开收款地址。矿机名限 1 至 64 个英文字母、数字、短横线或下划线。去掉 `--devices 0` 使用全部显卡，或用 `--devices 0,2` 选择显卡，按 PCI 总线顺序编号。请勿同时设置 CUDA_VISIBLE_DEVICES。支持 `--lang en`、`--lang zh-CN`、`--lang auto`、`--low-ram`、`--workers 1` 至 `4`、`--batch 1` 至 `32` 和 `--reserve-mib`。默认通过 auto 自动调优，指定线程数、批量或低内存模式时关闭调优。

面板将每秒尝试次数显示为 H/s。仅收到矿池回执后才显示已记录和拒绝的份额，未保留的份额另列于日志。超过 40 秒没有新统计时停止上报旧速度。首次下载、校验和调优可能较慢。请等速度稳定后再配置 HiveOS 看门狗，预留足够的启动时间。矿池断线后矿工自动重连，进程退出后由 HiveOS 管理。日志位于 `/var/log/miner/ikeagoneu/ikeagoneu.log`。若出现异常，切回原飞行表。

以下为通用命令行参考。在 HiveOS 上使用飞行表时无需另开矿工。

**按有效挖矿时间强制收取 2% 开发者费。** 此非官方 NVIDIA 矿工仅连接 Rector 的矿池 `pool.neuralblockco.fun:7400`。矿池费用另计。用户累计有效挖矿 49 分钟后，矿工会建立独立连接，可在最多 60 秒内启动兼容的开发者任务。错过的时间免收。开发者收款地址和计时细节见 README.md。真实开发者费到账情况尚未验证。 只需公开收款地址，切勿输入私钥或助记词。

支持 Linux x86-64 和 WSL2。需要支持的 NVIDIA RTX 显卡（SM 75、80、86、89 或 120）、glibc 2.35 或更高版本，以及支持 CUDA 13 的驱动。

## 语言设置

beta5.0 依次读取 `LC_ALL`、`LC_MESSAGES`、`LANG`，以第一个非空值为准。简体中文环境（如 `zh_CN.UTF-8`、`zh_SG` 或 `zh-Hans`）自动启用中文，其他环境默认使用英文。可以在主程序或 `./auto` 后加 `--lang zh-CN`、`--lang en` 或 `--lang auto`。如果监控脚本依赖英文日志格式，请指定 `--lang en`。诊断跟踪、驱动提示和部分底层错误可能仍显示英文。

```sh
./nb-miner-gpu --lang zh-CN --help
./auto --lang en --plan
```

## 验证下载

请下载上方对应平台的压缩包和验签 ZIP。先只解压验证 ZIP，核对 `Ikeago.pem` 的 SHA-256 指纹是否与可信值 `be2c0f66e569ef892dbea5195d03951506a94f2325ba43bdf64f91790a2dfbec` 一致。在同一目录中验证压缩包签名。

```sh
sha256sum Ikeago.pem
openssl dgst -sha256 -verify Ikeago.pem -signature Ikeago.sig ikeagoneu-0.2.0_beta5.0.tar.gz
```

仅在签名验证显示 **Verified OK** 后继续。将压缩包解压到新目录，保留旧版以便回退。进入新目录，在空闲显卡上检查文件并执行自检。

## 手动启动与训练文件排错

正常情况下飞行表会自动下载并校验训练文件。手动排查时先停止飞行表上的矿工，并确认有 25 GiB 可用磁盘空间。请在已验签并安装的目录中使用以下命令。每步成功后再继续。

```sh
cd /hive/miners/custom/ikeagoneu
sha256sum -c SHA256SUMS
nvidia-smi
./nb-miner-gpu --selftest --devices 0
mkdir -p /var/lib/ikeagoneu
./nb-miner-gpu --prepare-lanes --data /var/lib/ikeagoneu/lanes
```

出现找不到训练文件的错误时，请检查下方命令中的绝对路径。自检结束后程序会退出。请重新启动飞行表，或单独运行以下手动命令。

## 连接矿池

请将示例中的 `YOUR_PUBLIC_ADDRESS.rig1` 整体替换为自己的主网公开收款地址、英文句点和矿机名。启动前核对地址，并向矿池确认服务器地址、条款和最低付款额。此版本仅支持 `pool.neuralblockco.fun:7400`，不支持其他矿池、独立挖矿或 regtest。

```sh
./nb-miner-gpu --lang zh-CN --node pool.neuralblockco.fun:7400 --data /var/lib/ikeagoneu/lanes --user YOUR_PUBLIC_ADDRESS.rig1
```

按 Ctrl+C 停止。压缩包不会安装系统服务。请保留旧版以便回退。

## 查看统计

主连接重连后保留份额统计，进程重启后清零。开发者会话分开统计。

- 已发送份额（`shares_sent`）为已写入连接的份额数，写入失败计入 `share_write_errors`。
- 如果矿池支持回执，服务器已记录（`server_recorded`）、未保留（`not_kept`）和拒绝份额（`rejected_shares`）会分开显示。
- 未确认（`unconfirmed`）表示尚无匹配回执。若服务器不提供回执，所有提交都会显示为未确认。
- 接受（`accepted`）和拒绝（`rejected`）指区块。实际入账以矿池记录为准。

## 更新提醒和隐私

连接成功后及之后每小时，矿工会访问 https://pool.neuralblockco.fun/api/miner-version/ikeago 并发送程序名称和版本。如果矿池支持矿机上报，还会通过 HTTPS 向同一矿池发送公开收款地址、矿机名、所选显卡型号、CUDA 可见的每张卡显存、Linux 可见的系统内存和平台（Linux 或 WSL2）。内存以 MiB 为单位，无法读取时填 0。WSL2 上报虚拟机内存。系统内存可能高于容器限制。程序不要求私钥、序列号或主机名。矿池能看到公网 IP。

启动前设置 `NB_NO_UPDATE_CHECK=1` 可关闭提醒和上报，强制收取的 2% 开发者费保持不变。更新检查不会下载安装文件。矿池不支持或检查失败时仍会继续挖矿。每次运行只对每个新版本提醒一次。请从官方 GitHub 发布页下载并自行验证签名。

## 硬件和内存

早期兼容性测试覆盖桌面版 RTX 2060（6 和 12 GB）、2080 Ti（11 GB 和改装版 22 GB）、3050（6 GB）、3090、4060 Ti（8 GB）和 4090。其中七项运行一小时，4090 测试 30 分钟。测速时未启用公开版本的收费和上报功能。此包仅适用于 NVIDIA。笔记本显卡和 4 GB 显卡尚未验证。

系统内存与显存分开计算。部分测试机的进程常驻内存峰值接近 15 GiB，请为操作系统和开发者连接额外预留空间。内存不足时，可尝试使用 `./auto` 并加上 `--workers 1`，采用默认内存分配设置和自动批量。

## 可选低内存模式

**可选低内存模式默认关闭。** 建议先用一张显卡测试，观察多轮模型更新期间的内存使用情况。16 GiB 虚拟机运行三张卡仍可能耗尽内存。

要试用，请在挖矿命令中加入 `--low-ram`。先用一张显卡和一个工作线程。观察一次任务切换和一次开发者收费时段内的内存、交换空间和验证计数，再在同一进程中添加其他显卡。去掉该参数即可恢复默认行为。

此模式错开显卡初始化和模型上传，限制并行下载，并在兼容会话之间复用已校验的数据。后台参考验证依次进行，繁忙时可能跳过更多抽样。启动和切换任务可能更慢。

```sh
NB_TRACE_MEMORY=1 ./auto --lang zh-CN --low-ram --devices 0,1 --workers 1 --data /var/lib/ikeagoneu/lanes --user YOUR_PUBLIC_ADDRESS.rig1
```

单卡使用 `--devices 0`，三卡使用 `--devices 0,1,2`。编号之间不加空格。同一进程可以共享数据，各进程的内部缓存相互独立。显卡仍各自使用自己的显存。

启用该选项后会使用精简缓存，辅助脚本也会限制内存分配区数量。数据标识一致时，开发者连接可以复用已经校验的数据，任务和收益仍单独统计。辅助脚本默认每张卡一个工作线程。若要调优，请明确添加 `--autotune`，不要同时指定 `--workers` 或 `--batch`。

每次主连接下载前检查可用内存和 cgroup v2 剩余额度。至少有 4 GiB 时最多并行下载两个分片，否则只下载一个。开发者连接每次下载一个分片。直接传输仍可能占用临时内存，此选项无法保证内存峰值。请观察各卡验证计数，如果抽查数量明显下降，请恢复默认设置。

## 旧版低内存设置

请先完成签名验证和安装，从单卡开始并保留旧版。

```sh
NB_LOW_RAM=1 NB_TRACE_MEMORY=1 ./nb-miner-gpu --lang zh-CN --devices 0 --workers 1 --batch 1 --node pool.neuralblockco.fun:7400 --data /var/lib/ikeagoneu/lanes --user YOUR_PUBLIC_ADDRESS.rig1
```

尚未验证服务内存限制为 13 GiB 的 RTX 5060 Ti 直通环境。若占用持续逼近上限或验证失败，请停止运行。

低内存模式接收权重时会省略不用的动量数组。缓存最多保留三个当前或历史模型，以及两份非空的绑定和数据（bound sum）。正在处理的任务和验证可能保留额外数据，缓存淘汰后可能需要重新下载。验证回复会更早释放已完成的任务，每次发送一个数据块。

如需采集 Linux cgroup v2 内存信息，在服务外的另一个终端中将 PID 换成矿工进程号并运行

```sh
python3 watch-memory.py PID > memory.csv
```

脚本仅在本地每 5 秒记录一次，进程结束时停止，不上传信息。cgroup 总量包含组内所有进程，还应检查上级限制。空白表示数据不可用。求助时只需提供计数和模型切换、验证、开发者连接准备、内存耗尽的大致时间。不要发送钱包、私钥或服务凭证。

## 开发者费用

主连接保持在线。计时按主任务已完成的 GPU 尝试所用时间累计，多张卡同时工作只计一次。累计 49 分钟有效挖矿后，矿工会为开发者单独连接同一矿池 `pool.neuralblockco.fun:7400`，使用以下公开收款地址并自动生成矿机名。

`neu1q3w58as074kwy0f0f3mfdtjakymtksyemqnw68vcztna4ja8xxdms25d68f`

矿池可以看到公网 IP。第二条连接不发送用户的主账户名，但可能明显增加网络流量和系统内存占用，请额外留出几 GiB 内存。等待兼容任务的时间最长为 120 秒，期间继续为用户挖矿。匹配成功后，开发者可在 60 秒内启动挖矿批次，最后一批可能稍后完成。开发者会话产生的份额和区块归开发者，用户会话的收益按矿池规则归用户。

如果父区块、模型、数据集、绑定信息等不一致，或开发者连接中断，用户继续处理可用任务。未执行的时间免收，不累计欠费。计时器按用户和排序后的 CUDA 设备组合分别记录，每累计 5 秒有效时间及正常退出时写入 `$XDG_STATE_HOME/ikeago-neuralblock`（默认 `~/.local/state/ikeago-neuralblock`）。请使用权限为 0700 的 Linux 私有目录。同一用户不能同时启动使用相同设备组合的第二个进程。异常退出可能丢失最近几秒的记录，中断的收费时段不补收。计时文件损坏会阻止启动，运行时写入失败会发出警告并暂停本次运行的开发者挖矿。

2% 指有效挖矿时间的目标比例，实际收益比例可能不同。终端显示启动、连接准备和收费时段。显卡速度包含两条连接，主份额和区块计数只统计用户连接。此版本尚未验证真实开发者费到账情况。大规模部署前，请在测试机上分别核实两边的记录。

## 调优和限制

用 `./auto` 代替 `./nb-miner-gpu` 即可逐卡调优。辅助脚本检测 Linux 和 cgroup v2 的可用内存，在低内存模式下设置分配参数。显式指定工作线程数、批量或诊断选项时不会自动调优。也可运行 `./nb-miner-gpu --autotune --data /var/lib/ikeagoneu/lanes --user YOUR_PUBLIC_ADDRESS.rig1`，不同时指定批量或工作线程数。结果只在当前进程内有效。用 `--autotune --plan` 预览。

`NB_LOW_VRAM=1` 增加显存余量。`NB_DOWNLOAD_PARTS` 取值 1 至 8，默认 4，启用 `NB_LOW_RAM=1` 时最多为 4。`NB_TRACE_TRANSFERS=1` 和 `NB_TRACE_MEMORY=1` 开启诊断，请勿公开原始日志。显存估算包括绑定和数据及验证工作区。显存较少时，可能无法执行可选的矿池回放验证。矿工仍会进行参考验证和出块复核。

可用显存低于 4 GiB 时，默认批量上限为 1，4 至不足 8 GiB 为 2；8 至不足 12 GiB 为 4，12 至不足 16 GiB 为 8，16 至不足 24 GiB 为 16，24 GiB 及以上为 32。实际任务可能进一步降低批量。可用 `--batch 1` 保守测试，`--devices 0,1` 选择两张卡，`--reserve-mib 1024` 多留一些显存。

`--vram-table` 可离线估算 S6 的显存需求，`--plan` 使用当前可用显存。两者均无法覆盖所有运行时分配，也不保证速度。批量为 0 表示可用显存不足。启动时速度为零，请先检查权重下载和数据集提示。

系统内存紧张时，可在命令前加 `NB_LOW_RAM=1`。参考验证保持开启，速度可能下降。若反复出错、缺少训练文件或内存持续增长，请停止运行。不同板卡和笔记本型号尚未全面验证。部署前请检查温度、持续运行情况、矿池接受的份额和实际到账记录。程序不调整超频、风扇或功耗。

WSL2 单卡启动时，如可读取两种数据，则采用 NVIDIA SMI 和 CUDA 报告的较低可用显存。多卡 WSL2 使用 CUDA 数据。启动前关闭其他占用显卡的任务，为显示输出预留显存。实测情况见对应版本的发布说明。此软件尚未通过生产环境认证，也未对所有型号进行端到端测试。
