# Pipeline and Project Structure

## Project overview

![Pipeline overview](figures/pipeline.png)

*Figure 1. The six parts, the leakage-safe splits that apply to parts 3-6, and the evaluation step. Part 4 (decoding) is highlighted.*

<details>
<summary>Text version of the pipeline diagram (renders on GitHub)</summary>

```mermaid
flowchart LR
    A["1 Data<br/>ZuCo 1 + ZuCo 2<br/>EEG aligned to sentences"] --> B["2 Preprocessing<br/>filter, 200 Hz, CAR<br/>6 s windows, quality score q"]
    B --> C["3 Representations<br/>band power, CBraMod<br/>random / pretrained / SSL"]
    C --> D["4 Decoding (core)<br/>MLP head + InfoNCE<br/>to MiniLM embeddings"]
    D --> E["5 Robustness<br/>noise, dropout, artifacts<br/>quality-aware variant"]
    E --> F["6 Generalization<br/>leave-one-subject-out<br/>ZuCo 1 <-> ZuCo 2"]
    S["Splits: disjoint sentences, unseen test subject,<br/>normalisation fit on train only"] -.-> C
    S -.-> D
    S -.-> E
    S -.-> F
    F --> G["7 Evaluation vs chance and controls"]
    style D fill:#F9D5C9,stroke:#B03A1A,stroke-width:3px
```

</details>

The project has six parts. Decoding (part 4) is the core step: frozen EEG features are projected into the sentence-embedding space with a contrastive loss, and every score is reported next to the chance level.

## How the pipeline works

![How the decoding pipeline works](figures/how_it_works.png)

*Figure 2. Top: training builds a batch similarity matrix between EEG embeddings and sentence embeddings. Bottom: testing ranks the true sentence among the held-out candidates.*

<details>
<summary>Text version of the decoding diagram (renders on GitHub)</summary>

```mermaid
flowchart TB
    subgraph TRAIN["A. Training: only the MLP head learns"]
        direction LR
        T1["EEG trial<br/>(train subjects)"] --> T2["Frozen encoder<br/>band power / CBraMod"] --> T3["feature vector<br/>525-d / 400-d"] --> T4["MLP head<br/>512 -> 384"] --> T5["EEG embedding"]
        S1["Train sentence"] --> S2["Frozen MiniLM"] --> S3["Sentence embedding<br/>384-d"]
        T5 --> L["Symmetric InfoNCE<br/>diagonal = true pairs"]
        S3 --> L
    end
    subgraph TEST["B. Testing: unseen subject, unseen sentences"]
        direction LR
        E1["EEG trial"] --> E2["Same encoder + head"] --> E3["Cosine vs all<br/>test sentences"] --> E4["Rank of true sentence<br/>top-k, MRR"] --> E5["Compare with chance<br/>and noise-input control"]
    end
    TRAIN --> TEST
```

</details>

**A. Training.** Each EEG trial goes through a frozen encoder (band power or CBraMod) to give a feature vector. A small MLP head, the only trained part, maps it to an EEG embedding. The sentence the person read goes through the frozen MiniLM model to give a sentence embedding. Within a batch, every EEG embedding is compared with every sentence embedding. The symmetric InfoNCE loss raises the similarity of matching pairs (the diagonal) and lowers all other pairs.

**B. Testing.** An EEG trial from a held-out subject goes through the same encoder and head. Its embedding is compared with all candidate test sentences by cosine similarity, and the true sentence is ranked among them. Top-1/5/10, MRR, mean rank and cosine are computed from these ranks and compared with chance. A noise-input control, with random features in place of EEG, shows whether the result depends on the EEG.

## Repository structure

```
eeg-representation-learning-zuco/
|-- README.md
|-- PIPELINE.md
|-- LICENSE
|-- .gitignore
|-- requirements.txt
|-- notebooks/
|   `-- AI_Project_1.ipynb
|-- results/
|   |-- master_table.csv
|   |-- results_summary.md
|   |-- decoding_results.csv
|   |-- decoding_variants.csv
|   |-- block_heldout.csv
|   |-- rich_results.csv
|   |-- mid_results.csv
|   |-- robustness_results.csv
|   |-- quality_aware_results.csv
|   `-- transfer_results.csv
`-- figures/
    |-- pipeline.png
    |-- how_it_works.png
    |-- fig_*.png
    `-- demo_ZGW_*.png
```

Working directory on Google Drive (not part of the repository):

```
eeg_project/
|-- 01_data/converted/          per-subject .npz files (200 Hz)
|-- 02_preprocessed/            windows, metadata.csv, splits.json
|-- 02_preprocessed_mid/        extended run (14 subjects)
|-- 03_representations/         one .npy per method and dataset
|-- 03_representations_mid/
|-- models/                     self-supervised checkpoints
|-- 04_decoding/                decoding, block hold-out, extended-run results
|-- 05_robustness/              degradation and quality-aware results
|-- 06_generalization/          leave-one-subject-out and transfer results
|-- 07_report/                  master table, figures, report
`-- logs/                       stage completion markers
```

## Stage to output map

| Stage | Description | Main output |
|---|---|---|
| 1 | Conversion and sentence alignment | `01_data/converted/*.npz` |
| 2 | Preprocessing and quality scores | `02_preprocessed/*.npz`, `metadata.csv` |
| 3 | Splits and leakage checks | `splits.json` |
| 4 | Representation extraction | `03_representations/*.npy` |
| 5 | Decoding and controls | `decoding_results.csv`, `block_heldout.csv` |
| 6 | Robustness and quality-aware variant | `robustness_results.csv`, `quality_aware_results.csv` |
| 7 | Generalization and transfer | `transfer_results.csv` |
| 8 | Analysis and report | `master_table.csv`, figures, README |
| 9 | Richer CBraMod features | `rich_results.csv` |
| Extended | 8 and 6 subjects | `mid_results.csv` |
