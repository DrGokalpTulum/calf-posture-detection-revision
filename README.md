# Supplementary calf-posture detection experiments

**Private working draft.** Materials for three supplementary YOLO11 Large experiments performed for a PLOS ONE revision. These experiments are distinct from the original manuscript model and mobile application.

| Experiment | Test images | mAP@50 | mAP@50–95 |
|---|---:|---:|---:|
| New random image split | 172 | 93.39% | 80.61% |
| February–March training; May 7–9 test | 795 | 71.85% | 50.99% |
| Training includes May 7–8; May 9 test | 167 | 72.23% | 54.53% |

Use `calf_revision_materials.zip` for the current licensed code, 1,709 annotation files, three split manifests, and local results. The older file with `draft` in its name is superseded. Data images and the three model checkpoints are in the private draft release assets. The three test evaluations were repeated on the original computer and matched the saved results; training has not been reproduced independently on another computer.

The image and annotation data are licensed under CC BY 4.0; the new YOLO-related code and trained weights are licensed under AGPL-3.0. The Zenodo DOI 10.5281/zenodo.25556868 is reserved for an unpublished draft and is not yet active.

The analyses are retrospective and from one farm. Some animals appear in more than one period, and test images and prior results were examined during the study. The random split matches the manuscript image counts but the original split membership is unavailable. See the materials archive for the evaluation methods and class-level results.
