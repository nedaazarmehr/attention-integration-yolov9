# Attention Placement in YOLOv9: A Comparative Study of CBAM Integration for Polyp Detection

![PyTorch](https://img.shields.io/badge/PyTorch-ee4c2c?logo=pytorch&logoColor=white)
![YOLOv9](https://img.shields.io/badge/YOLOv9-CBAM-blue)
![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)

## Introduction

This repository contains the PyTorch implementation of **CBAM-enhanced YOLOv9c** 
for colonoscopy polyp detection. We systematically evaluate the effect of integrating 
the Convolutional Block Attention Module (**CBAM**) at different network depths — 
**backbone** and **detection head** — in YOLOv9c. Experiments are conducted on the 
**PolypGen** and **Kvasir-SEG** datasets to assess where attention placement 
matters most for polyp detection performance.

## Datasets
Download the datasets from the official sources:

- [PolypGen](https://www.synapse.org/#!Synapse:syn26376615/wiki/) — Ali et al. [1]
- [Kvasir-SEG](https://datasets.simula.no/kvasir-seg/)

Place the downloaded data under the `./data` folder:

## Environment Setup

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/attention-integration-yolov9-polyp.git
cd attention-integration-yolov9-polyp

# Create and activate conda environment
conda create --name cbam-yolov9 python=3.9
conda activate cbam-yolov9

# Install dependencies
pip install -r requirements.txt
```

## Attention Maps (EigenCAM)

![Attention Maps](figures/Figure7_attention_maps.png)

## Acknowledgements and References
The code implementation is inspired and partially based on earlier works xx-xx]. Thanks for their contributions to the open-source community.

```
[1] Ali, S., Jha, D., Ghatwary, N., Realdon, S., Cannizzaro, R., Salem, O.E., Lamarque, D., Daul, C., Riegler, M.A., Anonsen, K.V. and Petlund, A., 2023. 
A multi-centre polyp detection and segmentation dataset for generalisability assessment. *Scientific Data*, 10(1), p.75. https://doi.org/10.1038/s41597-023-01981-y

```
