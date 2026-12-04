# MPHY0058 Group 34 — Signal and Image Processing

Group coursework: Programming for Biomedical Engineering (2026/27).

## Team
- Jiayun Tao — GitHub: [Jiiayun](https://github.com/Jiiayun)
- Shengjie Xu — GitHub: [TimXsj](https://github.com/TimXsj)
- Paxton Zhang — GitHub: [zyywby123-sys](https://github.com/zyywby123-sys)

## Project structure
- `MPHY0058_Group Coursework.ipynb`: analysis notebook for Problems 1 and 2.
- `data/`: put the Moodle coursework data here locally (not uploaded).
- `figures/`: generated figures for the report.
- `MPHY0058_Group34_Report final.pdf`: final report in the repository root.
- `report/`: working documents and reproducibility notes; `Part_A_Optical_Sensor_Report.docx` is a Part A working draft.
- `requirements.txt`: libraries for a fresh environment.

## Tasks
1. Optical sensor: plot `heart_beat_signal.csv` against time in seconds and estimate heart rate; explain and justify the method.
2. Video: derive and plot mean grayscale intensity per frame over time from `video_of_finger.MOV`, then estimate heart rate.
3. Explain methods, decisions, results, limitations and improvements in the report, with citations and labelled figures.

## Working together
The brief asks us to work on `main`; branches and pull requests are not required. Coordinate edits to avoid simultaneous changes to the same files. Pull before working, commit meaningful changes, and push after completing a change. Each member must contribute; the teaching team reviews commit history.


## Submission checklist
- Notebook with code and outputs.
- Separate Word/PDF report, maximum 8 pages.
- Required data and generated figures/datasets included in the final Moodle ZIP.
- Report includes all members' names, GitHub usernames and this repository link.
- Repository public for assessment.
- Disclose any AI tools, versions and where they were used (Category 2).

## Final reproducible version
Use Python 3.13 and install the exact package versions in `requirements.txt`. The final video output uses `opencv-python==5.1.0.95`. The full notebook was rerun with unchanged analysis code; all 1,852 frame means match the collaborator's final data. Canonical filenames have no `_new` suffix. See `report/Part_B_Reproducibility_Notes.md` for the version comparison and limitations.
