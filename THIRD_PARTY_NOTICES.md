# 第三方声明与素材来源

本文件记录《江城子·密州出猎》三维网页中使用的第三方软件和制作资料。项目原创网页代码的许可见 [LICENSE](./LICENSE)。

## 作品与制作资料

| 内容 | 来源与范围 |
| --- | --- |
| 词作 | 北宋苏轼《江城子·密州出猎》。网页根据原词编排分句、镜头与词注。 |
| 角色、动物与场景 | 项目使用 Tripo 生成部分模型，在 Blender 中进行造型、骨骼、姿态、材质和场景装配。人物形象为艺术创作。 |
| 人物基础资料 | 头部、手部及眼部制作参考了 MakeHuman 的[基础网格、形态与眼部资料](https://github.com/makehumancommunity/makehuman/tree/a8bc2d54ff0ac92e78ff71431b1023eda42bf482/makehuman/data)及[系统素材包](https://static.makehumancommunity.org/assets/assetpacks/makehuman_system_assets.html)中的皮肤纹理。所用基础素材标注为 [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)。 |
| 朗诵 | 两条普通话朗诵由项目使用 Qwen3-TTS VoiceDesign 生成，按镜头和换气点整理。网页仅提供成品音轨。 |
| 配图 | 首页使用项目封面画作，README 中的场景图为本项目实机截图。 |

项目的 MIT 代码许可不自动授予上述模型、图像、贴图、音频等素材的单独使用或再分发权。已有独立许可的素材沿用其原许可。

### 环境与地表

下列资料来自 [Poly Haven](https://polyhaven.com/)，原始资产采用 [CC0](https://polyhaven.com/license)。网页运行时会直接读取 [Autumn Field (Pure Sky)](https://polyhaven.com/a/autumn_field_puresky)、[Grass Path 2](https://polyhaven.com/a/grass_path_2) 和 [Forest Floor](https://polyhaven.com/a/forest_floor)。

下表为地景制作阶段留存的纹理与植物资料索引。

- 建筑与木材　[Clay Plaster](https://polyhaven.com/a/clay_plaster) · [Grey Roof Tiles](https://polyhaven.com/a/grey_roof_tiles) · [Japanese Cedar Planks](https://polyhaven.com/a/japanese_cedar_planks) · [Chinese Cedar Bark](https://polyhaven.com/a/chinese_cedar_bark)
- 岩土、草地与石墙　[Rock Face 03](https://polyhaven.com/a/rock_face_03) · [Stony Dirt Path](https://polyhaven.com/a/stony_dirt_path) · [Withered Grass](https://polyhaven.com/a/withered_grass) · [Sparse Grass](https://polyhaven.com/a/sparse_grass) · [Rustic Stone Wall 02](https://polyhaven.com/a/rustic_stone_wall_02)
- 植物　[Shrub 02](https://polyhaven.com/a/shrub_02) · [Grass Medium 02](https://polyhaven.com/a/grass_medium_02) · [Tree Small 02](https://polyhaven.com/a/tree_small_02) · [Fir Tree 01](https://polyhaven.com/a/fir_tree_01)

## 网页所含第三方软件

以下为随构建产物使用的库和运行时代码的版权及许可声明。gltfpack 仅在构建时用于打包 GLB。

### [Three.js 0.180.0](https://github.com/mrdoob/three.js/tree/r180)

```text
The MIT License

Copyright © 2010-2025 three.js authors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```

### [MeshoptDecoder 0.22.0](https://github.com/zeux/meshoptimizer/tree/v0.22)

```text
MIT License

Copyright (c) 2016-2024 Arseny Kapoulkine

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### [Vite 7.3.5](https://github.com/vitejs/vite/tree/v7.3.5)

```text
MIT License

Copyright (c) 2019-present, VoidZero Inc. and Vite contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
