# 矢量绘制-手势追踪系统

**Vector Drawing — Gesture Tracking System**

单文件 HTML 网页，通过摄像头或上传视频实时追踪双手手指指尖，将左右手同名指尖横向连线、同手相邻指尖纵向连线（含拇指↔小指闭环），形成封闭多棱柱，每个面以不同颜色半透明填充。

> 本项目是**单文件系统**：所有代码（HTML + CSS + JS）都在一个 `index.html` 里，无需构建、无需安装依赖。MediaPipe Hands 模型直接从 CDN 加载。

---

## 在线体验

GitHub Pages 地址：<https://mumuxiaya.github.io/vector-drawing-system/>

建议使用最新版 Chrome 或 Edge 打开，并允许浏览器访问摄像头。摄像头功能必须通过 `https://` 或 `http://localhost` 访问。

---

## 功能特性

- **实时手势追踪**：基于 MediaPipe Hands（21 个手部关键点），支持摄像头与上传视频两种输入
- **封闭多棱柱渲染**：左右手同名指尖横连 + 同手相邻指尖纵连（含拇指↔小指闭环），5 指时共 15 条边、7 个半透明彩色面
- **3 套配色方案**：
  - 赛博霓虹（默认）
  - 梦幻泡影
  - 科幻电光
  - 支持透明度实时调节
- **上传视频**：选择本地视频文件后实时循环播放并识别（与摄像头模式一致）
- **录制**：将带特效的画面录制成 WebM 视频，一键下载
- **镜像显示**：画面默认镜像，符合用户直觉
- **CDN 三源兜底**：jsdelivr → unpkg → cdnjs，任一可用即可运行

---

## 快速开始

### 方式一：VS Code Live Server（推荐非技术用户）

1. 安装 VS Code 插件 **Live Server**
2. 右键 `index.html` → **Open with Live Server**
3. 浏览器自动打开页面，点击「摄像头」并授权即可

### 方式二：Python 本地服务

```bash
cd vector-drawing-system
python -m http.server 8000
```

然后浏览器访问 `http://localhost:8000/index.html`

> ⚠️ 必须通过 `http://localhost` 或 `http(s)://` 访问，**不能**直接双击用 `file://` 打开——浏览器会禁止摄像头权限。

---

## 使用说明

1. 打开页面后等待状态栏显示「模型: 就绪」（首次会从 CDN 加载模型，约几秒）
2. 点击「摄像头」按钮并允许浏览器使用摄像头
3. 面对镜头**张开双手**，系统会自动识别双手手指并绘制多棱柱
4. 用顶部配色面板切换风格、调节透明度
5. 需要录制时点击「开始录像」，再点一次停止并下载

---

## 文件结构

```
vector-drawing-system/
├── index.html   # 全部代码（HTML + CSS + JS 单文件）
└── README.md    # 本说明文档
```

---

## 技术栈

| 技术 | 说明 |
|---|---|
| MediaPipe Hands `0.4.1675469240` | Google 手部关键点检测（wasm 推理） |
| Canvas 2D | 视频帧渲染 + 多棱柱多边形填充 |
| 原生 JavaScript | 无框架、无构建步骤 |
| CDN 加载 | jsdelivr / unpkg / cdnjs 三源 fallback |

---

## 工作原理

1. 摄像头/视频帧送入 MediaPipe Hands，得到 21 个手部关键点
2. 按画面水平位置（landmark.x）对双手排序，判定左/右手
3. 取左右手都伸出的同名手指做交集
4. 同名指尖横向连线 + 同手相邻指尖纵向连线（首尾闭环），构成多棱柱骨架
5. 填充 7 个半透明面（左端面 + 右端面 + N 个侧面），每面取配色方案中的一个颜色

---

## 常见问题

**Q: 点击摄像头后提示 "Timeout starting video source"？**
A: 摄像头被其他程序占用（微信、钉钉、腾讯会议、Zoom、OBS 等），或另一个浏览器标签已占用。关闭后再试，或用无痕窗口访问。

**Q: 页面黑屏或提示模型加载失败？**
A: 检查网络是否能访问 jsdelivr/unpkg/cdnjs；或等待片刻重试（CDN 偶发波动）。

**Q: 上传视频后没反应？**
A: 确认视频格式受浏览器支持（MP4/WebM 常见格式），且文件未损坏。

---

## License

MIT — 可自由用于学习、演示与二次开发。
