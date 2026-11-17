# 0x99C5 GetLog

**Vendor Extension Operation**  
Returns the specified camera logs.  

### Supported Models
| ![X](https://img.shields.io/badge/X-purple) | ![Z1](https://img.shields.io/badge/Z1-blue) | ![V](https://img.shields.io/badge/V-green) | ![SC](https://img.shields.io/badge/SC-orange) | ![S](https://img.shields.io/badge/S-red) |
|:-:|:-:|:-:|:-:|:-:|
|   | ✓<sup>\*1</sup> |   |   |   |

<sup>\*1</sup>Firmware v3.80.2 and later  

| | |
|:--|:--|
| Operation Code | `0x99C5` |
| Operation Parameter 1 | Log type:<br>`0` for eventLog<br>`1` for eraseLog |
| Operation Parameter 2 | None |
| Operation Parameter 3 | None |
| Operation Parameter 4 | None |
| Operation Parameter 5 | None |
| Data | Log data |
| Data Direction | R->I |

### Log Types

| Value | Description |
|:-:|:--|
| `0` | Latest event logs. Refer to WebAPI [EventLog](../../theta-web-api-v2.1/protocols/event_log.md). |
| `1` | Latest factory resets logs. Refer to WebAPI [EraseLog](../../theta-web-api-v2.1/protocols/erase_log.md). |
