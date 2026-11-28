# Francisco Terán

Applied Mathematics and Computing student at Universidad San Francisco de Quito (USFQ), Ecuador. I work on machine learning for text and signals: large-scale NLP, learned communication systems and probabilistic modeling.

Research assistant at the DataHub lab · Founder and chair of the IEEE Computational Intelligence Society student chapter at USFQ

### Research at the DataHub lab, USFQ

Three pipelines that turn scanned Ecuadorian public records into structured, searchable data: measured OCR, rules first and language models only where reading is needed, quotes verified against the source, and results delivered as SQLite databases and offline explorers.

- **[ecuador-news-nlp-pipeline](https://github.com/AgesFranciscoTeran/ecuador-news-nlp-pipeline)**: 747k scanned pages of Ecuador's national press (2001–2022) turned into layout-aware text, each page dated from its own printed folio (92.9 %). The OCR was chosen by benchmarking five engines against hand-made references (0.42 % character error, against 26 % for the previous engine), and the full archive ran in 12 days on two shared GPUs. A first version built a dated corpus and a vector database of 9.5M passages.
- **Comptroller audit reports** (`cge-audit-reports-pipeline`, private repository): finding-level data from 489 scanned audit reports on public health institutions (23k pages). Hybrid OCR chosen by benchmarking 35 configurations, LLM extraction of condition, cause and effect, and a temporal model of audit campaigns and re-audits.
- **National Assembly minutes** (`anac-assembly-minutes-pipeline`, private repository): 12.8k session minutes of Ecuador's Congress and National Assembly (1831–2026, 605k pages) turned into agenda items, 564k interventions, votes and bill trajectories. A study version follows how the COVID-19 pandemic and the 2023 "muerte cruzada" crisis reached the Plenary, with a temporal regime model and blind validation by three domain experts.

### Other selected work

- **[bpsk-autoencoder-compression](https://github.com/AgesFranciscoTeran/bpsk-autoencoder-compression)**: When can an autoencoder compress a bit stream better than classical methods? Binary-latent autoencoders on five sources with exact entropy, measured against Shannon bounds and Lloyd-Max baselines over 4 seeds: they win narrowly on correlational and geometric structure (best point BER 0.0107, 0.0011 on the 90 % most confident bits) and fail on algebraic redundancy because of the training objective, not learnability. Fully reproduced from the published code.
- **[delphi-pipeline](https://github.com/AgesFranciscoTeran/delphi-pipeline)**: LLM-based method to analyze free-text Delphi consensus studies round by round, validated against human coding. Paper in preparation.
- **[kairos-tech](https://github.com/AgesFranciscoTeran/kairos-tech)**: Wearable that estimates physiological arousal from wrist signals and triggers local interventions.

### Recognition

- APRU Undergraduate Leaders' Program 2026, SUSTech, Shenzhen · Design for Good Award
- Bronze Award, CICSIC Middle East Regional Final
- Chancellor's List, USFQ

[LinkedIn](https://www.linkedin.com/in/franciscoteran-ds/) · ages.francisco.teran@gmail.com · +593 99 604 3268
