## **What Is This?**

These documents collate my own exploration of **detectron2**. The aim is to provide easier accessibility after long periods of inactivities for whatever ad-hoc reasons which surface to disrupt the current momentum of this endeavor. 

## Build :hammer: 
The steps below are what I executed to get started with getting started with **detectron2**:

1. Install **dependencies**:

- python `3.7`
- pytorch `≥ 1.8`
- torchvision `compatible with corresponding pytorch`
- opencv `4.5.4`

Refer below for the compatibilty matrix between the different versions of **pytorch** and **torchvision**.
**Reference**: https://github.com/pytorch/pytorch/wiki/PyTorch-Versions

```bash
pip3 install torch torchvision torchaudio
```

2. Install **detectron2**:
```bash
cd $HOME
git clone https://github.com/facebookresearch/detectron2.git
python -m pip install -e detectron2
# There is no need to cd into the detectron2 folder. 
```