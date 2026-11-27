## X-ray image-based COVID-19 detection using deep learning

This repository contains the source code and experimental notebooks for the research paper:

**Title:** _X-Ray image-based COVID-19 detection using deep learning_  
**Published in:** [Multimedia Tools and Applications, Springer (2023), 82(28): 44507–44525](https://link.springer.com/article/10.1007/s11042-023-15389-8)  
**DOI:** [10.1007/s11042-023-15389-8](https://doi.org/10.1007/s11042-023-15389-8)

### Objective

To classify chest X-ray images as normal or COVID-19 using a convolutional neural network (CNN), with a support vector machine (SVM) classifying the features the CNN learns.

### Notebooks included

- `COVID‑19 detection using deep learning Histogram Equalization.ipynb`: histogram equalization and CLAHE preprocessing of the X-ray images, and the train/test split.
- `COVID‑19 detection using deep learning Thresholding and Augmentation.ipynb`: CNN trained on the thresholded, augmented images; CNN features classified with Random Forest and SVM (linear, RBF, polynomial and sigmoid kernels); HOG and combined feature extraction.

### Key methods used

- **Preprocessing:** histogram equalization, image segmentation (thresholding), cropping and data augmentation.
- **Model:** CNN (convolution and max-pooling layers with ReLU, dropout and batch normalization, dense layers with a sigmoid output), followed by SVM classification.
- **Tools:** Python, OpenCV, Keras.

### Important results and plots

The paper reports three experiments, each trained for 50 epochs. The `Thresholding and Augmentation` notebook corresponds to Experiment 2.

| Experiment | Preprocessing | Training accuracy | Test accuracy |
|---|---|---|---|
| 1 | Data augmentation, no segmentation | 99.0% | 98.1% |
| 2 | Data augmentation + thresholding segmentation | 99.9% | 98.3% |
| 3 | Data augmentation + segmentation + image cropping | **99.8%** | **99.1%** |

Performance for 2-class classification (Table 2 in the paper):

| Experiment | Class | Precision (%) | Recall (%) | F1-score (%) | Accuracy (%) |
|---|---|---|---|---|---|
| 1 | COVID-19 | 100 | 98 | 99 | 98.1 |
|   | Normal | 99 | 100 | 99 | |
| 2 | COVID-19 | 99 | 98 | 98 | 98.3 |
|   | Normal | 98 | 99 | 98 | |
| 3 | COVID-19 | 99 | 99 | 99 | **99.1** |
|   | Normal | 99 | 99 | 99 | |

Model hyperparameters (Table 1 in the paper): 3 × 3 kernels with same padding, pooling size 2, ReLU, learning rate 0.001, 50 epochs, batch size 64, dropout 0.3 and 0.4.

<p align="center"> Proposed model system architecture (Fig. 1 in the paper)
  <img src="paper_system_architecture.jpg" alt="System architecture" width="600"/>
</p>

<p align="center"> Confusion matrices of the three experiments on 600 COVID-19 and 600 normal test images (Fig. 13 in the paper)
  <img src="paper_confusion_matrix.jpg" alt="Confusion Matrices" width="600"/>
</p>

> Note: For full details on dataset preparation, training setup, and hyperparameters, refer to the paper.

### Citation

If you use this code or reference the methodology in your research, please cite our paper:

```bibtex
@article{Ayalew2023COVID,
  title={X-Ray image-based COVID-19 detection using deep learning},
  author={Ayalew, Aleka Melese and Salau, Ayodeji Olalekan and Tamyalew, Yibeltal and Abeje, Bekalu Tadele and Woreta, Nigus},
  journal={Multimedia Tools and Applications},
  volume={82},
  number={28},
  pages={44507--44525},
  year={2023},
  publisher={Springer},
  doi={10.1007/s11042-023-15389-8}
}
```
