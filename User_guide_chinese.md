# pDeconv 中文使用手册

[项目主页](README.md) · [English User Manual](User_guide.md) · [下载 Linux 推理包（`pDeconv_v1.0.0`）](https://github.com/Aczy156/pDeconv/releases/download/pDeconv_v1.0.0/pDeconv_v1.0.0-linux-x86_64.tar.gz)

**目录：** [1. 系统环境要求](#1-系统环境要求) · [2. 安装部署](#2-安装部署) · [3. 示例数据验证](#3-示例数据验证) · [4. 运行自己的数据](#4-运行自己的数据) · [5. 输出格式说明](#5-输出格式说明) · [6. 常用参数与环境变量](#6-常用参数与环境变量) · [7. 常见问题](#7-常见问题)

---

## 1. 系统环境要求

| 项目 | 要求 |
| --- | --- |
| 操作系统 | Linux x86-64 |
| 系统工具 | `bash`、`taskset`、`prlimit`（`util-linux`） |
| Python | Python 3.12（含 `venv` 模块） |
| GPU（可选） | 支持 CUDA 12.1 版 PyTorch 的 NVIDIA GPU 与驱动（安装 GPU 版同样支持 CPU 推理） |
| 网络要求 | 仅首次执行 `setup.sh` 时需联网下载依赖，后续推理完全离线运行 |

## 2. 安装部署

从 [Releases](https://github.com/Aczy156/pDeconv/releases/tag/pDeconv_v1.0.0) 下载 Linux 推理包并解压，根据硬件选择 GPU 或 CPU 模式安装：

```bash
tar -xzf pDeconv_v1.0.0-linux-x86_64.tar.gz
cd pDeconv
bash setup.sh gpu   # 若仅使用 CPU，改为：bash setup.sh cpu
```

- 如需指定特定 Python 3.12 解释器，可在命令前加 `PYTHON=/path/to/python3.12 bash setup.sh gpu`。
- `setup.sh` 会在包内创建独立虚拟环境（`.venv`），并从原发布方下载 [Thermo RawFileReader](https://github.com/thermofisherlsms/RawFileReader) 组件与 [.NET 8.0 运行时](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)。

## 3. 示例数据验证

发布包内附完整酵母 DIA 示例文件（`examples/02052023_Yeast_KO_3Th_2p5ms_KO54_rep01.raw`，来源于 PRIDE [`PXD046386`](https://www.ebi.ac.uk/pride/archive/projects/PXD046386)，共 28,079 个 Event）。省略输入路径即可直接运行验证：

```bash
bash run_pseudo.sh cpu
bash run_precursor.sh cpu
```

默认参数下的参考导出量如下：

| 运行模式 | 输出文件 | 参考导出量 |
| --- | --- | --- |
| CPU | `examples/02052023_Yeast_KO_3Th_2p5ms_KO54_rep01-pDeconv.mgf` | 549 张伪谱图 |
| CPU | `examples/02052023_Yeast_KO_3Th_2p5ms_KO54_rep01-pDeconv-precursors.tsv` | 549 条母离子记录 |
| 单卡 RTX 3090 | `examples/02052023_Yeast_KO_3Th_2p5ms_KO54_rep01-pDeconv.mgf` | 553 张伪谱图 |

核对导出记录数：

```bash
demo=examples/02052023_Yeast_KO_3Th_2p5ms_KO54_rep01
grep -c '^BEGIN IONS' "${demo}-pDeconv.mgf"
awk 'END {print NR-1}' "${demo}-pDeconv-precursors.tsv"
```

> **说明**：以上统计为导出的伪谱图/母离子数量；肽段序列鉴定需将生成的 `.mgf` 提交至 DDA 搜索引擎（如 pFind、Open-pFind、MSFragger、Comet 等）。

## 4. 运行自己的数据

请在解压后的 `pDeconv/` 目录内执行命令；路径含空格时请用引号包裹。

### 4.1 导出伪谱图（`.mgf`）

```bash
# CPU 模式
bash run_pseudo.sh cpu /path/to/sample.raw

# 单张 NVIDIA GPU（0 号卡）
CUDA_VISIBLE_DEVICES=0 bash run_pseudo.sh gpu /path/to/sample.raw

# 多张 NVIDIA GPU（例如 0、1 号卡）
CUDA_VISIBLE_DEVICES=0,1 bash run_pseudo.sh gpu /path/to/sample.raw
```

默认在输入文件同目录写出 `/path/to/sample-pDeconv.mgf`。

### 4.2 导出母离子特征表（`.tsv`）

```bash
# CPU 模式
bash run_precursor.sh cpu /path/to/sample.raw

# GPU 模式
CUDA_VISIBLE_DEVICES=0 bash run_precursor.sh gpu /path/to/sample.raw
```

默认写出 `/path/to/sample-pDeconv-precursors.tsv`。该流程仅合并母离子检出结果，跳过碎片解码。

## 5. 输出格式说明

### 5.1 伪谱图（MGF）

每张谱图包含母离子质荷比（`PEPMASS`）、电荷（`CHARGE`）、保留时间（`RTINSECONDS`，秒）和扫描号（`SCANS`），随后为碎片峰的 `(m/z, intensity)` 对：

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
...
END IONS
```

### 5.2 母离子特征表（TSV）

每行对应一个跨扫描合并后的预测母离子：

| 字段 | 含义 |
| --- | --- |
| `feature_id` | 导出母离子的唯一标识符 |
| `precursor_mz` | 预测的单同位素母离子 *m/z* |
| `charge` | 预测的母离子电荷态 |
| `rt_sec` | 最高分检出记录对应的保留时间（秒） |
| `ms1_peak_height` | 保留的 MS1 轨迹最大峰强 |
| `model_score` | 母离子置信度分数（`[0, 1]`） |
| `evidence_scans` | 支持该母离子的扫描数 |
| `source_predictions` | 合并到该母离子的原始检出次数 |
| `first_detection_rt_sec` | 最早检出的保留时间（秒） |
| `last_detection_rt_sec` | 最晚检出的保留时间（秒） |

## 6. 常用参数与环境变量

| 环境变量 | 默认值 | 说明 |
| --- | --- | --- |
| `PDECONV_MONO_THRESHOLD` | `0.3796` | 母离子分数阈值；调低可接纳更多候选 |
| `PDECONV_WORK_DIR` | RAW 同目录 `.pdeconv-work` | 中间 Event 与模型预测缓存目录 |
| `PDECONV_MGF_OUT` | `<RAW>-pDeconv.mgf` | 自定义伪谱图输出路径（父目录须已存在） |
| `PDECONV_TABLE_OUT` | `<RAW>-pDeconv-precursors.tsv` | 自定义母离子表输出路径（父目录须已存在） |
| `CUDA_VISIBLE_DEVICES` | `0`（GPU 模式） | 指定可见的 NVIDIA GPU 编号（逗号分隔） |

示例——对同一份 RAW 改用更严格阈值 `0.46` 重新导出并保留原输出：

```bash
PDECONV_MONO_THRESHOLD=0.46 \
PDECONV_WORK_DIR=/scratch/sample-046 \
PDECONV_MGF_OUT=/path/to/sample-046.mgf \
bash run_pseudo.sh gpu /path/to/sample.raw
```

## 7. 常见问题

- **在哪里查看肽段鉴定结果？**
  pDeconv 负责将 DIA 原始数据脱卷积为伪谱图（`.mgf`）或母离子表（`.tsv`）。获得肽段序列需将 `.mgf` 提交给 pFind / Open-pFind、MSFragger、Comet、Sage、MS-GF+ 或 MaxQuant 等 DDA 搜索引擎。
- **如何用不同参数重跑同一份 RAW？**
  指定新的 `PDECONV_WORK_DIR` 与输出路径（`PDECONV_MGF_OUT` 或 `PDECONV_TABLE_OUT`），见第 6 节示例。
- **为什么 GPU 模式提示找不到显卡？**
  先运行 `nvidia-smi` 检查驱动，再用 `.venv/bin/python -c "import torch; print(torch.cuda.device_count())"` 检查 PyTorch CUDA 是否可用；请确认已通过 `bash setup.sh gpu` 安装。

提交 [GitHub Issue](https://github.com/Aczy156/pDeconv/issues/new) 时，请附上完整命令、运行模式（`cpu`/`gpu`）、显卡与驱动版本以及报错日志末尾信息。
