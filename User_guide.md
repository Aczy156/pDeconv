# Run pDeconv on a Thermo DIA acquisition

[Download the Linux package](https://github.com/Aczy156/pDeconv/releases/download/pDeconv_v0.1/pDeconv_v0.1-linux-x86_64.tar.gz) · [中文手册](User_guide.zh-CN.md) · [Project homepage](README.md)

## Install

Use Linux x86-64 with Python 3.12, venv, Bash, and util-linux (`taskset` and `prlimit`). For NVIDIA GPUs, use a driver compatible with the CUDA 12.1 PyTorch build. The GPU installation also supports CPU export.

```bash
tar -xzf pDeconv_v0.1-linux-x86_64.tar.gz
cd pDeconv
bash setup.sh cpu
```

For GPU support, use `bash setup.sh gpu` for the last command. To select a particular Python 3.12 interpreter, set `PYTHON=/path/to/python3.12` before that command. Setup creates a local virtual environment and downloads the Thermo RAW reader and .NET runtime from their publishers. Subsequent runs use local files. [Thermo RawFileReader and license](https://github.com/thermofisherlsms/RawFileReader) · [.NET runtime](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)

## Check the bundled example

```bash
bash run_pseudo.sh cpu
bash run_precursor.sh cpu
```

Both commands process the complete KO54 yeast acquisition (28,079 Events). With the packaged defaults, the CPU checks produced **549 MGF spectra** and **549 precursor rows**. A separate single-RTX 3090 MGF export produced **553 spectra**. These are export counts. Search the MGF to identify peptides. [Yeast data and provenance](https://www.ebi.ac.uk/pride/archive/projects/PXD046386)

## Run your data

Choose the export you need. Files are written beside the RAW.

| Task | Example | Output |
| --- | --- | --- |
| CPU pseudo-MS/MS | `bash run_pseudo.sh cpu /data/sample.raw` | `/data/sample-pDeconv.mgf` |
| Single-GPU pseudo-MS/MS | `CUDA_VISIBLE_DEVICES=0 bash run_pseudo.sh gpu /data/sample.raw` | `/data/sample-pDeconv.mgf` |
| Two-GPU precursor export | `CUDA_VISIBLE_DEVICES=0,1 bash run_precursor.sh gpu /data/sample.raw` | `/data/sample-pDeconv-precursors.tsv` |

Quote paths that contain spaces. Both launchers accept `cpu` and `gpu`. GPU mode uses one card by default.

### Read an MGF spectrum

Each spectrum carries its precursor m/z (`PEPMASS`), charge, retention time in seconds and scan number. The numeric pairs that follow are fragment m/z and intensity. Here are the header and first three peaks of the demo spectrum shown on the homepage.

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

### Read the precursor table

Each row gives a predicted precursor's `precursor_mz`, `charge`, and `rt_sec`. Other fields include MS1 peak height, the model score, the number of supporting scans, and the first and last detection times. In the CPU demo the first row is m/z **789.3562012**, charge **3**, at **91.10266794 s**, supported by **5 scans**.

## Adjust an export

| Setting | Use |
| --- | --- |
| `PDECONV_MONO_THRESHOLD` | Precursor score threshold. The default is 0.3796. A lower threshold admits more candidates. |
| `PDECONV_WORK_DIR` | Fresh directory for intermediate Events and predictions. The default is under `.pdeconv-work` beside the RAW. |
| `PDECONV_MGF_OUT` / `PDECONV_TABLE_OUT` | New destination for the final MGF or precursor table. The parent directory must exist. |

For example, to try a different threshold on the same acquisition while keeping the original output:

```bash
PDECONV_MONO_THRESHOLD=0.46 PDECONV_WORK_DIR=/scratch/sample-046 \
PDECONV_MGF_OUT=/data/sample-046.mgf bash run_pseudo.sh cpu /data/sample.raw
```

If a run reports that a path exists, select a fresh work directory **and** output filename. For GPU detection issues, check `nvidia-smi` and run `.venv/bin/python -c 'import torch; print(torch.cuda.device_count())'` from the package directory. [Report an issue](https://github.com/Aczy156/pDeconv/issues/new)

## 中文使用说明

[打开完整中文手册](User_guide.zh-CN.md)
