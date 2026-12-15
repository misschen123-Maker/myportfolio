# Portfolio Site

陈 · 电商视觉设计作品集（E-COMMERCE VISUAL DESIGN）

静态站点，入口为 `index.html`，图片与视频素材位于 `assets/`。

## 页面结构

- `index.html` — 首页。开头介绍为文字排版：肖像照 + 个人介绍 + 数据标签，下方以四列卡片展示「拍摄与精修 / 平面与排版 / AI 工具 / 相关软件」；作品案例区为横向滑动展廊，16 个作品可拖动 / 点击箭头 / 键盘左右切换，点击任意作品进入详情页；产品介绍视频区点击封面在页面内弹层直接播放（ESC 或点遮罩关闭）。
- `project.html?id=0` … `project.html?id=15` — 作品详情页。按「实拍与精修对比 / 主图 / A+ 详情」分组展示全部图片，点击任意图片放大（长图可上下滚动查看），支持键盘 ← → 与 ESC，可切换上 / 下一个作品。
- `data.js` — 作品、说明书与视频数据（`window.PORTFOLIO_DATA`，首页与详情页共用），新增或修改内容只需改这里。

## 素材

- `assets/intro/` — 首页开头介绍用个人肖像照 `portrait.webp`（640×963，已裁去原图圆角）。
- `assets/g/` — 图片的缩略图（`thumb/`）与大图（`full/`）。
- `assets/video/` — 4 段产品视频（`v1.mp4`–`v4.mp4`，H.264 + AAC，720p），已打包在站点内随站点一起部署；封面为 `assets/g/thumb/v1.webp`–`v4.webp`。

在线访问：https://misschen123-maker.github.io/myportfolio/
