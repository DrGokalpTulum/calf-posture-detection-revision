# Supplementary calf-posture detection experiments

Materials for three supplementary YOLO11 Large experiments undertaken for a PLOS ONE revision. These experiments are distinct from the original manuscript model and mobile application.

| Experiment | Test images | mAP@50 | mAP@50–95 |
| --- | ---: | ---: | ---: |
| New random image split | 172 | 93.39% | 80.61% |
| February–March training; May 7–9 test | 795 | 71.85% | 50.99% |
| Training includes May 7–8; May 9 test | 167 | 72.23% | 54.53% |

Use `calf_revision_materials.zip` for the current code, 1,709 annotation files, three split manifests, local evaluation records, and pretrained-checkpoint hashes. `portable_training_addon.zip` contains a training runner and recorded settings. The file with `draft` in its name is superseded. Images and three trained model checkpoints are preserved in the associated Zenodo record: https://doi.org/10.5281/zenodo.25556868.

The three test evaluations were repeated on the original computer and matched the saved results; training has not been reproduced independently on another computer. The analyses are retrospective and from one farm. Some animals appear in more than one period; test images and prior results were examined during the study. The random split matches the manuscript image counts but the original split membership is unavailable. See the materials archive for class-level results and exact evaluation definitions.

The image and annotation data are licensed under CC BY 4.0; the new YOLO-related code and trained weights are licensed under AGPL-3.0. See the individual archives for license and attribution details.
