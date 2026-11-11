# MeowOpenFlightRadar Wiki

基于 [MeowTileKit](https://github.com/RoslynMeow/MeowTileKit) 的全球航班追踪地图：实时飞机、全球机场 / 跑道 / 导航台 / 空域 / 情报区叠加，桌面版（Electron）+ 浏览器版。

## 最近更新

### 未发布
- 抽出 npm 包 `meow-open-flight-core` / `meow-open-flight-airspace`，应用改为依赖这两个包
- 新增坐标解析：16 种格式、格子 bbox、点 + 半径 bbox
- 移除 FAA CIFP 航路点 / SID-STAR 代码（SkyVector World 航图保留）

### v1.2.0 · 2026-11-02
- 新增 FlightRadar24 数据源并设为默认（配置 `FR24_API_TOKEN` 可获取完整数据）
- 机场与跑道开关合并为「机场」，空域 / 情报区 / 管制扇区统一为「空域」
- SkyVector World 航图改为设置面板下拉框
- 不提供航班板的数据源仅显示机场面板标题栏

### v1.1.0 · 2026-10-19
- 航图叠加：SkyVector World VFR / Lo / Hi
- 美国 IFR 航路点 + 全球 VFR 报告点 + SID/STAR 进离场程序
- 空域 / 情报区 / 管制扇区合并；导航台 VOR/DME、NDB 机场预览联动
- 新增数据导入脚本 `import:rpp` / `import:cifp`

### v1.0.0 · 2026-10-09
- 首个版本

[查看全部 Releases](https://github.com/RoslynMeow/MeowOpenFlightRadar/releases)

## 快速导航

| 文档 | 内容 |
| --- | --- |
| [安装与运行](Installation) | 下载、本地开发、桌面版打包、静态数据导入 |
| [配置](Configuration) | 服务端环境变量、代理设置 |
| [API 参考](API) | 全部 REST / SSE 接口与航迹来源 |
| [功能详解](Features) | 地图、标注、图层、机场面板、天气等 |
| [数据源与获取方式](Data-Sources) | 各数据来源、授权，以及 FlightAware 抓取 / FlightRadar24 接口 |
| [架构与开发](Architecture) | monorepo 结构、技术栈、模块职责 |
| [npm 包](Packages) | `meow-open-flight-core` / `meow-open-flight-airspace` 的安装、API、许可与发布 |
| [实现方式](Implementation) | 各功能是静态 / 接口 / 抓取 / 代理，以及 Pages 可行性 |
| [分发与部署](Deployment) | 桌面版 / 浏览器版，以及 Docker、Serverless 暂不做的原因 |
| [路线图](Roadmap) | 按 Issue 创建 / 关闭时间查看（GitHub Projects #5） |
| [FAQ](FAQ) | 常见问题与排查 |

## 常用链接

- [源码仓库](https://github.com/RoslynMeow/MeowOpenFlightRadar)
- [Releases](https://github.com/RoslynMeow/MeowOpenFlightRadar/releases/latest)
- [路线图](https://github.com/users/RoslynMeow/projects/5)
- [Issues](https://github.com/RoslynMeow/MeowOpenFlightRadar/issues)
