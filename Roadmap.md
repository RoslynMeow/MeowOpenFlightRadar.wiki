# 进度与记录

开发进度通过 **GitHub Issues** 跟踪，不再使用 GitHub Projects。

- 新功能 / 修复 / 文档任务先开一条 Issue。
- 完成时关闭 Issue，并在关闭评论或提交信息里引用对应的 PR / commit。
- **开始时间 = Issue 创建时间；完成时间 = Issue 关闭时间。**
- 不再维护 Project 的 Date / Start date 字段，也不使用 PR 工作流写 Project。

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

- 暂无；新计划请直接开 Issue。

> 历史 Issue 与完成记录：[Issues](https://github.com/RoslynMeow/MeowOpenFlightRadar/issues?q=is%3Aissue)
