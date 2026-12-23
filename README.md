# Supplementary calf-posture detection experiments

**Private working draft.** This repository contains materials for three supplementary YOLO11 Large experiments performed for a PLOS ONE revision. These experiments are distinct from the original manuscript model and mobile application.

| Experiment | Test images | mAP@50 | mAP@50–95 |
|---|---:|---:|---:|
| New random image split | 172 | 93.39% | 80.61% |
| February–March training; May 7–9 test | 795 | 71.85% | 50.99% |
| Training includes May 7–8; May 9 test | 167 | 72.23% | 54.53% |

`calf_revision_materials_draft.zip` contains the current 1,709 annotation files, three image-level manifests, selected code, training and local test summaries, and model checkpoint hashes. The underlying images and three checkpoint files are being prepared as separate release assets. This draft has not yet been independently reproduced end to end and has no DOI.

The analyses are retrospective and from one farm. Some animals appear in more than one period; test images and prior results were examined during the study. The random split matches the manuscript image counts but the original split membership is unavailable. See the archive for class-level results and evaluation details.

Rights and licenses for the data, code, pretrained components and weights are to be confirmed before public release.
