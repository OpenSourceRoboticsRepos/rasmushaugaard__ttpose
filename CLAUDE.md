# CLAUDE.md

## What this is
ttpose (ICRA 2024): fixture pose from a few touched surface points, without correspondences. A branch and bound over a
hierarchical SE(3) grid (HealPix rotations x octree positions) discards every cell that cannot explain the points; what
remains is meant to be guaranteed to contain the true pose. CPU only (Open3D/Embree distances).

## Architecture
- `src/ttpose/run.py`: command line; simulates points or reads `--samples`; writes bounds, expected pose, 95/99 % regions.
- `src/ttpose/ttpose.py`: grid refinement, pose likelihoods, confidence regions. `pose_grid.py`, `rotation_grid.py`,
  `translation_grid.py`: grids and cell radii. `sphere_intersection.py`: first position bound (SOCP).
- `src/ttpose/robot.py`, `sample_pts.py`, `calib/`: UR robot interface and tip calibration (not used offline).
- `experiments/`: scripts and real touch data of the paper.
- Poses refer to the mesh after centring on its smallest enclosing sphere, not to the CAD origin.

## Docker (replication)
- `docker build -t osrr/rasmushaugaard__ttpose:demo .`; usage in the header of `Dockerfile`.
- `docker/run_demo.sh`: authors' two experiment scripts, then `docker/evaluate.py` (comparison with the paper).
  Needs more than 6 GB of RAM (completed with a limit of 18 GB; 1e7 pose bins) and about 1 hour on 2 CPUs.
- `docker/run_demo.sh containment extra|paper`: `docker/containment.py`, is the true pose in the returned set?
- `ur_rtde` is not installed.
