# API 参考

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/health` | 健康检查（含各数据集是否就绪） |
| GET | `/api/aircraft?bbox=lamin,lomin,lamax,lomax` | 范围内实时飞机 |
| GET | `/api/airports?q=pek` | 机场搜索 |
| GET | `/api/airports?bbox=...` | 视野内机场 |
| GET | `/api/navaids?bbox=...` | 视野内导航台（VOR/DME/NDB） |
| GET | `/api/reporting-points?bbox=...` | 视野内 VFR 报告点（openAIP） |
| GET | `/api/waypoints?bbox=...` | 视野内 IFR 航路点（FAA CIFP，美国） |
| GET | `/api/airspace?bbox=...` | 视野内空域（openAIP GeoJSON） |
| GET | `/api/fir?bbox=...` | 视野内 FIR/UIR 边界 |
| GET | `/api/runways?bbox=...` | 视野内跑道（GeoJSON LineString） |
| GET | `/api/airports/:ident` | 机场详情（含跑道） |
| GET | `/api/airports/:ident/runways.geojson` | 跑道 GeoJSON |
| GET | `/api/airports/:ident/procedures` | 机场 SID/STAR 程序（GeoJSON，FAA CIFP） |
| GET | `/api/airports/:ident/flights` | 机场航班板（到达/出发/在途/计划，60s 缓存） |
| GET | `/api/weather/:ident` | 机场 METAR / TAF（5min 缓存） |
| GET | `/api/notam?q=<FIR/机场/空域>` | 分区 NOTAM（需 `SKYLINK_API_KEY`） |
| GET | `/api/tracks/:icao24` | 飞机历史航迹（点列） |
| GET | `/api/settings` | 当前数据源 + 可用数据源列表 |
| PUT | `/api/settings` | 切换数据源 `{provider}` |
| GET | `/event/aircraft?sid=&bbox=...` | SSE 实时推流（稳定长连接） |
| GET | `/api/viewport?sid=&bbox=...` | 更新会话视野（不重连） |

## 航迹来源

`/api/tracks/:icao24` 返回 `origin` 字段：

- `flightaware`：FlightAware 上游完整航迹（从起飞起）。
- `buffer`：服务端累计的位置缓冲，从服务器首次看到该机起累计。

> FlightAware 的 `vicinity` 端点不提供 icao24（hexid），本项目用其 `ident`（呼号/注册号）作为 key，因此对该源传入的 `:icao24` 实为 ident。
