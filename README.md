
# ECG Arrhythmia Detection Using Python and Machine Learning

## Project Overview
This project explores the use of digital signal processing and machine learning techniques to analyse electrocardiogram (ECG) signals and identify potentially abnormal heart rhythms.

The project uses the MIT-BIH Arrhythmia Database from PhysioNet.

## Objectives
- Load and analyse real ECG recordings.
- Apply signal preprocessing techniques.
- Detect R-peaks in ECG signals.
- Extract useful features from ECG recordings.
- Explore machine learning for arrhythmia detection.
- Evaluate model performance using reference annotations.

## Tools and Technologies
- Python
- Google Colab
- NumPy
- Pandas
- SciPy
- Matplotlib
- WFDB
- Scikit-learn

## Dataset
MIT-BIH Arrhythmia Database  
Source: https://physionet.org/content/mitdb/

## Current Progress
- ECG dataset loading and exploration.
- Signal preprocessing.
- R-peak detection.
- Feature extraction.
- Initial testing against expert annotations.

## Preliminary Validation
Initial testing produced the following results:

| Record | True Positives | False Negatives | Sensitivity |
|---|---:|---:|---:|
| 119 | 15 | 17 | 46.88% |

For record 119, the reported positive predictive value was 100%, while the F1-score was 63.83%.

These preliminary results show that detection performance needs further improvement and validation.

## Limitations
This is an academic engineering project under development. It is not a clinically validated diagnostic system and must not be used to make medical decisions.

## Future Work
- Improve R-peak detection.
- Investigate missed detections.
- Improve feature extraction.
- Explore additional machine learning models.
- Expand validation across more ECG records.

---
**Author:** Faruq Odeniyi  
**Field:** Biomedical Engineering  
**Institution:** University of Ilorin, Nigeria
