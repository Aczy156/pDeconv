![pDeconv。右侧为 CPU 从酵母 KO54 示例中导出的第一张伪谱图。](assets/pdeconv.png)

**[下载 pDeconv v0.1 Linux 推理包](https://github.com/Aczy156/pDeconv/releases/download/pDeconv_v0.1/pDeconv_v0.1-linux-x86_64.tar.gz)** · [中文手册](User_guide.zh-CN.md) · [English homepage](README.md) · [English manual](User_guide.md) · [版本说明](https://github.com/Aczy156/pDeconv/releases/tag/pDeconv_v0.1)

**pDeconv 将 Thermo DIA RAW 中混合采集的碎片整理成可直接搜索的伪谱图。** 预训练模型结合相邻的 MS1、MS2 扫描，判断哪些实测碎片属于同一个母离子。一次导出的 MGF 可以交给 pFind、MSFragger、Comet 等 DDA 搜索引擎。如果第一次直接 DIA 搜索没有指定某种修饰，也可以对这份 MGF 进行开放式搜索。

## 运行酵母示例

Linux 推理包包含 预训练模型权重和一份完整的酵母 RAW。准备好 Python 3.12 后，运行以下命令。

```bash
tar -xzf pDeconv_v0.1-linux-x86_64.tar.gz
cd pDeconv
bash setup.sh cpu
bash run_pseudo.sh cpu
```

输出的 MGF 在 `examples/` 里，与 RAW 同目录。CPU 实测导出 **549 张伪谱图**，页首画的就是这份 MGF 中的第一张。

| 要从自己的 RAW 中导出什么 | 命令 | 输出文件 |
| --- | --- | --- |
| 可送入搜索引擎的伪谱图 | `bash run_pseudo.sh cpu sample.raw` | `sample-pDeconv.mgf` |
| 带有 m/z、电荷和保留时间的预测母离子 | `bash run_precursor.sh cpu sample.raw` | `sample-pDeconv-precursors.tsv` |

使用 NVIDIA GPU 时，运行 `bash setup.sh gpu`，再把导出命令中的 `cpu` 换成 `gpu`。[安装与多卡示例](User_guide.zh-CN.md)

## 导出的谱峰少了，还能鉴定多少肽段？

在 15 份 Orbitrap Astral 数据中，pDeconv 导出的碎片峰总数比 OpenSpec 少 **71%**，比 DIA-Umpire 少 **94%**。从开发阶段考察过的五类样本中各选一份 RAW，三种方法的伪谱采用相同 Open-pFind 设置搜索。与每份样本中结果较高的对照相比，pDeconv 多鉴定 **23.6%–48.1%** 的肽段。在酵母 KO80-01 上更换八条 DDA 搜索流程，pDeconv 的肽段鉴定数均居首位。

![a 为伪谱图数和平均谱峰数，b 为五类样本的 Open-pFind 鉴定数，c 为同一份酵母数据的八条搜索流程，d 为酵母 entrapment 对照。](assets/benchmark.png)

<details>
<summary><strong>模型如何利用相邻扫描判断碎片归属</strong></summary>

模型在局部扫描范围内对候选母离子及其与实测碎片的关联进行评分。推理时复用同一组权重，将归属到各母离子的碎片写入伪谱图。

![DIA 局部扫描、模型训练与推理，以及导出伪谱图的搜索流程。](assets/workflow.png)

</details>

## 第一次直接 DIA 搜索后，还能用这些谱做什么？

- **探索未预设的修饰。** 用 Open-pFind 搜索伪谱图，可以提出修饰肽段候选。在 HepG2 O-糖基化数据上，全蛋白组预测库超出了可用内存。将 pDeconv＋Open-pFind 的候选加入背景库后，DIA-NN 鉴定到 **350 条 O-糖肽**。
- **解释额外的强信号。** 在 40 细胞 HeLa 数据中，119 个强度 ≥10⁶ 的实测 MS2 峰里，DIA-NN 解释了 **13 个**。加入 pDeconv＋Open-pFind 的结果后，联合解释了 **45 个**，新增 32 个。按全部强度统计，DIA-NN 仍覆盖更多 MS2 峰。

## 使用反馈与引用

安装或导出出错时，可以在 [GitHub Issues](https://github.com/Aczy156/pDeconv/issues/new) 附上运行命令、CPU/GPU 模式和日志最后几行。研究相关问题可联系通讯作者 [Hao Chi](mailto:chihao@ict.ac.cn)。

Ranfei Chen 和 Hao Chi，*pDeconv*，版本 0.1。[软件引用信息](CITATION.cff) · [pDeconv 推理代码与权重许可](LICENSE)
