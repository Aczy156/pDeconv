# pDeconv

[中文使用手册](User_guide_chinese.md) · [User manual](User_guide.md) · [Download for Linux](https://github.com/Aczy156/pDeconv/releases/download/pDeconv_v0.1/pDeconv_v0.1-linux-x86_64.tar.gz)

pDeconv turns Thermo DIA RAW files into searchable pseudo-MS/MS spectra. Its pretrained model uses neighboring MS1 and MS2 scans to assign measured fragments to precursor ions. You can search the exported spectra with a DDA search engine or export predicted precursors as a table.

## Key features

- **Reusable spectra.** Search the same MGF with pFind, MSFragger or Comet, or revisit an acquisition with an open search when the original analysis omitted a modification.
- **Precursor export.** Export precursor m/z, charge, retention time and MS1 peak height directly as a TSV.
- **CPU and GPU inference.** Run a complete RAW on Linux using a CPU, a single NVIDIA GPU or multiple GPUs.

<details>
<summary>How pDeconv assigns fragments to precursors</summary>

![Model training, precursor–fragment assignment across neighboring DIA scans, and export for downstream searching.](workflow.png)

</details>

## Benchmark

Across 15 Orbitrap Astral acquisitions, pDeconv exported 71% fewer fragment peaks than OpenSpec and 94% fewer than DIA-Umpire. On one representative acquisition from each of five sample classes examined during development, matched Open-pFind searches identified 23.6–48.1% more peptides than the stronger comparator in each sample. On yeast KO80-01, pDeconv yielded the most peptides across all eight DDA search workflows tested.

![Export size and peak density, peptide identifications across five sample classes, and eight search workflows on KO80-01 with a yeast entrapment control.](benchmark.png)

Open searches of the exported spectra also complemented direct DIA analysis. In HepG2, adding pDeconv–Open-pFind candidates to the DIA-NN library yielded 350 O-glycopeptides. In a 40-cell HeLa acquisition, combining the two analyses increased coverage of measured MS2 peaks with intensity ≥10⁶ from 13/119 to 45/119. DIA-NN covered more MS2 peaks overall.

## Getting started

The Linux package includes the pretrained weights and a complete yeast DIA RAW. Follow the [installation instructions](User_guide.md#install), then [run the yeast example](User_guide.md#check-the-bundled-example).

## Support

For installation or export questions, see the [FAQ](User_guide.md#faq) or [open an issue](https://github.com/Aczy156/pDeconv/issues). For scientific enquiries, contact [Hao Chi](mailto:chihao@ict.ac.cn).

## Citation

Ranfei Chen and Hao Chi. *pDeconv*, version 0.1. [Software release](https://github.com/Aczy156/pDeconv/releases/tag/pDeconv_v0.1)
