# AI vs Authentic

AI vs Authentic is an experimental research project on AI-generated vs authentic face-image detection.

The project should **not** be presented as a reliable production detector. Its strongest result is more important than a headline accuracy number: models can achieve extremely high benchmark performance while failing badly on truly external AI-generated images. The project is therefore a portfolio case study in dataset bias, leakage checks, distribution shift, and responsible ML evaluation.

## Research Question

Can AI-generated face images be distinguished from authentic face images using deep visual features and lower-level statistical image features?

The deeper question that emerged was:

When benchmark accuracy is very high, did the model learn general AI-generation artifacts, or did it learn shortcuts from the dataset/source distribution?

## Why It Matters

AI-image detection is high-risk if it is presented too confidently. A false positive can unfairly label a real person or image as fake. A false negative can wrongly reassure users that a generated image is authentic. This project demonstrates why strong internal metrics are not enough for responsible deployment.

## Methods

The project tested:

- ResNet/CNN baselines.
- RGB transition statistics.
- RGB transition probability and co-occurrence models.
- Frequency-domain features.
- Residual and texture features.
- Fusion models combining ResNet embeddings with engineered features.
- Streamlit dashboard inference.
- pHash duplicate checks.
- Manual external stress testing.
- Public dataset ingestion and source-aware manifest infrastructure.

## Key Findings

- ResNet and Fusion models reached very high benchmark and pHash-clean test performance.
- RGB-transition features retained meaningful statistical signal, but were not robust enough alone.
- pHash filtering reduced duplicate leakage concerns but did not prove real-world generalization.
- Truly external manually collected AI images exposed severe false-negative behavior.
- The most likely root cause is distribution shift and source-specific shortcut learning, not a simple dashboard bug.

## Generalization Failure

The final model performed strongly on the project benchmark but often predicted truly external AI-generated portraits as authentic with high confidence. This is the central research finding.

High benchmark performance does not guarantee real-world detection capability.

## Dashboard Demo

The Streamlit dashboard remains useful as a research demo of the inference pipeline:

```bash
streamlit run app.py
```

It should be framed as an experimental prototype, not a truth engine. Outputs are probabilistic research estimates and may fail under distribution shift.

## Repository Structure

```text
app.py                 Streamlit dashboard
notebooks/             Research notebooks and final audit notebook
src/                   Reusable project code
data/                  Local data folders and manifests
artifacts/             Dashboard/exported model artifacts
results/               Result tables and figures
reports/               Portfolio reports and cleanup manifests
archive/               Archived backup/scratch files
```

## How To Read The Notebooks

Start with:

1. `notebooks/17_final_project_audit_and_portfolio_summary.ipynb`
2. `notebooks/13_generalization_failure_root_cause.ipynb`
3. `notebooks/11_external_fusion_v3_and_generalization.ipynb`
4. `notebooks/10_external_retraining_regularized.ipynb`
5. `notebooks/06_clean_model_comparison_and_export.ipynb`

The earlier notebooks show the modeling path; the later notebooks show the audit and generalization failure analysis.

## Limitations

This project does not prove reliable AI-image detection in the wild. It does not support forensic, commercial, or accusatory use. Real deployment would require source-held-out datasets, generator-held-out evaluation, probability calibration, OOD detection, model cards, dataset cards, and much broader external validation.

## Ethical Disclaimer

Do not use this system to accuse people of using fake images. A positive prediction does not prove AI generation. A negative prediction does not prove authenticity.

## Final Conclusion

AI vs Authentic is best understood as a serious ML research case study: it shows how to build models, design mathematical features, run audits, discover failure, and report limitations honestly.
