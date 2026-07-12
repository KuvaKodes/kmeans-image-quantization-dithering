# K-Means Image Quantization & Dithering

From-scratch implementations of **K-means** and **K-means++** clustering applied to color image quantization, with **Floyd–Steinberg error-diffusion dithering**, naive threshold-based quantization baselines for comparison, and a bonus example applying the same K-means algorithm to unsupervised star classification.

Written for TJHSST's AI 1/2 course, Unit 7 (Unsupervised Learning). All clustering logic — distance calculation, centroid assignment, centroid re-averaging, K-means++ seeding, and error diffusion — is implemented by hand in pure Python (no `sklearn`, no `scipy`); [Pillow](https://python-pillow.org/) is used only for image I/O and pixel access, and `numpy`/the standard library handle the rest.

## Contents

| File | Description |
|---|---|
| `vector_quantization.py` | First-pass image color quantizer: pure K-means (random centroid initialization) on RGB pixel values. |
| `vector_quantization2.py` | Full version: K-means++ seeding, Floyd–Steinberg dithering, and three naive (non-clustering) threshold quantizers for comparison. This is the main script. |
| `star_classification.py` | K-means applied to `star_data.csv` — clusters stars by log-scaled temperature, luminosity, radius, and absolute magnitude to recover star types unsupervised. |
| `star_data.csv` | ~240-row stellar dataset (temperature, luminosity, radius, absolute magnitude, star type, color, spectral class) used by `star_classification.py`. |
| `harambe.jpg`, `puppy.jpg`, `rodgers.jpeg` | Sample input images used to exercise the quantization scripts. |
| `kmeansout.png`, `kmeansout_dithering.png` | Example K-means quantization outputs (see below). |
| `Naive_Eight_RED.png`, `Naive_Eight_Dithering_RED.png`, `Naive_Eight_Blue.png`, `Naive_Eight_Twenty_Seven.png`, `Naive_TwoSeven_RED.png`, `Naive_TwoSeven_Dither_RED.png` | Example outputs from the naive threshold quantizers, with and without dithering, for comparison against the K-means results. |

## The techniques

**Naive quantization** (`naive_quantization_eight`, `naive_quantization_twenty_seven` in both scripts) buckets each R/G/B channel independently by a fixed threshold — 2 buckets per channel (8 colors total) or 3 buckets per channel (27 colors total) — with no awareness of the image's actual color distribution. It's fast but produces harsh banding and often picks colors that don't appear anywhere near the source image.

**K-means quantization** (`k_means` in both scripts) instead clusters the image's actual pixel colors in 3D RGB space:
1. Every unique RGB value in the image is collected (with pixel counts, so identical colors aren't re-clustered redundantly).
2. `k` centroids are chosen as starting means.
3. Every pixel color is assigned to its nearest centroid by Euclidean distance in RGB space.
4. Each centroid is recomputed as the average color of its assigned pixels.
5. Steps 3–4 repeat until cluster assignments stop changing.
6. Every pixel in the image is recolored to its nearest final centroid, producing a `k`-color palette version of the image.

`vector_quantization.py` seeds the initial centroids with `random.sample` (plain K-means). `vector_quantization2.py` replaces this with **K-means++** (`k_plus`): the first centroid is picked at random, and each subsequent centroid is chosen from the point that is *farthest* from any already-chosen centroid. This spreads the initial means out across the color space and gives much more consistent, better-converged clusters than random seeding.

**Floyd–Steinberg dithering** (`dithering_kmeans` and the `_dither` naive variants in `vector_quantization2.py`) improves the visual result of quantization by diffusing each pixel's quantization error into its not-yet-processed neighbors, using the classic error-diffusion kernel:

```
        X   7/16
3/16  5/16  1/16
```

(`X` = current pixel, processed left-to-right, top-to-bottom.) Rather than hard-banding, this scatters the rounding error as dot-pattern noise, which the eye blends back into smoother gradients.

**Palette swatch strip**: `vector_quantization2.py` appends an 80px-tall strip to the bottom of every output image, divided into `k` equal segments — one per cluster color — so you can see the exact palette the algorithm learned alongside the quantized image itself.

## Sample outputs

Take a look at the included before/after images to see the techniques in action:
- `puppy.jpg` → `kmeansout.png` (K-means++ quantization with palette swatch strip)
- `harambe.jpg` → `kmeansout_dithering.png` (K-means++ quantization + Floyd–Steinberg dithering, with swatch strip)
- `harambe.jpg` → `Naive_Eight_RED.png` / `Naive_Eight_Dithering_RED.png` (naive 8-color quantization, without and with dithering)
- `harambe.jpg` → `Naive_TwoSeven_RED.png` / `Naive_TwoSeven_Dither_RED.png` (naive 27-color quantization, without and with dithering)

Comparing the naive outputs to the K-means ones shows the core payoff of clustering: the naive method wastes colors on buckets that may not be present anywhere in the image, while K-means always spends its color budget on colors that actually occur in the picture.

## Running it

Requires Python 3 with [Pillow](https://pypi.org/project/Pillow/):

```bash
pip install pillow
```

### K-means++ quantization with dithering (main script)

```bash
python3 vector_quantization2.py <image_path> <k>
# e.g.
python3 vector_quantization2.py puppy.jpg 8
```

This runs `dithering_kmeans`, which K-means++-seeds `k` clusters over the image's colors, quantizes every pixel, diffuses the rounding error via Floyd–Steinberg, appends the palette swatch strip, pops open the result, and saves it to `kmeansout.png` in the working directory.

The other functions in this file — `naive_quantization_eight`, `naive_quantization_eight_dither`, `naive_quantization_twenty_seven`, `naive_quantization_twenty_seven_dither`, and the non-dithered `k_means` — are defined but not wired to the CLI; uncomment the relevant call at the bottom of the file (below the `if __name__`-less script body) to run them directly, e.g.:

```python
naive_quantization_eight("harambe.jpg")
```

### Plain K-means quantization (random initialization, no dithering)

```bash
python3 vector_quantization.py <image_path> <k>
# e.g.
python3 vector_quantization.py rodgers.jpeg 8
```

Runs `k_means`, which uses `random.sample` for centroid initialization instead of K-means++. Saves to `kmeansout.png`. Useful for comparing against the K-means++-seeded version above — random seeding converges less reliably and can leave visibly worse clusters.

### K-means star classification (bonus)

```bash
python3 star_classification.py
```

Reads `star_data.csv` (must be in the working directory), log-scales temperature/luminosity/radius, and runs K-means (`k = 6`, hardcoded) over the 4D feature vectors (log-temperature, log-luminosity, log-radius, absolute magnitude) to cluster stars — then prints each cluster's true star types so you can see how well the unsupervised grouping recovers the actual classification. Centroid initialization is random, so cluster quality (and how cleanly the six real star types separate) varies run to run.

## Tech stack

- Python 3
- [Pillow (PIL)](https://python-pillow.org/) — image loading, pixel access, saving
- Standard library only otherwise (`math`, `random`, `ast`, `sys`) — all clustering math (distance, centroid averaging, K-means++ seeding, error diffusion) is hand-rolled, no ML libraries
