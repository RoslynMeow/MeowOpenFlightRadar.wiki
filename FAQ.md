# FAQ / 故障排查

## 地图上没有飞机？

- 检查 `/health`：`http://localhost:8787/health`，确认各数据集已就绪。
- 实时飞机依赖上游网页接口，可能受地域限制或临时变更；换用另一数据源试试（设置面板切换 `flightradar24` / `flightaware`）。
- FlightRadar24 免费网页接口只返回部分飞机；配置 `FR24_API_TOKEN` 可获得更完整数据。

## 启动时报缺少数据？

首次运行会自动执行 `setup:data` 下载并导入静态数据；若中断，重新运行，或手动执行对应的 `npm run import:*`。

## 独立 server 抓取失败 / 一直过盾？

`npm run install:chromium` 安装 Playwright Chromium；确认本机网络可访问上游。桌面版使用内置 Chromium，无需额外安装。

## 走代理但请求失败？

Node 的 `fetch` 默认不读 `HTTP(S)_PROXY`；项目脚本已通过 `cross-env NODE_USE_ENV_PROXY=1` 启用内置代理支持。请确认代理环境变量已设置。

## 桌面版没有航班板 / 航迹？

FlightRadar24 数据源暂不提供机场航班板与上游航迹：机场面板会自动收起航班板，航迹回退到服务端累计缓冲。

## 数据可以商用吗？

不可以。本项目仅供个人学习、研究与技术交流，禁止商业用途；数据版权归各来源所有，详见 [数据源与抓取](Data-Sources)。
