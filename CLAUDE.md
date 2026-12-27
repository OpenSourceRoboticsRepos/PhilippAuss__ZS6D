# ZS6D

Zero-shot 6D object pose estimation (ICRA 2024). A frozen, self-supervised DINO ViT-S/8 matches a segmented object crop
against rendered templates; patch correspondences give 2D-3D pairs for PnP + RANSAC. No training. Segmentation masks are an input.

## Layout
- `prepare_templates_and_gt.py`: from rendered templates (`<folder>/obj_<id>/NNNNNN.png`, `mask_NNNNNN.png`) and `obj_poses.npy` (t in mm)
  to crops, global descriptors (`.npy`, 1.4 GB per LM-O object), object-coordinate maps (`_uv.npy`) and a template json.
- `evaluate_zs6d_bop.py`: BOP evaluation with masks from `gts/test_gts/*.json`; writes `./results/*.csv` (relative to the cwd).
- `src/pose_extractor.py`: DINO features, best-buddy correspondences, k-means (`external/kmeans_pytorch`, submodule).
- `pose_utils/utils.py`: template matching, PnP. `rendering/`: vispy/pyglet renderer (needs an X display).
- `zs6d.py`, `zs6d_ros_wrapper.py`, `Dockerfile`: single-image class and ROS Noetic wrapper (not used by the evaluation).

## Replication in Docker (files under `docker/`)
- `docker build -f docker/Dockerfile.demo -t osrr/philippauss__zs6d:demo .` and
  `docker build -f docker/Dockerfile.render -t osrr/philippauss__zs6d:render docker`
- `bash docker/run_lmo.sh <work dir>`: download LM-O, render templates (BlenderProc), prepare, evaluate with the shipped and
  with the ground-truth masks, score with bop_toolkit. Steps can be given one by one and resumed.
- `docker run --rm osrr/philippauss__zs6d:demo`: quick installation check (CPU).

## Notes
- The upstream evaluation loads the descriptors of all objects: about 11 GB of RAM for LM-O. `lmo_inputs.py` splits it per object.
- Shipped LM-O test keys hold only the image number, so upstream would write it as scene_id; `lmo_inputs.py` uses `000002_<image>`.
- With `num_matched_templates` > 1 the evaluation picks the hypothesis closest to the ground-truth rotation: keep 1 (paper setting).
