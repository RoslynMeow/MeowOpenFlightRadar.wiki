# 数据源与抓取

## 数据来源

| 数据 | 来源 | 授权 |
| --- | --- | --- |
| 实时飞机 | FlightAware / FlightRadar24（网页抓取，实验性） | 非官方，仅供试用 |
| 机场 / 跑道 / 导航台 | [OurAirports](https://ourairports.com/data/) | 公有领域 |
| 空域 | [openAIP](https://www.openaip.net) | CC BY-NC 4.0 |
| VFR 报告点（VRP） | [openAIP](https://www.openaip.net) | CC BY-NC 4.0 |
| IFR 航路点 / SID / STAR（美国） | [FAA CIFP](https://www.faa.gov/air_traffic/flight_info/aeronav/digital_products/cifp/)（ARINC 424） | 公有领域 |
| FIR/UIR 情报区 | [VATSIM / VATSpy](https://github.com/vatsimnetwork/vatspy-data-project) | CC-BY-SA-4.0 |
| 机场天气 METAR/TAF | [aviationweather.gov](https://aviationweather.gov) | 公有领域 |

## FlightAware 抓取说明

- **桌面版**：用 **Electron 内置 Chromium**（隐藏窗口）过 Cloudflare 盾并读取 `VICINITY_TOKEN`，再在页面内 `fetch` 数据 —— 无需额外打包浏览器。
- **独立 server**：用 **Playwright 无头浏览器**做同样的事（`npm run install:chromium` 安装）。
- token 每 20 分钟或遇挑战自动重过盾；轮询器对 429 自动退避；后台按订阅视野独立刷新并缓存，SSE 客户端只读缓存，相同视野共享一次上游请求。
- **非官方、可能违反其服务条款，风险自负，仅供本地试用。**

## FlightRadar24 抓取说明

- 未配置 `FR24_API_TOKEN` 时，直接请求 `data-cloud.flightradar24.com/zones/fcgi/feed.js`，无需 key，也不需要无头浏览器；该免费接口只返回部分飞机。
- 配置 `FR24_API_TOKEN` 后改用官方 `fr24api.flightradar24.com/api/live/flight-positions/full`，数据完整但会消耗 API credits。
- 机场航班板与上游航迹暂不可用：机场面板会自动收起航班板区域、仅保留标题栏，航迹回退到服务端累计的位置缓冲。
- **非官方网页接口，可能受地域限制或随时变更，风险自负，仅供本地试用。**

## 声明

本项目**仅供个人学习、研究与技术交流使用**，禁止任何商业用途，且不提供任何担保。

实时飞机数据来自 FlightAware 网页抓取，属**非官方**方式，可能违反其服务条款，使用风险自负；其余数据的版权与授权归各自来源所有。
