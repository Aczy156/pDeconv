# pDeconv user guide

[中文使用说明](#中文使用说明)

## Install on Linux

Use a Linux x86-64 machine with Python 3.12, the venv module, Bash, and util-linux (taskset and prlimit). GPU mode also needs an NVIDIA driver compatible with the CUDA 12.1 PyTorch build. Unpack the inference archive, change into the pDeconv directory, and run one installation command. Choose the GPU build if you intend to use both CPU and GPU.

```bash
bash setup.sh cpu
# On a CUDA workstation, use this instead
bash setup.sh gpu
```

Setup creates a local Python environment and downloads the pinned [Thermo RawFileReader](https://github.com/thermofisherlsms/RawFileReader) and [.NET runtime](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) from their publishers. Read the reader's license before use. Setup requires internet access. Subsequent exports use the installed files locally.

## Export a complete acquisition

```bash
bash run_pseudo.sh cpu /data/sample.raw
CUDA_VISIBLE_DEVICES=0 bash run_pseudo.sh gpu /data/sample.raw
CUDA_VISIBLE_DEVICES=0,1 bash run_precursor.sh gpu /data/sample.raw
```

Choose one of these commands for the desired output. Omitting the RAW path runs the included yeast example.

| Command | Output beside the RAW | Contents |
| --- | --- | --- |
| run_pseudo.sh | sample-pDeconv.mgf | One MS/MS spectrum per exported precursor hypothesis, with precursor m/z, charge, retention time, and fragment peaks |
| run_precursor.sh | sample-pDeconv-precursors.tsv | Predicted precursor m/z, charge and retention time for downstream matching |

The table contains model predictions. Peptide identification requires a downstream search. GPU mode defaults to one GPU. A comma-separated CUDA_VISIBLE_DEVICES list enables multiple cards. To change the precursor score threshold, set PDECONV_MONO_THRESHOLD (default 0.3796). Lowering it admits more precursor candidates.

Intermediate files go under .pdeconv-work beside the RAW. Choose another disk with PDECONV_WORK_DIR. For a repeat run, supply a fresh work directory and set PDECONV_MGF_OUT or PDECONV_TABLE_OUT to a new filename. Keep the full acquisition and enough scratch space to hold intermediate events and predictions.

## 中文使用说明

在 Linux x86-64 上准备 Python 3.12、venv、Bash 和 util-linux。解压推理包后，在包内执行 `bash setup.sh cpu` 或 `bash setup.sh gpu`。GPU 模式需要兼容 CUDA 12.1 的 NVIDIA 驱动。安装脚本从原发布方直连获取 Thermo RAW 读取器和 .NET 运行时，安装完成后可离线推理。

- 导出伪谱图：`bash run_pseudo.sh cpu /data/sample.raw`，得到 RAW 同目录的 `sample-pDeconv.mgf`。
- 导出母离子：`bash run_precursor.sh gpu /data/sample.raw`，得到 `sample-pDeconv-precursors.tsv`。表中为预测母离子，可用 m/z、电荷和保留时间与其他报告匹配。
- 省略 RAW 路径可运行包内完整酵母示例。单卡默认为第 0 张，多卡可在命令前加 `CUDA_VISIBLE_DEVICES=0,1`。
- 母离子阈值通过 `PDECONV_MONO_THRESHOLD` 设置，默认 0.3796。阈值调低会接纳更多母离子候选。
- 中间文件默认写入 RAW 旁的 `.pdeconv-work`。换盘可设 `PDECONV_WORK_DIR`。重复运行时应指定新的工作目录和输出文件名，分别使用 `PDECONV_MGF_OUT` 或 `PDECONV_TABLE_OUT`。
