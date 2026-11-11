# 路线图

开发进度通过 **GitHub Issues** 记录，Project 只是视图：

[**MeowOpenFlightRadar Roadmap ✈️**](https://github.com/users/RoslynMeow/projects/5)

## 视图

| 视图 | 用途 |
| --- | --- |
| **Roadmap** | 按 Start / End 日期查看时间线 |
| **Board** | 按 Status 分组（Todo / In Progress / Done / Deferred / Canceled） |
| **All Issues** | 全部 Issue 表格 |
| **Canceled** | 已取消 |
| **Deferred** | 暂缓 |

## 规则

- 开始时间 = Issue 创建时间
- 完成时间 = Issue 关闭时间
- 取消 / 暂缓会在 Issue 上加 `canceled` / `deferred` 标签
- Project 的 Start / End 字段从 Issue 日期填写
- Issue 是记录源，Project 只负责展示

## 已完成

- 飞机详情与历史航迹
- 位置插值 / 航位推算平滑移动
- 全球航空叠加：机场 / 跑道 / 导航台（OurAirports）
- 全球空域叠加（openAIP）
- 全球 FIR/UIR 情报区边界（VATSIM/VATSpy）
- FlightAware 数据源 + 设置面板
- FlightRadar24 数据源（设置面板可切换）
- Electron 桌面版（Windows 便携版自动发布）
- 图层开关（机场/报告点；空域合并；航图下拉；导航台联动）
- VFR 报告点（openAIP）
- SID/STAR 全球覆盖 + 航路（已用 SkyVector World 航图实现）
- 移除工程内 FAA CIFP 航路点 / SID-STAR 代码（已由 SkyVector World 航图取代）
- 抽出 npm 包 `meow-open-flight-core` / `meow-open-flight-airspace`
- 16 种坐标格式解析 / 格式化 / 格子 bbox / 点 + 半径 bbox

## 进行中 / 计划

- 暂无；新计划请开 Issue，并加入 Project。

> [打开路线图](https://github.com/users/RoslynMeow/projects/5) · [全部 Issues](https://github.com/RoslynMeow/MeowOpenFlightRadar/issues)
