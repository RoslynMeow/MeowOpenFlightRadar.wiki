# 数据源与获取方式

## 数据来源

| 数据 | 来源 | 获取方式 | 授权 |
| --- | --- | --- | --- |
| 实时飞机 | FlightAware / FlightRadar24 / ADS-B | FlightAware = 浏览器抓取；FlightRadar24 = HTTP 接口；ADS-B = 开放 HTTP 接口 | 非官方 / 开放数据，仅供试用 |
| 机场 / 跑道 / 导航台 | [OurAirports](https://ourairports.com/data/) | 构建时导入静态数据 | 公有领域 |
| 空域 | [openAIP](https://www.openaip.net) | 构建时导入静态数据 | CC BY-NC 4.0 |
| VFR 报告点（VRP） | [openAIP](https://www.openaip.net) | 构建时导入静态数据 | CC BY-NC 4.0 |
| FIR/UIR 情报区 | [VATSIM / VATSpy](https://github.com/vatsimnetwork/vatspy-data-project) | 构建时导入静态数据 | CC-BY-SA-4.0 |
| 机场天气 METAR/TAF | [aviationweather.gov](https://aviationweather.gov) | 服务端请求 | 公有领域 |

## FlightAware（浏览器抓取）

- **桌面版**：用 **Electron 内置 Chromium**（隐藏窗口）过 Cloudflare 盾并读取 `VICINITY_TOKEN`，再在页面内 `fetch` 数据 —— 无需额外打包浏览器。
- **独立 server**：用 **Playwright 无头浏览器**做同样的事（`npm run install:chromium` 安装）。
- token 每 20 分钟或遇挑战自动重过盾；轮询器对 429 自动退避；后台按订阅视野独立刷新并缓存，SSE 客户端只读缓存，相同视野共享一次上游请求。
- **非官方、可能违反其服务条款，风险自负，仅供本地试用。**

## FlightRadar24（HTTP 接口）

- 未配置 `FR24_API_TOKEN` 时，服务端直接请求 `data-cloud.flightradar24.com/zones/fcgi/feed.js`，无需 key，也不需要无头浏览器；该免费接口只返回部分飞机。
- 配置 `FR24_API_TOKEN` 后改用官方 `fr24api.flightradar24.com/api/live/flight-positions/full`，数据完整但会消耗 API credits。
- 这是服务端 `fetch`，不是浏览器抓取。该免费接口的 CORS 只允许 `flightradar24.com`，所以浏览器页面不能直接请求，必须经由服务端/代理。
- 机场航班板与上游航迹暂不可用：机场面板会自动收起航班板区域、仅保留标题栏，航迹回退到服务端累计的位置缓冲。
- **非官方网页接口，可能受地域限制或随时变更，风险自负，仅供本地试用。**

## ADS-B（adsb.lol，开放数据）

- 服务端请求 `https://api.adsb.lol/v2/lat/{lat}/lon/{lon}/dist/{dist}`，无需 key。
- 作为第三数据源，也作为 FlightRadar24 / FlightAware 失败或 429 时的自动回退。
- 覆盖取决于社区接收站；半径查询上限 250 海里。

## 更多

各功能属于「静态数据 / HTTP 接口 / 浏览器抓取 / 服务端代理」的完整清单，以及纯静态页面能否使用，见 [实现方式](Implementation)。

## npm 包分发

静态数据也会随 npm 包分发：

- `meow-open-flight-core`：机场 / 跑道、导航台、VRP、FIR
- `meow-open-flight-airspace`：openAIP 空域

实时飞机、天气和 NOTAM 不进入 npm 包，仍由 Core 在运行时请求。详见 [npm 包](Packages)。

## 声明

本项目**仅供个人学习、研究与技术交流使用**，禁止任何商业用途，且不提供任何担保。

实时飞机数据来自 FlightAware 网页抓取，属**非官方**方式，可能违反其服务条款，使用风险自负；其余数据的版权与授权归各自来源所有。
