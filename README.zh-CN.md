# P4-CAN 中文入门与 CAN 诊断说明

这套固件面向 **ESP32-P4/C6** 方案。P4 负责处理三路 CAN 并运行网页仪表盘，C6 通过 ESP-Hosted 提供 Wi-Fi，三路 CAN 各有独立的收发器。仓库已经提供简体中文仪表盘，这份说明补充硬件分工、数据流和诊断术语。[英文 README](README.md) · [中文仪表盘模拟页面源码](zh-CN/dashboard_demo.zh-CN.html)

P4-CAN 与 LilyGO T-2CAN 使用各自的固件。英文 README 提到的上游 T2CAN Releases 是 Android 仪表盘 App 的发布位置。手机网页显示的 Wi-Fi 状态和车载 CAN 状态也属于不同的通信路径。网页能打开，只能确认浏览器能连接设备的网页服务。[英文 README](README.md) · [中文仪表盘源码](zh-CN/dashboard_source.zh-CN.html)

## 三路 CAN 怎么看

CAN 是电子控制单元（ECU）之间传送报文的总线。一条数据帧带有标识符（CAN ID）和数据字节。收发器处理电信号，CAN 控制器理解报文格式并维护协议状态，P4 固件读取这些信息并整理成诊断数据，再由仪表盘显示。[CiA 经典 CAN 说明](https://www.can-cia.org/can-knowledge/can-cc) · [乐鑫 ESP32-P4 TWAI 文档](https://docs.espressif.com/projects/esp-idf/en/latest/esp32p4/api-reference/peripherals/twai.html)

```mermaid
flowchart LR
    CAN[三条独立的 CAN 总线] --> PHY[各路收发器和 CAN 控制器]
    PHY --> P4[P4 统计状态并运行网页服务]
    P4 --> C6[C6 提供 Wi-Fi 通信]
    C6 --> UI[手机浏览器显示诊断]
```

诊断页的 **CAN 1 / 2 / 3** 对应物理控制器。页面其他位置也会用 **A / B** 表示固件内部的逻辑路由。阅读一份 CAN 日志时，应同时看物理通道和 CAN ID。不同总线上的同一个 ID 可以有不同的含义。[中文仪表盘源码](zh-CN/dashboard_source.zh-CN.html)

## 诊断术语中英对照

| 英文术语 | 中文 | 读数含义 |
| --- | --- | --- |
| RX / TX | 接收 / 发送 | 对应控制器收帧或发帧相关的计数。 |
| STALE | 数据已过时 | 页面显示的控制器状态快照没有及时刷新。先查看快照时效，再解释其他数值。 |
| Last RX | 上次接收 | 表示最近一次记录到报文的时间或距今多久。 |
| TX OK | 驱动接受入队 | 只确认了发送请求进入驱动队列。总线送达与对端执行属于后续阶段。 |
| TEC / REC | 发送 / 接收错误计数器 | 当前快照里的协议错误计数。错误累计次数和当前计数分别记录。 |
| Arbitration lost | 仲裁失败 | 同时竞争总线时有另一条报文先发出。正常的总线仲裁也会出现这一项。 |
| RX missed / overrun | 接收丢失 / 溢出 | 报文可能因缓冲或队列来不及处理而丢失。 |
| Bus-off | 总线关闭 | 控制器因发送错误计数过高而停止参与总线。 |
| Recovering | 恢复中 | 控制器正在重新满足参与总线通信的条件。 |

各计数的起点可能不同。比如接收总量可以从本次启动开始累计，而队列深度反映当前这一刻。`can_error_journal_pure.h` 按通道保存首次错误、最近错误、首次总线关闭等事件，适合用来看错误怎样随时间变化。[中文仪表盘源码](zh-CN/dashboard_source.zh-CN.html) · [CAN 错误日志实现](can_error_journal_pure.h)

## 读两条虚构记录

设一份离线样本里，CAN 1 在 `10 ms` 收到 `0x123`，CAN 2 在 `15 ms` 也收到 `0x123`。这里的 `5 ms` 是跨总线的时间差。估计某路报文的周期时，应在同一路内找相同 ID 的相邻记录。如果随后只有 CAN 2 的 `RX missed` 增加，应先把 CAN 2 这段日志视为不完整，再结合它自己的接收队列和错误计数判断。CAN 1 的数据可以独立观察。
