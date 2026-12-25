# 一树星光 · A Tree of Starlight

> 把江湖里的每一次亮相，挂成今夜的星光。

在线浏览：**https://1888-sun.github.io/**（备用旧地址：https://1888-sun.github.io/christmas-tree/ ）

一棵会不停旋转的 3D 圣诞树，树上挂着 29 帧人物影像。暗翡翠绿、香槟金与暖象牙白的配色，配以落雪、暖金灯串、彩球和树下的礼物盒。

## 页面里有什么

- **3D 圣诞树**：基于 Three.js 实时渲染，11 层松枝、数千片针叶、树皮树干与五个面都可看的金色五角星，整棵树缓缓自转（约 0.17 rad/s）。
- **挂满照片的树**：29 张人物照片装在立体金边相框里，用丝线、蝴蝶结挂在树上，每张带独立相位的轻微摆动；拖动可旋转树、调整俯仰，松手后带着惯性回到匀速自转。
- **高清查看器**：点击树上任意一张照片（或聚焦画布后按 Enter）即可打开。
  - 先秒开已缓存的缩略图，再换上高清 WebP 原图，放大后衣纹与眉眼依然清晰。
  - 滚轮 / `＋ －` / 双指捏合缩放，拖动平移，双击在「适应屏幕」与「2.2× 放大」之间切换。
  - 支持 `1:1` 原像素、适应屏幕、左右滑动或方向键切图，`0` / `1` / `±` / `Esc` 快捷键。
- **装饰与落雪**：31 颗红 / 金 / 翠绿 / 象牙 / 酒红彩球、6 股螺旋暖金灯串、树顶亮星与空中星点；独立 Canvas 绘制的多层柔焦雪花有远近景深与横向摆动，右上角可随时开关。
- **响应式与无障碍**：桌面左侧文案 + 右侧 3D 树，手机顶部短文案 + 满宽树体；滚轮 / 双指缩放场景，支持 `prefers-reduced-motion`（自动旋转与惯性降为静止）与无 WebGL 时的中文提示。

## 本地预览

页面是纯静态站点，没有构建步骤，但需要通过 HTTP 访问（ES Module 不支持 `file://`）：

```bash
python -m http.server 8000
# 打开 http://localhost:8000/
```

## 目录结构

```text
.
├── index.html                     # 单文件页面：内联 CSS / UI 脚本 / Three.js 场景
├── .nojekyll                      # 告诉 GitHub Pages 原样发布静态文件
└── assets
    ├── og.jpg                     # 社交分享封面（1200 × 630）
    ├── vendor
    │   └── three.module.min.js    # Three.js 0.160.1（MIT，自托管，不走 CDN）
    ├── fonts                      # 自托管字体与 OFL 许可证
    │   ├── serif.woff2            # Noto Serif SC（按页面字符集裁剪）
    │   ├── sans.woff2             # Noto Sans SC（按页面字符集裁剪）
    │   ├── cormorant.woff2        # Cormorant Garamond
    │   └── cormorant-italic.woff2
    └── photos
        ├── thumb/01.webp … 29.webp   # 缩略图（最长边 560px）
        └── full/01.webp … 29.webp    # 高清原图（保留原分辨率，WebP）
```

## 交互速查

| 操作 | 效果 |
| --- | --- |
| 拖动 / 单指滑动树体 | 旋转圣诞树（上下拖动调整俯仰） |
| 滚轮 / 双指捏合 | 拉近拉远镜头（0.72×–1.34×） |
| 点击照片 / Enter | 打开高清查看器 |
| 查看器内：滚轮、`＋ －`、双指 | 放大缩小 |
| 查看器内：拖动、双击 | 平移 / 快速放大复位 |
| 查看器内：左右滑动、`← →` | 切换照片 |
| `Esc` | 关闭查看器并恢复旋转 |

## 发布

仓库 `main` 分支根目录即站点根目录，推送到 `main` 后 GitHub Pages 会自动更新。

## 字体与素材许可

- Three.js 0.160.1：MIT License，见上游仓库 https://github.com/mrdoob/three.js 。
- Noto Serif SC、Noto Sans SC：SIL Open Font License 1.1，见 `assets/fonts/OFL-NotoSerifSC.txt`、`OFL-NotoSansSC.txt`。
- Cormorant Garamond：SIL Open Font License 1.1，见 `assets/fonts/OFL-CormorantGaramond.txt`。
- 人物照片来自站点主人的个人收藏，仅供本页展示。