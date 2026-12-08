# 6. Initial annotated research bibliography

This is the curated reading list from our literature discussion, not a systematic review or a claim that every full paper has been critically read. Verify metadata and full-text claims before citing in the report. DOI links are identifiers, not redistributed articles.

## Dataset and scene classification
1. Yang, Y. & Newsam, S. (2010). Bag-of-Visual-Words and Spatial Extensions for Land-Use Classification. ACM SIGSPATIAL GIS. https://doi.org/10.1145/1869790.1869829 — likely dataset foundation; original UC Merced 21 classes ×100, 256×256 RGB. Coursework shapes differ; provenance unconfirmed.
2. Cheng, G., Han, J. & Lu, X. (2017). Remote Sensing Image Scene Classification: Benchmark and State of the Art. Proceedings of the IEEE 105(10), 1865–1883. https://doi.org/10.1109/JPROC.2017.2675998 — overview of handcrafted and learned representations. Manuscript: https://arxiv.org/abs/1703.00121
3. Deep Learning for Remote Sensing Image Scene Classification: A Review and Meta-Analysis (2023), Remote Sensing 15(19), 4804. https://doi.org/10.3390/rs15194804 — review candidate; verify author metadata.

## HOG and SVM
4. Dalal, N. & Triggs, B. (2005). Histograms of Oriented Gradients for Human Detection. CVPR, 886–893. https://doi.org/10.1109/CVPR.2005.177 — foundational HOG, cells, blocks, normalisation; different application.
5. Cortes, C. & Vapnik, V. (1995). Support-Vector Networks. Machine Learning 20, 273–297. https://doi.org/10.1007/BF00994018 — margin and nonlinear classification theory.
6. Hsu, C.-W. & Lin, C.-J. (2002). A Comparison of Methods for Multiclass Support Vector Machines. IEEE Transactions on Neural Networks 13(2), 415–425. https://doi.org/10.1109/72.991427 — multiclass extension.
7. Semi-Supervised Ground-to-Aerial Adaptation with Heterogeneous Features Learning for Scene Classification (2018). ISPRS International Journal of Geo-Information 7(5), 182. https://doi.org/10.3390/ijgi7050182 — aerial handcrafted descriptors in a domain-adaptation setting.

## Autoencoders
8. Masci, J., Meier, U., Ciresan, D. & Schmidhuber, J. (2011). Stacked Convolutional Auto-Encoders for Hierarchical Feature Extraction. ICANN, 52–59. https://doi.org/10.1007/978-3-642-21735-7_7 — convolutional autoencoder foundation.
9. Othman et al. (2016). Using Convolutional Features and a Sparse Autoencoder for Land-Use Scene Classification. International Journal of Remote Sensing 37(10), 1977–1995. https://doi.org/10.1080/01431161.2016.1171928 — pretrained convolutional features plus sparse AE, not identical to our CAE.
10. Scene Classification Based on a Hierarchical Convolutional Sparse Auto-Encoder for High Spatial Resolution Imagery (2017). International Journal of Remote Sensing 38(2). https://doi.org/10.1080/01431161.2016.1266059 — application-specific CAE comparison.

## CNNs and learned features
11. Nogueira, K., Penatti, O.A.B. & dos Santos, J.A. (2017). Towards Better Exploiting Convolutional Neural Networks for Remote Sensing Scene Classification. Pattern Recognition 61. https://doi.org/10.1016/j.patcog.2016.07.001 — training from scratch vs pretrained feature extraction/fine tuning.
12. Hu, F., Xia, G.-S., Hu, J. & Zhang, L. (2015). Transferring Deep Convolutional Neural Networks for the Scene Classification of High-Resolution Remote Sensing Imagery. Remote Sensing 7(11), 14680–14707. https://doi.org/10.3390/rs71114680 — transfer learning under limited data.
13. Deep Learning for Feature Extraction in Remote Sensing: A Case-Study of Aerial Scene Classification (2020). Sensors 20(14), 3906. https://doi.org/10.3390/s20143906 — learned features with classification; https://pmc.ncbi.nlm.nih.gov/articles/PMC7411945/

## Reduction, sampling and efficiency
14. Jolliffe, I.T. & Cadima, J. (2016). Principal Component Analysis: A Review and Recent Developments. Philosophical Transactions of the Royal Society A. https://doi.org/10.1098/rsta.2015.0202 — PCA/eigenvectors/SVD.
15. A Comparative Study of Sampling Analysis in the Scene Classification of Optical High-Spatial Resolution Remote Sensing Imagery (2015). https://doi.org/10.3390/rs71114988 — sample selection.
16. Remote Sensing Scene Classification under Scarcity of Labelled Samples—A Survey of the State-of-the-Arts (2023). https://www.sciencedirect.com/science/article/pii/S0098300422002448 — limited labels and generalisation.
17. Lightweight Deep Learning Models for Aerial Scene Classification: A Comprehensive Survey (2025). https://doi.org/10.1016/j.engappai.2024.109859 — computational efficiency.

## Software references
- scikit-image HOG example: https://scikit-image.org/docs/stable/auto_examples/features_detection/plot_hog.html
- HOG API: https://scikit-image.org/docs/stable/api/skimage.feature.html#skimage.feature.hog
- scikit-learn SVC: https://scikit-learn.org/stable/modules/generated/sklearn.svm.SVC.html
- scikit-learn common pitfalls: https://scikit-learn.org/stable/common_pitfalls.html

Reading priority: Cheng, Yang, Dalal, Cortes, Hsu, Jolliffe, Masci, Othman, Nogueira, review. Use Zotero if helpful. Record exact claims, dataset, split, architecture, metrics and limitations from each full text. No paper scores copied into coursework results. Entries with abbreviated/incomplete author metadata require completion before submission.
