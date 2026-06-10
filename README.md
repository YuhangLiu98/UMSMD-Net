# 🧠 UMSMD-Net

<p align="center">
  <b>Unified Multi-Scale and Multi-Domain Representation Learning for Low-Dose CT Denoising</b>
</p>

<p align="center">
  <a href="#"><img src="https://img.shields.io/badge/Task-LDCT%20Denoising-green"></a>
  <a href="#"><img src="https://img.shields.io/badge/Status-Under%20Review-orange"></a>
  <a href="#"><img src="https://img.shields.io/badge/Code-Coming%20Soon-lightgrey"></a>
  <a href="#"><img src="https://img.shields.io/badge/Weights-To%20Be%20Released-blue"></a>
</p>

---

## 📌 Overview

This repository is for the implementation of **UMSMD-Net**, a low-dose CT (LDCT) denoising method proposed in the following manuscript:

**UMSMD-Net: Unified Multi-Scale and Multi-Domain Representation Learning for Low-Dose CT Denoising**

> Yuhang Liu, Qiang Chi, Jean-Louis Coatrieux, Huazhong Shu, Lang Qin, and Zhiguo Gui

The manuscript is currently **under review**. The code, pretrained weights, and detailed usage instructions will be released after acceptance.

---

## 📰 News

| Date | Update |
|---|---|
| Coming soon | Code will be released after acceptance. |
| Coming soon | Pretrained weights will be provided. |
| Coming soon | Data preparation and evaluation instructions will be updated. |
| Coming soon | Example denoising results will be added. |

---

## 🔍 Method

UMSMD-Net is designed for LDCT image denoising. It combines multi-scale representation learning and multi-domain feature modeling to suppress noise while preserving anatomical structures.

Main components:

| Component | Description |
|---|---|
| Wavelet-based multi-scale learning | Builds information-preserving multi-scale representations. |
| Multi-domain feature modeling | Exploits spatial, wavelet, and Fourier domain information. |
| Recurrent multi-scale refinement | Enhances feature interaction with lightweight recurrent transformations. |
| Adaptive multi-scale fusion | Aggregates complementary features across scales. |

A detailed implementation will be provided after the paper is accepted.

---

## 🚀 Release Plan

| Item | Status |
|---|---|
| Model implementation | Coming soon |
| Training code | Coming soon |
| Testing code | Coming soon |
| Evaluation scripts | Coming soon |
| Pretrained weights | Coming soon |
| Data preparation instructions | Coming soon |
| Example results | Coming soon |

---

## 🧩 Pretrained Weights

We plan to release pretrained weights after the paper is accepted.

| Dataset / Setting | Weights | Status |
|---|---|---|
| Mayo LDCT dataset | To be released | Coming soon |
| Piglet LDCT dataset | To be released | Coming soon |
| Cross-anatomy evaluation model | To be released | Coming soon |
| Clinical generalization model | To be released | Coming soon |

The download links will be updated in this section once the weights are available.

---

## 📂 Dataset

The experiments in the manuscript involve LDCT datasets used for paired denoising evaluation and clinical generalization analysis.

Due to data usage agreements and privacy restrictions, the datasets will not be redistributed in this repository. Users should obtain the corresponding public datasets from their official sources or prepare their own paired LDCT/NDCT data.

Detailed preprocessing instructions will be provided with the code release.

---

## 📊 Results

Quantitative and qualitative results are reported in the manuscript.

Example denoising results will be added after acceptance.

| Content | Status |
|---|---|
| Quantitative results | Reported in the manuscript |
| Qualitative comparisons | Reported in the manuscript |
| Visual examples | Coming soon |
| Reproducible evaluation scripts | Coming soon |

---

## 🛠️ Usage

The training and testing instructions will be updated after the code is released.

The repository will include:

```text
UMSMD-Net/
├── models/
├── datasets/
├── utils/
├── weights/
├── results/
├── train.py
├── test.py
└── README.md
```

The final structure may be adjusted when the complete implementation is released.

---

## 📖 Citation

The citation information will be updated after the paper is accepted and officially published.

```bibtex
@article{liu_umsmdnet,
  title={{UMSMD-Net}: Unified Multi-Scale and Multi-Domain Representation Learning for Low-Dose {CT} Denoising},
  author={Liu, Y. and Chi, Q. and Coatrieux, J.-L. and Shu, H. and Qin, L. and Gui, Z.},
  journal={To be updated},
  year={To be updated}
}
```

---

## 📬 Contact

For questions about this work, please contact the authors after the code is released.

---

## 📄 License

The license will be specified when the code is released.
