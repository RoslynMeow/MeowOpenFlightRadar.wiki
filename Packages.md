# npm 包

项目把可复用的核心拆成了两个 npm 包：

| 包 | 作用 |
| --- | --- |
| [`meow-open-flight-core`](https://www.npmjs.com/package/meow-open-flight-core) | 静态航空数据、实时飞机数据源、轮询/SSE、天气/NOTAM/SkyVector、坐标解析、Hono API |
| [`meow-open-flight-airspace`](https://www.npmjs.com/package/meow-open-flight-airspace) | openAIP 全球空域数据（可选安装） |

应用本身（`packages/server`）现在只是薄壳：创建 Core、注入空域数据、启动服务。

## 安装

```bash
npm i meow-open-flight-core
npm i meow-open-flight-airspace
```

可选依赖：

```bash
# FlightAware 抓取需要浏览器
npm i playwright-core
npx playwright-core install chromium

# 官方 Mapcode（需要地区代码）才需要
npm i mapcode-ts
```

## Core 快速开始

```ts
import { createCore } from 'meow-open-flight-core';

const core = createCore();

// core.app 是 Hono 实例
const server = core.start(8787);

// 退出时释放浏览器等资源
process.on('SIGINT', async () => {
  server.close();
  await core.dispose();
});
```

挂到已有 Hono 服务：

```ts
import { Hono } from 'hono';
import { createCore } from 'meow-open-flight-core';

const core = createCore();
const app = new Hono();
app.route('/', core.app);
```

配置：

```ts
const core = createCore({
  dataDir: '/path/to/data',
  provider: 'flightradar24', // 'flightaware' | 'flightradar24' | 'adsb'
  pollIntervalMs: 2000,
  cacheTtlMs: 4000,
  webOrigin: '*',
  skylinkApiKey: process.env.SKYLINK_API_KEY,
  airspace: airspaceStore, // 来自 meow-open-flight-airspace
});
```

环境变量：

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| `FLIGHTRADAR_DATA_DIR` | 包内 `data/` | 静态数据目录 |
| `FLIGHTRADAR_AIRSPACE_DIR` | 包内 `data/airspace` | 空域目录 |
| `AIRCRAFT_PROVIDER` | `flightradar24` | 初始数据源 |
| `POLL_INTERVAL_MS` | `2000` | 轮询间隔 |
| `CACHE_TTL_MS` | `4000` | 飞机缓存 TTL |
| `WEB_ORIGIN` | `*` | CORS |
| `SKYLINK_API_KEY` | 空 | NOTAM |
| `FR24_API_TOKEN` | 空 | FlightRadar24 官方 API |

## 静态数据

```ts
import { createDataStore } from 'meow-open-flight-core';

const data = createDataStore();

data.airports.get('ZBAA');
data.airports.search('PEK', 20);
data.airports.inBBox(bbox, 1200);
data.airports.runwaysInBBox(bbox);
data.airports.runwaysGeoJSON(airport);

data.navaids.inBBox(bbox);
data.reportingPoints.inBBox(bbox);
data.fir.inBBox(bbox);
data.manifest;
```

数据内容：

- 机场 / 跑道：OurAirports
- 导航台：OurAirports
- VFR 报告点：openAIP
- FIR / UIR：VATSpy

## 坐标解析

```ts
import {
  parseCoordinate,
  parseCoordinateToBBox,
  formatCoordinate,
  bboxFromRadius,
  bboxFromRadiusSplit,
} from 'meow-open-flight-core/coords';

parseCoordinate('wx4g0bm');
// { lat: 39.9044, lon: 116.4077, format: 'geohash', bbox: {...}, precisionM: 152.9 }

parseCoordinate('50N 449345 4417292'); // UTM
parseCoordinate('QJ9A TZT3');          // NAC
parseCoordinate('TQ37.JS9K');          // Mapcode（内置全局解码器）
parseCoordinate('116.4074, 39.9042', { order: 'lonlat' });

formatCoordinate(39.9042, 116.4074, 'geohash'); // 'wx4g0bm'
formatCoordinate(39.9042, 116.4074, 'nac');     // 'QJ9A TZT3'

bboxFromRadius(39.9042, 116.4074, { radius: 10 });          // 默认 km
bboxFromRadius(39.9042, 116.4074, { radius: 10, unit: 'nm' });
bboxFromRadiusSplit(0, 179.9, { radius: 50 });              // 跨日期变更线返回两个 bbox
```

支持的格式：

```text
decimal / dm / dms
geohash / geohash36 / geohash36-official
georef / utm / mgrs
csquares / imw / marsden / qdgc / wmo
nac / olc / mapcode
iso6709 / geouri（额外）
```

说明：

- 点格式（Decimal / DM / DMS）返回零面积 bbox。
- 网格格式返回格子 bbox 和 `precisionM`。
- `geohash36` 是 base36 变体（`st4f0a`）；官方 Wikipedia 版本用 `geohash36-official`。
- `marsden` 与 `wmo` 示例字符串相同，自动识别优先返回 `marsden`，可显式指定 `format: 'wmo'`。
- `mapcodeTerritory` 需要官方 Mapcode 时，配合 `coords/mapcode-official` 使用。

## 官方 Mapcode

```ts
import { parseCoordinate } from 'meow-open-flight-core/coords';
import { officialMapcode } from 'meow-open-flight-core/coords/mapcode-official';

parseCoordinate('TQ37.JS9K', {
  mapcodeTerritory: 'CN',
  officialMapcode,
});
```

## 数据源

```ts
import {
  AdsbSource,
  FlightAwareSource,
  FlightRadar24Source,
  SourceManager,
  createDefaultSourceFactories,
} from 'meow-open-flight-core';

const factories = createDefaultSourceFactories(data);
const manager = new SourceManager('flightradar24', factories);
await manager.get().fetchAircraft(bbox);
```

数据源接口：

```ts
interface AircraftSource {
  id: string;
  fetchAircraft(bbox: BBox): Promise<Aircraft[]>;
  fetchTrack?(icao24: string): Promise<TrackPoint[]>;
  fetchAirportInfo?(ident: string): Promise<AirportBoard[]>;
  fetchAirportWeather?(ident: string): Promise<Weather>;
  dispose?(): Promise<void> | void;
}
```

## Airspace

```ts
import { createCore } from 'meow-open-flight-core';
import { createAirspaceStore } from 'meow-open-flight-airspace';

const core = createCore({
  airspace: createAirspaceStore(),
});
```

单独查询：

```ts
const airspace = createAirspaceStore();
airspace.hasData();
airspace.countries();
airspace.inBBox({ lamin: 39, lomin: -75, lamax: 41, lomax: -73 });
```

## HTTP 路由

HTTP 路由由 Core 提供，完整列表见 [API 参考](API)。

## 数据与许可

- 代码：MIT
- 机场 / 跑道 / 导航台：OurAirports，Public Domain
- VFR 报告点：openAIP，CC BY-NC 4.0（仅限非商业用途）
- FIR / UIR：VATSpy，CC BY-SA 4.0
- 空域：openAIP，CC BY-NC 4.0

各包的 `NOTICE.md` / `DATA-LICENSES.md` 包含完整说明。

## 维护者发布

### 首次发布

前两个包第一次发布仍需要人工 2FA：

```bash
npm publish -w meow-open-flight-core --access public
npm publish -w meow-open-flight-airspace --access public
```

### Trusted Publisher

首次发布后，在 npmjs.com 的包设置中配置：

```text
Organization or user: RoslynMeow
Repository:           MeowOpenFlightRadar
Workflow filename:    publish.yml
Allowed actions:      npm publish
```

两个包分别配置一次。

### 后续发布

先提升版本号，再打 tag：

```bash
npm version 0.1.1 -w meow-open-flight-core --no-git-tag-version
git commit -am "chore: release core 0.1.1"
git tag core-v0.1.1
git push origin dev --follow-tags
```

空域包同理：

```bash
npm version 0.1.1 -w meow-open-flight-airspace --no-git-tag-version
git commit -am "chore: release airspace 0.1.1"
git tag airspace-v0.1.1
git push origin dev --follow-tags
```

配置好 Trusted Publisher 后，`.github/workflows/publish.yml` 会通过 GitHub OIDC 自动发布，不再需要 OTP 或长期 token。

> GitHub Packages 的 npm registry 只支持 scoped 包；本项目使用 unscoped 包名，因此只发布到 npmjs.org。
