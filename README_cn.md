## USB 扩展屏示例

使用 [LaunchPad](https://espressif.github.io/esp-launchpad/?flashConfigURL=https://dl.espressif.com/AE/esp-iot-solution/config.toml) 烧录该示例

> WT99P4C5-S1 相关文档：
> - 板级定义：`boards/wt99p4c5_s1/`
> - 使用指南：[docs/USER_GUIDE.md](docs/USER_GUIDE.md)
> - 移植记录：[docs/PORTING.md](docs/PORTING.md)
> - 开发日志：[docs/DEVELOPMENT_LOG.md](docs/DEVELOPMENT_LOG.md)
> - 项目展示文案：[docs/DEMO_SCRIPT.md](docs/DEMO_SCRIPT.md) / [xlsx](docs/WT99P4C5-S1_USB扩展屏_Demo文案.xlsx)

USB 扩展屏示例可以将兼容的 ESP32-P4、ESP32-S31 或 ESP32-S3 开发板作为一块 Windows 副屏。板级外设由 [ESP Board Manager](https://github.com/espressif/esp-board-manager) 描述和初始化，应用代码不再绑定某一个 BSP。

本示例直接使用 Board Manager 板卡定义，并按约定的设备名获取板级外设。兼容板卡需要提供帧缓冲格式为 RGB565 或 RGB888 的横屏 `display_lcd` 设备；触摸功能要求设备名为 `lcd_touch`；USB 音频要求存在 `audio_dac` 和 `audio_adc`；如果板卡提供 `lcd_brightness`，示例会自动打开背光。接入自定义板卡时，请在其 Board Manager 板卡定义中沿用这些设备名。

支持以下功能：

* P4: 支持 1024×600@60FPS 的屏幕刷新速率

* S3: 根据 LCD 子板支持 800×480@13FPS 或 480×480

* S31: 支持 800*480@60FPS 的屏幕刷新速率

* 支持最多五点的屏幕触摸

* 支持音频的输入和输出，P4/S31 默认 48 kHz，S3 默认 16 kHz

## 所需硬件

* WT99P4C5-S1 开发板（本仓库已附带板级定义）

   1. [WT99P4C5-S1](https://github.com/wireless-tag-com/WT99P4C5-S1)（启明云端，ESP32-P4 + 板载 ESP32-C5）
   2. 板载 7 英寸 1024×600 MIPI-DSI 屏（EK79007 + GT911 触摸），无需外接
   3. 一个 4Ω 3W 扬声器（接板载 ES8311 + PA）

   > 本示例**不使用 ESP32-C5**：C5 只负责 Wi-Fi/BLE，扩展屏走 USB + MIPI-DSI，不需要联网。C5 仍会随板上电启动，但不参与数据通路。

* P4 开发板

   1. [ESP32-P4-Function-EV-Board](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32p4/esp32-p4-function-ev-board/user_guide.html#getting-started) 开发板
   2. 开发套件中的一块 1024*600 的 MIPI 屏幕
   3. 一个扬声器

* S3 开发板

   1. [ESP32-S3-LCD-EV-Board](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-lcd-ev-board/user_guide.html#getting-started) 开发板
   2. 开发套件中的一块 800\*480 / 480\*480 的 RGB 屏幕
   3. 一个扬声器

* S31 开发板

   1. [ESP32-S31-Korvo](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s31/esp32-s31-korvo-1/user_guide.html#getting-started) 开发板
   2. 开发套件中的一块 800\*480 RGB 屏幕
   3. 一个扬声器

## 硬件连接

* 连接

    1. 将开发板上的高速 USB 口连接到 PC 上

* WT99P4C5-S1 上有两个 USB 口：USB-UART（CP210x）是下载口，另一个才是 P4 的高速 USB OTG。扩展屏必须接高速口，接下载口只会多出一个串口设备。

## 编译和烧录

### WT99P4C5-S1

板级定义在 `boards/wt99p4c5_s1/`，包含 `board_info.yaml`、`board_peripherals.yaml`、`board_devices.yaml`、`sdkconfig.defaults.board` 和 `setup_device.c`（EK79007 / GT911 驱动绑定）。上游业务代码未修改。

环境要求：**ESP-IDF v5.5.5**（厂商 README 指定的版本，commit `b774170`）、Python 3.12、`esp-bmgr-assist`。

```bash
. $IDF_PATH/export.sh
pip install esp-bmgr-assist

cd wt99p4c5_usb_extend_screen
idf.py bmgr -b boards/wt99p4c5_s1     # 校验 YAML 并生成 components/gen_bmgr_codes
idf.py build
idf.py -p PORT flash monitor          # PORT 是 USB-UART 下载口
```

不需要先执行 `idf.py set-target esp32p4`，`bmgr` 会按 `board_info.yaml` 自动设置目标。

实测构建结果（ESP-IDF 5.5.5）：

| 项目 | 结果 |
| --- | --- |
| 板级 YAML 校验 | 9 个外设、7 个设备全部通过 |
| 固件大小 | `0x8d100`（约 564 KB） |
| app 分区 | 4 MB，剩余 86% |

### 设备端

构建项目并将其烧录到板子上，然后运行监控工具以查看串行输出：

1. 运行 `. ./export.sh` 以设置 IDF 环境。

2. 在当前 ESP-IDF Python 环境中安装一次 Board Manager action helper：

   ```bash
   pip install esp-bmgr-assist
   ```

3. 进入本示例目录，查看可用板卡并生成所选板卡配置：

   ```bash
   cd examples/usb/device/usb_extend_screen
   idf.py bmgr -l

   # 三选一
   idf.py bmgr -b esp32_p4_function_ev_board
   idf.py bmgr -b esp32_s31_korvo_1
   idf.py bmgr -b esp32_s3_lcd_ev_board
   ```

   `bmgr` 会自动选择目标芯片，并生成 `components/gen_bmgr_codes`，不需要再单独执行 `idf.py set-target`。

4. ESP32-S3-LCD-EV-Board 使用 800×480 子板时，改为叠加官方 amend：

   ```bash
   idf.py bmgr -b esp32_s3_lcd_ev_board -a sub_board_800_480_lcd
   ```

   默认板卡定义对应 480×480 子板；该 amend 会把 `display_lcd` 和 `lcd_touch` 替换为 800×480 子板定义。

5. 运行 `idf.py -p PORT flash monitor` 来构建、烧录并监控项目。

（要退出串行监视器，请按 `Ctrl-]`。）

请参阅《入门指南》了解配置和使用 ESP-IDF 构建项目的所有步骤。

> 注意：首次配置/编译会下载托管组件，请确保网络可用。

切换板卡时执行：

```bash
idf.py bmgr -x
idf.py fullclean
idf.py bmgr -b <新板卡名称>
```

如果旧 `sdkconfig` 仍然存在，需要重新生成，使新板卡默认配置生效。

### PC 端

> **警告：** Windows 预编译驱动属于实验性软件，有报告指出安装包会添加第三方测试 CA 证书并禁用受信任根证书自动更新。请勿在生产环境或日常使用的电脑上安装。操作前请阅读[驱动安全警告和清理指引](./windows_driver/README_cn.md)。

准备工作，请参考 [windows_driver](./windows_driver/README_cn.md)

![Demo](https://dl.espressif.com/AE/esp-iot-solution/p4_usb_extern_screen.gif)

## WT99P4C5-S1 硬件说明

| 功能 | 器件 / 引脚 |
| --- | --- |
| 屏幕 | 7 英寸 1024×600，EK79007，MIPI-DSI 2 lane @ 1 Gbps |
| 屏幕时序 | 52 MHz，HBP/HFP 160/160，VBP/VFP 23/12（`EK79007_1024_600_PANEL_60HZ_CONFIG`） |
| 面板供电 | `LCD_EN` = GPIO22，高有效；不拉高会黑屏 |
| 背光 | `BLED_CTRL` = GPIO20，LEDC 低速通道 1 / 定时器 1 / 5 kHz / 10 bit |
| 触摸 | GT911，I2C0（SDA GPIO7 / SCL GPIO8），RST GPIO23 / INT GPIO21，8-bit 地址 0xBA/0x28 |
| 音频 | ES8311，I2C 地址 0x30；I2S MCLK 13 / BCLK 12 / WS 10 / DOUT 9 / DIN 11 |
| 功放使能 | `PA_CTRL` = GPIO53，高有效 |
| DSI PHY 供电 | 片内 LDO VO3，2.5 V |
| 下载按键 | BOOT = GPIO35，低有效 |
| USB | 高速口走 P4 片内 UTMI PHY，不需要配置任何 GPIO |

两个 Type-C 口别插错：**USB-UART（CP210x）是下载口**，**高速 Type-C / Type-A 才是 P4 的 USB OTG**，扩展屏必须接后者。

## WT99P4C5-S1 常见问题

**屏幕全黑，但背光有光**
`LCD_EN`（GPIO22）没拉高，面板 1.8 V 没使能。板级定义里 `lcd_power` 的 `init_level: 1`，并让 `display_lcd` 通过 `depends_on` 依赖它。如果自己改过 YAML，先确认这条依赖还在。

**没有触摸**
先看 I2C 总线能不能扫到 GT911（0x5D / 0x14）。GT911 的复位脚和面板复位共用 GPIO23，板级定义里把 `display_lcd` 的 `reset_gpio_num` 设为 `-1`，由触摸驱动单独控制，避免两边抢同一个脚。

**没有声音**
确认 ES8311 在 I2C 上应答（0x30），并且 `no_mclk: false`（板上 MCLK 确实接到了 GPIO13）。如果 I2C 正常但仍无声，量一下 GPIO53 是否有高电平。

**串口出现 `GPIO 20 is not usable`**
这是厂商 BSP 头文件里遗留的 `BSP_USB_POS = GPIO20` / `BSP_USB_NEG = GPIO19` 造成的误报。GPIO20 实际是背光、GPIO19 是 SDIO_CMD，P4 高速 USB 用片内 PHY，不需要这两个脚。本板级定义没有引用这两个宏，正常不应出现该日志。

**编译时报 `Failed to resolve component 'usb_device_uac'`**
本工程已改为从组件仓库拉取 `espressif/usb_device_uac`，组件名带 `espressif__` 前缀。`main/CMakeLists.txt` 里已做本地/仓库两种命名的兼容；如果你手工删除过 `managed_components`，重新 `idf.py build` 让组件管理器重新下载即可。

**换芯片版本（N16R16 / N16R32）**
模组丝印是 `WT0132P4-A1-N16R16`，厂商 README 也提到存在 N16R32 / N16R32X 变体。PSRAM 容量不同不影响本示例；但如果芯片是 P4 revision `<3.0`，必须在 menuconfig 里打开 `CONFIG_ESP32P4_SELECTS_REV_LESS_V3` 后重新完整编译，否则镜像不兼容。

## 其他问题

### 触摸屏控制的不是设备端的屏幕

* 在控制面板中选择 `平板电脑设置`

* 在配置栏中选择 `设置`

* 按照提示选择扩展屏

### 调高/调低 JPEG 的图片质量

* 修改 `CONFIG_USB_EXTEND_SCREEN_JPEG_QUALITY`，数字越大质量越高，同样的一帧图像占用内存更多。

### 修改副屏分辨率

* 分辨率以及 RGB565/RGB888 帧缓冲格式直接来自所选板卡的 `display_lcd` 配置，并同时用于生成 USB vendor 字符串、HID 触摸坐标范围、帧校验和 JPEG 输出缓冲区。
* 更换屏幕时，请选择匹配的板卡定义，或创建/叠加 Board Manager amend，然后重新执行 `idf.py bmgr`。

Note: 目前驱动不支持竖屏的屏幕，请使用硬件上为横屏的屏幕。

### ESP32-P4 芯片版本与 JPEG 对齐

* ESP-IDF 对 ESP32-P4 `<3.0` 和 `>=3.0` 生成的固件互不兼容。Board Manager 负责选择板卡和目标芯片，但不代替芯片版本选择。使用 `<3.0` 芯片时，请在 `idf.py menuconfig` 中启用 `CONFIG_ESP32P4_SELECTS_REV_LESS_V3`，然后重新完整编译；不要把这一选项写进通用板卡 defaults。
* 硬件 JPEG 解码输出会按输入 JPEG 的 MCU 对齐：YUV444 为 8×8、YUV422 为 16×8、YUV420 为 16×16。示例会解析每帧 JPEG 头、预留最坏情况下的 16×16 对齐空间，并在送屏前移除行尾填充，因此像 1024×600 这样的可见分辨率不需要改成 1024×608。
* `<3.0` 芯片还限制部分 YUV 到 YUV 的格式转换；本示例直接解码为屏幕配置的 RGB565 或 RGB888 帧缓冲格式，不使用这些受限组合。

### 修改图像输出帧率

* 修改 `CONFIG_USB_EXTEND_SCREEN_MAX_FPS`，降低该值可以有效的减少 USB 带宽，当 USB AUDIO 音频卡顿时，可以适当减少此值。

### 修改一帧图像的最大值

* 修改 `CONFIG_USB_EXTEND_SCREEN_FRAME_LIMIT_B`，可以限制 PC 驱动传来的图像最大长度。

### 不启用触摸屏功能

* 修改 `CONFIG_HID_TOUCH_ENABLE` 为 `n`
* 只有所选板卡提供 `lcd_touch` 时，此选项才可启用。

### 不启用音频功能

* 修改 `CONFIG_UAC_AUDIO_ENABLE` 为 `n`
* 只有所选板卡提供 Board Manager 音频编解码设备时，此选项才可启用。

Note: 当只启用副屏功能，请将 PID 修改为 `0x2987`
