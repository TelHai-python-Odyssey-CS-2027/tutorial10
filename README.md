# Tutorial 10 — Image processing

Practice for lecture 10: images as NumPy arrays, thresholding, histograms, grayscale conversion, and convolution filters (basis for **PS10**).

**Colab from GitHub:** use **Ctrl+click** / **⌘+click** (or middle-click) so Colab opens in a new tab.

- <a href="https://colab.research.google.com/github/TelHai-python-Odyssey-CS-2027/tutorial10/blob/main/basic_numpy.ipynb" target="_blank" rel="noopener noreferrer"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a> `basic_numpy.ipynb` (warm-up)
- <a href="https://colab.research.google.com/github/TelHai-python-Odyssey-CS-2027/tutorial10/blob/main/image_processing.ipynb" target="_blank" rel="noopener noreferrer"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a> `image_processing.ipynb`

## Order in class

1. Quick NumPy refresh (`basic_numpy.ipynb`) if needed.
2. Load `brain.png`, inspect `shape` / `dtype`, split left/right, threshold the tumor.
3. Camera image: histogram → binary mask (`threshold_otsu` as a check).
4. RGB (`lena.jpg`): grayscale + try several convolution kernels.

## New ideas to introduce briefly

`PIL.Image.open` · `np.array` images · `uint8` · `imshow` · thresholding · `flatten` / histogram · `convolve2d`

## Colab tips

- Write your answer in the empty code cell below each task; run with **Shift+Enter**.
- Files you save appear in the **Files** panel on the left.
- **File ▸ Save a copy in GitHub** is optional for the tutorial (PS10 is the submission).

No commit is required for the tutorial itself (PS10 is the submission).
