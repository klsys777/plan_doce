# 21 自由度灵巧手嵌入式软件架构（EtherCAT 版）
设计文档，更新于 2026-12-03。依据双 GD32H75EYMJ6A 硬件架构编写

## 1. 设计思路

**同一套业务代码，按主、副 MCU 角色配置资源；EtherCAT、CAN FD 和主副串口统一转换为电机控制命令。**

- 主 MCU：管理食指、中指的 8 个电机，采集 2 个 A 型 I²C 和 1 个 B 型 UART 触觉传感器。
- 副 MCU：管理拇指、无名指、小指的 13 个电机，采集 3 个 A 型 I²C 触觉传感器。
- EtherCAT 模式：两个独立从站各自接收指令、上传本地反馈。
- CAN FD 模式：主 MCU 接收整手指令，经串口分发副 MCU 的部分，再汇总两颗 MCU 的电机及触觉反馈上传。
- 第一版建议由上位机负责轨迹规划，MCU 负责分发、反馈与故障管理；电机内部闭环由驱动器完成。

已确定采用 **裸机主循环 + 中断 / DMA + 非阻塞调度**，电机使用 **ZJ CAN FD 协议**，EtherCAT 通信频率为 **1000 Hz（1 ms）**。两颗 MCU 烧录同一份通用固件，启动时读取 PH10（高为主、低为副）并锁定角色。主 MCU 对应原理图 MCU_A / U1，副 MCU 对应 MCU_B / U2；对外上位机 USART2 / RS-485 本期暂不实现，不作为控制入口。

## 2. 软件分层

```mermaid
flowchart TB
    IN["通信入口<br/>EtherCAT / 对外 CAN FD / 主副串口"]
    APP["应用层<br/>来源标识、命令检查、主副路由"]
    MOTOR["电机管理<br/>目标值、反馈、发送调度"]
    TACT["触觉管理：按角色配置<br/>主：2 个 A 型 + 1 个 B 型；副：3 个 A 型"]
    STATE["状态与故障管理<br/>有效性、超时、输出许可"]
    MP["电机协议<br/>厂家报文编码 / 解码"]
    TP["触觉协议<br/>A 型 / B 型数据解析"]
    BUS["通信设备与 BSP<br/>CAN、UART、I²C、ESC / OSPI"]
    HW["GD32 库与硬件"]

    IN <--> APP
    APP <--> MOTOR
    TACT --> APP
    STATE -.-> APP
    STATE -.-> MOTOR
    MOTOR <--> MP
    TACT <--> TP
    MP <--> BUS
    TP <--> BUS
    IN <--> BUS
    BUS <--> HW
```

业务模块不直接拼厂家报文或操作外设寄存器。软件分层表示职责边界，不要求每层都单独建文件，外设寄存器操作仍由 BSP 完成。

## 3. 主、副 MCU 分工

| 功能 | 主 MCU | 副 MCU |
| --- | --- | --- |
| 本地电机 | ID 6～13，共 8 个 | ID 1～5、14～21，共 13 个 |
| 手指 CAN | CAN1：食指；CAN2：中指 | CAN0：拇指；CAN1：无名指；CAN2：小指 |
| 对外 CAN FD | CAN0，整手命令入口与反馈出口 | 无 |
| EtherCAT | 从站 1，本地 8 电机、2 个 A 型及 1 个 B 型触觉 | 从站 2，本地 13 电机、3 个 A 型触觉 |
| 主副串口 | UART7：分发副 MCU 指令，接收其电机和触觉反馈 | UART7：接收主 MCU 指令，返回本地电机和触觉反馈 |
| A 型触觉采集 | I²C1 / CN5、I²C2 / CN6，各接 1 个 | I²C0 / CN7、I²C1 / CN8、I²C2 / CN9，各接 1 个 |
| B 型触觉采集 | 1 个 B 型接单路串口（暂按 USART0，待硬件确认）；USART1 / USART5 / UART3 预留 | 无 |
| 对外上位机 RS-485 | USART2 + 收发器，本期暂不实现 | 无 |
| 保护 | 管理本地输出及上行、串口异常 | 独立检测指令超时并管理本地输出 |

主副 UART7 与 B 型触觉串口独立。EtherCAT 模式下，副 MCU 的周期电机指令直接来自自己的从站，不经主 MCU 转发。

## 4. 两种模式的数据流

### 4.1 EtherCAT 模式

```mermaid
flowchart TB
    H["外部 EtherCAT 主站"]
    E1["从站 1：RxPDO → 统一命令"]
    E2["从站 2：RxPDO → 统一命令"]
    M["主 MCU：检查与调度"]
    S["副 MCU：检查与调度"]
    M8["2 路 CAN ↔ 8 个电机"]
    M13["3 路 CAN ↔ 13 个电机"]
    T["主 MCU：2 个 A 型 + 1 个 B 型触觉"]
    TS["副 MCU：3 个 A 型触觉"]
    F1["从站 1：电机与触觉 → TxPDO 映像"]
    F2["从站 2：电机与触觉 → TxPDO 映像"]

    H --> E1 --> M --> M8
    H --> E2 --> S --> M13
    M8 --> F1 --> H
    M13 --> F2 --> H
    T --> F1
    TS --> F2
```

RxPDO 表示从站接收的过程数据，TxPDO 表示从站发送的过程数据。

- **周期数据**：RxPDO 为控制字 + 每电机目标位置；TxPDO 为状态字、电机实际位置、触觉、心跳和故障位。字段、偏移与取值见 [EtherCAT-PDO映射说明.md](EtherCAT-PDO映射说明.md)。
- **非周期参数**：拟新增 CoE / SDO 异步电机参数服务；慢操作不占用周期回调等待电机。
- 两个角色分别定义对应 PDO；主站按关节 ID 和传感器 ID 合并两从站反馈。从站 1 的 PDO 包含 2 个 A 型和 1 个 B 型触觉，从站 2 的 PDO 包含 3 个 A 型触觉；触觉不依赖主副串口转发即可分别上报。


### 4.2 CAN FD 模式

```mermaid
flowchart TB
    H["外部 CAN FD 控制器"]
    R["主 MCU：解析整手指令、按关节路由"]
    M["主 MCU 本地 8 电机"]
    L["主副串口：命令 / 反馈"]
    S["副 MCU 本地 13 电机"]
    T["主 MCU 本地：2 个 A 型 + 1 个 B 型触觉"]
    TS["副 MCU 本地：3 个 A 型触觉"]
    F["主 MCU：汇总状态并经 CAN FD 上传"]

    H --> R
    R --> M --> F
    R --> L --> S
    S --> L --> F
    TS --> L
    T --> F --> H
```

主副串口需定义帧长度、消息类型、会话 / 序号、CRC、心跳和超时。反馈载荷包含副 MCU 的 13 电机及 3 个 A 型触觉

EtherCAT 路径的 TxPDO 映像由 hand_controller 持有；CAN FD 入口落地时，由它自己的缓存和汇总承担整手数据，不与 EtherCAT 共用数据结构。

### 4.3 EtherCAT 路径完整数据流

各外设数据经解析后直接进入 hand_controller：RxPDO 到达即解析并登记电机事务，电机应答和触觉样本到达即写入 TxPDO 映像，每个 TxPDO 帧把映像整块复制给 ESC。hand_controller 不保存整手快照，也不为 PDO 另设中转副本。

**下行（命令 → 电机）**

以下按当前固件的业务调用路径展开。缩进表示调用层级，方括号标出分支条件。SSC 根据同步配置触发 PDO 映射；CAN 邮箱由主循环单独推进。

```text
PDO_OutputMapping()                               // SSC 收到本机 RxPDO
    HW_EscReadIsr()                               // 从 ESC 读到过程数据缓冲区
    APPL_OutputMapping()
        Hand_Controller_ProcessRxPdo()            // 直接解析 RxPDO：首槽控制字，其后每电机一槽目标位置
            Hand_Controller_HandleCommand()       // 控制字变化时处理一次（见 §6）
                [ENABLE / DISABLE] Hand_Controller_StartBatch()  // 撤销未发帧，登记本机全部电机的控制字批次
            对每个本机节点按以下优先级选一项：
                [有待发控制字] Motor_Manager_Write()  // 登记使能或失能写事务
                [轮到反馈读]   Motor_Manager_Read()   // 读位置 / 状态字 / 模式 / 错误码，四个对象轮转
                [运行中]       Motor_Manager_Write()  // 写目标位置；该节点已有未发出的位置帧则就地覆盖
            心跳加一

Motor_Manager_Write() / Motor_Manager_Read()
    Motor_Manager_TxnClaim()                      // 尝试占用该节点的事务槽（每节点最多一个在途事务）
    Motor_ZhiJing_EncodeWrite() / EncodeGet()     // 编码 ZJ 请求
    Motor_Manager_TxnCommit()

Motor_Manager_Poll()                              // main() 主循环，逐节点推进
    Motor_Manager_PollNode()
        [待发送] BSP_Canfd_Send()                  // 向 CAN 邮箱提交已编码帧
        [超时或发送失败] Motor_Manager_Finish()    // 结束事务；控制字失败回报 Hand_Controller_ProcessFeedback()
```

**上行（电机 / 触觉 → 主站）**

```text
BSP_Canfd_IrqHandler()                            // CAN 中断：把收到的帧放入本总线接收缓冲

BSP_Canfd_RxPump()                                // main() 主循环：取出缓冲帧
    Motor_Manager_OnFrame()
        Motor_ZhiJing_Decode()                    // 解码节点、对象和应答类型
        [与在途事务匹配] Motor_Manager_Finish()
            Hand_Controller_ProcessFeedback()
                [控制字应答] 推进使能 / 失能批次；失败则本机视为未使能
                [位置应答]   写入映像对应电机的位置槽（低 4 字节）
                [错误码应答] 置位或清除映像故障位
                [其余对象]   不存储

Tactile_Manager_Poll()                            // main() 主循环：推进本机采集
    Tactile_Manager_APoll()                       // A 型 I²C，分多轮推进收发
        [接收完成] Tactile_Manager_AFinish()
            Tactile_Manager_AVerifyRsp()
            [校验通过] Hand_Controller_SetTactileA()  // 48 字节载荷直接写入映像触觉槽
    Tactile_Manager_BPoll()                       // B 型串口，仅主板启用
        [收齐样本] Hand_Controller_SetTactileB()   // 32 字节载荷直接写入映像触觉槽

PDO_InputMapping()                                // SSC 准备本机 TxPDO
    APPL_InputMapping()
        Hand_Controller_PublishTxPdo()            // 刷新状态字，映像整块复制到 TxPDO
    HW_EscWriteIsr()                              // 写回 ESC，供主站读取
```

模块间直接按函数名调用，不注册回调、不注入接口：`BSP_Canfd_RxPump()` 调 `Motor_Manager_OnFrame()`，motor_manager 调 `BSP_Canfd_Send()`、`systick_ms_get()` 和 `Hand_Controller_ProcessFeedback()`，tactile_manager 调 `Hand_Controller_SetTactileA / B()`。`Hand_Controller_ProcessFeedback()` 只在 `Motor_Manager_Finish()` 的关中断区内运行，自身不再加临界区。

主循环每轮依次调用 `MainLoop()`、`BSP_Canfd_RxPump()`、`Motor_Manager_Poll()`、`Tactile_Manager_Poll()`。电机应答和触觉样本各自直接更新映像；TxPDO 映射读取当时已有的数据，失败的触觉样本被丢弃，映像保留上一完整样本。




## 5. 主流程与调度

### 5.1 初始化与调用关系

以下只展示关键调用关系；除 SSC 现有入口与已实现的 hand_controller / motor_manager / tactile_manager 外，其余模块名为设计名称。

```text
main()
├─ 初始化时钟、MPU / Cache（DMA 缓冲区置于非缓存区）和角色识别 GPIO，保持禁止运动
├─ 等待电平稳定、连续采样并锁定角色；失败则进入配置故障
├─ 根据锁定角色加载映射，初始化外设、通信缓冲与命令来源状态
├─ 初始化电机管理、状态管理；两颗 MCU 按角色初始化本地触觉
├─ 初始化 EtherCAT：HW_Init() → MainInit()，同时保留 CAN FD / 主副串口入口
└─ 主循环
   ├─ 通信处理：持续调用 MainLoop()，并有界处理 CAN FD / 主副串口事件
   ├─ 状态检查：指令有效期、设备在线和输出许可
   ├─ 控制调度：提交完整命令，推进本地 CAN 发送
   ├─ 反馈处理：解析电机回复并更新本地状态
   ├─ 触觉调度：两颗 MCU 按采样周期推进本地 I²C，主 MCU 另推进 B 型串口
   └─ 状态发布：EtherCAT 路径由 TxPDO 映像随每个 TxPDO 帧发布；CAN FD 和主副串口的汇总待实现

中断 / DMA：收帧、记录时间、更新完成标志或投递事件
            → 主循环解析和处理业务
```

### 5.2 EtherCAT 回调边界

SSC 在 `PDO_OutputMapping()` 中读取 ESC 输出并调用 `APPL_OutputMapping()`，后者把过程数据交给 `Hand_Controller_ProcessRxPdo()` 解析并登记电机事务；在 `PDO_InputMapping()` 中调用 `APPL_InputMapping()`，后者由 `Hand_Controller_PublishTxPdo()` 把反馈映像整块复制到 TxPDO 再写回 ESC。两个回调各只有一行，过程数据布局由 hand_controller 掌握。当前 `APPL_Application()` 为空。

| CAN / UART / I²C 中断 | 收发搬运和事件通知，不执行整手业务 |

### 5.5 ZJ CAN FD 协议适配要点

参考 [ZJ-关节模组CANFD通信协议.md](电机协议/ZJ-关节模组CANFD通信协议.md)，该协议仍在修订，以下作为当前适配基线。

| 项目 | 当前协议与软件处理 |
| --- | --- |
| 链路 | 11 位标准 ID、CAN FD、BRS；仲裁段 1 Mbit/s、数据段 2 Mbit/s，采样点目标均为 83.3%，需按时钟配置复核 |
| 帧格式 | 普通对象 8 字节、PID 对象 16 字节；小端编码。16 字节对应 DLC 编码 0xA，不把长度与 DLC 混用 |
| 节点映射 | ZJ 协议允许 Node ID 0～21；本项目使用 0～20，对应整手逻辑 ID 1～21；通过配置表转换 |
| 控制 | 使能 / 失能、故障复位；CSP 位置、CSV 速度、CST 电流；切换模式在失能状态执行并读回确认；MIT 暂未实现 |
| 反馈 | 位置、速度、电流、状态和错误码按对象读取；写入应答只说明对象已接受，不代表运动完成 |
| 单位 | 位置示例为度、速度为 RPM、电流为 mA；0x6071 / 0x6077 当前按电流处理，不直接作为 N·m 力矩；符号和范围随修订确认 |
| 应答关联 | 按 CAN 通道、Node ID、TYPE 和 INDEX 匹配；初版建议每节点最多一个待应答事务，异步推进，禁止无界等待 |
| 协议缺口 | 心跳载荷 / 周期、通信超时动作、目标执行时刻未完整定义；超时后同类重试的迟到应答难以区分，不承诺严格逐周期关联 |

拇指的五电机总线若每周期对每个电机写一个目标并读位置、速度、电流，按每请求一个应答计算，共 **5 ×（2 + 3 × 2）= 40 帧 / 周期**。若要求 1 kHz，就是单总线每秒 40000 帧；必须计算线速占用并测量电机应答延迟，不能只按 8 字节载荷估算。

## 6. 命令、反馈与故障管理

统一维护三类数据：

| 数据 | 内容与归属 |
| --- | --- |
| 关节映射 | 整手 ID → 主副角色 → CAN 通道 → 电机地址；两颗 MCU 共用配置定义 |
| 电机目标与反馈 | 每颗 MCU 管理自己的 8 / 13 个电机；主 MCU 在 CAN FD 模式额外缓存副 MCU 反馈 |
| 触觉与系统状态 | 主 MCU 采集 2 个 A 型和 1 个 B 型，副 MCU 采集 3 个 A 型；主 MCU 在 CAN FD 路径缓存副 MCU 触觉以汇总 6 个传感器；各 MCU 独立维护本地状态字与故障位 |

EtherCAT 路径下，每颗 MCU 的 hand_controller 只拥有本地数据：本地电机的目标处理、批次状态和一份 TxPDO 映像（本地电机位置、本地触觉、心跳、故障位）。主 MCU 的本地电机为 ID 6～13，触觉为 2 个 A 型和 1 个 B 型；副 MCU 的本地电机为 ID 1～5、14～21，触觉为 3 个 A 型。两从站的 TxPDO 各自只发布本地数据，由主站按关节和传感器编号合并。

CAN FD 路径落地时，主 MCU 需额外缓存副 MCU 经串口回传的电机和触觉反馈，汇总为 21 电机、6 触觉的整手数据后上传；该缓存属于 CAN FD 路径，不改变传感器采集归属，也不借用 EtherCAT 的映像。

**控制字**：低 16 位，值变化时处理一次，被忽略的命令不排队。

| 命令 | 值 | 行为 |
| --- | --- | --- |
| IDLE | 0 | 运行中则回空闲、停止下发目标 |
| ENABLE | 1 | 向本机全部电机各写一次使能；运行中或忙时忽略 |
| DISABLE | 2 | 向本机全部电机各写一次失能；任何状态都生效，并抢占在途批次 |
| RUN | 3 | 已使能且不忙时进入运行，周期下发目标位置；否则忽略 |
| CLEAR_ERROR | 4 | 预留，未实现 |

**状态字**：0 空闲、1 运行、2 故障、3 忙（批次在途），优先级为忙 > 故障 > 运行 > 空闲。状态字回到非忙只表示批次结束，不代表成功：任一电机拒绝或不应答（本期不重试）即视为未使能，之后 RUN 被忽略。


在 EtherCAT 模式，主站负责跨从站的整手停机协调，两颗 MCU 各自执行本地保护；CAN FD 模式由主 MCU 发起跨板协调，副 MCU 同时独立监测串口超时后本地广播急停。

## 7. 文件结构

同名 `.c/.h` 合并展示。下列为目标结构：复用现有 EtherCAT 文件，其余模块在固件适配时逐步整理。

```text
User/
├─ main.c                       启动、角色锁定、初始化与主循环入口
├─ App/
│  ├─ hand_controller.c/.h      命令直达与 TxPDO 映像所有者：RxPDO 解析、控制字与批次、反馈与触觉写入映像、TxPDO 发布
│  ├─ safety_manager.c/.h       输出许可、超时与故障处理（暂不实现）
│  └─ diagnostics.c/.h          周期时序、总线占用与故障计数（暂不实现）
├─ Device/
│  ├─ motor_manager.c/.h        电机事务引擎：写 / 读事务、应答对号、位置帧覆盖
│  ├─ tactile_manager.c/.h      按角色采集本地 I²C / UART 触觉，样本直接写入 TxPDO 映像
│  └─ serial_link.c/.h          主副串口命令及电机 / 触觉反馈、组帧与心跳（暂不实现）
├─ Protocol/
│  ├─ canfd_protocol.c/.h       对外 CAN FD 编解码（直接操作本路邮箱，暂不实现）
│  ├─ motor_protocol.h          协议公共类型：kind 语义与应答结构
│  └─ motor_protocol_zhijing.c/.h  指境 CAN FD 编解码原语
├─ Config/
│  └─ hand_config.c/.h          公共类型；角色引脚、外设、通信参数、关节映射与限位
├─ BSP/                         GPIO、CAN、UART、I²C 硬件适配；对外 RS-485 暂不实现
└─ ethercat/
   ├─ EMB_DexHand.c/.h          SSC 应用回调：PDO 映射入口
   ├─ EMB_DexHandObjectsPrimary.h / Secondary.h  两角色对象字典与 PDO 定义
   ├─ ecat_def.h               SSC 功能与过程数据容量配置
   └─ 其余 SSC 文件             保留：状态机、同步、CoE / SDO 等协议栈

Firmware/                      GD32 库、ESC 驱动库与 CMSIS
ESI/                           与主、副角色及 EEPROM 匹配的从站描述
MDK-ARM/                       一个通用固件编译目标，主副烧录相同产物
```

### 通用固件与角色锁定

两颗 MCU 使用相同固件，采用 PH10（球位 T13）识别角色：**高电平 1 为主 MCU，低电平 0 为副 MCU**。

- 角色由启动阶段 `Hand_Config_SetRole` 一次写入，其他模块经 `Hand_Config_Role()` 只读；只有上电 / 复位才重新识别。
- 通用固件包含两套角色资源及对象字典 / 映射配置，须在 SSC 初始化前选定并锁定。


