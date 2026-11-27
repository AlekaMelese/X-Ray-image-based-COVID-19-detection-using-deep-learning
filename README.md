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

### Important results

- The combination of augmentation, image segmentation and image cropping gave the best results: **99.8% training accuracy** and **99.1% test accuracy**.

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
