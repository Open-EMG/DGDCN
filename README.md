# EEG Seizure Detection

This repository accompanies the paper:  
*Dynamic Graph Convolutional Network with Dilated Convolution for Epilepsy Seizure Detection*.

---

## 📁 Data

We use the **TUSZ** dataset in this study.  


## 📦 Requirements

Install dependencies using the following command:

```bash
pip install -r requirements.txt
```

## 🚀 Usage

```bash
python train_detection_DGDCN.py --model_name DGDCN --preproc_dir /data/TUSZ/your path/ --max_seq_len 12 

```
