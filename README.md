# ResNet18 × DAN｜从一张人脸看懂七分类

用 ResNet18 和 DAN 识别 RAF-DB 的七类表情。首次运行请先[安装环境](#安装环境)，然后按用途选择入口。

| 我想做什么 | 运行入口 | 需要准备什么 |
| --- | --- | --- |
| 浏览网络结构、上传照片识别表情 | [启动网页](#启动网页) | 首次启动自动下载网页权重，无需数据集 |
| 从预训练主干开始完整训练 40 轮 | [训练 ResNet18](#训练-resnet18) · [训练 DAN](#训练-dan) | RAF-DB 和对应的初始化权重 |
| 查看已发布模型的准确率和混淆矩阵 | [模型下载](#模型下载) · [复测模型](#复测模型) | RAF-DB 和对应的七分类权重，无需重新训练 |

## 安装环境

以下命令适用于 Windows 64 位的 PowerShell。请先安装 Git、Python 3.12 和 NVIDIA 显卡驱动。网页推理、训练和复测都需要 CUDA。

**首次下载项目**。已有源码时，直接进入含 `README.md` 和 `requirements.txt` 的项目根目录。后续命令均在该目录执行。

```powershell
git clone https://github.com/Yokenhuaigu/Project1-DAN_realease.git
Set-Location .\Project1-DAN_realease
```

**创建虚拟环境并检查 GPU**。已安装依赖时，只需运行最后一行自检。

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -c "from utils.gpu_runtime import require_cuda; require_cuda()"
```

看到 `torch.cuda.is_available()=True` 和显卡型号后即可继续。若 `py` 找不到解释器，可将 `py -3.12` 换成 Python 3.12 的完整路径，例如 `& "C:\Python312\python.exe" -m venv .venv`。更多排错步骤见[环境配置](docs/ENVIRONMENT.md)。

## 启动网页

一条命令同时启动 ResNet18、DAN 和照片识别三个页面。

```powershell
.\.venv\Scripts\python.exe web/run_demo.py
```

等终端打印访问地址后，保持窗口开启，在浏览器中打开下列链接。按 `Ctrl+C` 停止服务。首次启动会自动下载并校验权重，下载失败时可按[手动安装说明](weights/README.md)操作。

| 页面 | 功能 |
| --- | --- |
| [ResNet18 结构可视化](http://127.0.0.1:17862/) | 点击卷积、残差块和分类层，查看特征图和计算过程 |
| [DAN 注意力可视化](http://127.0.0.1:17862/dan) | 查看四个注意力头的空间权重、通道权重和融合结果 |
| [DAN 照片表情识别](http://127.0.0.1:17862/expression/) | 上传照片，在本机检测人脸并查看七类表情概率 |

两个 DAN 页面共用 `weights/demo/dan_8872.pth`。ResNet18 结构页使用独立演示权重 `resnet18_explainer.pth`。复测 83.28% 请使用下方的 `calibrated.pth`。

<details>
<summary>查看三个页面的截图</summary>

![ResNet18 网络结构与特征图](docs/images/resnet18.png)

| DAN 注意力可视化 | 照片表情识别 |
| --- | --- |
| ![DAN 注意力页面](docs/images/dan.png) | ![照片表情识别页面](docs/images/expression.png) |

</details>

## 准备数据集

**训练和复测共用这一步，只需准备一次。** 下载 [raf-basic.zip](https://github.com/Yokenhuaigu/Project1-DAN_realease/releases/download/raf-basic-v1/raf-basic.zip)，放在项目根目录。首次使用时校验并解压。

```powershell
$hash = (Get-FileHash .\raf-basic.zip -Algorithm SHA256).Hash
if ($hash -ne '09bb35c1536db727998c6d537608adba526368f2b03af27b830bb9a8870dc550') { throw '数据包校验失败' }
Expand-Archive -LiteralPath .\raf-basic.zip -DestinationPath .\datasets
```

已有数据集时，直接检查下列路径和图片数量。预期依次输出 `True`、`12271`、`3068`。标签文件名保留原始拼写 `list_patition_label.txt`，详见[数据集目录](datasets/README.md)。

```powershell
Test-Path .\datasets\raf-basic\EmoLabel\list_patition_label.txt
(Get-ChildItem .\datasets\raf-basic\Image\aligned -Filter 'train_*_aligned.jpg' -File).Count
(Get-ChildItem .\datasets\raf-basic\Image\aligned -Filter 'test_*_aligned.jpg' -File).Count
```

## 完整训练

先[准备数据集](#准备数据集)，再下载所选模型的[初始化权重](model/README.md)。单卡运行两个模型时，建议关闭网页服务，等第一个模型训练完再启动第二个。

### 训练 ResNet18

下载 [ImageNet 初始化权重](https://github.com/Yokenhuaigu/Project1-DAN_realease/releases/download/training-weights-v1/resnet18-baseline.pth)，保存为 `model/resnet18-baseline.pth`。

```powershell
.\.venv\Scripts\python.exe training/train_resnet18.py --raf_path datasets/raf-basic --epochs 40 --batch_size 32 --workers 2 --lr 0.0125 --seed 42
```

脚本冻结至 `layer3`，训练 `layer4` 和分类层。第 40 轮完成后，脚本用训练集校准 `layer4` 的 BatchNorm，再加载校准权重复测。等终端打印 `Final accuracy` 后读取结果。

每次运行都会在 `checkpoints/resnet18_runs/` 下新建子目录。终端的 `Checkpoint directory` 会显示具体路径。该目录中的 `calibrated.pth` 用于最终复测，`result.json` 保存准确率，`last.pth` 用于续训。[查看训练配置](results/resnet18/config.json)

### 训练 DAN

下载 [MS-Celeb 初始化权重](https://github.com/Yokenhuaigu/Project1-DAN_realease/releases/download/training-weights-v1/resnet18_dan.pth)，保存为 `model/resnet18_dan.pth`。下列命令使用四个注意力头，全量微调网络。

```powershell
.\.venv\Scripts\python.exe training/train_dan.py --raf_path datasets/raf-basic --epochs 40 --batch_size 32 --workers 2 --lr 0.0125 --num_head 4
```

每轮的 `Validation accuracy` 是当轮准确率，`best_acc` 是截至该轮的最高准确率。只有准确率超过 87% 且达到或追平当前最佳值时，脚本才会在 `checkpoints/` 下保存 `rafdb_epoch…_acc…_bacc….pth`。

常规 DAN 训练分支未固定随机种子，传入 `--seed` 也不会在该分支生效。重新训练的最佳轮次和准确率可能变化。要核对已发布的 88.72%，请直接复测下面的第 15 轮权重。[查看训练配置](results/dan/config.json)

## 模型下载

| 模型 | 正式权重 | RAF-DB 准确率 | 答对张数 |
| --- | --- | ---: | ---: |
| ResNet18 | [第 40 轮校准权重 ZIP](https://github.com/Yokenhuaigu/Project1-DAN_realease/releases/download/resnet18-rafdb-20261218/resnet18-rafdb-8328.zip) | [83.28%](results/resnet18/result.json) | 2,555 / 3,068 |
| DAN | [第 15 轮四头 DAN 权重](https://github.com/Yokenhuaigu/Project1-DAN_realease/releases/download/dan-rafdb-8872/dan_8872.pth) | [88.72%](results/dan/result.json) | 2,722 / 3,068 |

两套模型训练期间均逐轮评估 RAF-DB 官方测试集。DAN 按该测试集的最高准确率选取权重。下载文件可对照 [SHA-256 校验清单](weights/SHA256SUMS.txt) 核验。

## 复测模型

先[准备数据集](#准备数据集)，再按需下载上表中的正式权重。执行后，终端会显示样本数、准确率和平衡准确率，混淆矩阵会保存到 `checkpoints/`。

**ResNet18**　将 `resnet18-rafdb-8328.zip` 放到项目根目录。首次运行时解压，之后只需执行第二行。

```powershell
Expand-Archive -LiteralPath .\resnet18-rafdb-8328.zip -DestinationPath .
.\.venv\Scripts\python.exe evaluation/plot_confusion_matrix.py --checkpoint weights/resnet18_8328/calibrated.pth --raf-path datasets/raf-basic --device cuda --output checkpoints/resnet18_confusion.png
```

**DAN**　启动过新版网页可直接运行。单独下载时，先创建 `weights/demo/` 目录，将 `dan_8872.pth` 放入其中。

```powershell
.\.venv\Scripts\python.exe evaluation/plot_confusion_matrix.py --checkpoint weights/demo/dan_8872.pth --raf-path datasets/raf-basic --device cuda --output checkpoints/dan_confusion.png
```

复测自己训练的模型时，将对应命令中 `--checkpoint` 后的路径替换为本次训练生成的 `.pth` 文件路径。注意训练脚本使用 `--raf_path`，复测脚本使用 `--raf-path`。
