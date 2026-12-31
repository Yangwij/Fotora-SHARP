# 第三方组件与源码

[Apple SHARP](https://github.com/apple-aiml-research/ml-sharp) 的[代码许可](licenses/SHARP-LICENSE)、[模型许可](licenses/SHARP-LICENSE_MODEL)分别适用于代码和模型。SHARP 引用的第三方组件及其许可详见 Apple 随项目提供的[第三方版权声明](licenses/SHARP-ACKNOWLEDGEMENTS)。核心包保留原始文件。研究用途的限制不替代各独立软件组件的许可。

## 运行依赖

- CPython 3.13.17 随附 [Python 许可](licenses/Python.txt)。Microsoft Visual C++ 运行库受 [Microsoft 分发条款](https://learn.microsoft.com/en-us/cpp/windows/redistributing-visual-cpp-files)约束。
- PyTorch 2.9.1+cu128 及 torchvision 0.24.1+cu128 的许可和第三方声明位于各自的 `.dist-info` 目录。gsplat 1.5.3 采用 [Apache 2.0](licenses/gsplat.txt)。
- NVIDIA 库仅作为本应用的运行依赖分包传输，限本应用调用，不提供独立 SDK 或其他应用的使用授权。适用 [CUDA Toolkit 12.8 许可](https://docs.nvidia.com/cuda/archive/12.8.1/eula/index.html)及 [cuDNN 9.10.2 许可](https://docs.nvidia.com/deeplearning/cudnn/backend/v9.10.2/reference/eula.html)。须遵守各自的使用和再分发限制，保留权利声明，不得将 NVIDIA 专有库置于其他软件的开源许可之下。
- pillow-heif 1.9.0 的源码采用 BSD-3-Clause，随附二进制包标注为 [GPLv2](licenses/GPL-2.0.txt)。libheif 和 libde265 采用 LGPLv3，x265 采用 GPLv2。[组件版本及上游源码](licenses/LICENSES_bundled.txt)。
- plyfile 1.1.5 采用 [GPLv3 或更高版本](licenses/GPL-3.0.txt)。其他依赖保留各包中的版权、许可及声明文件。

## 对应源码

[下载 SHARP-Sources.zip](https://github.com/Yangwij/Fotora-SHARP/releases/latest/download/SHARP-Sources.zip) 与二进制包位于同一发布页。归档包括以下上游材料，按各自原许可提供。

| 组件 | 源码与构建材料 |
| --- | --- |
| pillow-heif 1.9.0 | [PyPI 源码包](https://pypi.org/project/pillow-heif/1.9.0/)及 [v1.9.0](https://github.com/bigcat88/pillow_heif/tree/v1.9.0) 的 libheif/windows、libheif/build_libs.py 和 wheels.yml |
| libheif 1.23.7、libde265 1.1.3、x265 4.3 | 对应上游版本源码及构建文件 |
| plyfile 1.1.5、gsplat 1.5.3 | PyPI 源码包 |

## Python 包清单

以下版本取自运行环境中的包元数据。完整许可见解压后 `SHARP/packages` 下对应的 `.dist-info` 目录。

| 包 | 版本 |
| --- | --- |
| anyio | 4.16.0 |
| click | 8.5.1 |
| colorama | 0.4.6 |
| contourpy | 1.4.0 |
| cycler | 0.12.1 |
| filelock | 4.7.0 |
| fonttools | 4.69.1 |
| fsspec | 2026.9.0 |
| gsplat | 1.5.3 |
| h11 | 0.16.0 |
| httpcore2 | 2.18.2 |
| httpx2 | 2.18.2 |
| huggingface_hub | 2.8.0 |
| idna | 3.22 |
| ImageIO | 2.39.0 |
| jaxtyping | 0.3.11 |
| Jinja2 | 3.1.6 |
| kiwisolver | 1.5.1 |
| markdown-it-py | 4.4.0 |
| MarkupSafe | 3.0.4 |
| matplotlib | 3.11.2 |
| mdurl | 0.1.2 |
| mpmath | 1.3.0 |
| networkx | 3.7 |
| numpy | 2.5.5 |
| packaging | 26.4 |
| pillow_heif | 1.9.0 |
| pillow | 13.0.0 |
| plyfile | 1.1.5 |
| Pygments | 2.21.1 |
| pyparsing | 3.3.4 |
| python-dateutil | 4.0.0 |
| PyYAML | 6.0.5 |
| rich | 15.0.0 |
| safetensors | 0.8.0 |
| scipy | 1.18.1 |
| sympy | 1.14.0 |
| timm | 1.0.32 |
| torch | 2.9.1+cu128 |
| torchvision | 0.24.1+cu128 |
| tqdm | 4.70.2 |
| truststore | 0.10.5 |
| typing_extensions | 4.16.0 |
| tzdata | 2026.6 |
| wadler_lindig | 0.1.8 |
