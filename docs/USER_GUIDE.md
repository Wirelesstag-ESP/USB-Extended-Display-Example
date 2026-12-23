# WT99P4C5-S1 USB 扩展屏 使用指南（ESP-IDF 版）

---

## 项目简介

本项目复刻自 [usb_extend_screen](https://github.com/espressif/esp-iot-solution/tree/master/examples/usb/device/usb_extend_screen)，基于 ESP32-P4 + ESP-IDF 实现 **Windows 第二块屏幕**：板子通过高速 USB 接到 PC，PC 端驱动把桌面编码成 JPEG 下发，P4 用硬件 JPEG 解码器解到 RGB565 帧缓冲，经 MIPI-DSI 送到 7 英寸 1024×600 屏；同时把触摸上报为 HID、音频做成 UAC 声卡。

移植方式是新增 ESP Board Manager 板级定义，**上游业务代码未修改**。

> ESP32-C5 说明：WT99P4C5-S1 板上有一颗 ESP32-C5，本示例**不使用它**。扩展屏走 USB + MIPI-DSI，不需要联网；C5 上电但不参与数据通路。

---

## 开发环境版本信息

| 项目 | 版本 | 备注 |
| --- | --- | --- |
| ESP-IDF | **v5.5.5** | 厂商 README 指定版本（commit `b774170`）；组件要求 `idf >= 5.5.3` |
| 芯片 | ESP32-P4（P4 revision 视模组而定） | `<3.0` 的芯片需额外打开 `CONFIG_ESP32P4_SELECTS_REV_LESS_V3` |
| 开发板 | WT99P4C5-S1（模组 WT0132P4-A1-N16R16） | 厂商另有 N16R32 / N16R32X 变体 |
| 操作系统 | Windows 11 / Ubuntu 22.04 / macOS 13+ | 烧录需能识别 CP210x 串口 |
| Python | 3.10–3.12 | ESP-IDF v5.5 要求 |

### 组件库版本

以下为本次构建实际解析到的版本（见 `dependencies.lock`）：

| 组件（Component） | 版本 | 来源 | 用途 |
| --- | --- | --- | --- |
| espressif/esp_board_manager | **0.7.6** | IDF Component Registry | 板级外设描述与初始化 |
| espressif/esp_boards | 0.7.3 | 同上 | 官方板卡集合 |
| espressif/esp_lcd_ek79007 | **1.0.4** | 同上 | EK79007 MIPI-DSI 屏驱动 |
| espressif/esp_lcd_touch | 1.2.1 | 同上 | 触摸抽象层 |
| espressif/esp_lcd_touch_gt911 | **1.2.1** | 同上 | GT911 电容触摸驱动 |
| espressif/esp_codec_dev | 2.0.0-beta5 | 同上 | ES8311 音频编解码 |
| espressif/tinyusb | **0.19.0~3** | 同上 | USB Device 协议栈 |
| espressif/usb_device_uac | **1.3.2** | 同上 | USB 音频类（UAC） |
| espressif/button | 4.2.3 | 同上 | BOOT 按键 |
| espressif/cmake_utilities | 0.5.3 | 同上 | 构建辅助 |
| esp-bmgr-assist | 0.8.4 | PyPI | `idf.py bmgr` 命令 |

> **注意**：`esp_codec_dev` 与 `usb_device_uac` 中带 `beta` / `~` 的版本号是上游锁定值，升级前后请查各自 CHANGELOG。

---

## 硬件清单

| 元件 | 型号/规格 | 数量 | 备注 |
| --- | --- | --- | --- |
| 主控板 | WT99P4C5-S1 | 1 | ESP32-P4 + 板载 ESP32-C5，16 MB Flash / 32 MB PSRAM |
| 显示屏 | 板载 7 英寸 1024×600 MIPI-DSI | 1 | EK79007，2 lane，型号 ZX7D00C1060M002A |
| 触摸 | 板载 GT911 | 1 | 与屏一体，I2C0 |
| 音频 | 板载 ES8311 + PA | 1 | 功放使能 GPIO53 |
| 扬声器 | 4Ω 3W | 1 | 接板载喇叭座 |
| USB 线 | Type-C 数据线 | 2 | 一根烧录、一根扩展屏，均需数据线 |

---

## 引脚连接

板载外设已固定连接，无需飞线。下表供排查使用：

| ESP32-P4 引脚 | 外设 | 说明 |
| --- | --- | --- |
| GPIO7 / GPIO8 | I2C0 SDA / SCL | ES8311、GT911、LCD 转接板 EEPROM 共用，400 kHz |
| GPIO13 / GPIO12 / GPIO10 | I2S MCLK / BCLK / WS | 主模式，48 kHz，16 bit |
| GPIO9 / GPIO11 | I2S DOUT / DIN | 接 ES8311 |
| GPIO53 | 功放使能 `PA_CTRL` | 高有效 |
| GPIO20 | 背光 `BLED_CTRL` | LEDC 低速通道 1 / 定时器 1 / 5 kHz / 10 bit |
| GPIO22 | 面板供电 `LCD_EN` | 高有效，**不拉高会黑屏** |
| GPIO23 / GPIO21 | 触摸 RST / INT | RST 与面板复位共用 |
| GPIO35 | BOOT 键 | 低有效 |
| 片内 LDO VO3 | MIPI DSI PHY | 2.5 V |
| USB DP/DN | P4 片内 UTMI PHY | 专用引脚，无需 GPIO 配置 |

> 厂商 BSP 头文件里的 `BSP_USB_POS (GPIO20)` / `BSP_USB_NEG (GPIO19)` 是**错误/过时**的宏：GPIO20 实际是背光，GPIO19 是 SDIO_CMD。本板级定义未引用它们。

---

## 项目配置

```bash
# 打开 menuconfig 图形化配置界面
idf.py menuconfig
```

本工程的默认值已写入 `boards/wt99p4c5_s1/sdkconfig.defaults.board`（由 `bmgr` 合并进 `components/gen_bmgr_codes/board_manager.defaults`，优先级高于 `sdkconfig.defaults`）。通常无需手工修改：

| 配置路径 | 设置值 | 说明 |
| --- | --- | --- |
| `Serial flasher config` → `Flash size` | 16 MB | 已由板级 defaults 设定 |
| `Serial flasher config` → `Flash mode / freq` | QIO / 80 MHz | |
| `Partition Table` → `Custom partition CSV` | `partitions.csv` | 4 MB app + 1 MB FAT |
| `Component config` → `ESP PSRAM` | 启用，HEX 模式，200 MHz | 32 MB |
| `Example Configuration` → `USB extend screen jpeg quality` | 6（范围 1–10） | 越高越清晰、越占内存 |
| `Example Configuration` → `USB extend screen max fps` | 60（P4 默认） | 音频卡顿时先降这个 |
| `Example Configuration` → `Maximum frame image (B)` | 300000 | 单帧上限 |
| `Example Configuration` → `Enable HID Touch Report` | y | 需板级提供 `lcd_touch` |
| `Example Configuration` → `Enable UAC Audio` | y | 需板级提供 `audio_dac`/`audio_adc` |
| `Example Configuration` → `enable print fps rate value` | y | 串口会打印帧率，便于实机测 |

修改屏幕相关参数（分辨率、时序、RGB 顺序）请改 `boards/wt99p4c5_s1/board_devices.yaml`，然后**重新执行 `idf.py bmgr`**，不要直接改生成的 `gen_bmgr_codes`。

---

## 编译与烧录

```bash
# 1. 设置 IDF 环境（Linux / macOS）
. $IDF_PATH/export.sh
# Windows: %IDF_PATH%\export.bat

# 2. 安装一次 Board Manager 命令扩展（在 IDF 的 Python 环境里）
pip install esp-bmgr-assist

# 3. 生成板级配置（会自动把 target 设为 esp32p4）
idf.py bmgr -b boards/wt99p4c5_s1

# 4. 编译
idf.py build

# 5. 烧录 + 监视（PORT 为 USB-UART 下载口）
idf.py -p /dev/ttyUSB0 flash monitor     # Linux
idf.py -p COM3 flash monitor             # Windows

# 6. 退出监视器：Ctrl+]
```

不需要先执行 `idf.py set-target esp32p4`，`bmgr` 会按 `board_info.yaml` 自动设置。若你已经手工 `set-target` 过，建议先 `idf.py fullclean` 再执行 `bmgr`。

### 本次构建结果

| 项目 | 结果 |
| --- | --- |
| `idf.py bmgr -b boards/wt99p4c5_s1` | 9 个外设、7 个设备全部通过校验 |
| `idf.py build` | 通过 |
| 固件大小 | `0x8d100` ≈ 564 KB |
| app 分区 | 4 MB，剩余 86% |

### 烧录失败排查

**报错：** `A fatal error occurred: Failed to connect to ESP32-P4: No serial data received.`

1. 按住 **BOOT**（GPIO35）不放
2. 执行 `idf.py -p PORT flash`
3. 出现 `Connecting....` 后松开

若仍失败：

- 确认插的是 **USB-UART 口**（CP210x），不是 OTG 口
- 确认是数据线（很多 Type-C 线只有供电）
- 确认已装 CP210x 驱动，设备管理器里有 COM 口
- Linux 下确认当前用户在 `dialout` 组：`sudo usermod -aG dialout $USER`（需重新登录）

---

## 使用说明

### PC 端驱动（重要）

> **警告：** 上游提供的 Windows 预编译驱动属于实验性软件。据上游 Issue #847 记录，安装包会静默向系统受信任证书存储区添加第三方 "Pikachu Test CA" / "Pikachu Trust Network CA" 证书，并把 `DisableRootAutoUpdate` 设为 `1`。**请勿在生产环境或日常使用的电脑上安装**，只在可随时销毁的测试 Windows 上操作。详见 `windows_driver/README_cn.md`。

安装后预期结果：

- 设备管理器「显示适配器」下多出一个显示器设备
- 「设置 → 系统 → 显示」里出现第二块 1024×600 的屏幕
- USB 设备 VID/PID 为 `0x303A` / `0x2986`（含触摸与音频）
- 只做显示时 PID 为 `0x2987`

### 首次上电

1. 用 USB-UART 口烧录固件
2. 用**另一根** Type-C 线把 OTG 口接到 Windows
3. 串口应依次打印板卡信息、LCD 初始化、USB Mount
4. 装好 PC 驱动后，副屏出现

### 操作方式

| 操作 | 效果 |
| --- | --- |
| Windows「显示设置」拖拽 | 调整副屏相对位置与缩放 |
| 手指点副屏 | 通过 HID 上报触摸，可操作副屏上的窗口 |
| 控制面板 → 平板电脑设置 → 设置 | 校准触摸到正确的显示器 |
| 短按 BOOT（GPIO35） | 本示例未绑定业务功能，仅保留板级设备定义 |

### 功能说明

#### 屏幕扩展

- PC 端把桌面截图为 JPEG，通过 USB Vendor 接口下发
- P4 用硬件 JPEG 解码器解到 RGB565，DMA2D 搬到 DSI 帧缓冲
- 目标 1024×600 @ 60 FPS，实际帧率受 USB 带宽与 PC 端影响

#### 触摸

- GT911 → I2C → HID 报告
- 支持多点（上游标称最多 5 点）
- 方向由板级 `mirror_x` / `mirror_y` 决定

#### USB 音频

- 电脑识别为 USB 声卡（UAC）
- 放音：PC → P4 → I2S → ES8311 → PA（GPIO53）→ 喇叭
- 录音：板载麦克风 → ES8311 → I2S → P4 → PC
- 默认 48 kHz / 16 bit；麦克风增益 `CONFIG_UAC_MIC_GAIN_DB` 默认 24 dB

---

## 项目目录结构

```
.
├── CMakeLists.txt                  # 顶层 CMake（含 bmgr defaults 合并逻辑）
├── partitions.csv                  # 16 MB flash：4 MB app + 1 MB FAT
├── sdkconfig.defaults              # 通用默认值
├── sdkconfig.defaults.esp32p4      # P4 目标默认值
├── boards/
│   └── wt99p4c5_s1/                # ★ 本次移植新增
│       ├── board_info.yaml
│       ├── board_peripherals.yaml
│       ├── board_devices.yaml
│       ├── sdkconfig.defaults.board
│       └── setup_device.c          # EK79007 / GT911 工厂绑定
├── components/
│   └── gen_bmgr_codes/             # 由 idf.py bmgr 生成，勿手改
├── main/
│   ├── CMakeLists.txt              # 主组件 + UAC 双命名解析
│   ├── Kconfig.projbuild           # 帧率/质量/PID/触摸/音频开关
│   ├── usb_extend_screen.c         # app_main()
│   ├── app_lcd.c / .h              # JPEG 解码 + DSI 送屏 + 背光
│   ├── app_usb.c / .h              # TinyUSB 初始化（UTMI 高速 PHY）
│   ├── app_vendor.c                # 接收 PC 下发帧
│   ├── app_touch.c / .h            # GT911 → HID
│   ├── app_uac.c                   # USB 音频
│   ├── app_hid.c                   # HID 报告
│   ├── usb_frame.c / .h            # 帧缓冲池
│   ├── tusb/                       # 描述符与 TinyUSB 配置
│   └── idf_component.yml           # 组件依赖
├── managed_components/             # 组件管理器下载，勿手改
├── docs/
│   ├── DEMO_SCRIPT.md              # 项目展示文案
│   ├── PORTING.md                  # 移植说明（映射表 + 三个坑）
│   ├── DEVELOPMENT_LOG.md          # 开发日志
│   └── USER_GUIDE.md               # 本文件
└── windows_driver/                 # PC 端驱动说明与安全警告
```

---

## 常见问题 (FAQ)

### Q: `Failed to resolve component 'usb_device_uac'`

**A:** 本工程从组件仓库拉取该组件，目录名是 `espressif__usb_device_uac`。`main/CMakeLists.txt` 已做双命名兼容。若你删过 `managed_components`，直接重新 `idf.py build` 让它重新下载即可。

### Q: 背光亮但屏幕全黑

**A:** 按顺序查：

1. `LCD_EN`（GPIO22）是否被拉高——板级 `lcd_power` 的 `init_level` 应为 `1`
2. `display_lcd` 的 `depends_on` 是否包含 `lcd_power`
3. 改过 YAML 后是否重新跑过 `idf.py bmgr -b boards/wt99p4c5_s1`
4. 串口是否有 `Failed to create ek79007 panel` 或 DSI 相关错误

### Q: 屏幕能亮，但画面撕裂/偏移

**A:** 时序不对。确认 `dpi_clock_freq_mhz = 52`，肩值为 `160/160/23/12`，与 `ESP_LCD_EK79007` 的 `EK79007_1024_600_PANEL_60HZ_CONFIG` 一致。厂商头文件里的 `BSP_LCD_PIXEL_CLOCK_MHZ (80)` 是遗留宏，不要照抄。

### Q: 没有触摸

**A:**

1. 用 I2C 扫描确认 GT911 在位（8-bit 地址 0xBA / 0x28，即 7-bit 0x5D / 0x14）
2. 确认 `reset_gpio_num: -1`（面板复位与触摸复位共用 GPIO23，不能让两边都去拉）
3. 触摸方向不对时，调 `mirror_x` / `mirror_y`
4. 控制面板里「平板电脑设置」重新校准

### Q: 没有声音

**A:**

1. I2C 上确认 ES8311 应答（0x30）
2. 确认 `no_mclk: false`（板上 MCLK 确实接到 GPIO13）
3. 量 GPIO53 是否为高（PA 使能）
4. Windows 声音设置里把输出切到该 USB 声卡
5. 音频卡顿：降低 `USB_EXTEND_SCREEN_MAX_FPS`，把带宽让给 UAC

### Q: 串口出现 `GPIO 20 is not usable`

**A:** 说明有代码在配置 GPIO20，通常是误用了厂商 BSP 的 `BSP_USB_POS`。GPIO20 是背光，GPIO19 是 SDIO_CMD，P4 高速 USB 不需要配这两个脚。检查是否混入了厂商 BSP 的头文件或初始化。

### Q: 设备管理器里没有新显示器

**A:**

1. 确认插的是 OTG 口，不是 USB-UART 口
2. 串口是否打印 `USB Mount`
3. 确认 PID：含触摸/音频为 `0x2986`，仅显示为 `0x2987`
4. 驱动是否安装成功（见上文安全警告）

### Q: 换了 P4 revision `<3.0` 的板子，固件起不来

**A:** ESP-IDF 对 P4 `<3.0` 与 `>=3.0` 生成的固件互不兼容。menuconfig 里打开 `CONFIG_ESP32P4_SELECTS_REV_LESS_V3`，然后 `idf.py fullclean && idf.py build`。不要把这个选项写进通用板级 defaults。

### Q: `idf.py build` 报 `ESP_ROM_ELF_DIR environment variable is not defined`

**A:** `export.sh` 没执行成功。正常环境重新 `. $IDF_PATH/export.sh`；如果确认环境已导出仍报错，检查 `$IDF_TOOLS_PATH/tools/esp-rom-elfs/` 是否存在。

---

## 参考资料

| 资料 | 链接 |
| --- | --- |
| 上游示例 | https://github.com/espressif/esp-iot-solution/tree/master/examples/usb/device/usb_extend_screen |
| ESP Board Manager | https://github.com/espressif/esp-board-manager |
| ESP-IDF v5.5 编程指南 | https://docs.espressif.com/projects/esp-idf/zh_CN/v5.5/esp32p4/ |
| IDF 组件库 | https://components.espressif.com/ |
| WT99P4C5-S1 厂商仓库 | https://github.com/wireless-tag-com/WT99P4C5-S1 |
| 启明云端 Wiki | https://wiki.wireless-tag.com/docs/zh/WT99P4C5-S1/ |
| Windows IDD 驱动模型 | https://learn.microsoft.com/zh-cn/windows-hardware/drivers/display/indirect-display-driver-model-overview |

---

## 许可证

上游示例为 Apache-2.0（见各源文件 SPDX 头）。本移植新增的板级定义与文档沿用同一许可证。PC 端 Windows 驱动为实验性第三方组件，授权与安全说明见 `windows_driver/README_cn.md`。
