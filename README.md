# MediaTek MT7621 U-Boot with Failsafe Web Recovery

U-Boot 2018.09 for MT7621 routers, with a built-in Web recovery UI. Forked from
[DragonBluep/uboot-mt7621](https://github.com/DragonBluep/uboot-mt7621) and
extended with a DHCP server, i18n, per-board presets and GitHub Actions builds.

> **Warning:** a wrong U-Boot image bricks the device. Verify the preset against
> your board before flashing, and keep a full flash backup plus a hardware
> programmer on hand. You flash at your own risk.

![Web recovery page](uboot.png)

## Features

- **Failsafe Web UI** — upload firmware, back up partitions, read sysinfo, or
  reflash U-Boot itself from <http://192.168.1.1>
- **Auto DHCP server** — the PC gets an address without manual configuration
- **TFTP recovery** — hold reset longer to fetch an initramfs kernel instead
- **Web U-Boot upgrade** — replace U-Boot from the recovery page
- **Initramfs boot** — boot a recovery kernel straight from the browser
- **Factory (RF) data flash** — write the factory partition
- **Partition / full-flash backup**
- **Sysinfo page** — SoC, RAM, flash and U-Boot version
- **i18n** — English, Chinese, Russian; auto-detected from the browser
- **Light / dark theme** — follows `prefers-color-scheme`, overridable
- **64 board presets** in `configs-mt7621/`, plus fully custom builds

## Online build (GitHub Actions)

Two workflows, both under **Actions → Run workflow**.

### Build u-boot by board (`build.yml`)

Pick a board from the dropdown, or `all` to build every preset in one run.

| Input | Meaning |
|---|---|
| `model` | a `configs-mt7621` preset name, or `all` |
| `pub_release` | publish the result as a GitHub Release |

`all` builds 64 boards and uploads `256` assets (`.bin`, `.img`, `.log` and
the generated `_defconfig` per board) into a single release. Assets are
uploaded one at a time: GitHub's secondary rate limit rejects the concurrent
burst that a 256-file release produces.

### Build customized u-boot (`custom.yml`)

Free-form inputs for a board with no preset: model, flash type, MTD layout,
kernel offset, GPIOs, CPU/DRAM frequency, DDR parameters and baud rate.

Both workflows download the **OpenWrt 24.10.8 release toolchain** (GCC 13.3.0,
musl 1.2.5) from `downloads.openwrt.org` and verify its SHA256 before use.

## Local build

### 1. Install packages

On Ubuntu 22.04:

```bash
sudo apt-get install git swig python2-dev zstd
```

`python2-dev` and `swig` are required: the U-Boot 2018.09 build still uses
Python 2 for `pylibfdt`.

### 2. Get the toolchain

```bash
curl -sSL -o toolchain.tar.zst \
  https://downloads.openwrt.org/releases/24.10.8/targets/ramips/mt7621/openwrt-toolchain-24.10.8-ramips-mt7621_gcc-13.3.0_musl.Linux-x86_64.tar.zst
echo "851d2bc29d29786200f83435e7b0bcc14b1beb8e096ce4c0ce070109932607ca  toolchain.tar.zst" | sha256sum -c -
tar --zstd -xf toolchain.tar.zst && rm toolchain.tar.zst
```

The toolchain and the source tree must sit in the **same parent directory**:

```text
├── openwrt-toolchain-24.10.8-ramips-mt7621_gcc-13.3.0_musl.Linux-x86_64
└── uboot-mt7621-dhcpd
```

`customize.sh` locates the compiler through the glob
`../openwrt*/toolchain-mipsel*/bin`, so keep exactly one matching directory
next to the checkout.

### 3. Build

```bash
./build.sh                 # interactive: pick every parameter
BOARD=jdcloud_re-cp-02 ./build.sh    # load configs-mt7621/jdcloud_re-cp-02_defconfig
```

Artifacts land in `archive/`:

| File | Purpose |
|---|---|
| `u-boot-mt7621_<board>_md5-<hash>.bin` | full image for the `u-boot` partition |
| `u-boot_<board>_md5-<hash>.img` | U-Boot uImage, for advanced use |
| `mt7621_<board>_defconfig` | the exact configuration used |

> Flash the **`.bin`**. It carries the first-stage header at `0x0` plus the
> XLOADER and U-Boot payloads, and it is the only file that fits the `u-boot`
> partition. The `.img` is larger and lacks the header.

### Preset builds

`configs-mt7621/` holds 64 presets generated from upstream OpenWrt data.

> These presets were produced automatically from public board information and
> **are not guaranteed correct** for your specific hardware revision. A wrong
> partition table or GPIO makes the board unbootable.
>
> **Check the preset before building.** If you find an error, please open an
> issue or send a pull request.

Comments in each preset document where its values came from, for example
[configs-mt7621/tenbay_t-mb5eu-v01_defconfig](configs-mt7621/tenbay_t-mb5eu-v01_defconfig).

## Parameters

```bash
./build.sh \
  --flash NOR \
  --mtdparts "256k(u-boot),64k(u-boot-env),256k(factory),-(firmware)" \
  --model "JDCloud_RE-CP-02" \
  --kernel-offset 0x90000 \
  --reset-pin 18 \
  --wps-pin 15 \
  --sysled-pin 6 \
  --sysled2-pin 7 \
  --sysled3-pin 8 \
  --cpufreq 880 \
  --ramfreq 1066 \
  --ddrparam DDR3-512MiB \
  --oldparam false \
  --baudrate 115200 \
  --yes
```

**`--flash`** — `NOR`, `NAND` or `NMBM` (NAND with bad-block management).
Selects the Kconfig template and the MTD device prefix.

**`--mtdparts`** — partition table **without** the device prefix, e.g.
`192k(u-boot),64k(u-boot-env),64k(factory),-(firmware)`. The `u-boot` and
`firmware` partitions are mandatory.

**`--kernel-offset`** — hexadecimal sum of every partition size before
`firmware`.

**`--reset-pin` / `--wps-pin`** — GPIO numbers, `0`–`48`, or `-1` to disable.
Without `--reset-pin` the reset button cannot enter failsafe mode. `--wps-pin`
enters TFTP download mode instead.

**`--sysled-pin` / `--sysled2-pin` / `--sysled3-pin`** — status LEDs. Without
one, no blink feedback is shown while the button is held.

**`--cpufreq`** — MHz, `400`–`1200`, default `880`. Overclocking may prevent
boot or cause overheating.

**`--ramfreq`** — MT/s: `400`, `800`, `1066` or `1200`. Default is `800` for
DDR2 and `1200` for DDR3. Lower it if the board is unstable.

**`--ddrparam`** — one of `DDR2-64MiB`, `DDR2-128MiB`,
`DDR2-W9751G6KB-64MiB-1066MHz`, `DDR2-W971GG6KB25-128MiB-800MHz`,
`DDR2-W971GG6KB18-128MiB-1066MHz`, `DDR3-128MiB`, `DDR3-256MiB`,
`DDR3-512MiB`, `DDR3-128MiB-KGD` (the last one is for MT7621DAT with 128 MiB
of on-package RAM).

**`--oldparam`** — reuse the DDR timing of the stock Ralink U-Boot 1.1.3. Leave
it `false` unless the board needs the legacy timings.

**`--baudrate`** — `57600` or `115200` for the TTL serial console.

**`--model` / `--board-name`** — strings shown in the failsafe sysinfo page.

## Flashing and recovery

1. Flash the `.bin` into the `u-boot` partition — from the Web recovery page
   (`/uboot.html`), from the vendor firmware's upgrade page, or with an
   external programmer. **Back up the original U-Boot first.**

2. Connect the PC to a LAN port and set it to obtain an address by DHCP.

3. Power off, hold the reset button, then apply power. Then:

   - **Release after the status LED blinks for about 1 second** (5 blinks) →
     Web recovery mode at <http://192.168.1.1>. Upload firmware, back up
     partitions, or reflash U-Boot.
   - **Keep holding until the LED stops blinking** (about 3 seconds) → TFTP
     download mode. Serve an **initramfs** `recovery.bin` from a TFTP server
     such as tftpd64.

Never cut power while flashing.

### JDCloud RE-CP-02 LED behaviour

The `jdcloud_re-cp-02` preset drives red/blue/green on GPIO 6/7/8. Red stays on
during a normal boot and LED control passes to the kernel after `bootm`.
Holding reset at power-on blinks blue with a 500 ms period, then turns green for
the Web recovery page. Holding WPS blinks green at the same period and keeps
blue on during TFTP recovery.

## Repository layout

```text
configs-mt7621/   64 board presets
failsafe/         Web recovery UI (HTML/CSS/JS embedded via embed.S)
  fsdata/         current UI
  fsdata-legacy/  legacy UI (CONFIG_FAILSAFE_LEGACY_MODE)
build.sh          build entry point, parses options and presets
customize.sh      generates the Kconfig defconfig and runs make
archive/          build output (created on demand)
```

The combined image is assembled by binman — see
[arch/mips/dts/mt7621-u-boot.dtsi](arch/mips/dts/mt7621-u-boot.dtsi): a
first-stage header at `0x0`, the XLOADER uImage, then the LZMA-compressed U-Boot
uImage at `0x10000`.

Upstream U-Boot documentation lives in `doc/` and in `README` — the stock
U-Boot 2018.09 README, carried over from upstream unchanged.

## License

GPL-2.0-or-later, inherited from U-Boot. The authoritative texts are in
[Licenses/](Licenses/) — `gpl-2.0.txt` for the license itself and
`Licenses/README` for how it applies to this tree, including the exception for
standalone applications that use the U-Boot jump table.
