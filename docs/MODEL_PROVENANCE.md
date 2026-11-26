# Model provenance

The public manifests describe fixed TabPFN 2.1.3 fit states from the 361-participant angiography cohort. A3 is the desktop model with 14 predictors. A1F is its 12-predictor structural counterpart, using clinical and resting echocardiographic measures plus the fundus distance factor ratio, outer-ring ELM–IS/OS thickness, and mean RPE thickness. A3 adds deep parafoveal and perifoveal vessel density.

| Model | Internal cross-validation AUC (median) |
| --- | --- |
| A1F (structural) | 0.803 |
| A3 (full) | 0.819 |

These estimates come from 20 repetitions of stratified fivefold cross-validation. The private deployment fit states use the same predictor order, preprocessing, and configuration as the cross-validation analysis and were fitted on the full cohort. Inference uses these frozen fit states.

Each manifest records predictor order, measurement precision, permitted missing fields, fit-state and foundation-checkpoint SHA-256 hashes, cohort counts, and cross-validation settings. The default desktop interface uses A3. A1F can be checked with the numerical verification command.

Fit states are available on approved request to the corresponding author and contain numerical training context. Obtain the foundation checkpoint from the pinned upstream source under its terms. The loader verifies the file hashes. It relocates the checkpoint path in a temporary local archive before loading the fit state.

The synthetic test vectors use invented input profiles. Verification uses separate CPU and CUDA reference values and an absolute tolerance of `1e-5` for the active device.
