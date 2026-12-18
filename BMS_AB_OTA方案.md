# RS485 A/B 双分区 OTA 方案

> 参考实现：EMB_BMS（STM32G431CBU6，128 KB Flash，单 Bank）。
> 本文描述方案

## 1. 设计目标

- App 通过现有 RS485 接收新固件，**Bootloader 不含任何通信代码**。
- 新固件写入非运行区，旧固件保持完整；升级失败、断电、新版卡死都能自动回到上一个已确认的版本。
- 回滚只切换启动地址，不搬运、不拷贝固件。
- Bootloader 只做三件事：校验、选区、跳转，写完以后基本不再修改。

不包含：数字签名、断点续传、Bootloader 在线升级、外部存储暂存固件。

## 2. 总体架构

| 模块 | 文件 | 职责 |
|---|---|---|
| Bootloader | `Bootloader/Core/Src/main.c` | 电源保持、安全关断输出、选择启动分区、跳转 |
| 公共模块 | `Shared/ota_common` | 分区定义、Flash 擦写、CRC32、镜像校验、确认标志、Info 记录 |
| App OTA | `Core/Src/bms_ota` | RS485 升级协议、写入非运行区、首次运行确认 |
| 打包脚本 | `Tools/ota_pack.py` | 二次链接 B 区镜像、构建 Boot、生成工厂 `.hex` / `.bin` 和升级 `.ota` |
| 上位机 | `Tools/bms_ota.py` | 解析 `.ota`、自动选择目标镜像、分包传输、确认结果 |

Boot 和 App 共用 `Shared/`，其中不包含 BMS 业务逻辑。

## 3. Flash 分区

| 分区 | 起始地址 | 大小 | 页号（2 KB/页） | 说明 |
|---|---|---:|---|---|
| Bootloader | `0x08000000` | 6 KB | 0～2 | 上电入口，OTA 不更新 |
| App A | `0x08001800` | 56 KB | 3～30 | 可直接运行 |
| App B | `0x0800F800` | 56 KB | 31～58 | 可直接运行 |
| OTA Info | `0x0801D800` | 2 KB | 59 | 升级状态记录 |
| Reserved | `0x0801E000` | 8 KB | 60～63 | 预留，OTA 不擦写 |

```text
0x08000000 ┌──────────────────────┐
           │ Bootloader     6 KB  │
0x08001800 ├──────────────────────┤
           │ App A         56 KB  │  镜像最大 57,336 B
0x0800F7F8 │   └ 确认标志    8 B  │
0x0800F800 ├──────────────────────┤
           │ App B         56 KB  │  镜像最大 57,336 B
0x0801D7F8 │   └ 确认标志    8 B  │
0x0801D800 ├──────────────────────┤
           │ OTA Info       2 KB  │  128 条 × 16 B
0x0801E000 ├──────────────────────┤
           │ Reserved       8 KB  │
0x08020000 └──────────────────────┘
```

分区规则：

- 所有分区按 Flash 擦除单位对齐，A、B 大小相同。
- Info 必须独占一个擦除单位，擦 Info 不能影响任何镜像。
- 每个 App 区最后 8 字节是确认标志，链接脚本把 App 的可用长度限制为 `56K - 8`，越界在链接阶段直接报错。
- A、B 镜像来自同一套源码，**链接地址不同**。同一个 `.bin` 不能放到另一个区运行，因为向量表和绝对地址都是按链接地址生成的。

## 4. 镜像与确认标志

### 4.1 镜像校验范围

镜像 CRC32 固定覆盖整个镜像区 **57,336 字节**（区大小减 8），实际固件后面的空白部分按 `0xFF` 参与计算。因此设备和上位机都不需要知道固件的实际长度。

Boot 和 App 校验镜像时还会检查向量表：

- 初始栈指针在 RAM 范围内，并且 8 字节对齐；
- 复位入口是 Thumb 地址（最低位为 1），并且落在本区镜像范围内。

这一步可以挡住"把 A 区镜像写进 B 区"这类打包错误。

### 4.2 区尾确认标志（8 字节）

| 偏移 | 字段 | 大小 | 说明 |
|---|---|---:|---|
| 0 | `slot` | 1 B | ASCII `'A'` 或 `'B'`，必须与所在分区一致 |
| 1 | `sequence` | 3 B | 确认序号，小端，24 位 |
| 4 | `crc32` | 4 B | CRC32(镜像区 57,336 B + 本标志前 4 字节) |

- 只由 App 在**新版首次运行成功后**写入一次，正好是 G4 一次双字编程的大小。
- 开始下载时，目标区从最后一页开始倒序擦除，旧的确认标志最先失效。
- 序号每次升级加 1，按 24 位回绕比较：`((a - b) & 0xFFFFFF) < 0x800000` 表示 a 比 b 新。
- **两区都有效时，启动序号较新的分区。** 即使 Info 页丢失或损坏，Boot 也只靠两个区尾标志就能选对版本。

## 5. OTA Info 记录

### 5.1 记录格式（16 字节）

| 偏移 | 字段 | 大小 | 说明 |
|---|---|---:|---|
| 0 | `state` | 1 B | 0 = NORMAL，1 = PENDING，2 = TRIAL |
| 1 | `slot` | 1 B | 目标分区 `'A'` / `'B'` |
| 2 | `reserved` | 2 B | 0 |
| 4 | `sequence` | 4 B | 目标确认序号，仅低 24 位有效 |
| 8 | `image_crc32` | 4 B | 目标镜像 CRC32 |
| 12 | `crc32` | 4 B | 前 12 字节的 CRC32 |

### 5.2 追加与回收

- **读取**：从页尾向前找第一条非空记录。若该记录损坏，视为无记录，不再使用更早的 `PENDING`。
- **Boot**：只通过 `OTA_AppendTrial()` 追加 `TRIAL`，不擦页。追加失败时启动已确认分区。
- **App**：当页内仅有工厂预置的 `TRIAL(A, 1)`，或准备写 `PENDING` 但剩余不足 3 条时，先回收 Info 页再追加记录。

回收前，App 必须是最新已确认版本。若写 `NORMAL`，分区和序号必须与当前版本一致；若写 `PENDING`，目标必须是非运行区，序号为当前序号加 1。

## 6. OTA 状态说明

### 6.1 状态定义

**区尾标志决定哪个版本已确认，Info 决定是否试运行新镜像。** 两者不是同一个状态：回滚后 Info 可以仍为 `TRIAL`，旧版照常运行。

| 值 | 状态 | 含义 | 写入时机 |
|---|---|---|---|
| 0 | `NORMAL` | 已确认 | App 写入并回读确认标志后 |
| 1 | `PENDING` | 待试运行 | App 下载完成并校验目标镜像后 |
| 2 | `TRIAL` | 已安排试运行 | Boot 跳转前追加并回读；工厂镜像直接预置 `TRIAL(A, 1)` |

### 6.2 运行流程

```mermaid
stateDiagram-v2
    state "运行已确认版本" as Running
    [*] --> TRIAL: 工厂首次启动 A
    Running --> PENDING: 下载并校验通过
    PENDING --> TRIAL: Boot 校验通过并追加记录
    TRIAL --> Running: App 写入有效确认标志，再记录 NORMAL
    TRIAL --> Running: 确认前复位，有旧版则回滚
    TRIAL --> TRIAL: 无已确认版本且试运行校验通过
```

## 7. Bootloader 启动流程

```mermaid
flowchart TD
    A[保持供电，关闭输出] --> B[校验两区标志，选出最新已确认分区]
    B --> C{最新 Info 记录}
    C -->|PENDING| D{试运行校验通过？}
    C -->|TRIAL 且无已确认分区| D
    C -->|其他或无效| F{有已确认分区？}
    D -->|未通过| F
    D -->|通过，PENDING| E{追加 TRIAL 并回读成功？}
    D -->|通过，已有 TRIAL| G[启动 IWDG，跳转目标分区]
    E -->|是| G
    E -->|否| F
    F -->|是| H[启动已确认分区]
    F -->|否| I[安全关断，等待 SWD 恢复]
```

试运行须满足三个条件：目标区与已选的确认区不同，且区尾标志为空白；序号为最新确认序号加 1（无已确认分区时为 1）；向量表和镜像 CRC32 均有效。

- Boot 不调用 `HAL_Init()`，保持复位后的 HSI16 时钟。`HAL_GetTick()` 用 DWT 周期计数器实现，只供 HAL Flash 驱动计算超时。
- 试运行前启动 IWDG（约 2 s），防止新 App 在 `MX_IWDG_Init()` 前卡死。
- Boot 内发生 HardFault，或非 OTA 区域出现 ECC 错误，直接安全关断。
- App 的 `SystemInit()` 把 `SCB->VTOR` 设为链接器符号 `g_pfnVectors`，A、B 两份镜像不需要区分宏。

## 8. App 端行为

| 阶段 | 行为 |
|---|---|
| 启动 | `BMS_OTA_Init()` 检查 `TRIAL` 是否指向当前未确认分区。试运行时跳过开机按键检查 |
| 下载或试运行 | 禁止充放电和均衡，暂停双包周期任务和普通 Modbus 处理。PB13 为 RS485 共享电源，短路保护仍可切断 |
| 首次主循环末尾 | `BMS_OTA_Confirm()` 复核镜像，写入并回读确认标志，再写 `NORMAL`。确认标志写入失败则复位 |
| 下载超时 | 连续 10 s 未收到有效 `START` 或 `DATA`，中止下载，输出交由保护逻辑控制 |

确认不依赖采样有效性或上位机应答。确认后的业务故障由保护逻辑处理，不触发 OTA 回滚。

设备仅在运行最新已确认版本时接受升级请求。设备拒绝广播、产品号或硬件版本不匹配的请求，并自行计算非运行区的写入地址。

## 9. RS485 OTA 协议

### 9.1 帧格式（小端）

```text
请求：A5 5A | addr | cmd | packet | len | payload       | crc32
应答：A5 5A | addr | ack | packet | len | status + data | crc32
```

- `addr`（单包为 1）、`cmd`、`ack`、`len`、`status` 各 1 B，`packet` 为 2 B，`crc32` 为 4 B。应答命令为 `ack = cmd | 0x80`。
- `len` 是载荷字节数，请求最多 128 B，应答包含 `status`。CRC32 覆盖此前所有字节。
- 与 Modbus 共用串口。`A5 5A` 开头的帧按 `len` 收齐，其余帧按 Modbus 帧间隔（2 ms）判断结束。

### 9.2 命令

| cmd | 名称 | 请求 payload | 应答 data | 说明 |
|---|---|---|---|---|
| 1 | `QUERY` | 无 | product u16、hw u16、sw u16、slot u8、state u8 | slot 为当前运行分区；state 为 0 正常，2 试运行中 |
| 2 | `START` | product u16、hw u16、target u8、image_crc32 u32 | 无 | 检查条件、禁止充放电、擦除目标区，擦完才应答 |
| 3 | `DATA` | 固件数据 ≤ 128 B | 无 | packet 从 0 开始，偏移 = packet × 128；不足 128 B 的包视为最后一包 |
| 4 | `FINISH` | 无（packet = 总包数） | 无 | 整区 CRC 校验，写 PENDING，应答后复位 |
| 5 | `ABORT` | 无 | 无 | 取消下载，当前版本不受影响 |

### 9.3 状态码

| 值 | 含义 |
|---|---|
| 0 | 成功 |
| 1 | 参数、型号或目标分区错误 |
| 2 | 设备忙（正在下载，或当前版本还没确认） |
| 3 | 分包顺序错误 |
| 4 | Flash 擦写失败 |
| 5 | 镜像校验失败 |

### 9.4 升级示例：A → B

```mermaid
sequenceDiagram
    participant PC as 上位机
    participant A as App A
    participant BOOT as Bootloader
    participant B as App B
    PC->>A: QUERY
    A-->>PC: 当前为 A，状态正常
    PC->>A: START（目标 B，镜像 CRC32）
    A->>A: 禁止充放电，倒序擦除 B 区
    A-->>PC: OK
    loop 每包最多 128 B
        PC->>A: DATA
        A->>A: 写入并回读
        A-->>PC: OK
    end
    PC->>A: FINISH
    A->>A: 校验 B 区，写 PENDING
    A-->>PC: OK
    A->>BOOT: 系统复位
    BOOT->>BOOT: 校验 B，追加 TRIAL，启动 IWDG
    BOOT->>B: 跳转 B 区
    B->>B: 首次主循环结束，写确认标志和 NORMAL
    PC->>B: QUERY
    B-->>PC: 当前为 B，版本匹配，状态正常
```

## 10. 异常与断电场景

| 场景 | 处理结果 |
|---|---|
| 擦除或下载过程中断电 | 启动原已确认分区 |
| CRC 错误、错误产品、错误分区、包乱序 | 拒绝，当前版本不受影响 |
| PENDING 写入时断电（记录损坏） | 视为没有记录，启动原分区 |
| TRIAL 写入失败或 Info 页已满 | 启动原分区 |
| OTA 试运行期间卡死、异常复位或断电 | 复位后启动原已确认分区 |
| OTA 写确认标志时断电 | 标志无效则回滚；标志有效则启动新版 |
| 确认标志有效，但 `NORMAL` 未写入 | 启动新版，不重复确认 |
| Info 页损坏或回收时断电 | 按两区确认标志选择最新版本 |
| 工厂首次试运行中断，A 区尾仍为空白 | `TRIAL` 记录和镜像校验通过后，重新试运行 A |
| 无已确认分区，且无可试运行镜像 | 安全关断，用 SWD 重新烧录工厂镜像 |

G4 写 Flash 时断电，读取未写完的双字可能触发 ECC 双位错误（NMI）。`OTA_HandleEcc()` 将相关 OTA 数据判为无效，不忽略当前运行区代码的 ECC 错误。

## 11. 构建与烧录

### 11.1 编译一次，链接两次

- App 链接脚本：`ROM ORIGIN = DEFINED(OTA_SLOT_BASE) ? OTA_SLOT_BASE : 0x08001800, LENGTH = 56K - 8`。
- CubeIDE Release 正常构建出 A 区 ELF，后处理脚本复用 `objects.list` 里的目标文件，加 `--defsym=OTA_SLOT_BASE=0x0800F800` 再链接一次得到 B 区 ELF。
- Boot 由后处理脚本直接调用 `arm-none-eabi-gcc` 构建，复用工程的启动文件、`system_stm32g4xx.c`、`syscalls.c` 和 HAL Flash 驱动。

### 11.2 构建产物

| 文件 | 内容 | 用途 |
|---|---|---|
| `BMS_<日期>_<commit>.hex` | 稀疏 HEX，只含非空白双字：Boot、App A、一条 TRIAL(A, 序号 1) 记录 | J-Flash 工厂烧录 |
| `BMS_<日期>_<commit>.bin` | 同样内容的完整 128 KB 镜像 | 仅限能跳过空白双字的烧录方式 |
| `BMS_<日期>_<commit>.ota` | ZIP 包：`manifest.json`、`app_a.bin`、`app_b.bin` | 现场升级 |

`manifest.json` 示例：

```json
{
  "product": "EMB_BMS_G431",
  "sw_version": "1.1",
  "hw_version": "1.0",
  "build_date": "2026-12-17",
  "git_commit": "3b3c76a",
  "images": {
    "A": { "file": "app_a.bin", "address": "0x08001800" },
    "B": { "file": "app_b.bin", "address": "0x0800F800" }
  }
}
```

- 版本号取自 `BMS_SW_VERSION` / `DEF_HW_VERSION`（高 8 位主版本，低 8 位次版本）。
- 上位机根据设备当前运行区选择另一份镜像，**只传一份**。传输时去掉末尾连续的 `0xFF`，CRC 按补齐到 57,336 B 计算。
- 工厂镜像里 A 区还没有确认标志：首次上电由 Boot 直接试运行，App 跑完首次主循环后自行确认，不需要按键。


## 12. 注意事项

- **Flash 擦写**：单 Bank 擦写会阻塞同一 Bank 的取指，可能延迟中断响应。下载期间禁止充放电，每次擦页前喂狗。双 Bank 芯片需确认是否支持跨 Bank 读写并行。
- **复位原因**：App 读取并清除 `RCC->CSR`。正常冷启动检查开机键；试运行、软件复位和看门狗复位跳过检查。
- **不要向空隙写入 `0xFF`**：G4 编程全 `0xFF` 的双字也会写入 ECC 位，可能导致后续确认标志或 Info 记录写入失败。
