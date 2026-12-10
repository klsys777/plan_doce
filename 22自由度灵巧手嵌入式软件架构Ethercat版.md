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
| 主副串口 | UART7：转发命令给副 MCU，接收其实际值、错误位和触觉 | UART7：接收主 MCU 命令并执行，回传实际值、错误位，上传触觉 |
| A 型触觉采集 | I²C1 / CN5、I²C2 / CN6，各接 1 个 | I²C0 / CN7、I²C1 / CN8、I²C2 / CN9，各接 1 个 |
| B 型触觉采集 | 1 个 B 型接单路串口（暂按 USART0，待硬件确认）；USART1 / USART5 / UART3 预留 | 无 |
| 对外上位机 RS-485 | USART2 + 收发器，本期暂不实现 | 无 |
| 保护 | 管理本地输出及上行；CAN FD 模式下检测副机离线并置错误位 | 管理本地输出；不检测主机失联 |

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

主副串口只搬运字节：帧头区分发送方，帧为 `帧头 | len | type | payload`，无校验、无序号，帧格式见 [Dexterous_Hand-主副Serial协议.md](Dexterous_Hand-主副Serial协议.md)。副 MCU 回传 13 电机的实际值、错误位和 3 个 A 型触觉；主 MCU 每 500 ms 发一帧状态作为心跳。

EtherCAT 将角度写入 `s_tx[s_layout.pos_slot[node]]` 的低 4 字节，位置槽由 `hand_config.c` 的本机节点顺序决定（槽 0 为状态字）。CAN FD 用独立的 `s_fd_actual[node]` 保存当前模式的实际值。

### 4.3 EtherCAT 路径完整数据流

两颗 MCU 各自解析本机的 RxPDO，运行目标在 PDO 回调内直接尝试提交到电机 CAN 邮箱。CAN 接收中断先收帧，主循环再解析应答并更新本机 TxPDO 映像。下一次输入映射发布当时可用的反馈。

**下行（命令 → 电机）**

```text
PDO_OutputMapping() → HW_EscReadIsr() → APPL_OutputMapping()
    Hand_Controller_ProcessRxPdo(rxpdo)
        首个 8 字节槽的低 16 位 → Hand_Controller_HandleCommand(command)
        [使能 / 失能] Hand_Controller_StartBatch() 设置本机节点的 to_send 位
        按 s_local.order 遍历本机电机，每节点每拍最多尝试一项
            [to_send 有位] Motor_Manager_SetCtrlWord(node, word)
                邮箱接受后清 to_send，置 waiting；未接受则保留到下拍
            [无待发控制字且处于 RUN] 从第 1+i 槽的低 4 字节取 float 角度
                Motor_Manager_SetPosition(node, deg) → Motor_Manager_Send(MAP_TARGET_POS, node, &deg)
                本拍未提交则跳过，下拍使用新 RxPDO 的目标
        本机 RxPDO 心跳计数加一

Motor_Manager_Send(kind, node, val)
    Hand_Config_BusOf(node) → 本机 CAN 通道；在临界区检查该节点是否已在等应答
    [写请求] Motor_ZhiJing_Target(bus, node, kind, val)
        8 字节标准帧：02 | 对象索引低字节、高字节 | 对象值 | 剩余字节补零
        BSP_Canfd_Send(bus, 0x0E0 + node, frame, 8)
            mb = 8 + (can_id % 8)；检查该邮箱的硬件 CODE
            [忙] 返回 BUSY；[空闲] BSP_Canfd_TxMailboxTrigger() → can_mailbox_config()
    [邮箱接受] 记录对象和 sent_at_ms，置 waiting；每个节点最多一个在途事务
    [节点忙、参数无效或邮箱未接受] 返回 false
```

**上行（电机 / 触觉 → 主站）**

```text
BSP_Canfd_IrqHandler()                            // CAN 中断：把收到的帧放入本总线接收缓冲

BSP_Canfd_RxPump()                                // main() 主循环：取出缓冲帧
    Motor_Manager_OnFrame()
        Motor_ZhiJing_Decode()                    // 解码节点、对象和应答类型
        [与在途事务匹配] Motor_Manager_Finish()
            Hand_Controller_ProcessFeedback()
                [控制字应答] 推进使能 / 失能批次；失败则本机视为未使能；成功应答带当前位置，写位置槽
                [成功写应答] 应答带当前位置，写入映像对应电机的位置槽（低 4 字节）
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


主循环先处理 EtherCAT，再取 CAN 接收帧、推进电机事务和触觉采集，完整顺序见 §5.1。若本轮输入映射早于 CAN 应答处理，新位置在下一次 TxPDO 发布时可见。

### 4.4 CAN FD 路径完整数据流

主 MCU 将外部目标换算为电机单位：本机节点逐个投递，副机节点按副机槽序直接写入 UART7 载荷。每个电机只有一个待发运动目标；已提交邮箱、正在等待应答的事务不受覆盖影响。上位机查询实际值时读取主机的 `s_fd_actual[node]`：本机节点来自电机应答，副机节点来自最近一次串口 `ACTUAL` 回包。

**下行（CAN FD 命令 → 电机）**

```text
BSP_Canfd_IrqHandler()                            // CAN0 中断：29 位扩展帧放入接收环

BSP_Canfd_RxPump()                                // main() 主循环：取出缓冲帧
    [扩展帧] Canfd_Protocol_OnFrame()             // 仅主 MCU；dir=1 或 device_id 不符丢弃
        Hand_Controller_FdHost()                  // 进入 / 保持活动期（1 s）
        [写命令 0x00~0x05、0x48] Canfd_Protocol_OnWrite()
            长度检查、模式值范围检查              // 不足 / 非法：使能类回状态 1，目标值写入忽略
            [位置 / 速度 / 扭矩] Canfd_Protocol_OnTarget()
                协议单位 → 电机单位                // 0.01° → 度；速度原值 RPM；6.5 mA → mA
                [本机] Hand_Controller_FdTarget(kind, node, value) → Motor_Manager_Post()；本机单关节到此结束
                [涉及副机] 换算结果直接写入 channel + 13 个 float 槽；单关节只填对应槽，其余为 0
                    Serial_Link_Push() → UART7 发送环；0xA5 / 0x02 位置、0x03 速度、0x04 扭矩
            [使能 / 失能 / 模式 / 清错]
                CAN FD 的 0x02 + 模式值 → 控制 cmd 0x02～0x04 // 模式值并入 cmd；使能 / 失能 / 清错 cmd 不变
                Hand_Controller_FdControl(cmd, channel)       // 模式变化时清零该节点 ACTUAL，由所属 MCU 丢弃其待发运动目标；重复设置同一模式不清读数或目标，仍投递模式命令
                [涉及副机] Serial_Link_Push() → UART7 发送环；0xA5 / 0x01：cmd、channel
                登记待回复，由 Canfd_Protocol_Poll() 在应答齐后回（见上行）
    [标准帧] Motor_Manager_OnFrame()              // 本机电机应答，同 §4.3

Motor_Manager_Poll()                              // main() 主循环，逐节点
    [待答已达 20 ms] Motor_Manager_Finish() 释放节点
    [节点空闲且有 Post 值] Motor_Manager_Flush()
        控制字 > 模式 > 运动目标，每轮每节点至多选一项
        按待发类型取值
            Motor_Manager_Send() → Motor_ZhiJing_Target() → BSP_Canfd_Send()，同 §4.3
        邮箱接受后清对应待发位；未接受的运动目标可由同节点任一新运动目标覆盖

Hand_Controller_FdPoll()                          // 控制类请求在 50 ms 内未收齐时结束等待

Serial_Link_Poll()                                // main() 主循环
    Serial_Link_RxPoll()                          // 收 UART7，见上行
    主：每 500 ms 发状态帧，并做副机离线判定；副：活动期内每 3 ms 上传触觉
    Serial_Link_TxPoll()                          // 发送环 → UART7 DMA
```

**上行（电机 / 副 MCU → CAN FD 应答）**

```text
BSP_Canfd_RxPump()
    Motor_Manager_OnFrame()                       // 本机电机应答
        [与在途事务匹配] Motor_Manager_Finish()
            Hand_Controller_ProcessFeedback()
                [成功写应答] DATA 角度写入本机 TxPDO 位置槽；当前为位置模式时，同时写 s_fd_actual[node]
                Hand_Controller_FdReply()
                    [控制字 / 模式应答] 清除应答等待位，失败置失败位
                [成功读取错误码] Hand_Controller_UpdateError() 更新驱动器错误码缓存和本机故障位

Serial_Link_Poll() → Serial_Link_RxPoll()         // UART7，只认对端帧头，收齐一帧即处理
    副 MCU（收 0xA5）→ Serial_Link_OnHostFrame()：
        [控制帧 0x01]
            Hand_Controller_FdHost()
            Hand_Controller_FdControl()               // 只执行 channel 涉及的本机节点
            0x5A / 0x04：控制应答，只有状态 2 字节
        [目标帧 0x02 位置 / 0x03 速度 / 0x04 扭矩]
            Hand_Controller_FdHost()
            Hand_Controller_FdTarget(kind, node, value)  // 按副机槽序读取，仅投递 channel 选中的节点；不展开为整手数组
            立即组 ACTUAL：2 字节状态 + 按副机节点顺序读取的 13 个 s_fd_actual 值（float）；新目标仅已登记
        [状态帧 0x05，active = 1]
            Hand_Controller_FdHost()
            0x5A / 0x02：状态 2 字节 + Hand_Controller_LocalError() 的本机故障位（2 字节）
        Serial_Link_Poll()  [活动期内每 3 ms]
            Hand_Controller_GetTactileA() × 3         // 从映像拷出 A3～A5，与 TxPDO 发布是同一份
            0x5A / 0x03：状态 2 字节 + 144 字节触觉
    主 MCU（收 0x5A）→ Serial_Link_OnPeerFrame()：
        刷新副机在线时刻
        Hand_Controller_FdPeerOk()                    // 状态位为 0 的节点：使能 / 模式写成功
        [实际值帧 0x01] Hand_Controller_FdSetActual() 将各 float 原样写入主机 s_fd_actual[node]
        [错误帧 0x02]   副机错误位
        [触觉帧 0x03]   缓存 144 字节（CAN FD 读触觉 0x14 暂未实现）
        [控制应答 0x04] 只有状态位，上面的 FdPeerOk 已处理
        Serial_Link_Poll()
            [活动期内 1500 ms 收不到副机任何帧] 副机离线

Canfd_Protocol_OnFrame()                          // 读 / 配置命令即时应答，不等电机
    [0x10~0x12] Canfd_Protocol_OnRead()           // 缓存 → 协议单位；只有与当前模式一致的那一项有值，其余读回 0
    [0x13]      整手 2 字节：本机电机错误码映射成协议错误位
    [0x40 / 0x41] Canfd_Protocol_OnConfig()       // len = 0 读当前值，否则只校验范围；保存命令回状态 2
    [0x44 / 0x45] Canfd_Protocol_OnDeviceInfo() / OnVersion()
    [0x42 / 0x46 / 0x47 / 0x49] 回状态 2
        Canfd_Protocol_Reply()                    // 响应 ID = 请求 ID | 0x200000，补齐到合法 DLC
            BSP_Canfd_SendExt()                   // 邮箱 1～4，返回本次提交结果

Canfd_Protocol_Poll()                             // main() 主循环，仅主 MCU
    [有待回复] Hand_Controller_FdAck()
        [应答齐 / 50 ms 超时] Canfd_Protocol_Reply()   // 状态 0 / 2；邮箱全忙则保留，下一轮重发
```

**报文示例：副机内部节点 2，目标 90°，实际反馈 42.5°**

假设设备号为 1、节点处于位置模式、初始反馈为 0°。外部通道从 1 编号，内部节点从 0 编号；`0x00002063` 选中节点 2，`0x00002062` 选中节点 1。下表为按协议推导的示例。

| 顺序 | 链路 | 报文及落点 |
| --- | --- | --- |
| 1 | 上位机 → 主 MCU，扩展帧 | `0x00002063 / 28 23`。小端 `0x2328 = 9000`，按 `0.01°` 换算为 `90°`。写目标无外部应答。 |
| 2 | 主 MCU → 副 MCU，UART7 | `A5 35 02 03` 后接 13 个 float。通道 3 选中第 3 项，`00 00 B4 42` 表示 `90.0f`。副机登记目标，立即组 `5A 36 01` 实际值包，该节点此时仍为 `0°`。 |
| 3 | 副 MCU ↔ 电机，CAN0 标准帧 | 副机发送 `0x0E2 / 02 7A 60 00 00 B4 42 00`；电机回复 `0x102 / 82 7A 60 00 00 2A 42 00`。字节 3～6 为 `42.5f`。 |
| 4 | 副机本地 | 匹配应答后，`42.5°` 写入 `s_tx[3]` 低 4 字节，供下次 TxPDO 发布。节点 2 处于位置模式，副机还将 `42.5f` 写入 `s_fd_actual[2]`。 |
| 5 | 副 MCU → 主 MCU，UART7 | 下次收到目标包时，副机读取已有反馈并回 `5A 36 01`。若第 3 个 float 仍为 `42.5f`，主机解析后将它写入自己的 `s_fd_actual[2]`。外部读位置仅查询主机缓存。 |
| 6 | 上位机 ↔ 主 MCU，扩展帧 | 发 `0x00002203` 读位置。缓存更新后回 `0x00202203 / E8 01 00 00 00 00 00 00`：`42.5 / 0.087` 截为 `488`。缓存更新前读到上一次回传值。 |

## 5. 主流程与调度

### 5.1 初始化与调用关系

电机 CAN 与对外 CAN FD 共用初始化入口。固定邮箱和事务超时属于电机路径；主 MCU 的 CAN0 独立处理对外扩展帧。

```text
main()
    锁定主 / 副角色并初始化应用映像
    BSP_Canfd_Init(CAN0 / CAN1 / CAN2)
        [主 MCU、CAN0] 对外扩展帧：MB0 收，MB1～4 发
        [电机通道] MB8～15 初始化为 TX inactive
    Motor_Manager_Init() → 本机各节点在 MB[node % 8] 配置 0x100 + node 应答接收邮箱
    初始化本机触觉、主副串口和 EtherCAT（HW_Init → MainInit）
    主循环按顺序执行
        MainLoop()                  SSC 服务；PDO 映射随同步配置触发
        BSP_Canfd_RxPump()          标准帧进入电机应答处理，扩展帧进入对外协议
        Motor_Manager_Poll()        检查应答超时，发送 Post 保留的最新值
        Tactile_Manager_Poll()      推进 A 型采集，主 MCU 同时推进 B 型采集
        Hand_Controller_FdPoll()    检查 CAN FD 控制批次的应答期限
        Serial_Link_Poll()          处理主副帧和串口发送
        [仅主 MCU] Canfd_Protocol_Poll() 提交延迟控制应答
```

## 6. 命令、反馈与故障管理

统一维护三类数据：

| 数据 | 内容与归属 |
| --- | --- |
| 关节映射 | 整手 ID → 主副角色 → CAN 通道 → 电机地址；两颗 MCU 共用配置定义 |
| 电机目标与反馈 | 每颗 MCU 管理自己的 8 / 13 个电机；主 MCU 在 CAN FD 模式额外缓存副 MCU 反馈 |
| 触觉与系统状态 | 主 MCU 采集 2 个 A 型和 1 个 B 型，副 MCU 采集 3 个 A 型；主 MCU 在 CAN FD 路径缓存副 MCU 触觉以汇总 6 个传感器；各 MCU 独立维护本地状态字与故障位 |

EtherCAT 路径下，每颗 MCU 的 hand_controller 只拥有本地数据：本地电机的目标处理、批次状态和一份 TxPDO 映像（本地电机位置、本地触觉、心跳、故障位）。主 MCU 的本地电机为 ID 6～13，触觉为 2 个 A 型和 1 个 B 型；副 MCU 的本地电机为 ID 1～5、14～21，触觉为 3 个 A 型。两从站的 TxPDO 各自只发布本地数据，由主站按关节和传感器编号合并。

串口 `ACTUAL` 按节点透传当前模式的实际值，单位由模式决定。当前 ZJ 写应答提供角度，因此本机仅在位置模式下用该应答更新 `s_fd_actual`；切到速度或力矩模式后，该项为 0，等待对应物理量的反馈。主机另由 `serial_link` 保存副机错误位和最近一包触觉。

**控制字**：低 16 位，值变化时处理一次，被忽略的命令不排队。

| 命令 | 值 | 行为 |
| --- | --- | --- |
| IDLE | 0 | 运行中则回空闲、停止下发目标 |
| ENABLE | 1 | 向本机全部电机各写一次使能；运行中或忙时忽略 |
| DISABLE | 2 | 向本机全部电机各写一次失能；任何状态都生效，并抢占在途批次 |
| RUN | 3 | 已使能且不忙时进入运行，周期下发目标位置；否则忽略 |
| CLEAR_ERROR | 4 | 预留，未实现 |

**状态字**：0 空闲、1 运行、2 故障、3 忙（批次在途），优先级为忙 > 故障 > 运行 > 空闲。状态字回到非忙只表示批次结束，不代表成功：任一电机拒绝或不应答（本期不重试）即视为未使能，之后 RUN 被忽略。


在 EtherCAT 模式，主站负责跨从站的整手停机协调，两颗 MCU 各自执行本地保护；CAN FD 模式由主 MCU 发起跨板协调，主 MCU 在活动期内检测副 MCU 离线并置电机掉线、传感器掉线错误位；副 MCU 不检测主机失联。

## 7. 文件结构

同名 `.c/.h` 合并展示。下列为目标结构：复用现有 EtherCAT 文件，其余模块在固件适配时逐步整理。

```text
User/
├─ main.c                       启动、角色锁定、初始化与主循环入口
├─ App/
│  ├─ hand_controller.c/.h      RxPDO 解析、控制字与批次、反馈与触觉写入 TxPDO 映像并发布；CAN FD 模式管理、控制请求应答跟踪、电机实际值与错误码缓存
│  ├─ safety_manager.c/.h       输出许可、超时与故障处理（暂不实现）
│  └─ diagnostics.c/.h          周期时序、总线占用与故障计数（暂不实现）
├─ Device/
│  ├─ motor_manager.c/.h        电机读写事务与应答匹配；CAN FD 按节点分别保存待发控制字、模式和唯一运动目标
│  ├─ tactile_manager.c/.h      按角色采集本地 I²C / UART 触觉，样本直接写入 TxPDO 映像
│  └─ serial_link.c/.h          主副串口组帧、入队、收发与分派；心跳、副机反馈和触觉上传、离线判定
├─ Protocol/
│  ├─ canfd_protocol.c/.h       对外 CAN FD 编解码与单位换算；本机运动目标逐节点投递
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


