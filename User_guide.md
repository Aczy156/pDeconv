# pDeconv User Manual

[Project Homepage](README.md) · [中文使用手册](User_guide_chinese.md) · [Download Linux Release (`pDeconv_v1.0.0`)](https://github.com/Aczy156/pDeconv/releases/download/pDeconv_v1.0.0/pDeconv_v1.0.0-linux-x86_64.tar.gz)

**Contents:** [1. System Requirements](#1-system-requirements) · [2. Installation](#2-installation) · [3. Verification with Bundled Example](#3-verification-with-bundled-example) · [4. Usage](#4-usage) · [5. Output Specification](#5-output-specification) · [6. Parameters and Environment Variables](#6-parameters-and-environment-variables) · [7. Troubleshooting and FAQ](#7-troubleshooting-and-faq)

---

## 1. System Requirements

| Requirement | Specification |
| --- | --- |
| Operating System | Linux x86-64 |
| System Utilities | `bash`, `taskset`, `prlimit` (`util-linux`) |
| Python | Python 3.12 with `venv` module |
| GPU (optional) | NVIDIA GPU with driver supporting CUDA 12.1 PyTorch builds (GPU install also supports CPU mode) |
| Disk & Network | Network access during initial `setup.sh` only; subsequent inference runs completely offline |

## 2. Installation

Download and extract the release archive, then run the setup script for either GPU or CPU deployment:

```bash
tar -xzf pDeconv_v1.0.0-linux-x86_64.tar.gz
cd pDeconv
bash setup.sh gpu   # or: bash setup.sh cpu
```

- To specify a custom Python 3.12 binary, prefix the command with `PYTHON=/path/to/python3.12 bash setup.sh gpu`.
- `setup.sh` creates an isolated local virtual environment (`.venv`) and fetches the [Thermo RawFileReader](https://github.com/thermofisherlsms/RawFileReader) assemblies and [.NET 8.0 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) from their official publishers.

## 3. Verification with Bundled Example

The release includes a complete yeast DIA acquisition (`examples/02052023_Yeast_KO_3Th_2p5ms_KO54_rep01.raw`, PRIDE [`PXD046386`](https://www.ebi.ac.uk/pride/archive/projects/PXD046386), 28,079 Events). Run both launchers without an input path to verify your installation:

```bash
bash run_pseudo.sh cpu
bash run_precursor.sh cpu
```

Expected reference counts under default settings:

| Mode | Output File | Expected Count |
| --- | --- | --- |
| CPU | `examples/02052023_Yeast_KO_3Th_2p5ms_KO54_rep01-pDeconv.mgf` | 549 pseudo-spectra |
| CPU | `examples/02052023_Yeast_KO_3Th_2p5ms_KO54_rep01-pDeconv-precursors.tsv` | 549 precursor rows |
| Single RTX 3090 GPU | `examples/02052023_Yeast_KO_3Th_2p5ms_KO54_rep01-pDeconv.mgf` | 553 pseudo-spectra |

Verify the exported counts:

```bash
demo=examples/02052023_Yeast_KO_3Th_2p5ms_KO54_rep01
grep -c '^BEGIN IONS' "${demo}-pDeconv.mgf"
awk 'END {print NR-1}' "${demo}-pDeconv-precursors.tsv"
```

> **Note:** These values are exported spectrum/precursor counts. Submit the exported `.mgf` to a DDA search engine (e.g., pFind, Open-pFind, MSFragger, Comet) to obtain peptide identifications.

## 4. Usage

Run all commands from the unpacked `pDeconv/` directory. Quote file paths that contain spaces.

### 4.1 Pseudo-MS/MS Spectrum Export (`.mgf`)

```bash
# CPU mode
bash run_pseudo.sh cpu /path/to/sample.raw

# Single NVIDIA GPU (card 0)
CUDA_VISIBLE_DEVICES=0 bash run_pseudo.sh gpu /path/to/sample.raw

# Multiple NVIDIA GPUs (cards 0 and 1)
CUDA_VISIBLE_DEVICES=0,1 bash run_pseudo.sh gpu /path/to/sample.raw
```

Output is written to `/path/to/sample-pDeconv.mgf` by default.

### 4.2 Precursor Feature Table Export (`.tsv`)

```bash
# CPU mode
bash run_precursor.sh cpu /path/to/sample.raw

# Single or multi-GPU mode
CUDA_VISIBLE_DEVICES=0 bash run_precursor.sh gpu /path/to/sample.raw
```

Output is written to `/path/to/sample-pDeconv-precursors.tsv`. This workflow merges precursor detections across scans and skips fragment decoding.

## 5. Output Specification

### 5.1 Pseudo-MS/MS Spectra (MGF)

Each spectrum block includes precursor *m/z* (`PEPMASS`), charge (`CHARGE`), retention time in seconds (`RTINSECONDS`), and scan number (`SCANS`), followed by `(m/z, intensity)` fragment pairs:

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

### 5.2 Precursor Feature Table (TSV)

Each row represents one merged precursor prediction:

| Column | Description |
| --- | --- |
| `feature_id` | Unique identifier for the exported precursor feature |
| `precursor_mz` | Predicted monoisotopic precursor *m/z* |
| `charge` | Predicted precursor charge state |
| `rt_sec` | Retention time of the highest-scoring detection (seconds) |
| `ms1_peak_height` | Maximum retained MS1 trace intensity |
| `model_score` | Precursor confidence score in `[0, 1]` |
| `evidence_scans` | Number of supporting scans |
| `source_predictions` | Number of raw detections merged into this precursor |
| `first_detection_rt_sec` | Earliest merged detection retention time (seconds) |
| `last_detection_rt_sec` | Latest merged detection retention time (seconds) |

## 6. Parameters and Environment Variables

| Variable | Default | Description |
| --- | --- | --- |
| `PDECONV_MONO_THRESHOLD` | `0.3796` | Precursor score threshold; lower values admit more candidates |
| `PDECONV_WORK_DIR` | `.pdeconv-work` beside RAW | Working directory for intermediate Events and predictions |
| `PDECONV_MGF_OUT` | `<RAW>-pDeconv.mgf` | Custom output path for MGF export (parent directory must exist) |
| `PDECONV_TABLE_OUT` | `<RAW>-pDeconv-precursors.tsv` | Custom output path for TSV export (parent directory must exist) |
| `CUDA_VISIBLE_DEVICES` | `0` (in GPU mode) | Comma-separated NVIDIA GPU indices |

Example—re-exporting the same RAW at a stricter precursor threshold (`0.46`) without overwriting previous outputs:

```bash
PDECONV_MONO_THRESHOLD=0.46 \
PDECONV_WORK_DIR=/scratch/sample-046 \
PDECONV_MGF_OUT=/path/to/sample-046.mgf \
bash run_pseudo.sh gpu /path/to/sample.raw
```

## 7. Troubleshooting and FAQ

- **Where are the peptide identifications?**
  pDeconv performs spectrum-centric deconvolution (`.mgf`) and precursor detection (`.tsv`). Submit the exported `.mgf` to any DDA search engine (e.g., pFind / Open-pFind, MSFragger, Comet, Sage, MS-GF+, MaxQuant) for sequence identification.
- **How do I re-run the same RAW file with different settings?**
  Specify a fresh `PDECONV_WORK_DIR` and a distinct output path (`PDECONV_MGF_OUT` or `PDECONV_TABLE_OUT`), as shown in Section 6.
- **Why does GPU mode detect no GPUs?**
  Check driver visibility with `nvidia-smi`, then verify PyTorch CUDA support via `.venv/bin/python -c "import torch; print(torch.cuda.device_count())"`. Ensure the environment was installed with `bash setup.sh gpu`.

When opening a [GitHub Issue](https://github.com/Aczy156/pDeconv/issues/new), please include the exact command, execution mode (`cpu` / `gpu`), GPU/driver version, and the tail of the error log.
