# OpenOSC for Victor VC152S

**OpenOSC `0.23.32` port for the Victor VC152S handheld scopemeter.**

> Experimental port. The main instrument features are ported from the original VC152S
> implementation; the wireless companion (ESP32 Wireless Module) is not available on VC152S.

## 特别鸣谢 / Special Thanks

- **[@bve](https://github.com/bve)** — OpenOSC 原作者。感谢他开发并维护 OpenOSC（ZT703S / ZT706S），
  本文档所在仓库的上游 `v0.23.32` 源码、工具和文档都来自他的工作。
- **[@happyme531](https://github.com/happyme531)** — 原 VC152S 移植作者。感谢他完成了
  FMC LCD、串口键盘、ADC、万用表、信号源、Recovery / `.PTS` 等 VC152S 硬件适配，
  本文档所在仓库是在他的 `feat/vc152s`（基于 `0.23.20`）基础上继续移植到 `0.23.32` 的。

也感谢 OpenOSC 上游所有贡献者，以及公开分享拆解、测试和移植经验的社区成员。

---

## 简体中文

### 这是什么

这是官方 **OpenOSC `0.23.32`** 的 **胜利 VC152S** 移植。VC152S 的硬件驱动来自
`happyme531/OpenOSC` 的 `feat/vc152s` 分支（基于 `0.23.20`），应用层和工具已合并到
官方 `0.23.32`。仓库保留了上游的 git 历史和 GPLv3 许可证。

移植包含 VC152S 本体功能：

- 示波器（GPIOB 双 8 位 ADC、触发、硬件频率计数器、FFT、瀑布图等上游功能）
- 万用表（UART5，25000 字；含直流/交流电流、mV、REL、统计、趋势等）
- 信号发生器（USART3 波形模块，GEN OUT）
- FMC LCD 显示、串口键盘、探头补偿 TIM13 1 kHz
- 通过 Recovery 的 USB 安装、FAT 检查/修复、`.OSC` 更新
- 默认包为 **简体中文 + 英文**，默认语言为简体中文

**不包含：无线伴侣。** VC152S 上相关设置项已隐藏，伴侣 UART 也已禁用（其 GPIO DMA
会与 PA9 的示波器耦合控制冲突）。

### 相对上游 / 原移植的补充修复

- 合并了官方 `0.23.20 → 0.23.32` 的应用改动。
- 修复 USB MSC 的写保护标志粘滞：Recovery 解除 FAT 只读后，Windows 仍报“磁盘被写保护”
  的问题（提交 `8e00f70`）。
- 修复万用表在 mA/uA 电流输入下从直流微安切到交流时，F4 功能卡短暂闪出 mV 的问题
  （提交 `96f16a2`）。
- 把上游的 DMM 供电切换后信号源恢复逻辑适配到 VC152S（`GeneratorControlBits == 0`）。

### 安装

仓库的 [`release/vc152s-0.23.32/`](release/vc152s-0.23.32/) 目录提供预编译包：

| 文件 | 用途 |
| --- | --- |
| [`VC152REC.PTS`](release/vc152s-0.23.32/VC152REC.PTS) | 工厂 USB 磁盘安装的 OpenOSC Recovery（写入 `0x08020000`），文件名不要改 |
| [`OpenOSC-Firmware-VC152S.OSC`](release/vc152s-0.23.32/OpenOSC-Firmware-VC152S.OSC) | 主应用包（写入 `0x08040000`，向量表 `0x08040400`），默认简体中文 |
| [`OpenOSC-VC152S-0.23.32.bin`](release/vc152s-0.23.32/OpenOSC-VC152S-0.23.32.bin) | 同一主应用的裸 BIN，供调试或 SWD 工具使用 |
| [`SHA256SUMS.txt`](release/vc152s-0.23.32/SHA256SUMS.txt) | 文件校验值 |
| [`安装说明.md`](release/vc152s-0.23.32/安装说明.md) | 中文安装步骤、验证范围和已知限制 |

安装步骤：

1. 按住 **F1** 上电，出现工厂 USB 磁盘 `FLASH`。
2. 把 `VC152REC.PTS` 复制到该磁盘的 `firmware` 目录，让工厂 loader 安装并启动 OpenOSC Recovery。
3. 电脑上出现 Recovery 磁盘后，把 `OpenOSC-Firmware-VC152S.OSC` 复制到 `/openosc/UPDATE/`，
   然后在电脑上安全弹出。
4. 在设备 Recovery 菜单选择 **Update Firmware**，选中该包并确认安装；完成后选择
   **Start Application**。
5. 之后如需回到 Recovery：**Settings → Files and USB → Recovery**，或通过 USB 发送 `SYST:REC`。

> **0.23.32 的 FAT 保护提示：** 如果 Recovery 显示 `USB READ ONLY. CHECK FAT`，先在设备上
> 运行 **Check FAT**；报告有修复项时按提示执行 **Repair**。本仓库的 Recovery 已包含
> USB MSC 写保护修复；如果设备里还是旧 Recovery，Check FAT 后还需要整机关机再开机（只插拔
> USB 不够），或重新安装本仓库的 `VC152REC.PTS`。详情见
> [`docs/VC152S.md`](docs/VC152S.md) 和安装说明。

> **刷机前备份：** OpenOSC 不修改 `0x08000000–0x0801FFFF` 的工厂 Bootloader/校准区，但会在
> `0x08020000` 写入 Recovery。胜利不提供原厂固件下载，若要保留完整原厂应用，请在首次安装前
> 通过 CMSIS-DAP/SWD 做完整 2 MiB 读回备份。工具为 [`tools/vc152s_swd.py`](tools/vc152s_swd.py)
> 的 `backup` 子命令；注意其旧的 `install/restore` 子命令不适用于当前 Recovery 新布局，且
> 拆机可能影响保修。Recovery 菜单里的 **Backup Factory Boot** 只备份 128 KiB 工厂块。

### 构建

需要 [PlatformIO](https://platformio.org/)。在仓库根目录运行：

```sh
pio run -e vc152s_recovery -e vc152s_firmware
```

输出：

- Recovery：`.pio/build/vc152s_recovery/VC152REC.PTS`
- 主应用：`.pio/build/vc152s_firmware/OpenOSC-Firmware-VC152S.OSC`

重新生成翻译或发布包：参见 [`docs/VC152S.md`](docs/VC152S.md)、[`scripts/build_firmware.py`](scripts/build_firmware.py)
和上游 `CONTRIBUTING.md`。

### 验证状态

- ARM 目标 `vc152s_recovery` / `vc152s_firmware` 构建成功（GCC 12.3.1，版本 `0.23.32`）。
- Python 工具测试通过；主机原生测试除一个与本次移植无关的 MinGW 链接问题外均通过。
- 原始的 `0.23.20` 移植在测试机上有实机验证记录；本 `0.23.32` 版已进行构建、主机测试和部分
  实机使用反馈，但完整功能仍需要更多实机验证。
- 最重要的限制：**无线伴侣不可用**；原厂完整固件没有官方下载来源，恢复完整原厂固件只能靠
  事先的完整 Flash 备份。

---

## English

### What is this

This is a port of the official **OpenOSC `0.23.32`** to the **Victor VC152S**. The VC152S
hardware support comes from the `feat/vc152s` branch of `happyme531/OpenOSC` (based on
`0.23.20`); the application and tools have been merged onto official `0.23.32`. The
repository keeps the upstream git history and GPLv3 license.

The port provides the main instrument functions:

- Oscilloscope: dual 8-bit ADC lanes on GPIOB, triggering, hardware frequency counter,
  FFT, waterfall and the other upstream scope features.
- Multimeter over UART5 (25000 counts): DC/AC current, mV, REL, statistics, trend and
  the other upstream meter features.
- Signal generator through the USART3 waveform module on GEN OUT.
- FMC LCD, serial keypad and the TIM13 1 kHz probe-compensation output.
- USB installation through Recovery, FAT check/repair and `.OSC` updates.
- The default package contains **Simplified Chinese + English**, with Simplified Chinese
  selected by default.

**The wireless companion is not included.** Its settings row is hidden and its UART path
is disabled on VC152S (the companion's GPIO DMA conflicts with the PA9 scope coupling
output).

### Fixes on top of the merge

- All upstream application changes from `0.23.20` to `0.23.32` are included.
- USB MSC write-protect sense is cleared when Recovery releases a previously protected
  FAT volume instead of keeping Windows' "disk is write-protected" state until reset
  (commit `8e00f70`).
- The DMM F4 card no longer flashes the mV group while selecting AC current from DC
  microamps; the card follows the awaited mA/uA function during the selection
  (commit `96f16a2`).
- The upstream generator power-loss recovery was adapted to VC152S
  (`GeneratorControlBits == 0`).

### Installation

Prebuilt packages are in [`release/vc152s-0.23.32/`](release/vc152s-0.23.32/):

| File | Purpose |
| --- | --- |
| [`VC152REC.PTS`](release/vc152s-0.23.32/VC152REC.PTS) | OpenOSC Recovery for the factory USB updater (written to `0x08020000`); keep the filename |
| [`OpenOSC-Firmware-VC152S.OSC`](release/vc152s-0.23.32/OpenOSC-Firmware-VC152S.OSC) | Main application package (written to `0x08040000`, vector table `0x08040400`), default Simplified Chinese |
| [`OpenOSC-VC152S-0.23.32.bin`](release/vc152s-0.23.32/OpenOSC-VC152S-0.23.32.bin) | Raw application BIN for debugging or SWD tools |
| [`SHA256SUMS.txt`](release/vc152s-0.23.32/SHA256SUMS.txt) | Checksums |

Steps:

1. Hold **F1** while powering on to open the factory USB disk `FLASH`.
2. Copy `VC152REC.PTS` into its `firmware` directory. The factory loader installs
   OpenOSC Recovery and starts it.
3. When the Recovery disk appears on the PC, copy `OpenOSC-Firmware-VC152S.OSC` into
   `/openosc/UPDATE/`, then eject the disk safely.
4. On the device choose **Update Firmware**, select the package and confirm. Choose
   **Start Application** when installation finishes.
5. To return to Recovery later, use **Settings → Files and USB → Recovery** or send
   `SYST:REC` over USB.

> **FAT protection in 0.23.32:** if Recovery reports `USB READ ONLY. CHECK FAT`, run
> **Check FAT** on the device and follow the repair prompt. This repository's Recovery
> includes the USB MSC write-protect fix. With an older Recovery already installed, a
> clean Check FAT may still require a full power cycle (not just a USB replug), or
> reinstall `VC152REC.PTS` from this repository. See [`docs/VC152S.md`](docs/VC152S.md)
> and the Chinese installation notes for details.

> **Back up before flashing:** OpenOSC leaves the factory bootloader/calibration at
> `0x08000000–0x0801FFFF` untouched, but it writes Recovery at `0x08020000`. Victor does
> not provide a stock firmware download. To keep the complete factory application, save
> a full 2 MiB readback through CMSIS-DAP/SWD before the first installation, using the
> `backup` operation of [`tools/vc152s_swd.py`](tools/vc152s_swd.py). Its old
> `install/restore` operations do not match the current Recovery layout, and opening
> the unit may void the warranty. Recovery's **Backup Factory Boot** saves only the
> 128 KiB factory block.

### Build

Install [PlatformIO](https://platformio.org/), then run from the repository root:

```sh
pio run -e vc152s_recovery -e vc152s_firmware
```

Outputs:

- Recovery: `.pio/build/vc152s_recovery/VC152REC.PTS`
- Application: `.pio/build/vc152s_firmware/OpenOSC-Firmware-VC152S.OSC`

See [`docs/VC152S.md`](docs/VC152S.md) for hardware notes and the original VC152S-port
history, and [`scripts/build_firmware.py`](scripts/build_firmware.py) for the release
build.

### Verification status

- Both ARM targets `vc152s_recovery` and `vc152s_firmware` build with GCC 12.3.1,
  version `0.23.32`.
- Python tooling tests pass. Host-native tests pass except one upstream test that has a
  MinGW linker issue unrelated to this port.
- The original `0.23.20` port has hardware test records on its prototype. This `0.23.32`
  port has build, host-test and some hardware feedback, but full hardware validation is
  still in progress.
- Most important limitation: **the wireless companion is unavailable on VC152S**, and
  Victor does not distribute stock firmware; a complete factory restore requires a full
  Flash backup taken beforehand.

---

## License

[GNU GPL v3.0](LICENSE). Third-party components retain their own licenses. OpenOSC and
this port are independent of the device manufacturers.
