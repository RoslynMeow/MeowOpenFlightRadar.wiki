# 配置

服务端环境变量（见 `packages/server/.env.example`）：

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| `PORT` | `8787` | 服务端口 |
| `AIRCRAFT_PROVIDER` | `flightradar24` | 飞机数据源（`flightradar24` / `flightaware`） |
| `POLL_INTERVAL_MS` | `2000` | 后台轮询上游间隔（毫秒） |
| `CACHE_TTL_MS` | `4000` | REST 结果缓存时间（毫秒） |
| `WEB_ORIGIN` | `*` | CORS 允许来源 |
| `SKYLINK_API_KEY` | 空 | NOTAM 源 SkyLink 的 API key（空则 NOTAM 不可用） |
| `FR24_API_TOKEN` | 空 | FlightRadar24 官方 API token；不填则使用免费网页接口（仅部分飞机） |

## 代理

若本机经代理访问外网，Node 的 `fetch` 默认不读 `HTTP(S)_PROXY`；server 脚本已用 `cross-env NODE_USE_ENV_PROXY=1` 启用 Node 内置代理支持（无代理时无副作用）。
