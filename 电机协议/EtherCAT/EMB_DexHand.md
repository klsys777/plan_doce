| Device Profile: | 5001 | Modular Device Profile |  | Usage Notes: <br>- The PDO mapping object and SyncManager assignment object doesn't need to be defined. In that case they are created automatically.<br>- The following objects are fixed included in the SSC and shall not be defined in the file : 0x1000, 0x1001, 0x1008, 0x1009, 0x100a, 0x1010, 0x1011, 0x1018, 0x10F0, 0x10F1, 0x10F3, 0x1c00, 0x1c32, 0x1c33<br>- Entries less or equal one 8Bit shall not overlap byte borders.<br>- Entries greater 8Bit shall always start at an exact word border<br> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Modul Profile: | 0 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| IndexIncrement | 0 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| PdoIndexIncrement: | 0 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| The object dictionary defined here shall be used complementary with ETG.5001 and ETG.1000 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Index | ObjectCode | SI | DataType | Name | Default Value | Min Value | Max Value | M/O/C | B/S | Access | rx/tx | CoeRead | CoeWrite | Description |  |  |  |
| //0x04xx | Units |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| //0x8xx | Enums (0x0800 - 0xFFF) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| //0x14nn | RxPDO Parameter (0x1400 - 0x15FF) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| //0x16nn | RxPDO Mapping (0x1600 - 0x17FF) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| //0x1600 | Outputs process data mapping |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0x1600 | RECORD |  |  | Outputs process data mapping |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | 1 | UINT64 | Controlword | 0x70100140 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 2 | UINT64 | Motor 6 Target | 0x70100240 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 3 | UINT64 | Motor 7 Target | 0x70100340 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 4 | UINT64 | Motor 8 Target | 0x70100440 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 5 | UINT64 | Motor 9 Target | 0x70100540 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 6 | UINT64 | Motor 10 Target | 0x70100640 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 7 | UINT64 | Motor 11 Target | 0x70100740 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 8 | UINT64 | Motor 12 Target | 0x70100840 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 9 | UINT64 | Motor 13 Target | 0x70100940 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| //0x18nn | TxPDO Paramter (0x1800 - 0x19FF) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| //0x1Ann | TxPDO Mapping (0x1A00 - 0x1BFF) | NOTE: if no TxPDO mapping object is defined the will  be created automatically |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| //0x1A00 | Motor feedback mapping |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0x1A00 | RECORD |  |  | Motor feedback mapping |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | 1 | UINT64 | Statusword | 0x60000140 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 2 | UINT64 | Motor 6 Actual | 0x60000240 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 3 | UINT64 | Motor 7 Actual | 0x60000340 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 4 | UINT64 | Motor 8 Actual | 0x60000440 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 5 | UINT64 | Motor 9 Actual | 0x60000540 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 6 | UINT64 | Motor 10 Actual | 0x60000640 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 7 | UINT64 | Motor 11 Actual | 0x60000740 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 8 | UINT64 | Motor 12 Actual | 0x60000840 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 9 | UINT64 | Motor 13 Actual | 0x60000940 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| //0x1A01 | Tactile data mapping |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0x1A01 | RECORD |  |  | Tactile data mapping |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | 1 | UINT64 | Tactile A1 word 1 | 0x60000A40 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 2 | UINT64 | Tactile A1 word 2 | 0x60000B40 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 3 | UINT64 | Tactile A1 word 3 | 0x60000C40 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 4 | UINT64 | Tactile A1 word 4 | 0x60000D40 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 5 | UINT64 | Tactile A1 word 5 | 0x60000E40 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 6 | UINT64 | Tactile A1 word 6 | 0x60000F40 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 7 | UINT64 | Tactile A1 word 7 | 0x60001040 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 8 | UINT64 | Tactile A2 word 1 | 0x60001140 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 9 | UINT64 | Tactile A2 word 2 | 0x60001240 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 10 | UINT64 | Tactile A2 word 3 | 0x60001340 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 11 | UINT64 | Tactile A2 word 4 | 0x60001440 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 12 | UINT64 | Tactile A2 word 5 | 0x60001540 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 13 | UINT64 | Tactile A2 word 6 | 0x60001640 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 14 | UINT64 | Tactile A2 word 7 | 0x60001740 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 15 | UINT64 | Tactile B1 word 1 | 0x60001840 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 16 | UINT64 | Tactile B1 word 2 | 0x60001940 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 17 | UINT64 | Tactile B1 word 3 | 0x60001A40 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 18 | UINT64 | Tactile B1 word 4 | 0x60001B40 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| //0x1A02 | Heartbeat and fault mapping |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0x1A02 | RECORD |  |  | Heartbeat and fault mapping |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | 1 | UINT64 | Heartbeat | 0x60001C40 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 2 | UINT64 | Fault flags | 0x60001D40 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| //0x1C12 | SyncManager 2 Assignment |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | 1 | UINT16 | Outputs process data mapping | 0x1600 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| //0x1C13 | SyncManager 3 Assignment |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | 1 | UINT16 | Motor feedback mapping | 0x1A00 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 2 | UINT16 | Tactile data mapping | 0x1A01 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  | 3 | UINT16 | Heartbeat and fault mapping | 0x1A02 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| //0x2000 | Protocol information |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | 1 | UINT32 | Protocol version | 0x00020013 |  |  |  |  | ro |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| //0x2001 | Motor parameters |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | 1 | UINT16 | Node ID | 0xFFFF |  |  |  |  | ro,wr_preop |  |  |  |  |  |  |  |
|  |  | 2 | REAL32 | Kp | 0 |  |  |  |  | ro,wr_preop |  |  |  |  |  |  |  |
|  |  | 3 | REAL32 | Ki | 0 |  |  |  |  | ro,wr_preop |  |  |  |  |  |  |  |
|  |  | 4 | REAL32 | Kd | 0 |  |  |  |  | ro,wr_preop |  |  |  |  |  |  |  |
|  |  | 5 | UINT16 | Select and read PID | 0 | 0 | 4 |  |  | ro,wr_preop |  |  |  |  |  |  |  |
|  |  | 6 | UINT16 | Save parameters | 0 | 0 | 1 |  |  | ro,wr_preop |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| //0x6nnx | Input Data of the Module (0x6000 - 0x6FFF) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | 1 | UINT64 | Statusword | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 2 | UINT64 | Motor 6 Actual | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 3 | UINT64 | Motor 7 Actual | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 4 | UINT64 | Motor 8 Actual | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 5 | UINT64 | Motor 9 Actual | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 6 | UINT64 | Motor 10 Actual | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 7 | UINT64 | Motor 11 Actual | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 8 | UINT64 | Motor 12 Actual | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 9 | UINT64 | Motor 13 Actual | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 10 | UINT64 | Tactile A1 word 1 | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 11 | UINT64 | Tactile A1 word 2 | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 12 | UINT64 | Tactile A1 word 3 | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 13 | UINT64 | Tactile A1 word 4 | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 14 | UINT64 | Tactile A1 word 5 | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 15 | UINT64 | Tactile A1 word 6 | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 16 | UINT64 | Tactile A1 word 7 | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 17 | UINT64 | Tactile A2 word 1 | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 18 | UINT64 | Tactile A2 word 2 | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 19 | UINT64 | Tactile A2 word 3 | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 20 | UINT64 | Tactile A2 word 4 | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 21 | UINT64 | Tactile A2 word 5 | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 22 | UINT64 | Tactile A2 word 6 | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 23 | UINT64 | Tactile A2 word 7 | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 24 | UINT64 | Tactile B1 word 1 | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 25 | UINT64 | Tactile B1 word 2 | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 26 | UINT64 | Tactile B1 word 3 | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 27 | UINT64 | Tactile B1 word 4 | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 28 | UINT64 | Heartbeat | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  | 29 | UINT64 | Fault flags | 0 |  |  |  |  | ro | tx |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| //0x7nnx | Output Data of the Module (0x7000 - 0x7FFF) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | 1 | UINT64 | Controlword | 0 |  |  |  |  | rw | rx |  |  |  |  |  |  |
|  |  | 2 | UINT64 | Motor 6 Target | 0 |  |  |  |  | rw | rx |  |  |  |  |  |  |
|  |  | 3 | UINT64 | Motor 7 Target | 0 |  |  |  |  | rw | rx |  |  |  |  |  |  |
|  |  | 4 | UINT64 | Motor 8 Target | 0 |  |  |  |  | rw | rx |  |  |  |  |  |  |
|  |  | 5 | UINT64 | Motor 9 Target | 0 |  |  |  |  | rw | rx |  |  |  |  |  |  |
|  |  | 6 | UINT64 | Motor 10 Target | 0 |  |  |  |  | rw | rx |  |  |  |  |  |  |
|  |  | 7 | UINT64 | Motor 11 Target | 0 |  |  |  |  | rw | rx |  |  |  |  |  |  |
|  |  | 8 | UINT64 | Motor 12 Target | 0 |  |  |  |  | rw | rx |  |  |  |  |  |  |
|  |  | 9 | UINT64 | Motor 13 Target | 0 |  |  |  |  | rw | rx |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| //0x8nnx | Configuration Data of the Module (0x8000 - 0x8FFF) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| //0x9nnx | Information Data of the Module (0x9000 - 0x9FFF) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| //0xAnnx | Diagnosis Data of the Module (0xA000 - 0xAFFF) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| //0xFxxx | Device Objects (0xF000 - 0xFFFF) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | 1 | UINT16 | Index distance | 0x10 |  |  | M |  | ro |  |  |  |  |  |  |  |
|  |  | 2 | UINT16 | Maximum number of modules | 0 |  |  | M |  | ro |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
