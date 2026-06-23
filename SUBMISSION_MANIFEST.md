# Submission Manifest

## Primary Deliverables

- `task_1_landmark/Report/Report.docx`
- `task_1_segmentation/Report/Report.docx`
- `task_1_landmark/Python Script/Trainer.ipynb`
- `task_1_landmark/Python Script/Tester.ipynb`
- `task_1_segmentation/Python Script/Trainer.ipynb`
- `task_1_segmentation/Python Script/Tester.ipynb`
- `data_preprocessing/Data_Preprocessing_and_Splits.ipynb`

The task-specific reports follow the required folder hierarchy. The combined
`Report/Report.docx` is supplied as a supplementary cross-task overview.

## Dataset Split

| Split | Task A | Task B |
|---|---:|---:|
| Train | 438 | 438 |
| Validation | 98 | 98 |
| Test | 86 | 86 |

The frozen CSV manifests are included under `data_preprocessing/manifests/`.
The challenge image and mask dataset is intentionally not duplicated.

## Promoted Checkpoints

| Task | File | Selected hypothesis |
|---|---|---|
| Task A | `task_1_landmark/Model Weights/hypothesis_final_landmark.pth` | H3 noise-aware geometry |
| Task B | `task_1_segmentation/Model Weights/hypothesis_final_full_saved_mode.pth` | H2 wider dual supervision |

All three controlled hypothesis checkpoints are retained for each task. Mini-overfit
checkpoints, training summaries, prediction CSVs, and per-case diagnostics are also
included as reproducibility evidence.

## Task A Checkpoint Integrity

| File | SHA-256 |
|---|---|
| `hypothesis_h1_heatmap.pth` | `5c29849d4d2efd497deb83a12c6912435639e1df099357f84d2f186b7511deb2` |
| `hypothesis_h2_offset_refinement.pth` | `0b70f788433e5f6a921b96582db10fdbd009d4922a0d653f0b2227d77b1a5f38` |
| `hypothesis_h3_noise_aware.pth` | `5652357fe6f07111bf44d542b82233a907ea9a41fdf2009f1a60b6cacc7aaa1e` |
| `hypothesis_final_landmark.pth` | `5652357fe6f07111bf44d542b82233a907ea9a41fdf2009f1a60b6cacc7aaa1e` |
| `mini_overfit_landmark.pth` | `e93ab1afad19b1e7769de3f6e7d6ddd0f72e1c35d125e8dcc28cd699150c8392` |

## Portability Contract

The directory containing `Abhishek_Rai_Research/` is treated as the workspace root.
Challenge data can be placed at either:

- `workspace/data/Task - Landmark/` and `workspace/data/Task - Segmentation/`; or
- `workspace/Abhishek_Rai_Research/data/Task - Landmark/` and
  `workspace/Abhishek_Rai_Research/data/Task - Segmentation/`.

No retained notebook contains a user-specific absolute path. Saved notebook outputs
are intentionally preserved and may display the original execution environment as
historical output text.

## Excluded Legacy Material

The following are intentionally outside the final package:

- `Trainer_updated.ipynb` and `Tester_updated.ipynb`
- legacy `landmark_config` checkpoints and cross-validation folds
- development probes, smoke checkpoints, generated notebook helpers, and caches
- superseded updated-pipeline experiment diagnostics

These artifacts were moved to `origin_medical_role_challenge_solution/non_submission_archive/`
and were not deleted.
