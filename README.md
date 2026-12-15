## Jeremy D. Wu

I’m a mathematician working across clinical AI, econometrics and probability. I study how new evidence changes a prediction or estimate, from combining clinical notes with facial images to estimating rent premiums from property descriptions. I earned my PhD in mathematics at Penn and my MA in statistics at Wharton.

[Website](https://dwuuuuuu.github.io/) · [Portfolio PDF](https://dwuuuuuu.github.io/portfolio.pdf) · [Publications and code](https://dwuuuuuu.github.io/publications.html) · [Google Scholar](https://scholar.google.com/citations?user=RGvMvRIAAAAJ&hl=en) · [LinkedIn](https://www.linkedin.com/in/jeremydwu)

### Selected models

**[GestaltMML](https://github.com/WGLab/GestaltMML) — clinical prediction**<br>
At Children’s Hospital of Philadelphia, I built a transformer that combines facial images, clinical notes and demographics to rank 528 rare disorders. On the frequent-disorder test split, it ranked the correct diagnosis first in **50.14%** of cases, compared with **43.02%** for the image-only ensemble. [BIBM 2026 paper](https://arxiv.org/abs/2312.15320) · [Compare both test splits](https://dwuuuuuu.github.io/#gestaltmml)

**[Green certification and office rents](https://dwuuuuuu.github.io/mina.html) — econometrics**<br>
At Mina Analytics, I used GPT-4o and latent Dirichlet allocation to extract amenities and topics from broker descriptions. Charles Calomiris and I fit hedonic regressions to **36,000+ building-years** of lease data. Interactions let us estimate how the premium associated with certification varied by property. [Methods and estimates](https://dwuuuuuu.github.io/mina.html#model) · [Working paper record](https://dwuuuuuu.github.io/publications.html#green-alpha)

**[Three-sided testing](https://dwuuuuuu.github.io/#two-controls) — causal inference**<br>
Iris Horng and I share first authorship on a study of high school football and later cognition. We compared former players with both non-contact athletes and non-athletes. Our procedure tests for differences in either direction and for equivalence while controlling the familywise error rate. [Study and JSM slides](https://dwuuuuuu.github.io/publications.html#three-sided-testing)

**[Random contingency tables](https://dwuuuuuu.github.io/#random-tables) — probability**<br>
I study what fixing row and column totals implies for individual entries and for the number of possible tables. For a family of binary tables with unequal margins, I showed how an independence approximation overestimates the count. [Paper](https://doi.org/10.47443/cm.2023.037) · [Related work](https://dwuuuuuu.github.io/publications.html#probability)

### Machine learning repositories

I share first authorship with Zhanliang Wang on MINT-LLM and CoT-RAG, and with Jingye Yang on the reversal curse paper.

| Project | Method | Paper |
| --- | --- | --- |
| [MINT-LLM](https://github.com/WGLab/MINT-LLM) | Train a text-only Llama model on GestaltMML’s rankings with odds ratio preference optimization (ORPO). | [Patterns 2026](https://doi.org/10.1016/j.patter.2026.101544) |
| [CoT-RAG](https://github.com/WGLab/CoT-RAG-LLM-Gene-Prioritization-Disease-Diagnosis) | Compare reasoning and retrieval in five gene-ranking pipelines. Retrieval uses PubMedBERT, FAISS and ColBERTv2. | [Medicine Bulletin 2026](https://doi.org/10.1002/mdb2.70033) |
| [PhenoGPT](https://github.com/WGLab/PhenoGPT) | Map findings in clinical notes to Human Phenotype Ontology terms with Llama 2 and BioSent2Vec. | [Patterns 2024](https://doi.org/10.1016/j.patter.2023.100887) |
| [RareDAI](https://github.com/WGLab/RareDAI) | Fine-tune Llama models to explain genetic test recommendations. | [npj Digital Medicine 2026](https://doi.org/10.1038/s41746-026-02733-z) |
| [Reversal curse](https://github.com/WGLab/Reversal_Curse) | Test whether BERT and GPT can retrieve a learned relation in reverse. | [Patterns 2024](https://doi.org/10.1016/j.patter.2024.101030) |
| [Integer classification](https://github.com/WGLab/Integer_divsibility) | Compare neural networks with Fourier regression on modular arithmetic. | [Patterns 2023](https://doi.org/10.1016/j.patter.2023.100860) |

### Research software and products

- [Investment research engine](https://github.com/DWuuuuuu/investment-research-engine) — Python tools for screening equities, comparing macro signals and tracking prediction markets.
- [Quant research harness](https://github.com/DWuuuuuu/quant-research-harness) — point-in-time backtests with explicit trading costs. [A strategy I rejected on synthetic data](https://github.com/DWuuuuuu/quant-research-harness#3-short-horizon-reversal-rejected)
- [Epigram](https://epi-gram.app/) — practice quantitative reasoning and compare solutions I’ve verified by hand. [Worked example](https://dwuuuuuu.github.io/epigram.html) · [Code](https://github.com/chkim15/epigram)
- [Fieldangle](https://fieldangle.app/) — select clips from a recording, check captions against source passages and track the outcome of each edit.

### Mathematical foundations

My [Penn dissertation](https://arxiv.org/abs/2612.21438) studies how random curves divide random surfaces. In the [SLE bubble paper](https://arxiv.org/abs/2302.13992), I show how to recover a random loop by welding the perimeter of a quantum disk to an equally long boundary segment of the exterior surface.

I publish most papers as **Da Wu**. [Full bibliography](https://dwuuuuuu.github.io/publications.html) · [BibTeX](https://dwuuuuuu.github.io/publications.bib) · [Website source](https://github.com/DWuuuuuu/DWuuuuuu.github.io)
