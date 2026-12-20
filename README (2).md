# Expedition Vision 🏺

**Ten classical computer-vision projects, one story.** An archaeological expedition to Giza
runs into a vision problem at every step: a crumpled treasure map, a chest of coins, an
entrance exam, a camel car park, a dark tomb. Each project in this repo solves one of them,
and each one comes from the *CSE381 Capstone & Portfolio Project Catalog* (MSA University,
Fall 2026).

> Author: **Sandy Essam** (ID 235209), CSE Department, MSA University
> Course: CSE381 / CSE5636 Computer Vision. Instructor Prof. Ghada Abdelhady, TA Eng. Youmna Ahmed

## What makes this repo different

1. **The key math is written by hand.** Homography (DLT with Hartley normalisation),
   RANSAC, Hough line voting, Hough circle voting, Zhang's calibration, HDR radiance merging,
   pose from a homography, and both tone mappers are plain NumPy in this repo. OpenCV does the
   I/O, the warping and the drawing. It also serves as a **cross-check**: every script prints
   how far my result is from OpenCV's (`[check] ...`).
2. **Every script saves a pipeline strip**, one image showing each stage in order. The strips
   below are produced by the code exactly as it is in this repo.
3. **The scripts check the baked-in labels instead of trusting them.** The input images are
   mock-ups with result labels already drawn on them ("Total: 247 EGP", "Free Bays: 2/3").
   Each script removes those labels first and then computes its own answer. Where the label
   and the computed answer disagree, the README says so.

## The ten projects

| # | Script | Catalog project | Tier | Headline result |
|---|---|---|---|---|
| 01 | `p01_papyrus_scanner.py` | #1 Document & ID Scanner | 1 | Torch-lit papyrus → flat black-and-white scan |
| 02 | `p02_desert_panorama.py` | #3 Panorama Stitcher | 1 | 4 shuffled shots, order found automatically, feather-blended |
| 03 | `p03_treasure_coin_counter.py` | #4 Egyptian Coin Counter | 1 | 5 × 1 EGP + 4 × 50 pt = **7.00 EGP visible** (the banner claimed 247) |
| 04 | `p04_exam_grader.py` | #5 Bubble-Sheet Grader | 1 | The bubble grid is its own fiducial; Q3 double mark → **manual review** |
| 05 | `p05_court_tactics.py` | #6 Court → Top-Down View | 1 | My Hough → court corners → 40 × 20 m tactics board with players |
| 06 | `p06_camel_parking.py` | #7 Smart Parking Occupancy | 2 | **0/3 free** (the overlay claimed 2/3); 98% accuracy over a simulated day |
| 07 | `p07_calibrated_fruit_sizer.py` | #8 Photogrammetric Produce Sizer | 2 | My Zhang calibration: focal-length error ≈1% vs. ground truth; dates sized in mm |
| 08 | `p08_badge_rectifier.py` | #9 ID / Tag Rectifier | 2 | Under a hard-shadow stress test, OCR goes from 46% to 87% with illumination flattening |
| 09 | `p09_tomb_hdr.py` | #10 HDR Fusion | 2 | 5-frame bracket → ~14.6 stops; a bat ghost is removed |
| 10 | `p10_ar_sarcophagus.py` | #12 AR Exhibit Guide | 2 | Custom marker plus a real ArUco, both cross-checked; 3-D info card |

---

### P01 · Papyrus Map Scanner
![P01](outputs/p01_strip.png)
Blue viewfinder brackets are removed with an HSV mask and inpainting. The papyrus is found with
Otsu on a combined "brightness + warmth" channel (L + 1.5·b\*), then the largest contour is
reduced to 4 corners with approxPolyDP (a brute-force max-area quad is the fallback). My DLT
warps it flat, and an adaptive threshold plus connected-component filtering removes the creases.

### P02 · Desert Skyline Panorama
![P02](outputs/p02_strip.png)
The dashed frames in the mock-up are erased: a white top-hat finds thin bright lines, and
closing followed by a 41-px line opening keeps only long straight runs. The scene is then
"re-shot" as 4 hand-held frames and **shuffled**. The stitcher uses SIFT, my ratio test and my
RANSAC. To recover the order, every pair's horizontal offset goes into a weighted
least-squares solve, which gives each shot a 1-D position (recovered order `[0,1,2,3]`).
Homographies are chained into the middle frame and blended with distance-transform feathering
plus gain compensation.

### P03 · Treasure Chest Coin Counter
![P03](outputs/p03_strip.png)
1 EGP coins are found by their bimetallic signature: a silver ring with a brass centre. Their
median size is the in-frame 25 mm reference. Plain brass coins are found by **my own
gradient-directed Hough circle voting** (accumulator over radius × y × x, normalised by
circumference). *Limitation:* in a heap of overlapping coins, one partly covered bimetallic
coin is counted as 50 pt and one is missed. A flat spread of coins would count perfectly.

### P04 · Expedition Entrance Exam Grader
![P04](outputs/p04_strip.png)
The sheet has no corner markers, so the 15 bubble centres serve as fiducials and are matched
to an ideal 5 × 3 grid with a 15-point least-squares DLT (RMS 1.45 px). An affine lattice
check catches a coffee stain that took bubble 5B's slot and moves it back to the predicted
position. Red crossed bubbles are detected separately, so **Q3 is flagged for review instead
of being graded silently**. Score 1/5 against key `ABBCA` (change it with `--key`).

### P05 · Base-Camp Court → Tactics Board
![P05](outputs/p05_strip.png)
White court lines inside the blue surface go into **my (ρ, θ) Hough accumulator**. Peaks are
split into two orientation families on the doubled angle, and the outermost line on each side
gives 4 corners. These map to the FIFA futsal template (40 × 20 m). Red and blue player tokens
are segmented, their base points projected, and each position printed in metres.

### P06 · Giza Camel Parking Monitor
![P06](outputs/p06_strip.png)
The overlay's faint green and red boxes are removed using colour differences (sand always has
R ≫ G; the strokes don't) combined with a long-run filter, so the red camel saddles survive.
Occupancy is scored per bay from the non-sand fraction (a robust Lab median/MAD model with
lightness down-weighted to handle the sun) plus edge density. **Every bay holds a camel, so
the honest answer is 0/3 free.** Stretch goal: each camel is replaced with Poisson-cloned
sand to make empty-bay plates, then 48 half-hour frames are composited from a scripted
schedule with a moving sun and noise, classified, smoothed, and charted (`outputs/p06_day_chart.png`).

### P07 · Calibrated Date & Fig Sizer
![P07](outputs/p07_strip.png)
**Part A:** the stone-tablet checkerboard (5 × 6 inner corners) is flattened into a texture and
re-photographed by a virtual camera with **known** intrinsics until 12 usable views exist. A
ground-truth audit rejects views where the detector locked on one square off. **My Zhang
closed-form solution** and `cv2.calibrateCamera` are both compared with the true K: focal
error ≈1% for both. The result is saved to `outputs/camera.json` and used by P10.
**Part B:** a museum ticket of known size (default 60 × 40 mm, set with `--ticket`) defines a
metric plane. Otsu on Lab a\* seeds **GrabCut**, distance-transform peaks split touching
fruit, and each silhouette is warped onto the plane, where minAreaRect gives length × width
in mm. Dates are also graded Tamr / Rutab / Khalal by darkness.
*Limitation:* the two overlapping dates at the top are still measured as one.

### P08 · Expedition Pass Rectifier
![P08](outputs/p08_strip.png)
GrabCut from a loose centre box → convex hull → 4 corners → DLT rectification. Then an
ISP-style correction: partial gray-world white balance, illumination flattening (L divided by
a heavy blur of itself), and CLAHE. A Tesseract **ablation** prints OCR word accuracy after
every stage. Honest finding: on this photo, rectification does most of the work, and CLAHE
looks better to the eye but *hurts* Tesseract. Flattening earns its place in the **hard-shadow
stress test (46% → 87%)**.

### P09 · Tomb Doorway HDR
![P09](outputs/p09_strip.png)
The single photo is first turned into a real HDR scene: gamma is undone, the sunlit doorway
is made about 10× brighter and the tomb about 3× darker. A virtual camera then shoots a
−5 … +3 EV bracket with clipping, quantisation and noise, and a bat flies through the +1 EV
frame. The merge uses weights of hat(z) · t; ghost removal compares each frame with a
per-pixel median of the well-exposed frames. Two hand-written tone mappers follow (Reinhard
global, Durand-style bilateral base/detail), with OpenCV's Mertens fusion as a visual
cross-check. The radiance map is saved as `outputs/p09_radiance.hdr`.

### P10 · AR Sarcophagus Guide
![P10](outputs/p10_strip.png)
**Path A, the custom marker in the photo:** white paper card → filled holes → dark marker
square → DLT rectification → 6 × 6 bit grid read → Hamming lookup over 4 rotations in an
exhibit table. **Path B, a real ArUco:** a genuine `DICT_4X4_50` id 7 is printed onto the
same spot and detected by `cv2.aruco`. Its corners land within 2 px of path A's.
The pose uses P07's calibration. My homography decomposition is printed next to
`cv2.solvePnP`, and a 3-D info card is projected 40 mm above the marker.
*Note:* the mock-up's marker isn't a perfect square in perspective, so the two pose methods
disagree by about 25°. A real printed marker removes this.

---

## Notebooks

`notebooks/` has one executed `.ipynb` per project:

- `01 PapyrusScan Map Document Scanner.ipynb`
- `02 DuneStitch Desert Panorama Stitcher.ipynb`
- `03 CoinChest Egyptian Coin Counter.ipynb`
- `04 ScrollGrade Bubble Sheet Exam Grader.ipynb`
- `05 CampCourt Top Down Tactical View.ipynb`
- `06 CamelPark Smart Parking Occupancy.ipynb`
- `07 OasisSizer Calibrated Fruit Sizer.ipynb`
- `08 PassClear ID Badge Rectifier.ipynb`
- `09 TombLight HDR Fusion Desert Light.ipynb`
- `10 RelicLens AR Museum Guide.ipynb`

Each one is **self-contained and Colab-ready**: it writes `ev_common.py` and its own input
image(s), explains the project (description, pipeline, results, limitations), runs the code
one step per cell, and ends with a results gallery. Open one in Colab and choose *Run all*.
The full write-up is in [`PROJECT_DESCRIPTION.md`](PROJECT_DESCRIPTION.md).

## Run it

```bash
pip install -r requirements.txt          # tesseract binary is optional (P08 OCR stretch goal)
python run_all.py                        # all ten, in order (P07 must run before P10)
python p04_exam_grader.py --key BBACA    # any single project
python p08_badge_rectifier.py --input my_badge.jpg
```

Every script accepts `--input` (P02: `--shots`, P07: `--calib/--fruit`, P09: `--bracket/--times`),
so you can run it on your own photos. Outputs go to `outputs/`.

## Repo layout

```
notebooks/          10 executed, self-contained Colab notebooks (one per project)
PROJECT_DESCRIPTION.md   full project description (problem, method, outcome per project)
tools/              make_notebooks.py - rebuilds the notebooks from the scripts
ev_common.py        hand-written geometry core (DLT, RANSAC, corner ordering) + pipeline strips
p01 … p10_*.py      one standalone script per project
images/             the 11 expedition images used as inputs
outputs/            strips, results, camera.json, radiance.hdr (regenerated by run_all.py)
```

## Honesty notes

* The inputs are illustrated mock-ups, not phone photos. Where a project needs more than one
  frame (panorama, calibration, HDR, a day of parking), the extra frames are **generated from
  the given image** with known geometry or exposure. That is why P02, P07 and P09 can report
  errors against ground truth. Results on real photos will be noisier.
* Several thresholds are tuned for these images, and each one is a named constant or a CLI
  flag in its script.
