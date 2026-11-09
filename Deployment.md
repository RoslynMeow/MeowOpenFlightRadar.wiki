# 分发与部署

## 现有方式

- **Windows**：Electron 便携版单文件，内置 server 与 Chromium
- **macOS / Linux**：由 GitHub Actions 构建的产物
- **浏览器版**：本地启动 server（`npm run dev` 或自托管）

## Docker

**暂不提供。**

Electron 已内置 server + Chromium，桌面版可直接运行；再引入 Docker 只会增加一个部署实体与维护面，没有实际收益。

## Serverless / 公网演示

**暂不做。**

- 公开数据源都不支持浏览器跨域：adsb.lol、aviationweather 没有 `Access-Control-Allow-Origin`，OpenSky 只允许它自己的域名。
- FlightRadar24 / FlightAware 需要服务端或代理；把代理放到公网会带来密钥、限流、运维和法律风险。
- SkyVector 瓦片代理流量大，免费额度不划算。

以后如果确实需要公网演示：

1. 优先做**静态回放演示**（预置数据，无后端、无密钥、无法律风险）。
2. 确实要实时，再考虑 **Cloudflare Worker**，只代理 FlightRadar24 + 天气，不代理 SkyVector，并加缓存与速率限制。

> 相关实现细节见 [实现方式](Implementation)。
