[README_Week6_Malaria_Detection.md](https://github.com/user-attachments/files/35599043/README_Week6_Malaria_Detection.md)
# Week 6: Malaria Cell Image Classification with ResNet18

## Project Overview

This project applies a deep-learning computer-vision pipeline to classify blood-cell images into two categories:

- **Parasitized** — images labelled as containing malaria parasites.
- **Uninfected** — images labelled as uninfected.

The project follows the Week 6 Lab 6 workflow: dataset audit, leakage checks, patient-grouped splitting, imbalance handling, model training, test evaluation, threshold selection, Grad-CAM inspection, and responsible-use documentation.

> **Important:** This is an educational machine-learning project. It is not a medical diagnostic device and must not be used as a substitute for examination by a qualified healthcare or laboratory professional.

## Who Benefits and Why It Matters

Researchers, students, and laboratory teams may be interested in computer-vision tools that support the review of microscopy images. Incorrect predictions can have consequences: a false negative could miss an image that needs further review, while a false positive could lead to unnecessary concern or follow-up. Human review remains essential.

## Dataset

- **Dataset:** Cell Images for Detecting Malaria (Kaggle dataset configured in the notebook).
- **Task:** Binary image classification.
- **Classes:** `Parasitized` and `Uninfected`.
- **Images indexed in the training source:** 27,558.
- **Class counts:** 13,779 Parasitized and 13,779 Uninfected.
- **Image format:** RGB colour images.
- **Observed image dimensions in the sample:** 61 × 82 to 229 × 187 pixels; median 130 × 133 pixels.
- **Model input size:** 224 × 224 pixels.
- **Labels:** Used as supplied by the dataset. The notebook does not independently establish who assigned or clinically verified the labels.
- **Dataset licence and provenance:** Check the original Kaggle dataset page before redistribution or reuse; the notebook output does not establish licence terms.

## Data Audit and Leakage Checks

### Class balance

The training data contains 13,779 images in each class.

- Imbalance ratio: **1.0**
- Average images per patient group in the indexed training data: **137.79**
- Patient groups identified: **200**

### Duplicate checks

- Exact duplicate files detected by MD5: **0**
- Validation images with a training near-duplicate candidate below the 0.10 fingerprint threshold: **249 / 5,105**
- Test images with a training near-duplicate candidate below the 0.10 fingerprint threshold: **234 / 3,335**
- Candidates below the stricter 0.05 threshold: **0** in validation and test.

The near-duplicate counts are candidate matches, not confirmed duplicates. Flagged pairs should be visually inspected before deciding whether any image should be removed.

### Patient-grouped split

The data was split by patient group to reduce leakage between training and evaluation sets.

| Split | Images | Patient groups |
|---|---:|---:|
| Training | 19,118 | 139 |
| Validation | 5,105 | 33 |
| Test | 3,335 | 28 |

Shared patient groups were **0** for train–validation, train–test, and validation–test.

A random image-level split could place images from the same patient in multiple splits. Patient-specific or slide-specific patterns could then make evaluation performance appear more optimistic than performance on unseen patients.

## Preprocessing and Imbalance Handling

- Images are loaded as RGB colour images.
- Training images are resized/cropped to 224 × 224.
- Training augmentation includes random resized crop, small rotations, horizontal and vertical flips, and mild brightness/contrast variation.
- Validation and test images are resized and normalized without random augmentation.
- Weighted cross-entropy loss is used; balanced sampling is disabled.

Training split class counts and weights:

| Class | Training images | Weight |
|---|---:|---:|
| Parasitized | 9,586 | 0.997 |
| Uninfected | 9,532 | 1.003 |

Weights use the Lab 6 formula:

\[
w_c = \frac{N}{K \times n_c}
\]

where \(N=19,118\), \(K=2\), and \(n_c\) is the number of training images in class \(c\).

## Model and Training

- **Backbone:** ResNet18 with ImageNet-pretrained weights.
- **Classifier:** Replaced with a new two-class output head.
- **Training strategy:** Two phases.
  1. Train the classification head while the backbone is frozen.
  2. Fine-tune the final ResNet block and classification head.

| Training phase | Best validation macro-F1 |
|---|---:|
| Head training | 0.866 |
| Fine-tuning | 0.937 |

Fine-tuning improved the best validation macro-F1 by **0.071**. Recorded epoch duration was approximately **41–42 seconds**.

## Test Results

The held-out test set contains 3,335 images. The notebook reports:

- **Test accuracy:** 0.970
- **Test macro-F1:** 0.969
- **Test AUC at the validation-selected threshold workflow:** 0.994

Per-class results at the default argmax prediction:

| Class | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| Parasitized | 0.964 | 0.961 | 0.963 | 1,340 |
| Uninfected | 0.974 | 0.976 | 0.975 | 1,995 |

The weakest class by F1-score is **Parasitized**, with an F1-score of **0.963**.

Confusion matrix in class order `[Parasitized, Uninfected]`:

```text
[[1288,   52],
 [  48, 1947]]
```

## Threshold Selection and Screening Metrics

The positive class is `Parasitized`. A decision threshold of **0.154** was selected using validation data to target recall of at least 0.95.

At this threshold, the test-set results were:

- Sensitivity: **0.982**
- Specificity: **0.942**
- Positive predictive value (PPV): **0.919**
- Test AUC: **0.994**

The prevalence calculation shows why PPV depends on the population being screened:

| Assumed prevalence | PPV |
|---|---:|
| Test-set prevalence (approximately 0.402) | 0.919 |
| Hypothetical prevalence of 5% | 0.471 |
| Hypothetical prevalence of 1% | 0.146 |

Even when sensitivity and specificity remain unchanged, PPV can decrease substantially in a lower-prevalence population. These hypothetical calculations are not evidence of clinical performance in those populations.

## Grad-CAM and Shortcut Check

Grad-CAM heatmaps were generated for three correct and three incorrect test predictions.

The additional 300-image background analysis reported:

- Mean background-pixel share: **0.266**
- Mean background-attention share: **0.146**
- Parasitized: background pixels 0.272; background attention 0.122
- Uninfected: background pixels 0.262; background attention 0.164

On average, the share of attention assigned to background was lower than the background pixel share. This is encouraging but does not prove that the model is free from shortcut learning.

**Current verdict:** A shortcut is **not confirmed**, but further inspection is required. Review each of the six Grad-CAM heatmaps and perform a controlled background-masking or cropping experiment. Compare predictions and performance before and after masking to test whether the model depends on background context.

## Limitations

1. Evaluation uses one dataset; external validation has not been established.
2. Performance has not been validated across independent hospitals, microscopes, staining protocols, geographic populations, or prospective clinical workflows.
3. The dataset labels were used as supplied and were not independently clinically verified in this project.
4. Near-duplicate candidates require visual inspection; the candidate counts should not be reported as confirmed duplicates.
5. Grad-CAM visual review and background-masking experiments are still needed before making a stronger shortcut conclusion.
6. High test metrics on this dataset do not establish real-world diagnostic accuracy.

## Responsible AI and Human Oversight

**Who could be harmed and how?** A patient could be harmed if a false negative delays further examination, or if a false positive leads to unnecessary concern or follow-up. Performance differences across settings or populations could also create unequal outcomes.

**Where has the model not been validated?** It has not been validated on independent hospitals, different microscopy equipment or staining procedures, other geographic populations, or prospective clinical data.

**What is the human role?** A qualified laboratory professional must inspect the image, consider the wider clinical context, and make the final decision. The model can only be considered an experimental support tool.

**What evidence would change the conclusions?** Independent external testing, expert review of labels, subgroup performance analysis, inspection of all Grad-CAM heatmaps, and controlled background-masking/cropping experiments would provide stronger evidence.

## Saved Model

The notebook saves the trained model checkpoint as:

```text
week6_model.pt
```

Saved metadata includes:

- Classes: `['Parasitized', 'Uninfected']`
- Backbone: `resnet18`
- Image size: `224`
- Grayscale: `False`

The notebook reports a checkpoint size of approximately **44.8 MB**.

## Reproducibility

Run the notebook in an environment with the required dataset mounted and the required Python packages installed. The notebook uses PyTorch, torchvision, NumPy, pandas, Matplotlib, Pillow, and scikit-learn. For GPU training, enable a compatible GPU runtime.

The random seeds are set in the notebook, but results may still vary with hardware, library versions, and runtime configuration.

## LinkedIn Post Draft

Week 6 of Applied AI: I built a computer-vision pipeline for malaria cell-image classification using ResNet18.

Using a patient-grouped split, the model achieved a test macro-F1 of **0.969** on the Cell Images for Detecting Malaria dataset. Fine-tuning improved validation macro-F1 from **0.866** to **0.937**.

One important finding: test PPV was **0.919** at the dataset's test prevalence, but it fell to **0.471** at a hypothetical 5% prevalence. This shows why evaluation context and prevalence matter—not accuracy alone.

I also generated Grad-CAM heatmaps and investigated whether the model was focusing on image background. Further visual review, shortcut testing, and external validation are still needed.

#ComputerVision #DeepLearning #MalariaDetection #AppliedAI #LearningInPublic
