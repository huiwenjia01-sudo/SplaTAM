# SplaTAM Improvements

This repository is a fork of the official SplaTAM repository (CVPR 2024) with two methodological improvements for dense RGB-D SLAM.

## Improvements

### Improvement 1: Depth Uncertainty Weighting (详见报告 Section 5.2)
- **Problem**: Original SplaTAM is sensitive to depth sensor noise
- **Solution**: Add depth confidence weighting w = exp(-D_GT/3.0) to reduce impact of noisy far-distance measurements
- **Code location**: scripts/splatam.py in get_loss() function

### Improvement 2: Edge-Aware Depth Smoothness Loss (详见报告 Section 5.3)
- **Problem**: Tracking drift in texture-less regions
- **Solution**: Add edge-aware depth smoothness loss that regularizes depth only in texture-less regions
- **Code location**: scripts/splatam.py in get_loss() function

## Reproduction Commands

### Environment Setup

# Create conda environment
conda create -n splatam python=3.9
conda activate splatam

# Install dependencies
pip install torch==2.0.1+cu118 torchvision==0.15.2+cu118 --index-url https://download.pytorch.org/whl/cu118
pip install -r requirements.txt

# Build CUDA extensions
pip install submodules/diff-gaussian-rasterization/
pip install submodules/simple-knn/

### Baseline (Original) Command

python scripts/splatam.py configs/tum/splatam.py

### Improved Version Command

python scripts/splatam.py configs/tum/splatam.py

## Environment Configuration

Component: Python 3.9.13
Component: CUDA 12.8
Component: PyTorch 2.8.0+cu128
Component: GPU NVIDIA RTX 4060 Laptop (8GB)
Component: OS Windows 11

## Dependencies

torch>=2.0.0
numpy>=1.23.0
opencv-python>=4.7.0
matplotlib>=3.5.0
tqdm>=4.64.0

## Experiment Logs

Results are saved in:

./experiments/TUM/freiburg3_long_office_household_seed0/eval/
./experiments/TUM/freiburg1_xyz_seed0/eval/

Note: No wandb logging was used. All results are stored locally.

## Branches

- main - Original SplaTAM code
- improvement - Code with both improvements

## Citation

If you use this code, please cite the original paper:

@inproceedings{sandstrom2024splatam,
  title={SplaTAM: Splat, Track \& Map 3D Gaussians for Dense RGB-D SLAM},
  author={Sandstrom, Erik and Li, Yue and Van Gool, Luc and Oswald, Martin R},
  booktitle={CVPR},
  year={2024}
}