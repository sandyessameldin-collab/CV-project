# Expedition Vision: Project Description

**Student:** Sandy Essam · ID 235209 · CSE Department, MSA University
**Course:** CSE381 / CSE5636 Advanced AI (Computer Vision), Fall 2026
**Instructor:** Prof. Ghada Abdelhady · **TA:** Eng. Youmna Ahmed
**Source brief:** CSE381 Capstone & Portfolio Project Catalog (Tier 1 and Tier 2 projects)

---

## 1. Overview

Expedition Vision is a portfolio of ten classical computer-vision systems tied together by one
story: an archaeological expedition at Giza that runs into a vision problem at every stage of
its work. Each system implements one project brief from the course catalog, from document
rectification and coin counting (Tier 1) up to camera calibration, HDR imaging and marker-based
AR (Tier 2).

The portfolio is built around three principles:

* **Understanding over library calls.** The core algorithms are implemented by hand in NumPy:
  DLT homography with Hartley normalisation, RANSAC, Hough line and circle voting, Zhang's
  calibration, weighted HDR radiance merging, pose from a homography, and the tone-mapping
  operators. OpenCV is used for I/O, warping and drawing, and as an **independent cross-check**:
  every run prints the difference between my result and OpenCV's.
* **Explainability.** Each system saves a *pipeline strip* showing every intermediate stage, so a
  reviewer can audit the method step by step. This is the "explainable, auditable"
  quality the catalog asks for in classical CV.
* **Honest evaluation.** The input images are illustrated mock-ups that already carry result
  labels. Each pipeline removes those labels and computes its own answer. Where the label is
  wrong (the coin total, the parking count), the system reports the correct value. Wherever the
  data allows a ground truth (calibration, panorama order, the simulated parking day), the error
  against it is measured.

## 2. Deliverables

| Deliverable | Location |
|---|---|
| 10 runnable scripts (one per project) | `p01_*.py` … `p10_*.py` |
| 10 executed notebooks (Colab-ready, self-contained) | `notebooks/` |
| Shared hand-written geometry core | `ev_common.py` |
| Input images | `images/` |
| Results, pipeline strips, `camera.json`, `radiance.hdr` | `outputs/` |
| Overview and gallery | `README.md` |

## 3. Project-by-project description

### P01: Papyrus Map Scanner (Catalog #1, Tier 1)
**Problem:** a hand-held photo of a crumpled map, taken by torchlight at an angle, must become
a flat, clean scan.
**Method:** viewfinder overlay removed (HSV mask + inpainting) → page mask by Otsu on an
"L + warmth" channel → largest contour → 4 corners (approxPolyDP, with a brute-force max-area
quad as fallback) → hand-written DLT homography → perspective warp → adaptive threshold and
speck removal with connected components.
**Outcome:** corners found without any user clicks (the catalog's stretch goal), plus a
black-and-white scan and a sepia archive copy.

### P02: Desert Skyline Panorama (Catalog #3, Tier 1)
**Problem:** stitch overlapping shots of the Giza skyline, given in any order, into one wide view.
**Method:** frames erased from the mock-up → 4 overlapping hand-held shots generated and
shuffled → SIFT → hand-written ratio test → my RANSAC homography per pair → **automatic
ordering**: pairwise offsets solved jointly by weighted least squares → homographies chained
into the middle frame → feather blending and gain compensation.
**Outcome:** the N-image stitching stretch goal, with the order recovered correctly.

### P03: Treasure Chest Coin Counter (Catalog #4, Tier 1)
**Problem:** count and value the Egyptian coins in a single photo.
**Method:** bimetallic 1 EGP coins detected by colour structure (silver ring + brass centre)
and used as the in-frame 25 mm size reference → plain brass coins found with a hand-written,
gradient-directed Hough circle transform → classification by colour and size → total.
**Outcome:** 7.00 EGP of visible coins, against the mock-up's claimed 247 EGP. The catalog's
colour stretch goal is used to tell denominations apart.

### P04: Expedition Entrance Exam Grader (Catalog #5, Tier 1)
**Problem:** grade a photographed multiple-choice sheet without silently mis-grading
ambiguous answers.
**Method:** bubbles found by adaptive threshold and circularity → sheet tilt estimated from
neighbour vectors → the bubble grid itself serves as the fiducial (15-point DLT) → an affine
lattice check repairs a slot taken by a stain → fill ratio and red-ink detection per bubble →
comparison with the answer key.
**Outcome:** double or crossed marks are flagged for manual review (the catalog's stretch goal).
Score 1/5 with Q3 sent to review.

### P05: Base-Camp Court → Tactics Board (Catalog #6, Tier 1)
**Problem:** turn an oblique drone photo of a futsal court into a top-down tactics diagram.
**Method:** white-line segmentation inside the court surface → hand-written (ρ, θ) Hough
transform → two orientation families → outermost lines → corners → FIFA 40 × 20 m template
homography → warp.
**Outcome:** a top-down view and a redrawn tactics board. Player tokens are detected and
projected automatically, which goes beyond the stretch goal's manual clicking.

### P06: Giza Camel Parking Monitor (Catalog #7, Tier 2)
**Problem:** from one fixed camera, report which marked bays are occupied.
**Method:** overlay removal → one-time bay ROI calibration → robust empty-sand colour model
(median/MAD in Lab, lighting-tolerant) → per-bay non-sand fraction + edge density → occupancy.
**Outcome:** 0/3 free, against the overlay's claimed 2/3. Stretch goal: a 48-frame simulated
day (empty-bay plates made by Poisson cloning, moving sun, noise) with temporal smoothing,
~98% per-bay accuracy, and an occupancy chart.

### P07: Calibrated Date & Fig Sizer (Catalog #8, Tier 2)
**Problem:** measure produce in real units after a one-time camera calibration.
**Method:** Part A detects the stone-tablet checkerboard and re-photographs it from 12 virtual
poses with **known** intrinsics. My Zhang closed-form solution and `cv2.calibrateCamera` are
both compared with the truth. Part B uses a reference ticket to define a metric plane: Otsu
seeds on Lab a\* → GrabCut → split of touching fruit → warp to the plane → length × width in mm.
**Outcome:** focal-length error ≈1%. Every fruit is sized, and dates get a Tamr / Rutab /
Khalal grade from their darkness (the colour-grading stretch goal).

### P08: Expedition Pass Rectifier (Catalog #9, Tier 2)
**Problem:** make an ID badge readable after it was photographed tilted under harsh sun and shadow.
**Method:** GrabCut silhouette → corners → homography rectification → ISP-style correction:
gray-world white balance, illumination flattening (retinex-style), CLAHE → Otsu binarisation
for OCR.
**Outcome:** a Tesseract ablation reports accuracy after every stage. Under a hard-shadow
stress test, flattening raises OCR accuracy from 46% to 87% (the OCR stretch goal).

### P09: Tomb Doorway HDR (Catalog #10, Tier 2)
**Problem:** recover both the dark tomb interior and the sunlit doorway in one image.
**Method:** scene radiance modelled from the photo → 5-exposure virtual bracket with clipping
and noise → linearisation → weighted merge (hat weights × exposure time) → median-consistency
ghost removal → Reinhard and Durand-style tone mapping (both hand-written), with OpenCV's
Mertens fusion as a check.
**Outcome:** about 14.6 stops of dynamic range, and a bat flying through one exposure is removed
(the ghost-removal stretch goal).

### P10: AR Sarcophagus Guide (Catalog #12, Tier 2)
**Problem:** show exhibit information anchored to a printed marker on an artefact.
**Method:** paper card → marker square → rectification → bit-grid fingerprint → exhibit lookup.
Separately, a real ArUco is printed onto the same spot and detected with `cv2.aruco` to
cross-check the corners. Pose comes from P07's calibration, both by my homography
decomposition and by `solvePnP`. A 3-D info card is projected 40 mm above the marker.
**Outcome:** a working marker-based AR overlay. The exhibit table supports multiple markers
(the stretch goal).

## 4. Course tools covered

Image filtering and edges (Canny, top-hat, morphology) · thresholding (Otsu, adaptive) ·
contours and shape approximation · Hough transforms (lines, circles) · feature matching (SIFT,
ratio test) · RANSAC · homographies and warping · camera calibration and pose (Zhang, PnP) ·
segmentation (GrabCut, distance transform) · colour spaces and white balance · ISP stages
(linearisation, tone mapping) · HDR · background/occupancy modelling · OCR integration.

## 5. Limitations and future work

* The inputs are illustrations. Multi-frame tasks use frames generated from them, so real
  phone photos will be noisier, and the next step is to re-run every script with `--input` on
  self-captured data.
* Heavily overlapping objects (the coin heap, two touching dates) are still hard for purely
  classical segmentation. A learned instance-segmentation step (Tier 3 tools) is the natural
  upgrade.
* The AR pose is only as good as the marker geometry; a real printed ArUco removes the
  discrepancy seen with the illustrated marker.
