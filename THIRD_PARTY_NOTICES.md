# M1 Player 第三方组件声明

本文件对应 `DOW-Meridian-Player-M1.zip` 技术预览包。正式商业发行前应重新执行依赖和许可证审计。

## 运行时和构建组件

| 组件 | 用途 | 许可证 |
|---|---|---|
| Asio Standalone | 网关异步网络 I/O | BSL-1.0 |
| Crow | HTTP 路由和静态资源服务 | BSD-3-Clause |
| nlohmann/json | JSON 编解码 | MIT |
| React / React-DOM | Web 控制台 UI | MIT |
| Zustand | Web 控制台冷状态管理 | MIT |
| MapLibre GL JS | Web 地图渲染 | BSD-3-Clause |
| pmtiles | PMTiles 协议支持 | BSD-3-Clause |
| uPlot | 指标曲线 | MIT |
| Vite | 前端构建工具 | MIT |
| TypeScript | 前端编译工具 | Apache-2.0 |

M1 Player 试用包不包含 `doctest` 测试框架，也不包含完整离线 PMTiles 地图数据。

使用者应保留本声明以及随第三方组件提供的原始版权和许可证文本。