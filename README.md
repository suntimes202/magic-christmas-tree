# 3D 科技感发光粒子圣诞树（手势互动版）

基于 **Three.js** 与 **Google MediaPipe Hands** 打造的纯前端单文件 3D 互动圣诞树，无需任何构建工具，直接部署到 **GitHub Pages** 即可通过浏览器调用摄像头进行隔空手势交互。

## 核心效果与魔法交互

- **3D 粒子圣诞树**：6,000 个自定义着色器绿色发光粒子沿螺旋灯带与圆锥体积分布，搭配 72 颗红/金自发光装饰球，围绕 Y 轴缓慢旋转。
- **食指视觉光标**：后台隐藏调用摄像头，实时追踪食指指尖（`landmarks[8]`），配合 **One Euro Filter** 自适应滤波 + 指数帧插值，驱动 3D 白色发光光球丝滑跟随。
- **✨ 点亮伯利恒之星**：食指光球触碰圣诞树顶端，点亮光芒四射的立体金色五角星，并触发 480 颗星辰粒子爆炸特效。
- **🤏 隔空挂饰品**：大拇指与食指做出**捏合（Pinch）**手势，即可在当前指向位置生成彩色发光球体，直接吸附并“挂”在旋转的圣诞树表面。
- **🖐️ 魔法雪花**：张开五指并横向挥动，召唤 1,600 颗发光雪花全屏飘落。

## 操作说明

| 交互方式 | 效果 |
| --- | --- |
| ☝️ 伸出食指移动 | 控制 3D 白色发光光球移动，靠近树冠会照亮周围饰品 |
| ⭐ 食指光球触碰树顶 | 点亮伯利恒之星并触发粒子爆炸（2.5 秒冷却后可再次引爆） |
| 🤏 拇指 + 食指捏合 | 在当前指向的树冠位置挂上一颗新的彩色发光装饰球 |
| 🖐️ 张开五指并挥动 | 触发全屏魔法下雪特效（持续约 12 秒，可重复挥动延长） |
| 🖱️ 鼠标拖拽 / 滚轮 | 自由旋转视角与缩放 |

## 在线部署（推荐：GitHub Pages）

由于浏览器安全策略限制，摄像头识别必须在 `https://` 或 `http://localhost` 环境下运行。上传本仓库到 GitHub 后直接开启 GitHub Pages 即可在电脑和手机上免配置使用：

1. 将本仓库推送到你的 GitHub 仓库（确保仓库根目录包含 `index.html`）。
2. 进入 GitHub 仓库页面的 **Settings → Pages**。
3. 在 **Build and deployment → Source** 选择 **Deploy from a branch**。
4. 分支选择 `main`（目录选择 `/ (root)`），点击 **Save**。
5. 等待数十秒后，访问页面提供的 `https://<你的用户名>.github.io/<仓库名>/` 链接，允许摄像头权限即可体验。

## 本地运行

因为需要调用摄像头，请不要直接以 `file://` 协议双击打开，建议在项目根目录启动本地静态服务器：

```bash
# Python 3
python -m http.server 8000
```

或使用 Node.js：

```bash
npx serve .
```

启动后在浏览器访问 `http://localhost:8000`。

## 技术栈

- [Three.js](https://threejs.org/) (`r147` via jsDelivr CDN)
- [Google MediaPipe Hands](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) (`0.4` via jsDelivr CDN)
- 原生 HTML5 / CSS3 / ES6+（零打包依赖）

## 开源协议

[MIT License](./LICENSE)
