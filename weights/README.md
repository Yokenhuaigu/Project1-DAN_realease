# 网页权重

首次启动网页会自动下载并校验 [demo_weights.zip](https://github.com/Yokenhuaigu/Project1-DAN_realease/releases/download/dan-rafdb-8872/demo_weights.zip)。也可以在项目根目录手动校验并解压。

```powershell
$expected = (Get-Content .\weights\SHA256SUMS.txt | Where-Object { $_.EndsWith('  demo_weights.zip') }) -split '  '
if ((Get-FileHash .\demo_weights.zip -Algorithm SHA256).Hash -ne $expected[0]) { throw '权重包校验失败' }
Expand-Archive -LiteralPath .\demo_weights.zip -DestinationPath . -Force
```

| 文件 | 使用页面 |
| --- | --- |
| `weights/demo/resnet18_explainer.pth` | ResNet18 结构演示，沿用原演示模型 |
| `weights/demo/dan_8872.pth` | DAN 注意力可视化和照片表情识别 |

只使用 DAN 时，可以单独下载 [dan_8872.pth](https://github.com/Yokenhuaigu/Project1-DAN_realease/releases/download/dan-rafdb-8872/dan_8872.pth)。旧版 `dan_explainer.pth` 和 `dan_expression.pth` 不再使用。

[文件校验值](SHA256SUMS.txt) · [正式模型下载](../README.md#模型下载)
