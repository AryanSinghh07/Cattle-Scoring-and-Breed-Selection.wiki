# How scoring works

```mermaid
flowchart LR
  A[Side photo<br/>+ optional top/back<br/>+ printed marker] --> B[Find the animal<br/>Mask R-CNN]
  B --> C[Body points]
  C --> D[Farmer checks /<br/>drags points]
  D --> E[Measurements<br/>cm from ArUco marker]
  E --> F[BCS 1–5 beta]
  A --> G[Breed model<br/>ConvNeXt-Tiny, 16 breeds]
  F --> H[(Saved result)]
  G --> H
  H --> I[Reviewer confirms<br/>or corrects]
```

## 1. Finding the animal and its points
**Mask R-CNN** (torchvision) finds the cow or buffalo and its outline. From the outline, 8 points are placed on the side view: nose, back, belly, tail, knee, hoof and two corners of the rib box. Points the code is less sure about are shown in orange for the farmer to check.

## 2. Marker and measurements
A printed **ArUco** marker (DICT_4X4_50, 20 cm) turns pixels into centimetres. It must be flat, fully visible and about as far from the camera as the animal. Without a marker the score still works, because its signals are ratios, but the cm values stay empty.

| Measurement | From |
|---|---|
| Body length | nose → tail (side) |
| Body depth | back → belly (side) |
| Leg length | knee → hoof (side), rough |
| Rump width / hip width | top view / back view |
| Rib visibility | edge density in the rib box, 0–1 |

## 3. Body condition score (BCS v2, beta)
The score uses the dairy standard of **1–5 in 0.25 steps**. It also gives a farmer score rounded to 0.5, a label and a confidence (at most 0.9).

| Signal | Thin anchor | Fat anchor | Weight |
|---|---|---|---|
| Depth ratio (depth ÷ length) | 0.28 | 0.48 | 0.50 |
| Rib visibility | 0.12 | 0.02 | 0.25 |
| Rump ÷ hip width | 0.85 | 1.05 | 0.25 |

The anchors come from measured photos of Indian breeds. The old v1 analyzer used 0.22/0.30 for the depth ratio, so it rated almost every animal as fat. That bug and 7 others were fixed in v2.

**Why "beta":** without expert-scored animals the score can't be validated yet. Reviewer-confirmed scores collected in the app are meant to recalibrate the anchors.

## 4. Breed model
The breed model is **ConvNeXt-Tiny**, trained on Kaggle with 3,383 cleaned photos of **16 breeds** (8 cattle, 8 buffalo) and exported to ONNX ([Hugging Face](https://huggingface.co/thearyansingh/cattle-breed-classifier)).

| On 508 held-out test photos | Result |
|---|---|
| Exact breed | **72.0%** |
| Right breed in top 3 | **90.4%** |
| Cattle / buffalo breeds | 82.9% / 61.5% |
| Cow vs buffalo | 97.6% |

The app says **"unsure"** when its confidence is below 0.45. With that threshold it answers for 79% of photos, and its answer is right 81.5% of the time.

## 5. Human review
Reviewers see saved results (only with the owner's consent) and confirm or correct the score and breed. Their corrections become training labels for a better model.

More detail: [ml/README.md](https://github.com/AryanSinghh07/Cattle-Scoring-and-Breed-Selection/blob/main/ml/README.md) · [ml/DATASETS.md](https://github.com/AryanSinghh07/Cattle-Scoring-and-Breed-Selection/blob/main/ml/DATASETS.md) · [api/README.md](https://github.com/AryanSinghh07/Cattle-Scoring-and-Breed-Selection/blob/main/api/README.md)
