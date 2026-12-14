# 海口经济学院 · 校园空间档案

把海口经济学院的校园做成一套可以转、可以量、可以讲的档案：一张总平面立体沙盘、几处单体空间的三维模型、
六张 360° 全景，以及东苑食堂与南洋小街的实测平面和调研数据。

线上浏览：<https://zwc-20051125.github.io/haikou-campus-3d/>

所有页面都是纯静态文件，不依赖后端。克隆下来直接双击 `index.html` 也能看（`page_comm/inject.js`
这类平台注入脚本已移除，否则会触发"安全限制"提示页）。

---

## 目录结构

```
index.html                              档案首页（索引 + 预览）
pages/
  campus-sandbox/hue_campus_sandbox.html  总平面 · 立体沙盘（0—480m，功能分层 / 昼夜 / 生长动画）
  campus-sandbox/janus.data.json          沙盘场景数据
  canteen-1f/canteen-1f.html              食堂一层 · 空间三维模型（430 座 / 108 桌面 / 2580 m²）
  canteen-1f/janus.data.json              模型场景数据
  panorama/index.html                     六张可旋转全景 · 目录
  panorama/01 全景鸟瞰.html               单张全景，图片内嵌，离线可看
  panorama/02 南苑.html
  panorama/03 西苑.html
  panorama/04 东苑.html
  panorama/05 东大门.html
  panorama/06 运动场夜景.html
assets/thumbs/                          首页用的预览缩略图
```

单张全景各自带一个同名 `.janus.data.json`，与 HTML 放在同一目录，改名或移动时需要成对操作。

---

## 待补齐清单

下面 12 项仍是资料库（`www.workbuddy.cn/space/d/…`）页面，源文件未导出，暂以原链接挂载。
补齐方式是：在原页面导出/下载 HTML 与同名数据文件，放入 `pages/` 下对应目录，再把首页对应条目
改成站内链接、徽标由「待补齐」改为「在线」。

| # | 条目 | 原链接 |
|---|---|---|
| 1 | 东苑食堂 · 三维模型（可旋转查看） | https://www.workbuddy.cn/space/d/pRqzDHyjl2YC88h2HvReX1 |
| 2 | 南洋小街 · 三维模型 | https://www.workbuddy.cn/space/d/oa1eFfQqBsnCoy6EYBKnK0 |
| 3 | 东苑食堂 1F · 平面布置（实采校正） | https://www.workbuddy.cn/space/d/g7KOng9pDLiZOA0LevlWAM |
| 4 | 东苑食堂 · 1F | https://www.workbuddy.cn/space/d/65XVX9ANTXgF4gaeDPbNU6 |
| 5 | dongyuan-1f | https://www.workbuddy.cn/space/d/lCKXyC8ns9vqw2LhTB8Sfe |
| 6 | 南洋小街 · 调研数据表 | https://www.workbuddy.cn/space/d/Cp7VLMvvblzPgBe2vDn46Y |
| 7 | m4-racer | https://www.workbuddy.cn/space/d/4veI8pE0jx71MxZ9HuiLM0 |
| 8 | 未命名工程 · hhLhXHEa | https://www.workbuddy.cn/space/d/hhLhXHEaOdMr5hQWzIi3nM |
| 9 | 未命名工程 · dhli5gVg | https://www.workbuddy.cn/space/d/dhli5gVghucUeEqjtcNyVq |
| 10 | 未命名工程 · BZhiwtgO | https://www.workbuddy.cn/space/d/BZhiwtgOnbLDi69tTkcCj5 |
| 11 | 未命名工程 · UigWx7yY | https://www.workbuddy.cn/space/d/UigWx7yYcLUdQFbsCD58JG |
| 12 | 未命名工程 · joujampj | https://www.workbuddy.cn/space/d/joujampjkmdMGTdb4KdkWL |

## 原始发布页

仓库内三个在线页面对应以下 WorkBuddy 发布页（原链接仍可访问，作为溯源）：

- 总平面立体沙盘　https://workbuddy.link/p/ZGpCVSNLOh5wFyX0XXDLWD
- 食堂一层三维模型　https://workbuddy.link/p/lIm0UiGIky8NpXvTUrYXj4
- 六张可旋转全景　https://workbuddy.link/p/2OsmeZb6ZUzNONFYXezj6m

## 参考

- [gxu-campus-3d](https://github.com/wcqqq1214/gxu-campus-3d) — 校园三维的开源实现参考（Vite + React + Blender 管线）

---

## 口径与声明

- 体块、面积与座位数均由图纸换算，属示意，非测绘数据，不用于工程报建。
- 图片素材来自校内实拍与公开卫星影像，仅用于课程与教学展示。
- 整理：曾文超　·　2026.12
