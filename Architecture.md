# 架构与开发

## 目录结构

```text
packages/
  core/      npm: meow-open-flight-core
             静态数据、实时数据源、轮询/SSE、天气/NOTAM/SkyVector、坐标解析、Hono API
             data/      机场 / 导航台 / VRP / FIR（setup:data 生成，已 gitignore）
             scripts/   import-*.mjs + setup-data.mjs + verify-data.mjs

  airspace/  npm: meow-open-flight-airspace
             openAIP 全球空域数据与 bbox 查询
             data/airspace/  index.json + 各国 .geojson（已 gitignore）

  server/    私有薄壳：createCore() + 注入 airspace + 启动 API
  web/       Vite + meow-tile-kit + Leaflet：地图与各叠加图层
  desktop/   Electron 主进程（内置 Chromium 抓取）+ electron-builder 打包
```

`packages/shared` 已移除；共享类型和 BBox 工具在 `meow-open-flight-core/shared`。

## 技术栈

**Hono** · **Vite** · **Leaflet / MeowTileKit** · **Electron** · **Playwright**（仅独立 server 用）

## 模块职责

- **core**：静态数据查询、数据源适配器、后台轮询 + SSE、天气 / NOTAM / SkyVector、16 种坐标格式解析与格式化、Hono 路由。
- **airspace**：openAIP 空域数据，按国家懒加载，按 bbox 查询。
- **server**：创建 Core，注入空域数据，启动 API；不再包含数据源和业务实现。
- **web**：地图渲染与交互层，各类叠加图层用 Canvas 绘制，SSE 消费实时飞机。
- **desktop**：Electron 主进程，内置 Chromium 处理抓取，electron-builder 产出便携包。

## 分支策略

- `dev`：唯一开发分支，功能 / 修复 / 文档直接提交到这里。
- `main`：稳定 / 发布分支，只从 `dev` 合并。
- 不再创建长期 feature / release 分支；临时分支用完即删。

## 开发命令

```bash
npm run dev          # API + 前端
npm run build        # 构建 web
npm run typecheck    # 全 workspace 类型检查
npm run test         # Vitest
npm run verify:data  # 校验静态数据与 manifest
npm run dist:win     # Windows 便携版
```

npm 包的安装、API 与发布流程见 [npm 包](Packages)。
