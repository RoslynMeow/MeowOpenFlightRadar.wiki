# 安装与运行

## 下载（普通用户）

到 [**Releases**](https://github.com/RoslynMeow/MeowOpenFlightRadar/releases/latest) 下载 Windows 便携版（单文件、免安装，双击即用）：

| 平台 | 形式 | 获取方式 |
| --- | --- | --- |
| **Windows** | 便携版单文件 `.exe` | [Releases](https://github.com/RoslynMeow/MeowOpenFlightRadar/releases/latest)（每次推 `main` 且版本号变化时自动构建发布） |
| **macOS** | `.app`（zip） | 由 GitHub Actions 构建，见 [Actions](https://github.com/RoslynMeow/MeowOpenFlightRadar/actions) 产物 |
| **Linux** | AppImage | 由 GitHub Actions 构建，见 [Actions](https://github.com/RoslynMeow/MeowOpenFlightRadar/actions) 产物 |

> 桌面版内置 Chromium 用于抓取，无需额外安装浏览器或 Node。

## 本地开发（浏览器版）

```bash
npm install
npm run install:chromium   # 仅独立 server 需要：下载 Playwright Chromium（过 Cloudflare 盾用）
npm run dev                # 自动准备数据后启动 API + 前端（同一进程）
```

打开 <http://localhost:5173>，拖动地图，飞机位置按可视范围自动刷新。

## 桌面版开发 / 打包

```bash
npm run build -w @flightradar/web        # 先构建前端
npm run build -w @flightradar/desktop    # esbuild 打包主进程
npm run start -w @flightradar/desktop    # 本地跑 Electron

npm run dist:win     # Windows 便携版（release/）
npm run dist:dir     # 免打包，仅生成解包目录
```

## 静态数据导入

`dev` / `build` / `start` 前会自动运行 `setup:data`，**只导入缺失的数据**（机场/导航台、空域、报告点、情报区），已存在则跳过。

强制刷新：删掉对应数据文件，或用单独的导入脚本：

```bash
npm run import:airports
npm run import:airspace
npm run import:rpp
npm run import:fir
```

生成目录：

```text
packages/core/data/            机场 / 导航台 / VRP / FIR
packages/airspace/data/airspace/   openAIP 空域
```

两者都已 gitignore；npm 包发布时通过 `files` 白名单包含。

## 作为 npm 包使用

核心逻辑也可以单独安装使用：

```bash
npm i meow-open-flight-core
npm i meow-open-flight-airspace
```

详见 [npm 包](Packages)。

## 代理

若本机经代理访问外网，Node 的 `fetch` 默认不读 `HTTP(S)_PROXY`；server 脚本已用 `cross-env NODE_USE_ENV_PROXY=1` 启用 Node 内置代理支持（无代理时无副作用）。

## 其他分发方式

Docker / 公网 Serverless 目前不提供，原因见 [分发与部署](Deployment)。
