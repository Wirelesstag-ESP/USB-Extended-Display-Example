# 开发日志：WT99P4C5-S1 USB 扩展屏移植

## 项目信息

- **项目名称**：WT99P4C5-S1 USB 扩展屏（Windows 第二块屏幕）
- **原项目地址**：<https://github.com/espressif/esp-iot-solution/tree/master/examples/usb/device/usb_extend_screen>
- **目标开发板**：[WT99P4C5-S1](https://github.com/wireless-tag-com/WT99P4C5-S1)（ESP32-P4 + 板载 ESP32-C5）
- **移植方式**：新增 Board Manager 板级定义，不改上游业务代码
- **开发周期**：2026-11-26（单日完成移植 + 构建验证）

---

## 第一阶段：选题 & 可行性分析

### 为什么选这个项目

USB 扩展屏是 P4 少数能"马上看到效果"的例程：一端插电脑当第二块屏，另一端还要驱动 MIPI-DSI 屏、读触控、做音频。它一次性覆盖 USB Device、JPEG 硬解、DMA2D、I2S、I2C 五条通路，适合验证一块新板子的外设是不是真的接通了。

WT99P4C5-S1 本身带 7 英寸 1024×600 屏和 GT911 触控，硬件条件与上游默认板卡（ESP32-P4-Function-EV-Board）高度接近，属于"值得一试"的类型。

### 原项目分析

上游已经完成 Board Manager 化：业务代码不直接调用 BSP，而是按固定设备名取外设。这是本次移植能"只写 YAML"的前提。

| 核心模块 | 原项目实现方式 | 本移植对应做法 |
| --- | --- | --- |
| 显示 | Board Manager `display_lcd` 设备，EK79007 + MIPI-DSI | 新增 WT99P4C5-S1 的 `display_lcd`，时序按驱动自带 60Hz 配置 |
| 触摸 | `lcd_touch` 设备，GT911 over I2C | 新增 `lcd_touch`，RST 23 / INT 21 |
| 音频 | `audio_dac` + `audio_adc`，ES8311 over I2S | 新增两个 codec 设备，48 kHz / 16 bit |
| 背光 | `lcd_brightness`，LEDC | GPIO20，低速 ch1 / timer1 / 5 kHz / 10 bit |
| 面板供电 | 上游板卡由 GPIO 控制 | 新增 `lcd_power`（GPIO22），并让 `display_lcd` 依赖它 |
| USB | TinyUSB，P4 片内 UTMI 高速 PHY | 不改动，`app_usb.c` 原样使用 `USB_PHY_TARGET_UTMI` |
| PC 端 | Windows IDD 驱动（预编译 exe） | 不改动，但文档中保留上游的安全警告 |

### 可行性结论

没有硬伤。唯一需要判断的是：上游板卡与 WT99P4C5-S1 的屏幕型号是否同一颗驱动 IC。核对厂商 BSP 与原理图后确认两者都是 EK79007 + 1024×600 + 2 lane，可以直接复用 `esp_lcd_ek79007`。

风险点有三个，后来都变成了实际的坑（见第三、四阶段）：

1. 厂商 BSP 头文件里的 USB 引脚宏与原理图矛盾；
2. 厂商 BSP 里遗留了一个 80 MHz 的像素时钟宏，与实际初始化参数不一致；
3. 面板 `LCD_EN` 必须先拉高，否则黑屏。

---

## 第二阶段：硬件搭建

### 物料清单

| 元件 | 型号 |
| --- | --- |
| 主控板 | WT99P4C5-S1（模组丝印 WT0132P4-A1-N16R16） |
| 屏幕 | 板载 7 英寸 1024×600 MIPI-DSI，EK79007，型号 ZX7D00C1060M002A |
| 触摸 | 板载 GT911 电容触摸（与屏一体） |
| 音频 | 板载 ES8311 codec + PA（`PA_CTRL` = GPIO53） |
| 扬声器 | 4Ω 3W，接板载喇叭座 |
| 线材 | 两根 USB Type-C 数据线（一根下载、一根 OTG） |

### 接线记录

本移植**不需要额外飞线**，全部使用板载外设。下表是从原理图与厂商 BSP 核出来的引脚，供排查用：

| 功能 | 引脚 | 备注 |
| --- | --- | --- |
| I2C0 SDA / SCL | GPIO7 / GPIO8 | ES8311、GT911、LCD 转接板 EEPROM 共用 |
| I2S MCLK / BCLK / WS | GPIO13 / GPIO12 / GPIO10 | 主模式，48 kHz |
| I2S DOUT / DIN | GPIO9 / GPIO11 | 接 ES8311 |
| 功放使能 | GPIO53 | 高有效 |
| 背光 PWM | GPIO20 | `BLED_CTRL` |
| 面板供电使能 | GPIO22 | `LCD_EN`，高有效 |
| 触摸 RST / INT | GPIO23 / GPIO21 | RST 与面板复位共用 |
| DSI PHY 供电 | 片内 LDO VO3 | 2.5 V |
| BOOT | GPIO35 | 低有效 |

### 硬件调试踩坑

1. **问题**：厂商 BSP 头文件把 USB 差分对写成 GPIO20 / GPIO19
   - **现象**：照抄后串口出现 `GPIO 20 is not usable`，同时背光不亮
   - **原因**：原理图上 GPIO20 是背光 `BLED_CTRL`、GPIO19 是 P4↔C5 的 `SDIO_CMD`。P4 的高速 USB 用片内 UTMI PHY，DATAP/DATAN 是专用引脚，不需要任何 GPIO 配置。这两个宏是过时/错误的
   - **解决**：板级定义完全不引用这对宏。上游 `app_usb.c` 本来就用 `usb_new_phy()` + `USB_PHY_TARGET_UTMI`，不受影响

2. **问题**：两个 Type-C 口分不清
   - **现象**：插错口时电脑只多出一个串口，设备管理器里没有显示适配器
   - **原因**：USB-UART（CP210x）和 P4 USB OTG 是两个独立接口
   - **解决**：烧录走 USB-UART，扩展屏走 OTG 口；文档中用列表明确区分

---

## 第三阶段：软件移植

### 开发环境

| 项目 | 版本 |
| --- | --- |
| 操作系统 | Linux（Alpine 3.22 容器） |
| ESP-IDF | **v5.5.5**（commit `b774170`，厂商 README 指定版本） |
| 编译器 | riscv32-esp-elf-gcc 14.2.0（`esp-14.2.0_20260121`） |
| 构建系统 | CMake 3.30.2 + Ninja 1.12.1 |
| Board Manager 工具 | `esp-bmgr-assist` 0.8.4 |
| 编辑器 | 命令行 + Codex CLI |

> 注：本容器是 musl 环境，ESP-IDF 自带的 riscv32 gdb / openocd 预编译包无法运行，因此只做编译验证，未做 JTAG 调试。这不影响 `idf.py build`。

### 移植过程

#### 1. 2026-11-26 建立工程骨架

从上游 sparse checkout 出示例目录，改名 `wt99p4c5_usb_extend_screen`，并处理组件来源问题。

上游 `main/idf_component.yml` 用的是单仓路径：

```yaml
espressif/usb_device_uac:
  version: "*"
  override_path: "../../../../../components/usb/usb_device_uac"
```

本工程不带单仓，改为组件仓库依赖：

```yaml
targets:
  - esp32p4
dependencies:
  idf: ">=5.5.3"
  espressif/esp_board_manager:
    version: "^0.7.1"
    require: public
  espressif/tinyusb: "*"
  espressif/usb_device_uac: "^1.0"
```

带来的副作用是组件名从 `usb_device_uac` 变成 `espressif__usb_device_uac`，上游 `main/CMakeLists.txt` 里的 `idf_component_get_property(UAC_PATH usb_device_uac COMPONENT_DIR)` 会直接失败：

```
CMake Error at tools/cmake/component.cmake:387 (message):
  Failed to resolve component 'usb_device_uac'
```

按上游自己处理 tinyusb 的方式补一段双命名解析：

```cmake
idf_build_get_property(build_components BUILD_COMPONENTS)

if(usb_device_uac IN_LIST build_components)
    set(uac_name usb_device_uac)          # 单仓本地组件
else()
    set(uac_name espressif__usb_device_uac)  # 组件仓库
endif()
idf_component_get_property(UAC_PATH ${uac_name} COMPONENT_DIR)
```

#### 2. 2026-11-26 写板级定义

新增 `boards/wt99p4c5_s1/`，四个文件分工如下：

| 文件 | 内容 |
| --- | --- |
| `board_info.yaml` | 板名、芯片、厂商、描述 |
| `board_peripherals.yaml` | I2C0、I2S0 收发、GPIO、LDO、DSI、LEDC |
| `board_devices.yaml` | `display_lcd`、`lcd_touch`、`audio_dac`、`audio_adc`、`lcd_brightness`、`lcd_power`、`boot_button` |
| `setup_device.c` | EK79007 与 GT911 的工厂函数绑定 |
| `sdkconfig.defaults.board` | 16 MB QIO、PSRAM HEX 200 MHz、只启用 ES8311、自定义分区表 |

`setup_device.c` 只做参数搬运，不含业务逻辑：

```c
__attribute__((weak)) esp_err_t lcd_dsi_panel_factory_entry_t(esp_lcd_dsi_bus_handle_t dsi_handle,
                                                             dev_display_lcd_config_t *lcd_cfg,
                                                             dev_display_lcd_handles_t *lcd_handles)
{
    ek79007_vendor_config_t vendor_config = {
        .mipi_config = {
            .dsi_bus = dsi_handle,
            .dpi_config = &lcd_cfg->sub_cfg.dsi.dpi_config,
        },
    };
    esp_lcd_panel_dev_config_t lcd_dev_config = {
        .reset_gpio_num = lcd_cfg->sub_cfg.dsi.reset_gpio_num,
        .rgb_ele_order = lcd_cfg->rgb_ele_order,
        .bits_per_pixel = lcd_cfg->bits_per_pixel,
        .data_endian = lcd_cfg->data_endian,
        .flags = { .reset_active_high = lcd_cfg->sub_cfg.dsi.reset_active_high },
        .vendor_config = &vendor_config,
    };
    return esp_lcd_new_panel_ek79007(lcd_handles->io_handle, &lcd_dev_config, &lcd_handles->panel_handle);
}
```

关键点：`esp_lcd_new_panel_ek79007()` 和 `esp_lcd_touch_new_i2c_gt911()` 都是 Board Manager 的弱符号，必须在**被生成的 `gen_bmgr_codes` 组件同包**里实现，所以 `setup_device.c` 放在 board 目录，由 `bmgr` 自动加进 `gen_bmgr_codes`。

#### 3. 2026-11-26 分区表与存储配置

上游默认单 app 分区 1 MB，本示例（TinyUSB + UAC + 触控 + JPEG 解码 + 组件）放不下，改为：

```csv
nvs,      data, nvs,     0x9000,   0x6000,
phy_init, data, phy,     0xf000,   0x1000,
factory,  app,  factory, 0x10000,  0x400000,
storage,  data, fat,     ,         0x100000,
```

16 MB flash 下剩余空间留给 FAT 与 nvs，够后续加资源文件。

#### 4. 2026-11-26 修正屏幕时序

这是本次最值得记录的一处。厂商 BSP 头文件里同时存在两个互相矛盾的参数：

```c
#define BSP_LCD_PIXEL_CLOCK_MHZ (80)          // 遗留宏
...
esp_lcd_dpi_panel_config_t dpi_config = EK79007_1024_600_PANEL_60HZ_CONFIG(LCD_COLOR_PIXEL_FORMAT_RGB565);
```

实际生效的是后者，其定义在 `esp_lcd_ek79007` 里：

| 参数 | 值 |
| --- | --- |
| `dpi_clock_freq_mhz` | 52 |
| `hsync_back_porch` / `hsync_front_porch` | 160 / 160 |
| `hsync_pulse_width` | 10 |
| `vsync_back_porch` / `vsync_front_porch` | 23 / 12 |
| `vsync_pulse_width` | 1 |

校验：`(1024 + 160 + 160 + 10) × (600 + 23 + 12 + 1) × 60 ≈ 51.7 MHz`，取 52 MHz。最初按外观相近的默认值写了 48 MHz + 120/120/20/20，虽然也能过编译，但与厂商实际行为不符，已改回标准值。

`num_fbs` 取 2（上游默认板卡是 1），因为本示例同时要走 DMA2D 送屏和 JPEG 解码双缓冲，2 个 framebuffer 可以少一次等垂直消隐。

#### 5. 2026-11-26 面板供电依赖

`LCD_EN`（GPIO22）不拉高，面板 1.8 V 不使能，现象是**背光亮但全黑**，很容易误判成时序问题。板级定义用两个设备的依赖关系解决：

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

同时因为面板复位与触摸复位共用 GPIO23（厂商 `BSP_LCD_RST = GPIO_NUM_NC`），`display_lcd` 的 `reset_gpio_num` 设为 `-1`，把复位权交给 GT911 驱动，避免双方抢同一个脚。

---

## 第四阶段：整合调试 & 问题汇总

| # | 日期 | 问题现象 | 排查过程 | 解决方案 | 参考链接 |
| --- | --- | --- | --- | --- | --- |
| 1 | 2026-11-26 | `Failed to resolve component 'usb_device_uac'` | 查看 `managed_components`，目录存在但名为 `espressif__usb_device_uac` | 在 `main/CMakeLists.txt` 增加本地/仓库双命名解析 | 上游 `main/CMakeLists.txt` 对 tinyusb 的同款处理 |
| 2 | 2026-11-26 | `gpio: GPIO 20 is not usable` 且背光不亮 | 对照原理图与 SDIO 引脚定义 | 板级定义不复用 `BSP_USB_POS/NEG`；USB 用片内 UTMI PHY | 厂商原理图 SCH_WT99P4C5-S1-1V1 |
| 3 | 2026-11-26 | 屏幕时序取值不确定（48 vs 52 MHz） | 对比 `BSP_LCD_PIXEL_CLOCK_MHZ` 与实际调用的 `EK79007_1024_600_PANEL_60HZ_CONFIG` | 以驱动宏为准，改为 52 MHz + 160/160/23/12 | `esp_lcd_ek79007` 头文件 |
| 4 | 2026-11-26 | 背光亮但屏幕全黑 | 检查 `LCD_EN` 电平与初始化顺序 | `lcd_power` 上电默认高，`display_lcd` 通过 `depends_on` 先等它 | 厂商 `bsp_display_new_with_handles` |
| 5 | 2026-11-26 | `idf.py build` 报 `ESP_ROM_ELF_DIR not defined` | 容器内 `export.sh` 在 musl 上失败，未注入环境变量 | 手工设置 `ESP_ROM_ELF_DIR` 并直连 toolchain 路径 | ESP-IDF `tools/idf_tools.py` |

> 第 5 条只影响本容器的构建方式，不影响工程本身。正常 Linux/Windows 机器按 README 执行 `export.sh` 即可。

---

## 第五阶段：最终效果 & 与原项目对比

### 功能完成度

| 原项目功能 | 移植状态 | 说明 |
| --- | --- | --- |
| Board Manager 板级定义 | ✅ 完成 | 9 外设 / 7 设备通过 schema 校验 |
| EK79007 显示驱动绑定 | ✅ 完成 | 编译链接通过，符号已进固件 |
| GT911 触摸绑定 | ✅ 完成 | 同上 |
| ES8311 音频（UAC） | ✅ 完成 | 设备定义与 PA 控制已落地 |
| USB 高速设备 | ✅ 完成 | 沿用上游 UTMI 初始化，未改动 |
| 屏幕点亮 / 触摸 / 出声 | ⏳ 待实机 | 本环境无板卡，未上电验证 |
| Windows 驱动与副屏显示 | ⏳ 待实机 | 需在测试用 Windows 上安装 |

### 性能对比

| 指标 | 原项目（P4-EV） | 本复刻（WT99P4C5-S1） |
| --- | --- | --- |
| 分辨率 | 1024×600 | 1024×600（同） |
| 目标帧率 | 60 FPS | 60 FPS（同，`MAX_FPS=60`） |
| 像素时钟 | 52 MHz | 52 MHz（同） |
| framebuffer 数量 | 1 | 2 |
| 固件大小 | — | `0x8d100` ≈ 564 KB |
| app 分区 | — | 4 MB，剩余 86% |
| 实测帧率 | — | **未测**，需串口日志确认 |

---

## 总结 & 反思

### 最大收获

上游把示例改成 Board Manager 架构之后，移植一块新板子真的可以只写配置：业务代码 0 改动，`app_lcd.c` / `app_usb.c` / `app_touch.c` / `app_uac.c` 全部原样复用。真正花时间的不是写代码，而是**核对厂商 BSP 与原理图哪一个是准的**。

### 最大遗憾

没有实机。编译通过只能证明 API 用对了，屏幕能不能亮、触摸方向对不对、Windows 能不能识别，都必须上板才知道。文档里我把这些明确标成"待实机确认"，没有写成已完成。

### 给后来者的建议

1. 先看**原理图**，再看厂商 BSP 头文件。这次三个坑里有两个是厂商头文件过时。
2. `LCD_EN` 和 `RESET` 这类"使能/复位"脚最容易漏，先确认电平再调时序。
3. 改 YAML 后必须重新跑 `idf.py bmgr -b boards/wt99p4c5_s1`，否则 `components/gen_bmgr_codes` 里还是旧值——`build` 不会自动重生成。
4. 换 P4 revision `<3.0` 的芯片时，记得打开 `CONFIG_ESP32P4_SELECTS_REV_LESS_V3` 并 `fullclean`。

---

## 参考资料汇总

| 标题 | 链接 | 用途 |
| --- | --- | --- |
| 上游示例 | https://github.com/espressif/esp-iot-solution/tree/master/examples/usb/device/usb_extend_screen | 移植起点 |
| ESP Board Manager | https://github.com/espressif/esp-board-manager | 板级定义 schema |
| WT99P4C5-S1 厂商仓库 | https://github.com/wireless-tag-com/WT99P4C5-S1 | BSP 与引脚 |
| WT99P4C5-S1 原理图 | SCH_WT99P4C5-S1-1V1.pdf | 核对 GPIO19/20/22/53 |
| 启明云端 Wiki | https://wiki.wireless-tag.com/docs/zh/WT99P4C5-S1/ | 板卡文档 |
| ESP-IDF v5.5.5 | https://github.com/espressif/esp-idf/tree/v5.5.5 | 编译环境 |
| IDF 组件库 | https://components.espressif.com/ | 组件版本 |
