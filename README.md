## Jeremy D. Wu

I’m a mathematician working across clinical AI, econometrics and probability. I study how new evidence changes a prediction or estimate, from adding clinical notes to a diagnostic model to accounting for amenities in office rents. I earned my PhD in mathematics at Penn and my MA in statistics at Wharton.

[Portfolio](https://dwuuuuuu.github.io/) · [Portfolio PDF](https://dwuuuuuu.github.io/portfolio.pdf) · [Publications and code](https://dwuuuuuu.github.io/publications.html) · [Google Scholar](https://scholar.google.com/citations?user=RGvMvRIAAAAJ&hl=en) · [LinkedIn](https://www.linkedin.com/in/jeremydwu)

### Selected models

**[GestaltMML](https://github.com/WGLab/GestaltMML) — clinical prediction**<br>
At Children’s Hospital of Philadelphia, I built a transformer that combines facial images, clinical notes and demographics to rank 528 rare disorders. On the frequent-disorder test split it ranked the correct diagnosis first in **50.14%** of cases, compared with **43.02%** for the image-only ensemble. [Paper](https://arxiv.org/abs/2312.15320) · [Compare both test splits](https://dwuuuuuu.github.io/#gestaltmml)

**[Green certification and office rents](https://dwuuuuuu.github.io/mina.html) — econometrics**<br>
At Mina Analytics, I used GPT-4o and latent Dirichlet allocation to extract amenities and topics from broker descriptions. Charles Calomiris and I fit hedonic regressions to **36,000+ building-years** of lease data. Interactions let us estimate how the premium associated with certification varied by property. [Methods and estimates](https://dwuuuuuu.github.io/mina.html#model) · [Working paper record](https://dwuuuuuu.github.io/publications.html#green-alpha)

**[Three-sided testing](https://dwuuuuuu.github.io/#two-controls) — causal inference**<br>
How does the comparison group change an observational study? We compared former high school football players with both non-contact athletes and non-athletes. Our procedure tests for differences in either direction and for equivalence while controlling the familywise error rate. [Study and JSM slides](https://dwuuuuuu.github.io/publications.html#three-sided-testing)

**[Random contingency tables](https://dwuuuuuu.github.io/#random-tables) — probability**<br>
I study what fixing row and column totals implies for individual entries and for the number of possible tables. For a family of binary tables with unequal margins, I showed how an independence approximation overestimates the count. [Paper](https://doi.org/10.47443/cm.2023.037) · [Related work](https://dwuuuuuu.github.io/publications.html#probability)

### Machine learning repositories

| Project | Method | Paper |
| --- | --- | --- |
| [MINT-LLM](https://github.com/WGLab/MINT-LLM) | Transfer a multimodal teacher’s rankings to a text model with odds ratio preference optimization. | [Patterns](https://doi.org/10.1016/j.patter.2026.101544) |
| [CoT-RAG](https://github.com/WGLab/CoT-RAG-LLM-Gene-Prioritization-Disease-Diagnosis) | Compare five inference methods using biomedical embeddings, FAISS and reranking. | [Medicine Bulletin](https://doi.org/10.1002/mdb2.70033) |
| [PhenoGPT](https://github.com/WGLab/PhenoGPT) | Extract findings from free text and match them to a clinical ontology. | [Patterns](https://doi.org/10.1016/j.patter.2023.100887) |
| [RareDAI](https://github.com/WGLab/RareDAI) | Fine-tune Llama models to explain genetic test recommendations. | [npj Digital Medicine](https://doi.org/10.1038/s41746-026-02733-z) |
| [Reversal curse](https://github.com/WGLab/Reversal_Curse) | Test whether a model can retrieve a learned relation in reverse. | [Patterns](https://doi.org/10.1016/j.patter.2024.101030) |
| [Integer classification](https://github.com/WGLab/Integer_divsibility) | Compare neural networks with Fourier regression on modular arithmetic. | [Patterns](https://doi.org/10.1016/j.patter.2023.100860) |

### Research software and products

- [Investment research engine](https://github.com/DWuuuuuu/investment-research-engine) — Python tools for screening equities, comparing macro signals and tracking prediction markets.
- [Quant research harness](https://github.com/DWuuuuuu/quant-research-harness) — point-in-time backtests with explicit trading costs. [A strategy I rejected on synthetic data](https://github.com/DWuuuuuu/quant-research-harness#3-short-horizon-reversal-rejected)
- [Epigram](https://epi-gram.app/) — practice quantitative reasoning and compare solutions I’ve verified by hand. [Worked example](https://dwuuuuuu.github.io/epigram.html) · [Code](https://github.com/chkim15/epigram)
- [Fieldangle](https://fieldangle.app/) — select clips from a recording, check captions against source passages and track the outcome of each edit.

### Mathematical foundations

My [Penn dissertation](https://arxiv.org/abs/2612.21438) studies how random curves divide random surfaces. The [SLE bubble paper](https://arxiv.org/abs/2302.13992) gives a construction by conformal welding. The dissertation and the revised paper are both available on arXiv.

I publish most papers as **Da Wu**. [Full bibliography](https://dwuuuuuu.github.io/publications.html) · [BibTeX](https://dwuuuuuu.github.io/publications.bib) · [Website source](https://github.com/DWuuuuuu/DWuuuuuu.github.io)
