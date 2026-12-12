# EEG Representation Learning for Brain Signal Decoding

Can a model tell **which sentence a person was reading** from their EEG alone?
This project tests that on **ZuCo 1.0 and 2.0** (normal reading) using
pretrained and self-supervised EEG representations, with strict controls.

**Result in one line:** no method decoded sentences above chance under fair
tests (unseen subjects, or whole recording blocks held out). An early
positive result was caught and explained by the controls.

See [PIPELINE.md](PIPELINE.md) for the pipeline diagram and project structure.

## Method

- **Data:** ZuCo 1.0 and 2.0, converted to 200 Hz, 6 s windows (6 patches
  of 200 samples), 105 channels. Main run: 4 subjects per dataset.
  Extended run: 8 (ZuCo1) and 6 (ZuCo2) subjects.
- **Preprocessing:** 0.5-75 Hz filter, 50 Hz notch, common-average
  reference, demean, clip, quality scores per trial.
- **Representations (frozen):** band power baseline, CBraMod random init,
  CBraMod pretrained, CBraMod fine-tuned with masked reconstruction on
  ZuCo1 and on ZuCo2 (self-supervised).
- **Decoding:** small MLP head trained with symmetric InfoNCE to MiniLM
  (all-MiniLM-L6-v2) sentence embeddings.
  Metrics: top-1/5/10, MRR, mean rank, cosine, each next to chance.
- **Controls:** noise input, noise at test time, shuffled EEG-sentence
  pairs, length-only baseline.
- **Evaluation:** leave-one-subject-out, whole recording blocks held out,
  cross-dataset transfer (ZuCo1 <-> ZuCo2), robustness to noise, channel
  dropout and artifacts, and a quality-aware variant.

## Main findings (single seed, small sample)

- **Unseen subjects:** all 5 methods are at chance; controls scatter around
  chance at levels similar to the real runs.
- **The early "win" was not real.** Within a subject with a random sentence
  split, band power looked strong (top-10 0.427 vs chance 0.167 in ZuCo1;
  0.344 vs 0.145 in ZuCo2). With whole recording blocks held out it fell to
  chance (0.137 vs 0.150; 0.135 vs 0.126). Likely cause: block/session
  structure shared by train and test sentences (hypothesis, not proven).
- **Cross-dataset transfer:** at chance in both directions.
- **More subjects (8 and 6):** still at chance. Largest MRR gap over chance
  was +0.010.
- **Richer CBraMod features** (per time slice, per electrode) and a
  hubness correction: no improvement.
- **Robustness and augmentation curves** come from the block-confounded
  setting, so they describe how that signal degrades, not real decoding
  robustness.
- The quality-aware variant (a heuristic `q_hat` computed from the degraded
  signal) was not shown to beat plain augmentation.

## Limitations

- One seed; about 60 test sentences per fold. Differences under about 0.02
  MRR should be treated as noise.
- The self-supervised models saw unlabeled EEG of some test subjects
  (only the ZGW and YDR folds are clean).
- Per-subject normalization uses the test subject's own unlabeled
  statistics (transductive).
- `q_hat` is a heuristic; the metadata quality score was not used for the
  quality-aware variant.
- Only the normal-reading task; sentence-level retrieval only.
- Sentence lists of the extended run were not compared to the first split.
- Not verified: that `oip_` and `gip_` ZuCo files are exactly equivalent
  (supported only by similar signal sizes).

## Data

ZuCo is **not included**. Download it from OSF:

- ZuCo 1.0: https://osf.io/q3zws/
- ZuCo 2.0: https://osf.io/2urht/

## How to run

The code is in `notebooks/AI_Project_1.ipynb`, written for Google Colab
(T4 GPU) with Drive mounted at `/content/drive/MyDrive/eeg_project`.
Run the stages in order; do not use "Run all".

Important: any CBraMod embedding extraction (also on degraded data) must
first apply the per-trial rescale (std 0.3, clip +-5). Band power uses the
unrescaled signal.

Result tables are in `results/`, figures in `figures/`.

## Acknowledgements

ZuCo datasets (Hollenstein et al.), CBraMod (via braindecode),
all-MiniLM-L6-v2 (sentence-transformers). Please check the exact
references before citing.

## License

Code: MIT. This license does not cover the ZuCo data.
