# Fotora SHARP

用于单张图像三维重建与新视角合成实验的 Windows x64 运行环境。包含 Apple SHARP 模型、推理脚本及 GPU 运行依赖，可用于研究视角变化下的遮挡、视差和重建误差。

**模型仅限非商业科学研究和学术开发。** 实验、分析或测试须以增进科学知识和推进研究为唯一目的。许可排除商业利用、产品开发及在商业产品或服务中的使用。日常照片欣赏不属于本项目所述的研究场景。免费使用或公开代码不会扩大模型许可范围。

Apple Machine Learning Research Model is licensed under the Apple Machine Learning Research Model License Agreement.

[模型许可原文](licenses/SHARP-LICENSE_MODEL) · [Apple 代码许可](licenses/SHARP-LICENSE) · [致谢](licenses/SHARP-ACKNOWLEDGEMENTS) · [第三方组件与源码](THIRD_PARTY_NOTICES.md)

## 下载与解压

[下载科研运行环境](https://github.com/Yangwij/Fotora-SHARP/releases/latest) · [SHA-256 校验清单](SHA256SUMS.txt)

适用于 Windows x64 和支持 CUDA 的 NVIDIA 显卡。显卡驱动需单独安装。下载量约 4.09 GiB，解压后约 6.26 GiB，另需预留缓存空间。本地测试使用 RTX 4050 Laptop GPU。压缩包内的运行库共同组成这一研究环境。

| 文件 | 内容 | 大小 |
| --- | --- | ---: |
| `SHARP-Core.7z` | 研究代码、运行脚本及 Apple 许可 | 47.6 KiB |
| `SHARP-Python.7z` | Python 3.13 及基础运行库 | 8.1 MiB |
| `SHARP-Packages.7z` | 科学计算与图像处理依赖 | 30.8 MiB |
| `SHARP-PyTorch.7z` | PyTorch、torchvision、gsplat | 422.6 MiB |
| `SHARP-CUDA.7z` | 仅供本应用使用的 GPU 运行库 | 1,238 MiB |
| `SHARP-Model.7z.001` | 模型分卷 1 | 1,900 MiB |
| `SHARP-Model.7z.002` | 模型分卷 2 | 591.4 MiB |

1. 将表中七个文件下载至同一目录。核对下方命令的输出与校验清单。校验失败时重新下载对应文件。
2. 使用 7-Zip 将五个单独的 `.7z` 文件和 `.7z.001` 依次解压到同一个空目录。选择“解压到当前位置”或指定同一个目标目录，避免为每个包另建子目录。第二分卷由 7-Zip 自动读取。
3. 合并后的 `SHARP` 目录应直接包含 `python.exe`、`sharp.pt`、`worker.py`、`gsplat_cuda.pyd` 和 `packages`。在 Fotora 设置中选择该目录，校验通过后，在照片查看器中按 **V** 切换研究视图。

```powershell
Get-FileHash -Algorithm SHA256 -Path .\SHARP-*.7z*
```

发布附件中的 `SHARP-Sources.zip` 提供部分第三方组件的对应源码与构建材料。GitHub 自动生成的 Source code 归档仅包含本仓库内容。二者均无需解压到运行目录。

## 模型和组件的使用范围

模型来源为 [Apple ml-sharp](https://github.com/apple-aiml-research/ml-sharp)。本次打包直接使用现有模型文件，未在打包过程中训练、微调或修改权重。模型文件 SHA-256 为 `94211a75198c47f61fca7d739ba08a215418d8d398d48fddf023baccc24f073d`。

使用、修改或再分发前须阅读并遵守模型许可。再分发须随附协议全文和上述英文署名。模型衍生作品须明确标识并披露修改。不得暗示 Apple 背书。模型限制仅适用于对应材料，各独立组件按各自条款授权。
