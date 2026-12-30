
# CV6: Computer Vision Practicals

**Name:** Mishti Joshi  
**Enrollment No.:** PU02424EUG10045  
**University:** Avantika University, Ujjain  
**Course:** Computer Vision

## Index
| No. | Title | Notebook |
|---|---|---|
| 1 | Grayscale Image Conversion and Analysis | [Open](https://github.com/josmishti/CV6/blob/main/practical1_MishtiJoshi.ipynb) |
| 2 | RGB Channel Extraction and Visualization | [Open](https://github.com/josmishti/CV6/blob/main/practical2_MishtiJoshi.ipynb) |
| 3 | Image Negative and Binary Thresholding | [Open](https://github.com/josmishti/CV6/blob/main/practical3_MishtiJoshi.ipynb) |
| 4	| Geometric Image Transformations	|[Open](https://github.com/josmishti/CV6/blob/main/practical4_MishtiJoshi.ipynb)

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
**Notebook:** [practical2_MishtiJoshi.ipynb](practical2_MishtiJoshi.ipynb) | colab link - https://colab.research.google.com/drive/1QZ-tCnJT_qnABFr5WyBMIEuetMXkI3qn?usp=sharing

**Aim:** Separate colour channels and detect green regions.

**Images:** Coffee, colour wheel, Hubble deep field

**Tasks performed**
- R, G and B channel extraction, mean intensity and reconstruction
- Green segmentation using an RGB rule and HSV thresholds
- Effect of threshold values and lighting

**Key result:** HSV segmentation rejected dark-area noise that the RGB rule detected as green.

---

## Practical 3: Image Negative and Binary Thresholding
**Notebook:** ([https://colab.research.google.com/drive/15WkBVvlu-OF37XZxhWpDpmwIvJZcSZ3h?usp=sharing](https://colab.research.google.com/drive/15WkBVvlu-OF37XZxhWpDpmwIvJZcSZ3h?usp=sharing))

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
Practical 4: Geometric Image Transformations

Notebook: practical4_MishtiJoshi.ipynb  | colab link - https://colab.research.google.com/drive/16bqJfNswIG2GZA8sH48VGBpZAwORkw9W?usp=sharing 

Aim: Transform images and compare interpolation methods.

Images: Rocket, astronaut, Chelsea (cat)

Tasks performed

Rotation at 30, 45, 90 and 180 degrees, with and without cropping
Horizontal translation (50, 100 px) and vertical translation (30, 60 px)
Scaling at 0.5x, 1.5x and 2.0x
Horizontal and vertical flipping
Nearest, Bilinear and Bicubic comparison using PSNR
Effect of repeated resizing and a dimension table

Key result: Bicubic interpolation gave the highest PSNR on all three images.

Tools

Python, OpenCV, NumPy, Pandas, Matplotlib, Google Colab
## Tools
Python, OpenCV, NumPy, Pandas, Matplotlib, Google Colab

## How to Run
1. Open a notebook and load it in Google Colab.
2. Select **Runtime → Run all**.
3. Upload the images when asked.
