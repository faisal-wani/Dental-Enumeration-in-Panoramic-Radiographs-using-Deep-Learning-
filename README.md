# 🦷 Dental Enumeration in Panoramic Radiographs using Deep Learning

Automatic tooth segmentation and FDI-based dental enumeration from panoramic dental X-ray (OPG) images using deep learning and semantic segmentation.

---

# 📖 Overview

This project presents a deep learning approach for automatic tooth segmentation and dental enumeration from panoramic dental radiographs. The system performs pixel-wise semantic segmentation of individual teeth and automatically assigns their corresponding FDI numbers, reducing the need for manual annotation and improving efficiency in dental image analysis.

The proposed framework combines a CNN-based encoder-decoder architecture with attention mechanisms to improve feature extraction, preserve tooth boundaries, and accurately distinguish adjacent teeth in challenging panoramic radiographs.

The complete workflow includes image preprocessing, data augmentation, model training, evaluation, post-processing, and automatic dental enumeration.

---

# ✨ Key Features

* Automatic tooth segmentation from panoramic dental X-rays
* FDI-based dental enumeration
* Multi-class semantic segmentation (33 classes)
* Attention-enhanced feature learning
* Image preprocessing and augmentation
* Hybrid loss function for improved segmentation
* Mixed precision training
* Morphological post-processing
* Confidence-based prediction refinement
* End-to-end deep learning pipeline

---

# 🧠 Methodology

The overall workflow of the project is:

1. Load panoramic dental radiographs and segmentation masks.
2. Apply preprocessing and data augmentation.
3. Train the deep learning segmentation model.
4. Generate pixel-wise tooth segmentation masks.
5. Refine predictions using post-processing techniques.
6. Automatically assign FDI tooth numbers.
7. Evaluate segmentation and enumeration performance.

---

# 📂 Dataset

The model was trained using **150 panoramic dental radiographs (Orthopantomograms - OPG)** provided by **SaralPixels AI Labs**.

Each image was manually annotated at the pixel level using **Supervisely**, where every permanent tooth was assigned its corresponding **FDI label**.

### Dataset Information

* Total Images: **150**
* Image Type: Panoramic Dental X-rays (OPG)
* Annotation Tool: Supervisely
* Number of Classes: **33**

  * Background
  * 32 Permanent Teeth
* Data Split

  * Training: 80%
  * Validation: 10%
  * Testing: 10%

---

# 🔒 Dataset Availability

The dataset is **not included** in this repository due to privacy, licensing, and confidentiality restrictions.

If you are interested in reproducing this work for academic or research purposes, feel free to contact me. Depending on the data-sharing permissions, I will be happy to guide you regarding dataset preparation or possible access.

---

# ⚙️ Data Preprocessing

The preprocessing pipeline consists of:

* Aspect ratio preserving image resizing
* Adaptive cropping and reflection padding
* Image normalization
* Data augmentation using:

  * Rotation
  * Affine transformations
  * Brightness & Contrast adjustment
  * Gaussian Noise
  * Gaussian Blur

These techniques improve model robustness and generalization.

---

# 🏗️ Model

The proposed deep learning model consists of:

* CNN-based encoder
* Attention-guided skip connections
* Feature refinement blocks
* Multi-class semantic segmentation head
* Post-processing module for cleaner predictions

The model predicts **33 semantic classes**, representing the background and all permanent teeth according to the FDI numbering system.

---

# 📊 Results

| Metric                     | Performance |
| -------------------------- | ----------: |
| Mean Dice Score            |   **91.3%** |
| Mean IoU                   |   **85.1%** |
| Precision                  |   **92.5%** |
| Recall                     |   **91.0%** |
| Tooth Enumeration Accuracy |   **99.3%** |

---

# 💻 Technologies Used

* Python
* PyTorch
* OpenCV
* NumPy
* Albumentations
* EfficientNet
* TorchVision
* CUDA
* Matplotlib

---

# 📁 Repository Structure


The entire implementation—including preprocessing, data augmentation, model architecture, training, evaluation, and inference—is contained in a single notebook for simplicity and reproducibility.



# 🚀 Getting Started

### Clone the repository
### Install dependencies
### Run
and execute the cells sequentially.



# 🔮 Future Improvements

* Larger multi-center dataset
* CBCT (3D) support
* Web application deployment
* Real-time inference
* Dental disease detection
* Clinical decision support integration

---

# 👨‍💻 Author

**Faisal Yousuf Wani**

B.Tech in Computer Engineering
Jamia Millia Islamia, New Delhi

📧 Email:fasilwani50@gmail.com


# 🙏 Acknowledgements

This work was completed as a Bachelor of Technology major project under the guidance of **Dr. Mohammad Zeeshan Ansari**, Department of Computer Engineering, Jamia Millia Islamia.

Special thanks to **SaralPixels AI Labs** for providing the panoramic dental radiographs used in this research.

---

# 📄 License

This project is released for **academic and research purposes**.

If you find this work useful, please consider giving the repository a ⭐ on GitHub.
