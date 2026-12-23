# WT99P4C5-S1 移植说明

上游：<https://github.com/espressif/esp-iot-solution/tree/master/examples/usb/device/usb_extend_screen>

## 结论

上游已迁移到 ESP Board Manager 架构，业务代码通过设备名（`display_lcd`、`lcd_touch`、`audio_dac`、`audio_adc`、`lcd_brightness`）取外设。因此**移植不需要改业务代码**，只需新增一份板级定义。本工程对上游的改动仅三处：

| 文件 | 改动 | 原因 |
| --- | --- | --- |
| `CMakeLists.txt` | `project()` 改名为 `wt99p4c5_usb_extend_screen` | 工程名 |
| `main/CMakeLists.txt` | UAC 组件按本地 / 组件仓库两种命名解析 | 上游用单仓 `override_path`，本工程从组件仓库拉 `espressif/usb_device_uac`，组件名变成 `espressif__usb_device_uac` |
| `main/idf_component.yml` | 去掉 `override_path`，改依赖 `espressif/usb_device_uac` | 同上 |

新增：

- `boards/wt99p4c5_s1/` —— 板级定义
- `partitions.csv` —— 16 MB flash 分区（默认 1 MB app 放不下）
- `docs/DEMO_SCRIPT.md`、`docs/PORTING.md`

## 板级映射

| Board Manager 项 | WT99P4C5-S1 | 依据 |
| --- | --- | --- |
| `i2c_master` | SDA 7 / SCL 8，port 0 | 厂商 BSP `BSP_I2C_SDA/SCL` |
| `i2s_audio_out` / `in` | MCLK 13 / BCLK 12 / WS 10 / DOUT 9 / DIN 11 | 厂商 BSP `BSP_I2S_*` |
| `gpio_pa_control` | GPIO53，高有效 | `BSP_POWER_AMP_IO` |
| `gpio_lcd_enable` | GPIO22，默认高 | 原理图 `LCD_EN`，面板 1.8 V 使能 |
| `ledc_backlight` | GPIO20，低速 ch1 / timer1 / 5 kHz / 10 bit | `BSP_LCD_BACKLIGHT` 及厂商背光初始化 |
| `ldo_mipi` | 片内 LDO VO3，2.5 V | 厂商 BSP `BSP_MIPI_DSI_PHY_PWR_LDO_CHAN/VOLTAGE` |
| `dsi_display` | 2 lane，1 Gbps | `BSP_LCD_MIPI_DSI_LANE_NUM/BITRATE` |
| `display_lcd` | EK79007，1024×600，RGB565，2 framebuffer | 见下节时序 |
| `lcd_touch` | GT911，RST 23 / INT 21，`mirror_x/mirror_y: true` | 厂商 BSP `bsp_display_new_with_handles` |
| `audio_dac` / `audio_adc` | ES8311，I2C 0x30，`no_mclk: false` | 厂商 BSP 音频初始化 |
| `boot_button` | GPIO35，低有效 | 原理图 BOOT |

## 三处踩坑与修正

### 1. 厂商 BSP 的 USB 引脚宏是错的

厂商头文件：

```c
#define BSP_USB_POS (GPIO_NUM_20)
#define BSP_USB_NEG (GPIO_NUM_19)
```

但原理图与 SDIO 配置显示：

- GPIO19 = `SDIO_CMD`（P4 ↔ C5）
- GPIO20 = `BLED_CTRL`（背光）

P4 的高速 USB 用片内 UTMI PHY，DATAP/DATAN 是专用引脚，不需要任何 GPIO 配置。上游 `app_usb.c` 用的是 `usb_new_phy()` + `USB_PHY_TARGET_UTMI`，本身就不依赖这两个宏。照旧宏配置会得到：

```
W (xxx) gpio: GPIO 20 is not usable, maybe conflict with others
```

并且背光被 USB 抢走。本板级定义不引用这两个宏。

### 2. 像素时钟不能照抄 `BSP_LCD_PIXEL_CLOCK_MHZ`

厂商头文件里还留着 `#define BSP_LCD_PIXEL_CLOCK_MHZ (80)`，但它的显示初始化实际用的是：

```c
esp_lcd_dpi_panel_config_t dpi_config = EK79007_1024_600_PANEL_60HZ_CONFIG(LCD_COLOR_PIXEL_FORMAT_RGB565);
```

而这个宏在 `esp_lcd_ek79007` 里的值是：

| 参数 | 值 |
| --- | --- |
| `dpi_clock_freq_mhz` | 52 |
| `hsync_back_porch` | 160 |
| `hsync_front_porch` | 160 |
| `hsync_pulse_width` | 10 |
| `vsync_back_porch` | 23 |
| `vsync_front_porch` | 12 |
| `vsync_pulse_width` | 1 |
| `num_fbs` | 1（本工程用 2 做双缓冲） |

校验：`(1024+160+160+10) × (600+23+12+1) × 60 ≈ 51.7 MHz`，取 52 MHz。最初的板级定义误用了 48 MHz + 120/120/20/20 的近似值，已修正为驱动自带的标准时序。

### 3. 面板供电依赖顺序

`LCD_EN`（GPIO22）不拉高，面板 1.8 V 不使能，表现为背光亮但全黑。板级定义用：

```yaml
- name: lcd_power
  type: gpio_ctrl
  config:
    active_level: 1
    default_level: 0
    init_level: 1

- name: display_lcd
  depends_on:
    - lcd_power
```

`depends_on` 保证 Board Manager 先初始化 `lcd_power` 再初始化 `display_lcd`。

另外面板复位与触摸复位共用 GPIO23（厂商 `BSP_LCD_RST = GPIO_NUM_NC`，`BSP_LCD_TOUCH_RST = GPIO23`），所以 `display_lcd` 的 `reset_gpio_num` 设为 `-1`，由 GT911 驱动单独控制，避免双方抢脚。

## 其它工程性改动

- **分区表**：默认单 app 分区 1 MB，TinyUSB + UAC + 触控 + JPEG 解码放不下。改为 4 MB app + 1 MB FAT storage，总量在 16 MB 内。
- **sdkconfig.defaults.board**：16 MB QIO / 80 MHz flash，PSRAM HEX / 200 MHz，只启用 ES8311 编解码器。
- **组件依赖**：`idf >= 5.5.3`，`esp_board_manager ^0.7.1`，`tinyusb *`，`usb_device_uac ^1.0`。

## 验证状态

已完成：

- `idf.py bmgr -b boards/wt99p4c5_s1`：9 个外设、7 个设备全部通过 schema 校验，生成 `components/gen_bmgr_codes`
- `idf.py build`（ESP-IDF 5.5.5）：通过，镜像 `0x8d100`（约 564 KB），4 MB app 分区余量 86%
- 生成的 `gen_board_device_config.c` 中 `dpi_clock_freq_mhz = 52`、`hsync_back_porch = 160`、`num_fbs = 2`，确认 YAML 已正确落盘
- 固件 ELF 中包含 `lcd_dsi_panel_factory_entry_t` / `lcd_touch_factory_entry_t` 与 EK79007 / GT911 驱动符号

**未完成（需实机上板）**：

- 屏幕点亮与颜色、方向
- GT911 触摸坐标与五点触摸
- ES8311 放音与录音
- Windows 驱动安装与副屏显示、实际帧率

本仓库不声称上述项目已实测通过。
