# pDeconv

**把 DIA 数据转换为可直接搜索的伪谱图。** pDeconv 使用预训练模型，结合相邻扫描中的实测峰，判断哪些碎片属于同一个母离子，并将这些碎片导出为 MGF。对同一份 MGF 可以更换搜索引擎，或用开放式搜索重新探索修饰。只关注母离子时，可单独导出 TSV 表。

[English](README.md) · [使用指南](User_guide.md#中文使用说明) · [获取 Linux 推理包](mailto:chihao@ict.ac.cn?subject=pDeconv%20inference%20package)

![pDeconv 方法流程](assets/workflow.png)

## 运行示例

解压 Linux 推理包，在解压目录运行以下命令。包内示例为酵母敲除数据集的一份完整 Thermo RAW。[PXD046386](https://www.ebi.ac.uk/pride/archive/projects/PXD046386)

```bash
bash setup.sh cpu
bash run_pseudo.sh cpu
bash run_precursor.sh cpu
```

两条导出命令分别在 RAW 同目录生成 `*-pDeconv.mgf` 和 `*-pDeconv-precursors.tsv`。处理自己的数据时，把 RAW 路径作为第二个参数传入。

## 伪谱图鉴定对照

在酵母 KO80-01 上，将 pDeconv、OpenSpec 和 DIA-Umpire 的完整伪谱图分别送入八条 DDA 搜索流程，每条流程内三种方法使用相同的搜索设置。例如，MSFragger 开放式搜索从 pDeconv 伪谱图中鉴定到 16,571 条肽段，同组较高的对照为 15,983 条。图中同时给出五类开发阶段考察过的样本、八条搜索流程及酵母 entrapment 对照的结果。

![伪谱图规模、不同样本和搜索流程的肽段鉴定及 entrapment 对照](assets/benchmark.png)

## 引用与联系

论文题目见[英文主页](README.md#citation-and-contact)，软件引用信息见 [CITATION.cff](CITATION.cff)。第一作者为 Ranfei Chen，通讯作者为 Hao Chi。软件获取与使用问题请联系[通讯作者](mailto:chihao@ict.ac.cn)。

pDeconv 自有推理程序和 E8 权重使用 [Apache-2.0](LICENSE) 许可。第三方 RAW 读取器、运行依赖及示例数据适用各自条款。
