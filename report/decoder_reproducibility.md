# Final video decoding reproducibility check

The final outputs use opencv-python 5.1.0.95 (OpenCV 5.1.0) on Windows.
The full notebook was executed in a fresh kernel without changing any code-cell source.

- All 1,852 frames decoded successfully.
- Every final frame timestamp and grayscale mean matches the collaborator's `_new.csv` to absolute tolerance 1e-9.
- Old and final timestamps match to absolute tolerance 1e-9: True.
- New-minus-old grayscale difference: minimum 10.352146, mean 11.901025, maximum 14.012297.
- Both series: FFT 71.86982900 bpm; 73 detected positive pulses; median-interval estimate 71.94752612 bpm.

The old local environment used opencv-python 5.0.0.93 with FFmpeg avcodec 61.19.100 / avformat 61.7.100. The tested new wheel reports avcodec and avformat 63.1.102. Its decoder debug log reports yuv420p, BT.709 colour space, TV range, BT.709 primaries and transfer. This supports a decoder-dependent intensity difference; it is not evidence of improved heart-rate accuracy.

Canonical final outputs are `figures/part_b_mean_grayscale.csv`, `figures/part_b_mean_grayscale.png`, `figures/part_b_heart_rate_analysis.png`, and `figures/part_b_heart_rate_summary.csv`. Duplicate `_new` files are removed after the full-series equality check. The old outputs remain in Git history.

Dependencies are pinned in `requirements.txt`. Run the notebook from the project root with the original video and sensor CSV in `data/`. A fresh installation should use Python 3.13; the tested local Python version was 3.13.9. Binary decoder output can also depend on platform and backend, so package versions alone do not guarantee pixel-identical output on all platforms.

Official implementation and release references:
- https://github.com/opencv/opencv-python/releases/tag/95
- https://github.com/opencv/opencv/blob/5.1.0/modules/videoio/src/cap_ffmpeg_impl.hpp
