# 架构与开发

## 目录结构

```
packages/
  shared/    共享类型与工具（Aircraft / Airport / Runway / Navaid / TrackPoint / BBox）
  server/    Hono API：数据源适配器 + 后台轮询缓存 + 静态航空数据 + SSE
             data/      生成的静态数据（setup:data 生成，已 gitignore）
             scripts/   导入脚本 import-*.mjs + setup-data.mjs
  web/       Vite + meow-tile-kit + Leaflet：地图与各叠加图层
  desktop/   Electron 主进程（内置 Chromium 抓取）+ electron-builder 打包
```

## 技术栈

**Hono** · **Vite** · **Leaflet / MeowTileKit** · **Electron** · **Playwright**（仅独立 server 用）

## 模块职责

- **shared**：跨端共享的类型与纯工具函数，无运行时依赖。
- **server**：对外提供 REST + SSE；把上游实时数据适配成统一格式，后台按订阅视野轮询并缓存；加载并查询本地静态航空数据（机场/跑道/导航台/空域/情报区/程序）。
- **web**：地图渲染与交互层，各类叠加图层用 Canvas 绘制，SSE 消费实时飞机。
- **desktop**：Electron 主进程，内置 Chromium 处理抓取，electron-builder 产出便携包。

## 开发命令

```bash
npm run dev          # API + 前端
npm run build        # 构建 web
npm run typecheck    # 全 workspace 类型检查
npm run dist:win     # Windows 便携版
```

详见 [安装与运行](Installation)。
