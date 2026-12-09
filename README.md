# 无期迷途动态壁纸工坊（path-to-nowhere-dynamic-wallpaper）

《无期迷途》（Path to Nowhere）立绘提取与 Wallpaper Engine 动态壁纸工具。从官方热更 CDN 与本地模拟器目录定位并提取 Live2D Cubism 4 立绘与静态立绘，配齐语音台词并在本地预览后导出为 Wallpaper Engine 网页壁纸。

## 基本功能

- **图鉴管理**：已随库预置 BWIKI 图鉴元数据（角色、装束、职业/稀有度/星级标签），克隆后可直接浏览；支持拼音与关键词检索。
- **双源资源获取**：支持官方热更 CDN 双通道断点下载与本地模拟器目录扫描装配，兼容两代 UnityFS 加密容器与两阶段互动装束分包。
- **Live2D 预览与互动**：支持 Cubism 4 动作播放、鼠标视线追踪、摸头与多段点击互动、阶梯关键帧平滑与背景层动作合并；支持配套 BWIKI 语音与字幕同步。
- **AI 超分**：内置 Waifu2x / Real-CUGAN / Real-ESRGAN 本地 GPU 超分工具，支持 Live2D 贴图与静态立绘无损多版本放大与预览热切换。
- **壁纸导出**：一键生成封面图并导出/应用到 Wallpaper Engine，支持帧率、缩放、偏移、对齐与语音/互动开关等原生设置。

## 快速开始

### 环境要求

- Windows 10 / 11（需要 WebView2 运行时，Win11 通常自带）
- Python 3.10+
- Node.js 18+

### 启动（源码版）

```bat
:: 1. 安装 Python 依赖
pip install -r requirements.txt

:: 2. 安装前端依赖（start_dev.bat 也会在缺失时自动执行）
cd frontend && npm install && cd ..

:: 3. 一键启动（默认后端 8876 / 前端 5185 / 桌面窗口）
start_dev.bat
```

- 关闭应用窗口后启动器会自动清理后端与 Vite 进程；也可执行 `start_dev.bat --stop` 手动关闭。
- 语音音频不随仓库分发，可执行 `python tools/sync_voice_lines.py` 从 BWIKI 补齐（纯文本台词预览不受影响）。
- 打包桌面版可执行 `python scripts/build_pack.py`（产物位于 `dist/ptn-wallpaper/`，内置后端 8875 / 静态前端 5195）。

## 第三方开源代码与协议

### 参考项目与集成工具

| 项目 / 工具 | 用途 | 开源协议 |
|---|---|---|
| [mos9527/UnityPyLive2DExtractor](https://github.com/mos9527/UnityPyLive2DExtractor) | Live2D 模型提取与装配参考（`references/UnityPyLive2DExtractor`） | Apache-2.0 |
| [Guan/simple-live2d-wallpaper](https://github.com/Guan/simple-live2d-wallpaper) | Wallpaper Engine Live2D 壁纸模板参考（`references/simple-live2d-wallpaper`） | MIT |
| [Perfare / Radu AssetStudio](https://github.com/Perfare/AssetStudio) | `Live2DTools` 附带第三方许可组件 | MIT |
| [nihui/realcugan-ncnn-vulkan](https://github.com/nihui/realcugan-ncnn-vulkan) | 本地 Real-CUGAN Vulkan 超分引擎 | MIT |
| [nihui/waifu2x-ncnn-vulkan](https://github.com/nihui/waifu2x-ncnn-vulkan) | 本地 Waifu2x Vulkan 超分引擎 | MIT |
| [xinntao/Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) | 本地 Real-ESRGAN 超分引擎与模型 | BSD-3-Clause |
| Live2D Cubism SDK Core | Live2D 网页渲染核心（`live2dcubismcore.min.js`） | Live2D Proprietary License |

### 核心依赖库

- **Python**：`pywebview`（BSD-3-Clause）、`UnityPy`（MIT）、`Pillow`（MIT-CMU）、`requests`（Apache-2.0）、`sssekai`（MIT）、`coloredlogs`（MIT）、`pypinyin`（MIT）
- **前端**：`Vue` / `Vue Router` / `Naive UI` / `PixiJS` / `pixi-live2d-display` / `pixi-live2d-display-lipsyncpatch`（MIT）

## 免责声明

- 本工具仅作为个人学习、桌面预览与 Wallpaper Engine 壁纸制作用途，仓库不内置、不传播任何游戏版权素材。
- 所有提取的立绘、Live2D 模型与语音版权均归《无期迷途》开发商与发行商（自意网络 AISNO Games）所有，请遵守游戏服务条款，勿用于商业用途。
