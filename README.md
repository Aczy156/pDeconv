![pDeconv. The spectrum shown is the first pseudo-MS/MS spectrum exported from the yeast KO54 demo on CPU.](assets/pdeconv.png)

**[Download pDeconv v0.1 for Linux](https://github.com/Aczy156/pDeconv/releases/download/pDeconv_v0.1/pDeconv_v0.1-linux-x86_64.tar.gz)** · [English manual](User_guide.md) · [中文主页](README.zh-CN.md) · [中文手册](User_guide.zh-CN.md) · [Release notes](https://github.com/Aczy156/pDeconv/releases/tag/pDeconv_v0.1)

**pDeconv turns a Thermo DIA RAW file into searchable MS/MS spectra.** Its pretrained model uses neighboring MS1 and MS2 scans to assign measured fragments to candidate precursors. Export once, then search the same MGF with pFind, MSFragger, Comet, or another DDA search engine. If an initial DIA search omitted a modification, you can revisit the same spectra with an open search.

## Run the yeast example

The Linux package includes the pretrained model weights and one complete yeast acquisition. With Python 3.12 installed, unpack it and run these commands.

```bash
tar -xzf pDeconv_v0.1-linux-x86_64.tar.gz
cd pDeconv
bash setup.sh cpu
bash run_pseudo.sh cpu
```

The MGF appears beside the RAW in `examples/`. On CPU, the bundled example produced **549 spectra**. The spectrum at the top of this page is the first record in that file.

| To export from your own RAW | Command | Output |
| --- | --- | --- |
| Pseudo-MS/MS spectra for database searching | `bash run_pseudo.sh cpu sample.raw` | `sample-pDeconv.mgf` |
| Predicted precursors with m/z, charge and retention time | `bash run_precursor.sh cpu sample.raw` | `sample-pDeconv-precursors.tsv` |

For an NVIDIA workstation, use `bash setup.sh gpu` and replace `cpu` with `gpu` in the export command. [Installation and multi-GPU examples](User_guide.md)

## What do the spectra retain?

Across 15 Orbitrap Astral acquisitions, pDeconv exported **71% fewer fragment peaks than OpenSpec and 94% fewer than DIA-Umpire**. On one representative RAW from each of five sample classes examined during development, the same Open-pFind search identified **23.6–48.1% more peptides** from pDeconv spectra than from the stronger comparator in each sample. On yeast KO80-01, pDeconv yielded the most peptides in all eight DDA search workflows tested.

![Spectrum count and peaks per spectrum (a), Open-pFind identifications in five sample classes (b), eight searches of the same yeast exports (c), and yeast entrapment results (d).](assets/benchmark.png)

<details>
<summary><strong>How pDeconv assigns fragments across DIA scans</strong></summary>

The model scores candidate precursor peaks and their associations with measured fragments in a local scan neighborhood. At inference, the fixed weights produce precursor-specific fragment lists for MGF export.

![DIA scan neighborhoods, model training and inference, and reuse of exported spectra.](assets/workflow.png)

</details>

## What can you revisit after a direct DIA search?

- **Modifications omitted from the first search.** Open-pFind can nominate modified peptides from the exported spectra. In the HepG2 O-glycosylation study, a proteome-wide prediction library exceeded available memory. A library supplemented with pDeconv–Open-pFind candidates enabled DIA-NN to identify **350 O-glycopeptides**.
- **High-intensity signals.** In a 40-cell HeLa acquisition, DIA-NN explained **13 of 119** measured MS2 peaks with intensity ≥10⁶. Including pDeconv–Open-pFind assignments raised this to **45 of 119**, adding 32 peaks. DIA-NN covered more MS2 peaks overall.

## Support and citation

For an installation or export problem, [open a GitHub issue](https://github.com/Aczy156/pDeconv/issues/new) with the command, CPU/GPU mode, and the final lines of the log. For scientific enquiries, contact [Hao Chi](mailto:chihao@ict.ac.cn).

Ranfei Chen and Hao Chi. *pDeconv*. Version 0.1. [Software citation](CITATION.cff) · [Apache-2.0 license for pDeconv inference code and weights](LICENSE)
