# pDeconv

**Turn DIA measurements into searchable MS/MS spectra.** pDeconv uses a pretrained model to assign measured fragments to candidate precursors across neighboring DIA scans. It writes pseudo-MS/MS spectra to MGF. You can search the same MGF with pFind, MSFragger, Comet, or another compatible search engine, and revisit the data with an open modification search. A second export mode writes a table of predicted precursors.

[中文说明](README.zh-CN.md) · [User guide](User_guide.md) · [Request the Linux inference package](mailto:chihao@ict.ac.cn?subject=pDeconv%20inference%20package)

![From labeled DIA measurements to a fixed model and searchable spectra](assets/workflow.png)

## Try the yeast example

Unpack the Linux inference package and run the following commands from its directory. The example uses a complete Thermo RAW from the yeast knockout dataset [PXD046386](https://www.ebi.ac.uk/pride/archive/projects/PXD046386).

```bash
bash setup.sh cpu
bash run_pseudo.sh cpu
bash run_precursor.sh cpu
```

The two commands write `*-pDeconv.mgf` and `*-pDeconv-precursors.tsv` next to the example RAW. For your own acquisition, pass the path as the second argument. The guide includes single- and multi-GPU examples.

## Benchmark

On yeast KO80-01, pDeconv, OpenSpec, and DIA-Umpire spectra were searched with the same settings within each of eight DDA search workflows. pDeconv yielded 16,571 peptides in the MSFragger open search compared with 15,983 for the stronger comparator in that search. The figure shows all eight comparisons, the five sample classes examined during method development, and the yeast entrapment analysis.

![Pseudo-spectrum export, peptide identifications across samples and search engines, and entrapment analysis](assets/benchmark.png)

## Citation and contact

**pDeconv: A Pretrained Relation Model for Compact Pseudo-MS/MS Construction and Modification Discovery in DIA Data.** Ranfei Chen (first author) and Hao Chi (corresponding author). For software citation, use the repository's [citation metadata](CITATION.cff). For access and technical questions, contact [Hao Chi](mailto:chihao@ict.ac.cn).

The pDeconv inference software and E8 weights are licensed under [Apache-2.0](LICENSE). The RAW reader, runtime dependencies, and example data retain their respective terms.
