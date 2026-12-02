<h1 align="center">
  <a href="https://aethel.songhai.site">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/brand/lockup-dark.svg" />
      <img src=".github/brand/lockup-light.svg" width="320" alt="Aethel" />
    </picture>
  </a>
</h1>

<p align="center"><b>Interactive 3D music Theme &amp; Variations explorer with an offline Python audio feature and MERT embedding pipeline.</b></p>

<p align="center">交互式 3D 音乐主题与变奏可视化浏览器，配套离线 Python 音频特征与 MERT Embedding 流水线。</p>

<p align="center">
  <a href="https://aethel.songhai.site">Live / 在线访问</a> ·
  <a href="https://github.com/SonghaiFan/aethel/issues">Issues</a> ·
  <a href="docs/project_engineering_explanation.md">Docs / 工程说明</a>
</p>

![The Aethel explorer: thousands of theme and variation segments in a 3D space, coloured by period.](.github/brand/screenshot.jpg)

Aethel separates offline audio analysis in Python (35 handcrafted features + MERT-v1-330M embeddings over 692 Theme & Variations recordings) from a static React + Three.js browser explorer. Visit the [live explorer](https://aethel.songhai.site) to browse the visualization directly.

Aethel 将离线 Python 音频分析（覆盖 692 条主题与变奏录音的 35 维手工特征与 MERT-v1-330M Embedding）与纯前端 React + Three.js 可视化浏览器解耦。产品体验请直接访问[在线浏览器](https://aethel.songhai.site)。

## Quick Start / 本地运行

Prerequisites: Node.js 20+ and npm for the web explorer. Pre-computed data lives in `explorer_app/src/data/`, so neither Python nor raw audio files are required to run the frontend.

前置环境：运行前端浏览器需要 Node.js 20+ 与 npm。预计算数据已存放在 `explorer_app/src/data/` 中，因此无需 Python 或原始音频即可启动前端。

```bash
git clone https://github.com/SonghaiFan/aethel.git
cd aethel/explorer_app
npm ci
npm run dev
```

Open `http://localhost:3000`. No environment variables are required. Raw audio files are not stored in Git; to regenerate features or embeddings offline, follow the Python pipeline notes in [`AGENTS.md`](AGENTS.md).

打开 `http://localhost:3000`。运行前端无需配置环境变量。原始音频文件未提交到仓库；如需离线重新提取特征或 Embedding，请参阅 [`AGENTS.md`](AGENTS.md) 中的 Python 流水线说明。

## Architecture & Structure / 技术栈与目录结构

**Tech Stack / 技术栈**: React 19, TypeScript, Vite 6, Three.js (`@react-three/fiber`, `@react-three/drei`), Tailwind CSS 4 (`explorer_app/`); Python offline audio analysis & MERT-v1-330M pipeline (`tv_core.py`, `backend/`).

| Path / 路径 | Description / 说明 |
| --- | --- |
| [`explorer_app/`](explorer_app/) | React, Vite, and Three.js interactive explorer deployed to production<br>部署到线上的 React、Vite 与 Three.js 交互浏览器 |
| [`tv_core.py`](tv_core.py) | Core Python library for dataset loading, handcrafted features, MERT embedder, and similarity<br>Python 核心模块：数据集读取、手工特征、MERT 提取与相似度计算 |
| [`backend/pipeline/`](backend/pipeline/) | Ordered scripts to cut WAV segments and extract handcrafted features and MERT embeddings<br>按序执行的音频切分、特征提取与 MERT Embedding 脚本 |
| [`backend/analysis/`](backend/analysis/) | Feature selection, dimensionality reduction, clustering, and waveform thumbnail rendering<br>特征选择、降维、聚类与波形缩略图生成 |
| [`backend/export/`](backend/export/) | Exports pre-computed JSON/data artifacts into `explorer_app/src/data/`<br>将预计算数据导出至 `explorer_app/src/data/` |
| [`data/`](data/) | Cleaned Theme & Variations boundary annotations (`TV_annotation_clean.csv`, 692 recordings)<br>清洗后的主题与变奏边界标注数据（`TV_annotation_clean.csv`，692 条录音） |
| [`docs/`](docs/) & [`notebooks/`](notebooks/) | Engineering notes, cluster analysis, and pipeline notebooks<br>工程说明、聚类分析文档与主流程 Notebook |

## Development & Testing / 开发与测试

Run commands inside `explorer_app/`:

在 `explorer_app/` 目录下执行以下命令：

| Command / 命令 | Purpose / 用途 |
| --- | --- |
| `npm run dev` | Start Vite dev server on `http://localhost:3000`<br>在 `http://localhost:3000` 启动 Vite 开发服务器 |
| `npm run lint` | Run TypeScript type check (`tsc --noEmit`)<br>运行 TypeScript 类型检查（`tsc --noEmit`） |
| `npm run build` | Build production bundle (`vite build`)<br>生成生产构建（`vite build`） |
| `npm run preview` | Preview the production build locally<br>本地预览生产构建 |
| `npm run clean` | Remove the `dist/` build directory<br>清理 `dist/` 构建产物 |

## Contributing / 参与贡献

1. Fork this repository and create a branch from `deploy`.<br>Fork 本仓库并从 `deploy` 默认分支切出新分支。
2. Run `npm run lint` and `npm run build` inside `explorer_app/` to verify frontend changes; do not commit raw `audio/`, `features/`, or `embeddings/` files.<br>在 `explorer_app/` 中运行 `npm run lint` 与 `npm run build` 校验改动；请勿提交本地生成的 `audio/`、`features/` 或 `embeddings/` 文件。
3. Open a pull request describing your changes and verification steps.<br>提交 Pull Request，说明修改内容与验证结果。

## License / 许可证

No `LICENSE` file is currently included in this repository. All rights reserved unless otherwise stated.

本仓库目前未包含 `LICENSE` 文件。除非另有说明，保留所有权利。

---

<!-- series-footer:start -->

<p align="center">
<a href="https://github.com/SonghaiFan/narrative-graph"><picture data-monochrome="ttng"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/ttng-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/ttng.png" width="32" height="32" alt="ttng" title="ttng" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/cytocausal"><picture data-monochrome="cytocausal"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/cytocausal-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/cytocausal.png" width="32" height="32" alt="cytocausal" title="cytocausal" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/aethel"><picture data-monochrome="aethel"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/aethel-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/aethel.png" width="32" height="32" alt="Aethel" title="Aethel" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/visdelta"><picture data-monochrome="visdelta"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/visdelta-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/visdelta.png" width="32" height="32" alt="VisDelta" title="VisDelta" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/syuze"><picture data-monochrome="syuze"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/syuze-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/syuze.png" width="32" height="32" alt="syuze" title="syuze" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/news-metro"><picture data-monochrome="news-metro"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/news-metro-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/news-metro.png" width="32" height="32" alt="News Metro" title="News Metro" /></picture></a>
</p>

<p align="center"><a href="https://github.com/SonghaiFan/access">Access</a> · <a href="https://github.com/SonghaiFan/perspectiva">Perspectiva</a></p>

<p align="center"><sub>Frank series · Made by <a href="https://github.com/SonghaiFan">Songhai Fan</a></sub></p>

<!-- series-footer:end -->

<p align="right">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/brand/frank-signature-dark.svg" />
    <img src=".github/brand/frank-signature-light.svg" width="72" alt="Frank" />
  </picture>
</p>
