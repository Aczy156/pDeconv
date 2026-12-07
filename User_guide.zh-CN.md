# 用 pDeconv 处理 Thermo DIA 数据

[下载 Linux 推理包](https://github.com/Aczy156/pDeconv/releases/download/pDeconv_v0.1/pDeconv_v0.1-linux-x86_64.tar.gz) · [English manual](User_guide.md) · [中文主页](README.zh-CN.md)

## 安装

准备 Linux x86-64、Python 3.12、venv、Bash 和 util-linux（含 `taskset`、`prlimit`）。使用 NVIDIA GPU 时，驱动需要兼容 CUDA 12.1 版 PyTorch。安装 GPU 版也可以运行 CPU 模式。

```bash
tar -xzf pDeconv_v0.1-linux-x86_64.tar.gz
cd pDeconv
bash setup.sh cpu
```

如需 GPU，最后一行改为 `bash setup.sh gpu`。要选择具体的 Python 3.12，可在安装命令前加 `PYTHON=/path/to/python3.12`。安装时会创建包内虚拟环境，并从原发布方下载 Thermo RAW 读取器及 .NET 运行时。之后可以离线推理。[Thermo 读取器及许可](https://github.com/thermofisherlsms/RawFileReader) · [.NET 运行时](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)

## 用完整示例检查安装

```bash
bash run_pseudo.sh cpu
bash run_precursor.sh cpu
```

省略 RAW 路径时，两条命令分别处理包内酵母 KO54 的全部 28,079 个 Event。默认参数下，CPU 实测得到 **549 张伪谱图**和 **549 条母离子记录**，单张 RTX 3090 实测得到 **553 张伪谱图**。这些数字是导出量，肽段鉴定须将 MGF 送入搜索引擎。[示例数据来源](https://www.ebi.ac.uk/pride/archive/projects/PXD046386)

## 处理自己的 RAW

按需要选择一项。默认输出到 RAW 所在目录。

| 任务 | 命令 | 结果 |
| --- | --- | --- |
| CPU 导出伪谱图 | `bash run_pseudo.sh cpu /data/sample.raw` | `/data/sample-pDeconv.mgf` |
| 单卡导出伪谱图 | `CUDA_VISIBLE_DEVICES=0 bash run_pseudo.sh gpu /data/sample.raw` | `/data/sample-pDeconv.mgf` |
| 双卡导出母离子 | `CUDA_VISIBLE_DEVICES=0,1 bash run_precursor.sh gpu /data/sample.raw` | `/data/sample-pDeconv-precursors.tsv` |

两个入口都支持 CPU 或 GPU，GPU 默认单卡。文件路径包含空格时用引号括起。

### 读取伪谱图

MGF 每张谱先给出母离子 m/z（`PEPMASS`）、电荷、保留时间（秒）和扫描编号，再逐行列出碎片 m/z 与强度。主页谱图对应的 MGF 谱头和前三个峰如下。

```text
BEGIN IONS
TITLE=02052023_Yeast_KO_3Th_2p5ms_KO54_rep01.18512.18512.1.dta
PEPMASS=789.356201
CHARGE=3+
RTINSECONDS=91.1027
SCANS=18512
212.103577 699.4619
216.097336 1510.0137
283.139526 1018.5135
```

### 读取母离子表

TSV 每行对应一个预测母离子，包含 `precursor_mz`、`charge` 和 `rt_sec`，另有 MS1 峰高、模型分数、支持扫描数和首次、末次检出时间。CPU 示例第一行为 m/z **789.3562012**、**3 价**、保留时间 **91.10266794 秒**，有 **5 次扫描**支持。

## 调整导出设置

| 参数 | 作用 |
| --- | --- |
| `PDECONV_MONO_THRESHOLD` | 母离子分数阈值，默认 0.3796。调低会接纳更多候选。 |
| `PDECONV_WORK_DIR` | 存放中间 Event 和预测结果的新目录，默认位于 RAW 旁的 `.pdeconv-work` 下。 |
| `PDECONV_MGF_OUT` / `PDECONV_TABLE_OUT` | 最终 MGF 或母离子 TSV 的新路径，父目录须已存在。 |

例如，对同一份 RAW 改用 0.46 的阈值重新导出，并保留原来的结果：

```bash
PDECONV_MONO_THRESHOLD=0.46 PDECONV_WORK_DIR=/scratch/sample-046 \
PDECONV_MGF_OUT=/data/sample-046.mgf bash run_pseudo.sh cpu /data/sample.raw
```

遇到路径已存在的提示，请同时换用新的工作目录和输出文件名。如果程序找不到 GPU，可先运行 `nvidia-smi`，再在包内运行 `.venv/bin/python -c 'import torch; print(torch.cuda.device_count())'` 核对可见卡数。[提交使用问题](https://github.com/Aczy156/pDeconv/issues/new)
