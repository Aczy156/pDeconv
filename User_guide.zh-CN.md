# pDeconv 使用手册

[下载 Linux 推理包](https://github.com/Aczy156/pDeconv/releases/download/pDeconv_v0.1/pDeconv_v0.1-linux-x86_64.tar.gz) · [English manual](User_guide.md) · [中文主页](README.zh-CN.md)

[安装](#安装) · [酵母示例](#用完整示例检查安装) · [处理自己的 RAW](#处理自己的-raw) · [输出格式](#输出格式) · [导出参数](#调整导出设置) · [常见问题](#常见问题)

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

MGF 和 TSV 都写在 `examples/` 下，与示例 RAW 同目录。可以用以下命令分别核对谱图数和母离子记录数。

```bash
demo=examples/02052023_Yeast_KO_3Th_2p5ms_KO54_rep01
grep -c '^BEGIN IONS' "${demo}-pDeconv.mgf"
awk 'END {print NR-1}' "${demo}-pDeconv-precursors.tsv"
```

## 处理自己的 RAW

在解压后的 `pDeconv/` 目录运行。将 `/data/sample.raw` 换成自己的 Thermo DIA RAW 路径，路径中有空格时加引号。

### 导出伪谱图

```bash
bash run_pseudo.sh cpu /data/sample.raw
```

输出 `/data/sample-pDeconv.mgf`，可送入 DDA 搜索引擎。使用单张 NVIDIA GPU 时，命令改为 `CUDA_VISIBLE_DEVICES=0 bash run_pseudo.sh gpu /data/sample.raw`。

### 导出母离子表

```bash
bash run_precursor.sh cpu /data/sample.raw
```

输出 `/data/sample-pDeconv-precursors.tsv`。这个流程合并母离子检测结果，跳过碎片解码。两个导出入口均支持多卡，例如用 `CUDA_VISIBLE_DEVICES=0,1 bash run_precursor.sh gpu /data/sample.raw` 在两张卡上导出母离子表。GPU 模式默认使用第 0 张卡。

## 输出格式

### 读取伪谱图

MGF 每张谱先给出母离子 m/z（`PEPMASS`）、电荷、保留时间（秒）和扫描编号，再逐行列出碎片 m/z 与强度。以下是 CPU 示例中第一张伪谱图的谱头和前三个碎片峰。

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

每行对应合并检测记录后的一个预测母离子。CPU 示例第一行为 m/z **789.3562012**、电荷 **3+**、保留时间 **91.10266794 秒**。

| 字段 | 含义 |
| --- | --- |
| `feature_id` | 导出母离子的标识符。 |
| `precursor_mz`、`charge` | 母离子质荷比和预测电荷态。 |
| `rt_sec` | 最高分检测记录的保留时间，单位为秒。 |
| `ms1_peak_height` | 该母离子保留的 MS1 强度轨迹中的最大值。 |
| `model_score` | 母离子模型分数，范围为 0 到 1。 |
| `evidence_scans`、`source_predictions` | 分别为支持扫描数和合并到该母离子的检测记录数。 |
| `first_detection_rt_sec`、`last_detection_rt_sec` | 参与合并的记录中最早和最晚的检出时间，单位为秒。 |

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

## 常见问题

**在哪里看肽段鉴定结果？** pDeconv 导出伪谱图或母离子特征。要获得肽段序列，可将 MGF 交给 pFind、MSFragger 或 Comet 等 DDA 搜索引擎。

**同一份 RAW 怎么重新跑？** 指定新的 `PDECONV_WORK_DIR` 和输出文件名。伪谱图使用 `PDECONV_MGF_OUT`，母离子表使用 `PDECONV_TABLE_OUT`。[阈值示例](#调整导出设置)给出了重新导出 MGF 的完整命令。

**为什么 GPU 模式识别不到显卡？** 在安装目录运行 `nvidia-smi` 查看驱动，再用 `.venv/bin/python -c 'import torch; print(torch.cuda.device_count())'` 查看 PyTorch 可见的显卡数。运行 GPU 版前需执行 `bash setup.sh gpu`。

需要协助时，请附上运行命令、CPU/GPU 模式和错误日志的末尾几行。[提交 GitHub Issue](https://github.com/Aczy156/pDeconv/issues/new)
