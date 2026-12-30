
# CV6: Computer Vision Practicals

**Name:** Mishti Joshi  
**Enrollment No.:** PU02424EUG242410045  
**University:** Avantika University, Ujjain  
**Course:** Computer Vision

## Index
| No. | Title | Notebook |
|---|---|---|
| 1 | Grayscale Image Conversion and Analysis | [Open](https://colab.research.google.com/drive/1VOV1hEUkJlLSV9TRnNdA1Ap7ABjDKI-v?usp=sharing) |
| 2 | RGB Channel Extraction and Visualization | [Open](https://github.com/josmishti/CV6/blob/main/practical2_MishtiJoshi.ipynb) |
| 3 | Image Negative and Binary Thresholding | [Open](https://github.com/josmishti/CV6/blob/main/practical3_MishtiJoshi.ipynb) |

---

## Practical 1: Grayscale Image Conversion and Analysis
**Notebook:** [practical1_MishtiJoshi.ipynb](practical1_MishtiJoshi.ipynb) | colab link - https://colab.research.google.com/drive/1VOV1hEUkJlLSV9TRnNdA1Ap7ABjDKI-v?usp=sharing

**Aim:** Convert colour images to grayscale and analyse their pixel intensities.

**Images:** Sunflower, hummingbird, coffee

**Tasks performed**
- Grayscale conversion using OpenCV
- Manual conversion: `Gray = 0.299R + 0.587G + 0.114B`
- Minimum, maximum, mean and standard deviation
- Intensity histograms
- Comparison with equal-weight conversion

**Key result:** Manual conversion matched OpenCV within 1 intensity level.

---

## Practical 2: RGB Channel Extraction and Visualization
[practical2_MishtiJoshi.ipynb](practical2_MishtiJoshi.ipynb) | colab link - https://colab.research.google.com/drive/1VOV1hEUkJlLSV9TRnNdA1Ap7ABjDKI-v?usp=sharing

**Aim:** Separate colour channels and detect green regions.

**Images:** Coffee, colour wheel, Hubble deep field

**Tasks performed**
- R, G and B channel extraction, mean intensity and reconstruction
- Green segmentation using an RGB rule and HSV thresholds
- Effect of threshold values and lighting

**Key result:** HSV segmentation rejected dark-area noise that the RGB rule detected as green.

---

## Practical 3: Image Negative and Binary Thresholding
**Notebook:** [practical3_MishtiJoshi.ipynb]([https://github.com/josmishti/CV6/blob/main/practical3_MishtiJoshi.ipynb](https://colab.research.google.com/drive/15WkBVvlu-OF37XZxhWpDpmwIvJZcSZ3h?usp=sharing))

**Aim:** Separate text from background in document images.

**Images:** Original page, faded page, unevenly lit page

**Tasks performed**
- Image negative: `s = 255 - r`
- Fixed thresholding at 80, 127, 180 and 200
- Otsu's thresholding
- Adaptive Mean and Adaptive Gaussian thresholding
- Black and white pixel percentage comparison

**Key result:** Adaptive thresholding kept all three pages readable, while fixed and Otsu thresholding failed in shadowed areas.

---

## Tools
Python, OpenCV, NumPy, Pandas, Matplotlib, Google Colab

## How to Run
1. Open a notebook and load it in Google Colab.
2. Select **Runtime → Run all**.
3. Upload the images when asked.
