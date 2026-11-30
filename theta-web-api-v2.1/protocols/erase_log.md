# EraseLog

### API

GET `/log/eraseLog`

### Overview

Returns factory resets logs.

### Support model

| X | Z1 | V | SC | S |
|:--|:--|:--|:--|:--|
| --- | v3.80.2 and later | --- | --- | --- |

### Request

None.

### Response

* Content-Type: text/plain; charset=utf-8  
* Response body: Factory resets logs.  

Sample

```
[2025-07-01T11:30:00.000Z] taskId=.. monotonic_ms=2000 event=SESSION_START mode=FACTORY_RESET destructive=true policy=STRICT_NO_FALLBACK
...
[2025-07-01T11:30:20.000Z] taskId=.. monotonic_ms=22000 event=SANITIZE_COMPLETE device=/dev/block/mmcblk0 result=SUCCESS errno=0
...
[2025-07-01T11:30:20.500Z] taskId=.. monotonic_ms=22500 event=SESSION_COMPLETE result=SUCCESS duration_ms=20500
```
