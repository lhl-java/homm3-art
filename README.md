# Art & UI Workspace (Nano Banana 3 · 道家 Q 版 + 春节招财风)

- **唯一指定生图引擎**：**Nano Banana 3 最高画质**（在 Antigravity 中统一调用 `image-generator` subagent；本项目**不**使用 GPT Image 2.6）。
- **画风规范**：道家 Q 版比例 + 春节招财元素（金元宝、财神意象、聚宝盆、摇钱树、铜钱、三足金蟾、貔貅、锦鲤、春联横批、红灯笼、中国结、红绸流苏），明亮柔和日景、禁止光污染、绝不遮挡文字与操作区；UI 组件与角色精灵必须透明底 PNG。
- **参照原图**：通过环境变量 `DAO_REF_ART_DIR` 指向本机道家 Q 版参考图目录，禁止在仓库中硬编码盘符路径。
- **来源回执规范**：每产出一张正式美术图 `<name>.png`，必须同步落盘同目录 `<name>.generation.json`：
  ```json
  {
    "generator": "nano-banana-3",
    "quality": "max",
    "style": "daoist-q-spring-festival",
    "reference_images": ["<basename-only>"],
    "transparent_background": true,
    "output_file": "<relative-path>"
  }
  ```
- **LFS 瘦身**：所有 `.png/.psd/.fbx/.wav/.ogg` 自动走 Git LFS，运行时客户端按 Addressables / CDN 分包加载，保证 WebGL 首包 <= 4 MiB。