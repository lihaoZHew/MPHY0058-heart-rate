# MPHY0058 Group Coursework – Heart Rate Estimation

Estimating heart rate from (A) an optical sensor signal and (B) a phone-camera video of a finger, using Python.

## Team
| Name | GitHub | Role |
|---|---|---|
| Haozhe Li | @lihaoZHew | Repository owner, Part A code |
| Lucas Xue | @Lucas-Xue | Part A code & report |
| Yanxi Xie | @Eden19697 | Part B – video loading & filtering |
| Shuming Zhang | @zsooogod | Part B – FFT, peak detection & summary |
| Xiaoan Shi | @SeanS1026 | Introduction, discussion, references |

## Project structure
- `heart_rate.ipynb` – all analysis code
- `report.pdf` – written report
- `data/` – input data
- `figures/` – generated plots

## Unpacking the submission

1. Extract `MPHY0058_Group_Coursework.zip`.
2. Extract `data_and_figures.zip` into the same directory as `heart_rate.ipynb`.
   The `data/` and `figures/` folders should sit beside the notebook. The
   original video and sensor CSV are included.

## Environment
The project documents the following reference environment:

| Package | Version |
|---|---|
| Python | 3.13.9 |
| numpy | 2.3.5 |
| pandas | 2.3.3 |
| scipy | 1.16.3 |
| matplotlib | 3.10.6 |
| opencv-python | 5.0.0.93 |

Install with:

```bash
pip install numpy==2.3.5 pandas==2.3.3 scipy==1.16.3 matplotlib==3.10.6 opencv-python==5.0.0.93 jupyter
```

The video is read with OpenCV's **FFmpeg** backend (`cv2.CAP_FFMPEG`), which the standard `opencv-python` wheels include. Different backends decode the same file to different grayscale values, so the notebook fixes the backend and prints its name and the OpenCV version in section B.1.

## How to run
1. Start Jupyter in the directory containing `heart_rate.ipynb`.
2. Open `heart_rate.ipynb` and choose **Restart & Run All**. Part B depends on the earlier imports, HR_BAND, and the Preparation for Part B cell, so the cells must run in order.
3. Figures are written to `figures/` and numerical results to `data/` (`partA_*.csv`, `partB_*.csv`).

The notebook outputs, generated CSVs and figures use the reference environment above
with the FFmpeg backend. Part A gives 55.1 bpm (FFT) and 55.5 bpm (peak detection).
Part B gives 71.869857 bpm (windowed FFT) and 71.947554 bpm (peak intervals), a
difference of 0.077697 bpm. Running all cells writes fresh CSVs and figures.

Part A checks CSV shape, finite values, increasing timestamps, sampling rate,
approximate uniform timing, and usable variation. Timestamp deviations over half a
sample interval are rejected; this is a practical screening tolerance, not an
accuracy guarantee. Its peak-spacing rule uses a ceiling (10 samples for the
supplied data), and fewer than two detected peaks produce a clear error.

The notebook must be saved after Restart & Run All so its displayed results remain
consistent with the exported files. Results from other software versions or decoding
backends should be recorded separately, with both conditions identified.
