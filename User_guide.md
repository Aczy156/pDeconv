# pDeconv user manual

[Download the Linux package](https://github.com/Aczy156/pDeconv/releases/download/pDeconv_v0.1/pDeconv_v0.1-linux-x86_64.tar.gz) · [中文手册](User_guide_chinese.md) · [Project homepage](README.md)

[Installation](#install) · [Yeast example](#check-the-bundled-example) · [Run your data](#run-your-data) · [Output formats](#output-formats) · [Parameters](#adjust-an-export) · [FAQ](#faq)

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

The MGF and TSV are written beside the RAW in `examples/`. To count the exported records on Linux:

```bash
demo=examples/02052023_Yeast_KO_3Th_2p5ms_KO54_rep01
grep -c '^BEGIN IONS' "${demo}-pDeconv.mgf"
awk 'END {print NR-1}' "${demo}-pDeconv-precursors.tsv"
```

## Run your data

Run the following commands from the unpacked `pDeconv/` directory. Replace `/data/sample.raw` with your Thermo DIA RAW path. Quote paths containing spaces.

### Export pseudo-MS/MS spectra

```bash
bash run_pseudo.sh cpu /data/sample.raw
```

This writes `/data/sample-pDeconv.mgf` for downstream database searching. To use one NVIDIA GPU, run `CUDA_VISIBLE_DEVICES=0 bash run_pseudo.sh gpu /data/sample.raw` instead.

### Export a precursor table

```bash
bash run_precursor.sh cpu /data/sample.raw
```

This writes `/data/sample-pDeconv-precursors.tsv`. The precursor-only workflow merges precursor detections and skips fragment decoding. Both workflows can use multiple GPUs. For example, select two cards with `CUDA_VISIBLE_DEVICES=0,1 bash run_precursor.sh gpu /data/sample.raw`. GPU mode selects card 0 by default.

## Output formats

### Read an MGF spectrum

Each spectrum carries its precursor m/z (`PEPMASS`), charge, retention time in seconds and scan number. The numeric pairs that follow are fragment m/z and intensity. The first spectrum in the CPU example begins as follows.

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

Each row describes one predicted precursor after merging detections. The first row of the CPU example has m/z **789.3562012**, charge **3**, and retention time **91.10266794 s**.

| Column | Meaning |
| --- | --- |
| `feature_id` | Identifier for the exported precursor. |
| `precursor_mz`, `charge` | Precursor mass-to-charge ratio and predicted charge state. |
| `rt_sec` | Retention time of the highest-scoring detection, in seconds. |
| `ms1_peak_height` | Maximum retained MS1 trace intensity for the precursor. |
| `model_score` | Precursor model score from 0 to 1. |
| `evidence_scans`, `source_predictions` | Supporting scan count and number of detections merged into the precursor, respectively. |
| `first_detection_rt_sec`, `last_detection_rt_sec` | Earliest and latest merged detection times, in seconds. |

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

## FAQ

**Where are my peptide identifications?** pDeconv exports spectra or precursor features. To identify peptide sequences, search the MGF with a DDA search engine such as pFind, MSFragger or Comet.

**How do I rerun the same RAW?** Choose a fresh `PDECONV_WORK_DIR` and a new output name. Use `PDECONV_MGF_OUT` for spectra or `PDECONV_TABLE_OUT` for precursors. The [threshold example](#adjust-an-export) shows both settings for MGF.

**Why does GPU mode see no cards?** From the package directory, run `nvidia-smi` to check the driver, then `.venv/bin/python -c 'import torch; print(torch.cuda.device_count())'` to check how many cards PyTorch sees. GPU export requires `bash setup.sh gpu`.

For help, include the command, CPU/GPU mode and the last lines of the error log in a [GitHub issue](https://github.com/Aczy156/pDeconv/issues/new).

## 中文使用说明

[打开完整中文手册](User_guide_chinese.md)
