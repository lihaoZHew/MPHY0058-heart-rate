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

- `heart_rate.ipynb` – analysis code and saved outputs for Parts A and B
- `report.docx` – written report (Word source)
- `data/heart_beat_signal.csv` – supplied optical sensor data for Part A
- `data/partA_*.csv`, `data/partB_*.csv` – generated numerical results
- `figures/` – generated plots
- `data/video_of_finger.MOV` – required Part B input, downloaded separately and excluded from Git

## Getting the repository and input data

```bash
git clone https://github.com/lihaoZHew/MPHY0058-heart-rate.git
cd MPHY0058-heart-rate
```

Alternatively, download and extract the repository using GitHub's **Code → Download ZIP**.

The sensor CSV, saved notebook outputs, result CSVs and figures are included.
The original video is excluded by `.gitignore` because of its size (approximately
118 MB). Download `video_of_finger.MOV` from the module's Moodle coursework
materials and place it in `data/`, keeping the filename exactly as shown.
Part A can run without the video; rerunning Part B requires it. Saved Part B
outputs can still be viewed without downloading the video.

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
python -m pip install numpy==2.3.5 pandas==2.3.3 scipy==1.16.3 matplotlib==3.10.6 opencv-python==5.0.0.93 jupyter
```

The video is read with OpenCV's **FFmpeg** backend (`cv2.CAP_FFMPEG`), which the standard `opencv-python` wheels include. Different backends decode the same file to different grayscale values, so the notebook fixes the backend and prints its name and the OpenCV version in section B.1.

## How to run

1. After installing the dependencies and adding the video, run `jupyter notebook` from the repository directory containing `heart_rate.ipynb`. Select a kernel using the environment in which the dependencies were installed.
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
