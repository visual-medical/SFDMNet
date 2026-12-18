## Update

- **🚀 October 24, 2025: Code released for SFDMNet!!!**

## Installation

Requirements: `Ubuntu 20.04`, `CUDA 11.8`

1. Create a virtual environment: `conda create -n sfdmnet python=3.10 -y` and `conda activate sfdmnet `
2. Install [Pytorch](https://pytorch.org/get-started/previous-versions/#linux-and-windows-4) 2.1.2: `pip install torch==2.1.2 torchvision==0.16.2 --index-url https://download.pytorch.org/whl/cu118`
3. Install [Mamba](https://github.com/state-spaces/mamba): cd /causal-conv1d `pip install -e .` and cd /mamba  `pip install -e .`
4. Download code: `git clone https://github.com/Visual-Medical/SFDMNet`
5. `cd SFDMNet/sfdmnet` and run `pip install -e .`


## Model Training

SFDMNet is constructed upon the widely used [nnU-Net](https://github.com/MIC-DKFZ/nnUNet) framework. To train SFDMNet with your dataset, adhere to this [guideline](https://github.com/MIC-DKFZ/nnUNet/blob/master/documentation/dataset_format.md) for dataset preparation.

> Download datasets: [BraTS2019](https://www.kaggle.com/datasets/aryashah2k/brain-tumor-segmentation-brats-2019), [BraTS2023](https://www.kaggle.com/datasets/xiaopan9802/brats2023), [BraTS2024](https://www.kaggle.com/datasets/nimmanagotiroopasri/brats2024), [CHAOS](https://chaos.grand-challenge.org/Download/)



### Preprocessing

```python
nnUNetv2_plan_and_preprocess -d DATASET_ID --verify_dataset_integrity
```



### Train models

```python
nnUNetv2_train DATASET_ID 3d_fullres all -tr SFDMNetTrainer
```



## Inference

```python
nnUNetv2_predict -i INPUT_FOLDER -o OUTPUT_FOLDER -d DATASET_ID -c CONFIGURATION -f all -tr SFDMNetTrainer --disable_tta
```



## Paper

```



```



## Acknowledgement

We acknowledge the foundational contributions of the [nnUNet](https://github.com/MIC-DKFZ/nnUNet), [U-Mamba](https://github.com/bowang-lab/U-Mamba) and [Mamba](https://github.com/state-spaces/mamba) frameworks, which formed the basis of our work.
