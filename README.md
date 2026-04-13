# Pre-Trained CNN Benchmark for Multi-Class Weather Modeling

##  Overview

Weather forecasting plays a crucial role in mitigating risks associated with extreme environmental events. However, traditional forecasting methods often face limitations due to the complexity of atmospheric systems and data constraints.

This project explores the use of **Deep Learning**, specifically **Convolutional Neural Networks (CNNs)**, for automatic weather classification using image data.

The study benchmarks four pre-trained CNN architectures:

* VGG16
* ResNet50
* AlexNet
* InceptionV3

All models are evaluated on the **Kaggle Multi-class Weather Dataset**, which consists of 860 images across four categories:
**Cloudy, Shine, Rain, and Sunrise**.

---

##  Objective

The main objective of this study is to **compare the performance of different pre-trained CNN architectures** in multi-class weather classification and identify the most effective model.

---

##  Methodology

The experimental pipeline includes:

* Data augmentation to improve model generalization
* Transfer learning with fine-tuning
* Hyperparameter tuning
* Evaluation using multiple data split scenarios

---

##  Evaluation Metrics

Model performance is assessed using:

* Accuracy
* Precision
* Recall
* F1-Score

---

##  Results

The experimental results show clear differences in model performance:

* **InceptionV3** achieved the best performance

  * 98% training accuracy
  * 96% validation accuracy
  * Strong multi-scale feature extraction

* **ResNet50** delivered stable and balanced results

  * Up to 94% validation accuracy

* **AlexNet** showed good detection capability

  * But lower overall performance

* **VGG16** produced the lowest accuracy among all models

 These findings highlight that **model architecture selection significantly impacts performance**, especially in balancing accuracy and computational efficiency.

---

##  Conclusion

This study demonstrates that **InceptionV3 is the most robust model** for multi-class weather classification in this dataset.

The results provide a strong foundation for developing **deep learning-based weather recognition systems**, particularly for:

* Early warning systems
* Disaster risk reduction
* Environmental monitoring

---

## 🔗 Publication

Full article:
https://ejournal.unesa.ac.id/index.php/jinacs/article/view/72788

---

## 📂 Notes

* The uploaded files in this repository may not represent the absolute best experimental results.
* Due to multiple experiments and dataset variations, the available files reflect the **latest working version stored locally**.
* Dataset is not included due to size and organization constraints.
