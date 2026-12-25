# CV6: Computer Vision Lab

Seven image processing practicals in Python, from grayscale conversion to frequency-domain filtering.

**Name:** Saptashya Pahari  
**Enrollment No.:** PU02424EUG10023  
**University:** Avantika University, B.Tech Computer Science & Engineering  
**Course code:** BCS6553Y26

## Practicals

| # | Topic | Main methods | Images | Notebook |
|---|---|---|---|---|
| 1 | Grayscale Conversion and Analysis | Weighted RGB formula, statistics, histograms | page, moon, chelsea | [Open](practical1_SaptashyaPahari.ipynb) |
| 2 | RGB Channels and Colour Segmentation | RGB rule, HSV thresholds | rocket, cat, grass | [Open](practical2_SaptashyaPahari.ipynb) |
| 3 | Image Negative and Thresholding | Negative, binary, Otsu, adaptive | three versions of a page | [Open](practical3_SaptashyaPahari.ipynb) |
| 4 | Geometric Transformations | Rotation, translation, scaling | horse, coffee, clock | [Open](practical4_SaptashyaPahari.ipynb) |
| 5 | Fourier Magnitude Spectrum | 2-D FFT, spectrum shift | gravel, camera, coins | [Open](practical5_SaptashyaPahari.ipynb) |
| 6 | Inverse Fourier Reconstruction | Inverse FFT, magnitude vs phase | coins, page, brick | [Open](practical6_SaptashyaPahari.ipynb) |
| 7 | Frequency-Domain Filtering | Ideal and Gaussian low-pass and high-pass | camera, brick, astronaut | [Open](practical7_SaptashyaPahari.ipynb) |

## Key results

- **Practical 1:** the page image had the highest contrast (standard deviation 56.81) and the moon the lowest (13.33).
- **Practical 2:** HSV gave fewer false green detections than the RGB rule on these images.
- **Practical 3:** adaptive thresholding gave the clearest text under uneven lighting.
- **Practical 4:** enlarging the canvas during rotation prevents corners being cut off.
- **Practical 5:** gravel's fine texture spreads its energy across many more frequencies than camera or coins.
- **Practical 6:** all three images were recovered exactly after rounding.
- **Practical 7:** ideal filters caused ringing, which Gaussian filters avoided.

## Tools

Python, OpenCV, NumPy, pandas, Matplotlib, Google Colab

## How to run

1. Open a notebook in Google Colab.
2. Click **Runtime → Run all**.
3. When **Choose Files** appears, upload that practical's three images together.

The images come from the course's `image-data-set` folder and are not included in this repository.

## Note on the dataset

In Practical 2, `03_grass.png` is grayscale, so green segmentation detects nothing in it. None of the three images contains coloured vegetation.

## References

- Gonzalez and Woods, *Digital Image Processing*, 4th edition
- Richard Szeliski, *Computer Vision: Algorithms and Applications*, 2nd edition

## AI disclosure

An AI assistant (Claude) helped draft the code, explanations and observations.
