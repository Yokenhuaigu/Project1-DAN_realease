# ResNet18 × DAN｜从一张人脸看懂七分类

一个基于 RAF-DB 的表情识别教学项目。用同一张示例图观察 ResNet18 的逐层计算、DAN 的多头注意力，再上传自己的照片看看模型如何分类。

[快速开始](#快速开始) · [三个网页](#三个网页) · [模型下载](#模型下载)

## 快速开始

> 推荐使用 Windows 64 位、Python 3.12、Git 和已安装驱动的 NVIDIA 显卡。训练、评估和网页模型推理均使用 CUDA。网页演示使用自带的示例图与自动下载的权重，适合先体验再准备训练数据。

打开 PowerShell，依次执行下面四步。

**1. 下载项目并进入目录**

```powershell
git clone https://github.com/Yokenhuaigu/Project1-DAN_realease.git
cd Project1-DAN_realease
```

克隆成功后，`Get-ChildItem` 可以看到 `README.md`、`requirements.txt` 以及 `networks/`、`training/`、`evaluation/`、`utils/`、`web/` 等代码目录。

**2. 创建独立环境并安装依赖**

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

首次安装会下载 PyTorch 2.7.1、torchvision 0.22.1 的 CUDA 11.8 构建，以及网页、训练和绘图依赖。安装后运行 `.\.venv\Scripts\python.exe -m pip check`，正常会显示 `No broken requirements found.`。完整自检和排错见 [环境配置](docs/ENVIRONMENT.md)。

**3. 启动三个页面**

```powershell
.\.venv\Scripts\python.exe web/run_demo.py
```

启动脚本会验证 `cuda:0`，打印 PyTorch 版本、CUDA 构建版本和显卡型号，并下载和校验缺少的演示权重。

如果自动下载失败，可手动下载 [演示权重 `demo_weights.zip`](https://github.com/Yokenhuaigu/Project1-DAN_realease/releases/download/dan-rafdb-8872/demo_weights.zip)，放到项目根目录，按 [演示权重说明](weights/README.md) 核对 SHA-256 后解压，再重试启动。

```powershell
Expand-Archive -LiteralPath .\demo_weights.zip -DestinationPath .
```

**4. 打开网页**

终端显示 `请在浏览器打开 http://127.0.0.1:17862（模型设备 cuda:0）` 后，打开 [本地演示](http://127.0.0.1:17862)。页面顶部可切换三项功能。演示结束后回到终端，按 `Ctrl+C` 停止。

## 三个网页

![ResNet18 网络可视化实拍，含示例照片、各层通道与特征图](docs/images/resnet18.png)

| 页面 | 地址 | 可以体验什么 |
| --- | --- | --- |
| ResNet18 结构可视化 | `/` | 从输入照片跟踪卷积、残差块、池化和七分类。点击节点查看算子和特征通道。 |
| DAN 注意力可视化 | `/dan` | 查看四个注意力头的空间与通道计算，以及头间融合如何影响最终分类。 |
| 照片表情识别 | `/expression/` | 上传一张照片，查看人脸框与七类表情概率。 |

| DAN 多头注意力 | 统一站点的照片识别 |
| --- | --- |
| ![DAN 页面实拍](docs/images/dan.png) | ![照片表情识别页面实拍](docs/images/expression.png) |

DAN 可视化和照片识别共用 `dan_8872.pth`。识别流程先用 OpenCV 在本机定位人脸，再由 DAN 在 CUDA 上完成七分类。照片处理由本机服务完成。

## 模型下载

| 模型 | RAF-DB 准确率 | 下载 |
| --- | ---: | --- |
| ResNet18 | [83.28%](results/resnet18/result.json) | [校准权重](https://github.com/Yokenhuaigu/Project1-DAN_realease/releases/download/resnet18-rafdb-20261218/resnet18-rafdb-8328.zip) |
| DAN | [88.72%](results/dan/result.json) | [四头 DAN 权重](https://github.com/Yokenhuaigu/Project1-DAN_realease/releases/download/dan-rafdb-8872/dan_8872.pth) |

两项成绩均使用 RAF-DB 官方测试集的 3,068 张图像。ResNet18 使用第 40 轮校准权重，DAN 使用逐轮评估中准确率最高的第 15 轮权重。测试集参与了选模。

[网页权重与校验](weights/README.md) · [数据集](datasets/README.md) · [初始化权重](model/README.md)
