## Jeremy D. Wu

I’m a mathematician working across clinical AI, econometrics and probability. I study what an extra source of information adds to a prediction. I’ve tested how clinical notes change a model’s ranking of diagnoses and how broker listings help explain differences in office rents.

I earned my PhD in mathematics at Penn and my MA in statistics at Wharton. I publish most papers as **Da Wu**.

[Website](https://dwuuuuuu.github.io/) · [Portfolio PDF](https://dwuuuuuu.github.io/portfolio.pdf) · [Publications and code](https://dwuuuuuu.github.io/publications.html) · [Google Scholar](https://scholar.google.com/citations?user=RGvMvRIAAAAJ&hl=en) · [LinkedIn](https://www.linkedin.com/in/jeremydwu)

### Selected research

**[GestaltMML](https://github.com/WGLab/GestaltMML) — ranking rare diagnoses**<br>
At Children’s Hospital of Philadelphia, I built a transformer that combines facial images, clinical notes and demographics to rank 528 rare disorders. For disorders with more than six patients in the database, it ranked the correct diagnosis first in **50.14%** of cases, compared with **43.02%** for an image-only ensemble. [BIBM 2026 paper](https://arxiv.org/abs/2312.15320) · [Compare both groups](https://dwuuuuuu.github.io/#gestaltmml)

**[Green certification and office rents](https://dwuuuuuu.github.io/mina.html) — econometrics**<br>
At Mina Analytics, I extracted amenities and topics from broker listings with GPT-4o and latent Dirichlet allocation. Charles W. Calomiris and I fit hedonic regressions to **36,000+ building-years** of lease data. Interactions with building and location features let the estimated certification premium vary by property. [Two offices in Los Angeles](https://dwuuuuuu.github.io/mina.html#interpretation) · [ZIP maps and reports](https://dwuuuuuu.github.io/#green-alpha) · [Paper details](https://dwuuuuuu.github.io/publications.html#green-alpha)

**[Random conformal geometry](https://dwuuuuuu.github.io/#random-geometry) — PhD dissertation**<br>
I studied how a random loop divides a quantum surface. I showed how to recover the loop by matching the inner disk’s perimeter to an arc of equal quantum length on the exterior. [Dissertation](https://arxiv.org/abs/2612.21438) · [SLE paper](https://arxiv.org/abs/2302.13992) · [Related 3D simulation](https://dwuuuuuu.github.io/#quantum-surface) · [Random walks to Brownian motion](https://dwuuuuuu.github.io/#walk-limit)

**[Three-sided testing](https://dwuuuuuu.github.io/#two-controls) — causal inference**<br>
Iris Horng and I share first authorship on a study of high school football and later cognition. We compared former players with non-contact athletes and non-athletes. Our method tests for differences in either direction and for equivalence while controlling the familywise error rate. [Study and JSM slides](https://dwuuuuuu.github.io/publications.html#three-sided-testing)

### Machine learning repositories

I share first authorship with Zhanliang Wang on MINT-LLM and CoT-RAG, and with Jingye Yang on the reversal curse paper.

| Code | Method and paper |
| --- | --- |
| [MINT-LLM](https://github.com/WGLab/MINT-LLM) | Transfer GestaltMML’s rankings to a text-only Llama model with odds ratio preference optimization. [Patterns 2026](https://doi.org/10.1016/j.patter.2026.101544) |
| [CoT-RAG](https://github.com/WGLab/CoT-RAG-LLM-Gene-Prioritization-Disease-Diagnosis) | [Compare five gene-ranking strategies](https://dwuuuuuu.github.io/#cot-rag) using PubMedBERT, FAISS and ColBERTv2. [Medicine Bulletin 2026](https://doi.org/10.1002/mdb2.70033) |
| [PhenoGPT](https://github.com/WGLab/PhenoGPT) | Map clinical findings to Human Phenotype Ontology terms. The public code uses Llama 2 and BioSent2Vec. [Patterns 2024](https://doi.org/10.1016/j.patter.2023.100887) |
| [RareDAI](https://github.com/WGLab/RareDAI) | Explain genetic test choices with fine-tuned Llama models. [npj Digital Medicine 2026](https://doi.org/10.1038/s41746-026-02733-z) |
| [Reversal curse](https://github.com/WGLab/Reversal_Curse) | Test whether BERT and GPT can retrieve a learned relation in reverse. [Patterns 2024](https://doi.org/10.1016/j.patter.2024.101030) |
| [Integers](https://github.com/WGLab/Integer_divsibility) | Compare neural networks with Fourier regression on modular arithmetic. [Patterns 2023](https://doi.org/10.1016/j.patter.2023.100860) |

### Research software and products

- [Investment research engine](https://github.com/DWuuuuuu/investment-research-engine) — Python tools for screening equities, comparing macro signals and tracking prediction markets.
- [Quant research harness](https://github.com/DWuuuuuu/quant-research-harness) — point-in-time backtests with explicit trading costs. [A strategy I rejected on synthetic data](https://github.com/DWuuuuuu/quant-research-harness#3-short-horizon-reversal-rejected)
- [Epigram](https://epi-gram.app/) — practice quantitative reasoning and compare solutions I’ve verified by hand. [Worked example](https://dwuuuuuu.github.io/epigram.html) · [Code](https://github.com/chkim15/epigram)
- [Fieldangle](https://fieldangle.app/) — compare campaign drafts with the original source and review suggested video clips. [Four-step tour](https://dwuuuuuu.github.io/#fieldangle)

[Full bibliography](https://dwuuuuuu.github.io/publications.html) · [BibTeX](https://dwuuuuuu.github.io/publications.bib) · [Website source](https://github.com/DWuuuuuu/DWuuuuuu.github.io)
