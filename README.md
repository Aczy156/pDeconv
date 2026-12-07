# pDeconv

**A Pretrained Local Relation Model for Compact Pseudo-MS/MS Construction and Modification Discovery in DIA Data**

[![Release](https://img.shields.io/github/v/release/Aczy156/pDeconv?include_prereleases&label=Release)](https://github.com/Aczy156/pDeconv/releases)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Linux%20x86--64-lightgrey.svg)](https://github.com/Aczy156/pDeconv/releases/tag/pDeconv_v1.0.0)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB.svg)](User_guide.md#1-system-requirements)

[English User Manual](User_guide.md) · [中文使用手册](User_guide_chinese.md) · [Linux Release (`pDeconv_v1.0.0`)](https://github.com/Aczy156/pDeconv/releases/tag/pDeconv_v1.0.0) · [Report an Issue](https://github.com/Aczy156/pDeconv/issues)

---

## Overview

**pDeconv** is a pretrained deep learning framework developed by the **pFind group** (Institute of Computing Technology, Chinese Academy of Sciences) for spectrum-centric deconvolution of data-independent acquisition (DIA) mass spectrometry data.

Using a Perceiver-inspired latent bottleneck architecture trained on local MS1/MS2 peak neighborhoods, pDeconv jointly predicts monoisotopic precursor evidence, precursor charge, and precursor-conditioned fragment ranking and assignment. Deployed with completely fixed weights across instruments and experimental protocols, pDeconv converts Thermo DIA `.raw` acquisitions into compact, engine-agnostic pseudo-MS/MS spectra (`.mgf`) or precursor feature tables (`.tsv`) for downstream restricted search, open modification discovery, and spectral library generation.

![pDeconv architecture and end-to-end DIA deconvolution workflow.](workflow.png)

## Key Capabilities

- **Compact, Reusable Pseudo-MS/MS Spectra (`.mgf`)**: Concentrates genuine fragment ions (~65–100 peaks per spectrum) while allowing shared fragments to support coeluting precursors, enabling downstream analysis with any standard DDA search engine (e.g., pFind, Open-pFind, MSFragger, Comet, MS-GF+, Sage, MaxQuant).
- **Unbiased PTM Discovery & Direct DIA Complementarity**: Enables blind open searching to nominate unexpected post-translational modifications (PTMs) and supply compact candidate libraries to guide or rescue direct DIA engines (DIA-NN, MSFragger-DIA).
- **Direct Precursor Feature Export (`.tsv`)**: Provides a lightweight precursor-only workflow that merges precursor detections and exports *m/z*, charge, retention time, MS1 peak height, and model confidence without fragment decoding.
- **Flexible CPU & GPU Deployment**: Supports end-to-end `RAW → MGF` and `RAW → TSV` inference on Linux x86-64 using multi-core CPUs, a single NVIDIA GPU, or multiple GPUs.

## Benchmark Highlights

- **Compactness and Cross-Engine Yield**: Across 15 Orbitrap Astral acquisitions, pDeconv exported **71% fewer** total fragment peaks than OpenSpec and **94% fewer** than DIA-Umpire, while identifying **23.6–48.1% more peptides** than the stronger comparator in matched Open-pFind searches across all five sample classes. On yeast KO80-01, pDeconv outperformed both comparators across all eight evaluated DDA search workflows (**+3.7% to +113.6%**) and maintained a **+35.1% to +51.2%** advantage at a common 1% estimated entrapment FDP.
- **Modification Discovery and Library Rescue**: Across seven PTM cohorts (44 acquisitions spanning six chemistries), blind open searches of pDeconv spectra recovered the most target-modified peptides in five cohorts. In HepG2 S/T O-glycosylation, where proteome-wide enumeration exceeded host memory, appending pDeconv–Open-pFind candidates to the background library enabled DIA-NN to identify **350 O-glycopeptides**.
- **High-Intensity Raw Peak Explanation**: In a 40-cell HeLa acquisition, combining pDeconv–Open-pFind with DIA-NN expanded explanation of the strongest measured MS2 peaks (intensity ≥ 10⁶) **3.5-fold**, from 13 to 45 of 119 peaks.

![Benchmark summary: export compactness, cross-sample peptide identifications, eight DDA search workflows, and yeast entrapment validation.](benchmark.png)

## Quick Start

### System Requirements

- **OS**: Linux x86-64 (`bash`, `taskset`, `prlimit`)
- **Python**: Python 3.12 with `venv`
- **GPU (optional)**: NVIDIA GPU with a driver compatible with CUDA 12.1 PyTorch builds (GPU installation also supports CPU inference)

### Installation and Verification

Download the Linux release package from the [Releases](https://github.com/Aczy156/pDeconv/releases/tag/pDeconv_v1.0.0) page:

```bash
tar -xzf pDeconv_v1.0.0-linux-x86_64.tar.gz
cd pDeconv
bash setup.sh gpu   # or: bash setup.sh cpu
```

Verify the installation on the bundled yeast DIA acquisition (`KO54_rep01.raw`):

```bash
bash run_pseudo.sh gpu      # exports pseudo-MS/MS spectra (.mgf)
bash run_precursor.sh gpu   # exports precursor feature table (.tsv)
```

Run on your own Thermo DIA `.raw` file:

```bash
CUDA_VISIBLE_DEVICES=0 bash run_pseudo.sh gpu /path/to/sample.raw
```

For full installation options, parameter tuning, output schemas, and troubleshooting, see the [English User Manual](User_guide.md) or [中文使用手册](User_guide_chinese.md).

## Release Package Contents (`pDeconv_v1.0.0`)

| Component | Description |
| --- | --- |
| `pdeconv.pyz` | Self-contained inference runtime and CLI |
| `checkpoint.epoch08.pt` | Fixed pretrained model weights (7.93M parameters, ~30 MiB FP32) |
| `setup.sh` | Local virtual environment and Thermo RAW reader / .NET 8.0 setup script |
| `run_pseudo.sh` / `run_precursor.sh` | End-to-end `RAW → MGF` and `RAW → TSV` launchers (CPU / single-GPU / multi-GPU) |
| `examples/` | Bundled yeast DIA acquisition (`02052023_Yeast_KO_3Th_2p5ms_KO54_rep01.raw`, PRIDE `PXD046386`) |

## License and Third-Party Dependencies

pDeconv is released under the [Apache License 2.0](LICENSE).

During installation, `setup.sh` downloads the [Thermo Fisher RawFileReader](https://github.com/thermofisherlsms/RawFileReader) assemblies and the [.NET 8.0 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) directly from their respective publishers under their own license terms. Subsequent inference runs completely offline.

## Citation

If you use pDeconv in your research, please cite:

> Chen, R.; Chi, H. pDeconv: A Pretrained Relation Model for Compact Pseudo-MS/MS Construction and Modification Discovery in DIA Data. *Manuscript in preparation* (2026). Software release `pDeconv_v1.0.0`: https://github.com/Aczy156/pDeconv/releases/tag/pDeconv_v1.0.0

```bibtex
@article{chen2026pdeconv,
  title   = {pDeconv: A Pretrained Relation Model for Compact Pseudo-MS/MS Construction and Modification Discovery in DIA Data},
  author  = {Chen, Ranfei and Chi, Hao},
  year    = {2026},
  note    = {Software available at https://github.com/Aczy156/pDeconv}
}
```

## Contact and Support

- **Bug Reports & Usage Questions**: Please check the [FAQ](User_guide.md#7-troubleshooting-and-faq) or open a [GitHub Issue](https://github.com/Aczy156/pDeconv/issues).
- **Scientific Correspondence**: Hao Chi ([chihao@ict.ac.cn](mailto:chihao@ict.ac.cn)), Key Laboratory of Intelligent Information Processing, Institute of Computing Technology, Chinese Academy of Sciences.
