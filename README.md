<h1 align="center">
  <a href="https://aethel.songhai.site">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/brand/lockup-dark.svg" />
      <img src=".github/brand/lockup-light.svg" width="320" alt="Aethel" />
    </picture>
  </a>
</h1>

<p align="center"><b>Listen, look and compare variations.</b></p>

<p align="center">听、看、比较变奏。</p>

<p align="center">
  <a href="https://aethel.songhai.site">Live explorer / 在线浏览</a> ·
  <a href="#run-the-explorer--运行浏览器前端">Run the explorer / 运行前端</a> ·
  <a href="docs/project_engineering_explanation.md">Engineering notes / 工程说明</a> ·
  <a href="PROJECT_PROGRESS.md">Progress log / 进度记录</a>
</p>

![The Aethel explorer: thousands of theme and variation segments in a 3D space, coloured by period.](.github/brand/screenshot.jpg)

Aethel turns the theme and each variation of a Theme & Variations piece into a visual object you can hear, see and compare. It asks whether variations that sound alike also look alike, and whether similarity in a deep audio embedding can be explained with interpretable features.

Aethel 把主题与变奏（Theme & Variations）作品中的主题和每段变奏，变成可以听、可以看、可以比较的视觉对象。它想回答：听起来相似的变奏，看起来是否也相似？深度音频表示中的相似性，能否用可解释的特征来说明？

## How it works / 工作原理

Heavy audio work runs offline in Python; the browser only reads the results.

繁重的音频计算在 Python 中离线完成；浏览器只读取结果。

```text
CSV annotation → raw WAV → segmented WAV → handcrafted features + MERT embeddings
  → similarity, reduction and clustering → waveform thumbnails → React + Three.js explorer
```

- **Annotations:** `data/TV_annotation_clean.csv` holds 692 recordings (Classical, Romantic and Modern) with the boundaries and labels of each theme (`T`), variation (`V1`…`Vn`) and extra section.<br>**标注：** `data/TV_annotation_clean.csv` 收录 692 条录音（古典、浪漫和现代时期），记录每段主题（`T`）、变奏（`V1`…`Vn`）和附加段落的边界与标签。
- **Features:** 35 handcrafted audio features per segment, and MERT-v1-330M embeddings.<br>**特征：** 每个片段 35 维手工音频特征，以及 MERT-v1-330M embedding。
- **Explorer:** Map, Side and 3D views, Follow, Gallery and Compare. Click a dot to hear that moment.<br>**浏览器：** Map、Side 和 3D 视图，以及 Follow、Gallery 和 Compare。点击一个点就能听到对应的片段。

## Repository layout / 目录结构

| Path / 路径 | What it is / 内容 |
| --- | --- |
| [tv_core.py](tv_core.py) | Core library: dataset, handcrafted features, MERT embedder, similarity<br>核心库：数据集、手工特征、MERT 提取、相似度 |
| [backend/pipeline](backend/pipeline) | Ordered processing scripts: cut segments, extract features and embeddings<br>按顺序执行的处理脚本：切分片段、提取特征和 embedding |
| [backend/analysis](backend/analysis) | Feature selection, reduction, clustering and thumbnail rendering<br>特征选择、降维、聚类和缩略图渲染 |
| [backend/export](backend/export) | Writes the explorer's data files to `explorer_app/src/data/`<br>把浏览器所需的数据写入 `explorer_app/src/data/` |
| [notebooks](notebooks) | The main pipeline notebook; run it from the repository root<br>主流程 notebook；需要从仓库根目录运行 |
| [explorer_app](explorer_app) | The React, Vite and Three.js explorer deployed to the live site<br>部署到线上站点的 React、Vite 与 Three.js 浏览器 |
| [docs](docs) | Engineering notes and cluster analysis (Chinese)<br>工程说明和聚类分析（中文） |

## Run the explorer / 运行浏览器前端

You need Node.js and npm.

需要 Node.js 和 npm。

```sh
cd explorer_app
npm install
npm run dev
```

Open `http://localhost:3000`. The explorer reads pre-computed files in `explorer_app/src/data/`, so it runs without Python or audio.

打开 `http://localhost:3000`。浏览器读取 `explorer_app/src/data/` 中预先计算好的文件，所以不需要 Python 或音频也能运行。

Audio files are not in this repository. Regenerating features or embeddings needs the audio and the Python environment described in [AGENTS.md](AGENTS.md).

音频文件不在这个仓库里。重新生成特征或 embedding 需要音频和 [AGENTS.md](AGENTS.md) 中说明的 Python 环境。

---

<!-- series-footer:start -->

<p align="center">
<a href="https://github.com/SonghaiFan/narrative-graph"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/ttng.svg" width="32" height="32" alt="ttng" title="ttng" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/cytocausal"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/cytocausal.svg" width="32" height="32" alt="cytocausal" title="cytocausal" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/aethel"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/aethel.svg" width="32" height="32" alt="Aethel" title="Aethel" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/visdelta"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/visdelta.svg" width="32" height="32" alt="VisDelta" title="VisDelta" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/syuze"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/syuze.svg" width="32" height="32" alt="syuze" title="syuze" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/news-metro"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/news-metro.svg" width="32" height="32" alt="News Metro" title="News Metro" /></a>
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
