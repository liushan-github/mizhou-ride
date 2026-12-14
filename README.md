<h1 align="center">江城子 · 密州出猎</h1>

<p align="center">苏轼 · 北宋　｜　六幕 · 十六个分句 · 105 秒</p>

<p align="center">
  <a href="https://liushan-github.github.io/mizhou-ride/"><strong>入画 · 在线体验</strong></a>　·
  <a href="https://liushan-github.github.io/mizhou-ride/portrait.html">苏轼人物细览</a>　·
  <a href="./LICENSE">MIT License</a>
</p>

[![为报倾城随太守。苏轼回望，送行的百姓和骑队从密州城门一路延伸到近景。点击进入网页版。](docs/images/mizhou.jpg)](https://liushan-github.github.io/mizhou-ride/)

《江城子·密州出猎》是一部可以自由环看的三维诗词作品。镜头从密州城门出发，在“千骑卷平冈”时升到骑队上方，读到“鬓微霜”时收回到苏轼的面容。下阕的天色逐渐转冷，最后一幕留给西北方向的月亮。

画面由浏览器实时渲染。试着在[第 35.6 秒](https://liushan-github.github.io/mizhou-ride/?at=35.617)暂停，拖动视角看队伍和道旁的乡人，再切到「随骑视角」，从马背旁重新看这段路。

## 六幕选览

点图可直达画面所在的时刻。镜头会先停在这一帧，按播放键即可从这里继续听词。

| **01　出城** | **02　卷冈** | **03　孙郎** |
| :---: | :---: | :---: |
| [![密州城门前，苍鹰停在苏轼右臂上](docs/images/01-gate.jpg)](https://liushan-github.github.io/mizhou-ride/?at=11.8) | [![从高处望向穿过秋草的骑队](docs/images/02-cavalry.jpg)](https://liushan-github.github.io/mizhou-ride/?at=23.6) | [![林间低机位拍到虎从草丛中走出](docs/images/03-grove.jpg)](https://liushan-github.github.io/mizhou-ride/?at=40.38) |
| [右擎苍](https://liushan-github.github.io/mizhou-ride/?at=11.8) | [千骑卷平冈](https://liushan-github.github.io/mizhou-ride/?at=23.6) | [亲射虎，看孙郎](https://liushan-github.github.io/mizhou-ride/?at=40.38) |

| **04　微霜** | **05　云中** | **06　西北望** |
| :---: | :---: | :---: |
| [![晚照下的苏轼与苍鹰近景](docs/images/04-portrait.jpg)](https://liushan-github.github.io/mizhou-ride/?at=60.29) | [![暮色中，持节使者与边将隔路相对](docs/images/05-envoy.jpg)](https://liushan-github.github.io/mizhou-ride/?at=73.8) | [![月色下，苏轼遥望远处的山脊和烽燧](docs/images/06-moon.jpg)](https://liushan-github.github.io/mizhou-ride/?at=95) |
| [鬓微霜，又何妨](https://liushan-github.github.io/mizhou-ride/?at=60.29) | [持节云中](https://liushan-github.github.io/mizhou-ride/?at=73.8) | [西北望，射天狼](https://liushan-github.github.io/mizhou-ride/?at=95) |

> 首图来自线上播放界面，六幅分镜取自同一版本的实时三维场景，拍摄时隐藏了操作栏。人物、服饰和地景采用艺术化复原。

## 如何游览

打开[作品首页](https://liushan-github.github.io/mizhou-ride/)，点「入画」。建议在支持 WebGL 2 的浏览器中横屏观看。主场景首次加载约需下载 **130 MiB**，网络较慢时可能需要数分钟。加载失败可点「重新载入」，也可先点「读全词」。

| 操作 | 用法 |
| --- | --- |
| 播放与定位 | 空格暂停或继续，← / → 前后跳转 5 秒。拖动时间轴可定位到某个分句，「选幕」可跳到一幕的开头。 |
| 镜头与对焦 | 拖动环顾，滚轮推近或拉远，双击放大或还原。关闭「全景清晰」后，单击或轻触画面可对焦。 |
| 视角与界面 | 「随骑视角」切到近身机位，「诗境镜头」恢复逐句运镜。按 H 隐藏或显示界面。 |
| 朗诵与环境 | 可选男声、女声或静音。朗诵途中换声线会等当前分句结束。按 M 单独开关环境音。 |
| 画质与帧率 | 画质菜单提供原生、高清、超清三档，默认高清，可打开实时帧率显示。 |

人物细览支持拖动旋转。可直接查看[面容](https://liushan-github.github.io/mizhou-ride/portrait.html?part=face)、[执盏](https://liushan-github.github.io/mizhou-ride/portrait.html?part=hand)、[鹰手](https://liushan-github.github.io/mizhou-ride/portrait.html?part=glove)和[原雕](https://liushan-github.github.io/mizhou-ride/portrait.html?part=source)，再点「入画观词」回到对应镜头。

## 从词句到三维画面

| 环节 | 实现 |
| --- | --- |
| 资产制作 | 以人物和动物的多视图设计稿为依据，用 Tripo 生成模型，在 Blender 中调整几何、蒙皮、动作与材质，交付带骨骼动画的 GLB。 |
| 动作与镜头 | 以同一份分句时间表驱动朗诵、机位和光照。骑队沿古道前进，马蹄落点与骑手姿态按时间重新求值，拖动进度条也能回到对应姿势。 |
| 光影与景深 | Three.js 处理场景和骨骼，HDR 环境提供反射，ACES 映射亮度，GLSL 根据深度缓冲计算山雾与离焦，草木通过实例化绘制。 |
| 声音 | Web Audio 根据当前时间定位两条完整朗诵音轨。环境音单独控制，蹄声跟随马蹄落地的时点。 |
| 网络加载 | 支持分段请求时，每段模型数据最多 2 MiB。合并前核对文件版本，模型与环境贴图共用 4 个下载名额，单次请求失败后最多重试 3 次。 |

## 在本地打开

这个仓库提供可直接运行的静态发布文件。安装 Git 和 Python 3 后，在终端运行以下命令。

```sh
git clone --depth 1 https://github.com/liushan-github/mizhou-ride.git
cd mizhou-ride
python3 -m http.server 8080 --bind 127.0.0.1
```

访问 [本地首页](http://127.0.0.1:8080/) 或 [本地人物页](http://127.0.0.1:8080/portrait.html)。使用 HTTP 服务可以让浏览器正确加载模块、模型和音频。

## 文件与部署

| 路径 | 内容 |
| --- | --- |
| `index.html` · `portrait.html` | 诗词行程与人物细览 |
| `assets/` | Vite 构建的 JavaScript 与 CSS |
| `models/` · `landscape/` | 人物、动物、道具、地形、树木与旗帜 |
| `field/` · `art/` · `audio/` | HDR 天空、地表贴图、封面、加载图与男女声朗诵 |
| `docs/images/` | 本页使用的实机截图，主场景不会加载这些图片 |

本站由 GitHub Pages 从 `main` 分支根目录发布。其他静态托管服务也可以直接使用这个目录。资源采用相对路径，迁移时保留目录结构，建议让服务器支持 HTTP Range 请求。

## 许可与来源

本项目的原创网页代码采用 [MIT 许可证](./LICENSE)，署名为 **2026 liushan-github**。分发代码时请保留版权与许可声明。

Three.js、MeshoptDecoder 和 Vite 运行时代码保留各自的许可声明。模型、贴图、封面、朗诵和截图按各自来源处理，代码的 MIT 许可不自动涵盖这些素材。详见[第三方声明与素材来源](./THIRD_PARTY_NOTICES.md)。
