# 实现方式

说明各功能属于「静态数据 / HTTP 接口 / 浏览器抓取 / 服务端代理」中的哪一种，以及能否用于纯静态页面（GitHub Pages）。

## 实时飞机

### FlightRadar24（HTTP 接口，不是浏览器抓取）

`packages/server/src/sources/flightradar24.ts`

- 配置 `FR24_API_TOKEN`：官方 API `https://fr24api.flightradar24.com/api/live/flight-positions/full`（Bearer）
- 未配置：免费网页接口 `https://data-cloud.flightradar24.com/zones/fcgi/feed.js`（带 `Referer: https://www.flightradar24.com/` 和 UA）
- 全程服务端 `fetch` 轮询并缓存，前端通过 SSE 读取，**没有 Playwright/Chromium**

CORS 实测：

```
Access-Control-Allow-Origin: https://www.flightradar24.com
Access-Control-Allow-Credentials: true
```

所以浏览器在其它源（例如 GitHub Pages）上**直接请求会被拦**；官方 API 的 token 也不能放进静态 JS。结论：**需要服务端 / 代理**。

### FlightAware（浏览器抓取）

`flightaware.ts` + `browser-host.ts`

- 独立 server：Playwright 无头 Chromium；桌面版：Electron 内置 Chromium
- 过 Cloudflare 读取 `VICINITY_TOKEN`，再请求 `vicinity_aircraft.rvt`
- 机场航班板、天气同样来自机场 HTML 解析（`cheerio`）

结论：**纯静态不可能**。

### 前端取数

`packages/web/src/api.ts` 只访问本项目服务端：

- 地址 = Electron 注入的 `apiBase` / `VITE_API_BASE` / 同源
- 实时飞机走 `GET /event/aircraft`（SSE）

## 各功能实现一览

| 功能 | 实现 | 类型 | 纯静态可用 |
| --- | --- | --- | --- |
| 机场 / 跑道 / 导航台 | OurAirports 构建时导入 | 静态数据 | ✅ |
| 空域 / 报告点 | openAIP 构建时导入 | 静态数据 | ✅ |
| FIR / UIR | VATSpy 构建时导入 | 静态数据 | ✅ |
| 实时飞机（FlightRadar24） | 官方 / 免费 HTTP 接口 | 服务端请求 | ❌（CORS / 密钥） |
| 实时飞机（FlightAware） | Playwright / Electron 抓取 | 浏览器抓取 | ❌ |
| 天气 METAR / TAF | aviationweather.gov（FA 还会抓机场页） | 服务端请求 | ❌ |
| NOTAM | SkyLink API（`SKYLINK_API_KEY`） | 服务端请求 | ❌（密钥） |
| SkyVector 航图 | 服务端瓦片代理 + 动态 session | 服务端代理 | ❌ |
| 历史航迹 | 服务端内存缓冲 / FlightAware 上游 | 服务端 | ❌ |
| 机场航班板 | FlightAware 机场 HTML 解析 | 浏览器抓取 | ❌ |
| 数据源切换 | 服务端 `SourceManager` | 服务端 | ❌ |

## 纯静态（GitHub Pages）能做什么

**可以**：地图、机场 / 跑道 / 导航台 / 空域 / FIR、搜索与 UI（这些数据在构建时导入，可打包成静态文件）。

**不可以（无后端时）**：FlightRadar24 / FlightAware 实时飞机、天气、NOTAM、SkyVector 航图、历史航迹、机场航班板、数据源切换。

**可行方案**：

1. 纯静态演示：静态航空数据 + 预置飞机快照回放
2. 静态 + 公开 ADS-B：使用支持 CORS 的公开数据源（OpenSky / adsb.lol 等）
3. 静态前端 + Serverless 代理：Cloudflare Worker / Vercel 转发 FlightRadar24、天气、SkyVector
