# 🖌️ Image Inpainting: Exemplar-Based Filling of Missing Image Regions (MATLAB)

**Image inpainting** reconstructs missing or damaged parts of an image so the result looks natural: removing objects, repairing scratches, filling holes. This repository contains a **MATLAB exemplar-based (patch-based) inpainting** framework that I studied and experimented with as a hobby project while exploring how machines "imagine" missing image content. That question leads directly to today's generative AI inpainting models.

<p align="center">
  <img src="target/eagle.png" width="32%" alt="Eagle image with missing regions"/>
  <img src="target/bungee1.png" width="32%" alt="Bungee image with person removed"/>
  <img src="target/battleship.png" width="32%" alt="Battleship image with missing regions"/>
</p>
<p align="center"><em>Test images: the white regions are the "void" (target area) that the algorithm must fill using information from the rest of the image.</em></p>

> **Credits:** the core MATLAB code was written by the original research authors (output images are tagged *"Cunningham and gang"*). It builds on the classic exemplar-based method of **Criminisi, Pérez and Toyama (2004)**. I use it to learn, run experiments and document the method. It is classical computer vision, not a neural network.

---

## 📌 Contents
1. [How exemplar-based inpainting works](#-how-exemplar-based-inpainting-works)
2. [What this implementation adds](#-what-this-implementation-adds)
3. [Code structure](#-code-structure)
4. [How to run](#-how-to-run)
5. [Key settings](#-key-settings)
6. [Test images](#-test-images)
7. [Exemplar-based vs. generative AI inpainting](#-exemplar-based-vs-generative-ai-inpainting)
8. [Next steps](#-next-steps)

---

## 🧠 How exemplar-based inpainting works

The algorithm fills the hole **from the outside in**, one patch at a time, copying the best-matching patch from the known part of the image.

```mermaid
flowchart TD
    A[Load image + mask of missing region] --> B[Find the fill front:<br/>contour between known and missing pixels]
    B --> C[Compute priority for every contour pixel<br/>P = Confidence × Data term]
    C --> D[Pick highest-priority pixel]
    D --> E[Build target patch around it]
    E --> F[Search the known image for the<br/>best-matching source patch<br/>SSD in Lab color space]
    F --> G[Copy source pixels into the missing part]
    G --> H[Update confidence and contour]
    H -->|contour not empty| C
    H -->|hole filled| I[Save result image]
```

**Priority = Confidence × Data term**
* **Confidence C(p):** how many reliable (known or already filled) pixels surround p. Pixels with more known neighbors are filled first.
* **Data term D(p):** how strongly an image edge (isophote) flows into the hole at p. Pixels where strong edges hit the boundary are filled first, so **lines and structures are continued** into the hole instead of being blurred over.

This ordering is what lets exemplar-based methods reconstruct both **texture** (water, grass) and **structure** (horizon lines, building edges).

## ✨ What this implementation adds
Compared with the basic Criminisi algorithm, this codebase experiments with:

| Feature | Idea |
|---|---|
| **Adaptive (dynamic) patch size** | The target patch grows from `patch_radius_min` to `patch_radius_max` until the dominant gradient direction changes, so it can be large in flat texture and small at edges |
| **Dominant gradient via histogram** | Gradient angles are binned (`numBins`, 0–180°) and weighted by magnitude to find the main structure direction |
| **Per-channel color gradients** | Gradients are computed separately for L, a and b channels (`doColorSeparate`) |
| **"Amoeba" patches** | Irregular, image-adaptive patch shapes that follow similar-colored regions instead of square boxes (`useAmoeba`, `useMultiAmoeba`) |
| **Lab color SSD matching** | Patch similarity measured as the sum of squared differences over L, a and b |
| **Modular strategy selection** | Priority, matching, patch creation and fill-in functions are chosen by name in the settings |

## 🗂️ Code structure
```
Image-Inpainting-MATLAB/
├── main.m                                   # Batch run: loops over patch sizes 4..10
├── testSettings.m                           # All parameters for an experiment
├── ImageInpainting_Main_Simplified_2017.m   # Main algorithm loop
├── ImageInpainting_Main_MultiAmoeba_2020.m  # Variant with multi-amoeba patches
├── initializeMe.m
├── Initialize/   # Defaults, function selection, image preparation (mask, Lab conversion)
├── Priority/     # Contour, normals, gradients, dominant angle, priority, next pixel
├── Patches/      # Square, adaptive and amoeba patch creation
├── Match/        # Best-match search (SSD in Lab color space)
├── Fill/         # Strategies for copying source pixels into the hole, blending
├── Update/       # Update confidence, contour and progress after each fill
├── target/       # Test images with white "void" regions
├── scripts/      # Bash scripts for batch runs on lab machines and result grids (ImageMagick)
└── Options.pdf   # Documentation of every selectable function and parameter
```

## ▶️ How to run
1. Install **MATLAB** with the **Image Processing Toolbox** (used for `rgb2lab`, `lab2rgb`, `imread` and gradients).
2. Clone the repository and open the folder in MATLAB:
   ```bash
   git clone https://github.com/githubanooprode/Image-Inpainting-MATLAB.git
   ```
3. Add all subfolders to the path:
   ```matlab
   addpath(genpath(pwd));
   ```
4. Choose the image and parameters in `testSettings.m`. For example:
   ```matlab
   settings.theImage = 'eagle';   % any file name in target/ without .png
   settings.resultsDir = 'results';
   settings.display_progress = true;
   ```
5. Run a single experiment:
   ```matlab
   settings = testSettings(4, 10);   % min and max target patch radius
   out = ImageInpainting_Main_Simplified_2017(settings);
   imshow(out)
   ```
   or run `main` to sweep several patch sizes. Results (PNG and log) are written to `settings.resultsDir`.

> Tip: to inpaint your own photo, paint the region you want removed **pure white (255, 255, 255)**, save it as PNG in `target/` and set `settings.theImage` to its name.

## ⚙️ Key settings
| Setting | Meaning | Example |
|---|---|---|
| `patch_radius_min` / `patch_radius_max` | Size range of the adaptive target patch | 4 / 10 |
| `source_patch_radius_min/max` | Size of the source search patch | 20 |
| `numBins` | Number of gradient-orientation histogram bins | 30 |
| `useAmoeba`, `useMultiAmoeba` | Use irregular amoeba patches | 0 / 1 |
| `amoeba_max_distance` | Color threshold for growing an amoeba | 15 |
| `FillIn` | Fill strategy, e.g. `FillIn_ShiftWholeImage` | |
| `voidBitThreshold` | Max share of void pixels allowed in a target patch | 0.5 |
| `display_progress`, `saveStepImages` | Show and save each iteration (great for learning) | true |

See [`Options.pdf`](Options.pdf) for the full list.

## 🖼️ Test images
`target/` contains about 40 benchmark images (eagle, cat, bungee jumper, battleship, mountains, colosseum, and more) with different kinds of holes: rectangles in texture, holes crossing strong edges, and object-shaped removals.

| Texture-heavy | Structure-heavy | Object removal |
|---|---|---|
| <img src="target/mountains3.png"/> | <img src="target/brick_house.png"/> | <img src="target/bungee1.png"/> |

## 🤖 Exemplar-based vs. generative AI inpainting
| | Exemplar-based (this repo) | Generative AI (e.g. diffusion models, LaMa) |
|---|---|---|
| Source of new pixels | Copied from the same image | Generated by a model trained on millions of images |
| Training needed | None | Large datasets and GPUs |
| Strengths | Exact textures, interpretable, runs on CPU | Can invent content that does not exist in the image (faces, objects) |
| Weaknesses | Cannot create new semantic content | Heavy compute, can hallucinate |

## 🛣️ Next steps
* Add before/after result images for each test image.
* Compare with OpenCV's built-in `cv2.inpaint` (Telea, Navier–Stokes) and a deep learning model (LaMa or Stable Diffusion inpainting) on the same masks.
* Port the core loop to Python/NumPy.

---

**Tools:** MATLAB · Image Processing Toolbox · Bash · ImageMagick

**Maintained by:** Anoop Rode · [Portfolio](https://anoop.base44.app) · [LinkedIn](https://www.linkedin.com/in/anooprode)
