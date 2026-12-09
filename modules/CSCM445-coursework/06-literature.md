# 6. Coursework research bibliography

Updated 2026-12-08 under the learner's instruction to focus contemporary research on peer-reviewed work published from 2020 onwards, reflecting developments in AI. This is a curated candidate reading list, not a systematic review or a completed critical appraisal. Publication links and descriptions below carry forward our literature discussions; they have not been independently reverified in this commit. Check authors, publication year, journal record, peer-review status, corrections/retractions and full-text claims before citing. Some full texts were inaccessible in the earlier search. No unreviewed preprint is an eligible research source; a manuscript link may be used to access the peer-reviewed work after confirming correspondence.

## Selection policy

- Main research literature: peer-reviewed journal and reputable conference publications from 2020 onwards; prioritise 2023–2026 where directly relevant.
- Focus on aerial scene classification, representations, limited labelled samples, resolution, model evaluation and computational efficiency. Related land-cover mapping, object detection and modern self-supervised work may provide context, but distinguish their tasks from whole-image classification.
- Prefer transparent experimental methodology and reproducibility. Do not treat a recent publication or a high reported accuracy as evidence of superiority under our conditions.
- Older original algorithm papers remain eligible for foundational attribution; older application papers are historical context only, not contemporary comparative evidence.
- Textbooks support established theory regardless of date; software documentation supports actual implementation behaviour, not peer-reviewed performance claims.
- Independent reading and critical understanding of journal papers are outside the 20-hour core coursework budget. Integrating evidence into our own writing and experiments is part of the coursework.

## A. Contemporary surveys and problem formulation

| Publication (candidate) | Relevance | Link |
|---|---|---|
| Survey on Remote Sensing Scene Classification: From Traditional Methods to Large Generative AI Models (2026) | Contemporary progression from classical descriptors to foundation models | https://doi.org/10.1007/s44443-026-00694-7 |
| Deep Learning for Remote Sensing Image Scene Classification: A Review and Meta-Analysis (2023), Remote Sensing 15(19), 4804 | Handcrafted and learned representations; synthesis of results | https://doi.org/10.3390/rs15194804 |
| Cheng et al. (2020), Remote Sensing Image Scene Classification Meets Deep Learning: Challenges, Methods, Benchmarks, and Opportunities, IEEE JSTARS 13, 3735–3756 | Directly relevant survey of scene classification, CAEs and CNNs | https://doi.org/10.1109/JSTARS.2020.3005403 |
| Advancing Horizons in Remote Sensing: A Comprehensive Survey of Deep Learning Models and Applications in Image Classification and Beyond (2024) | Applications and recent deep learning developments | https://doi.org/10.1007/s00521-024-10165-7 |
| Land Use and Land Cover Classification Meets Deep Learning: A Review (2023), Sensors 23(21), 8966 | Land-cover/use classification context | https://doi.org/10.3390/s23218966 |
| A Review of Landcover Classification with Very-High Resolution Remotely Sensed Optical Images—Analysis Unit, Model Scalability and Transferability (2022) | Spatial units and generalisation; distinguish scene and pixel tasks | https://doi.org/10.3390/rs14030646 |
| Remote Sensing Image Scene Classification: Advances and Open Challenges (2023), Geomatics 3(1) | Overview of methods and unresolved challenges | https://www.mdpi.com/2673-7418/3/1/7 |
| Fine-Grained Interpretation of Remote Sensing Image: A Review (2025) | Pixel/object/scene distinctions and classification challenges | https://doi.org/10.3390/rs17233887 |

## B. Limited samples, validation and generalisation

| Publication (candidate) | Relevance | Link |
|---|---|---|
| Remote Sensing Scene Classification under Scarcity of Labelled Samples—A Survey of the State-of-the-Arts (2023), Computers & Geosciences | Small labelled datasets; sample efficiency | https://www.sciencedirect.com/science/article/pii/S0098300422002448 |
| Few-Shot Remote Sensing Image Scene Classification: Recent Advances, New Baselines, and Future Trends (2024), ISPRS JPRS | Few-shot context; our experiment is not strictly few-shot | https://doi.org/10.1016/j.isprsjprs.2024.02.005 |
| Reference Data Generation for Remote Sensing Image Classification: A Comprehensive Review of Methods, Challenges, and Recent Advances (2026) | Sampling, labels and accuracy assessment | https://doi.org/10.3390/rs18203479 |
| Training Data in Satellite Image Classification for Land Cover Mapping: A Review (2024), European Journal of Remote Sensing | Training sample quality and selection | https://doi.org/10.1080/22797254.2024.2341414 |

## C. Original experimental studies — feature representation and classification

| Publication (candidate) | Relevance and qualification | Link |
|---|---|---|
| Deep Learning for Feature Extraction in Remote Sensing: A Case-Study of Aerial Scene Classification (2020), Sensors 20(14), 3906 | Deep feature extraction plus separate classification; UC Merced context | https://doi.org/10.3390/s20143906 |
| Self-Attention-Based Deep Feature Fusion for Remote Sensing Scene Classification (2021) | Learned feature fusion and SVM classification | https://doi.org/10.1109/LGRS.2020.2968550 |
| Scene Classification for Remote Sensing Images with Self-Attention Augmented CNN (2022) | CNN and attention, comparison of feature strategies | https://doi.org/10.1049/ipr2.12540 |
| Remote Sensing Image Scene Classification with Self-Supervised Learning Based on Partially Unlabeled Datasets (2022) | Masked reconstruction; related to, not identical to, conventional CAE | https://doi.org/10.3390/rs14225838 |
| Learning Scene-Vectors for Remote Sensing Image Scene Classification (2024) | Convolutional features and Gaussian mixture modelling | https://doi.org/10.1016/j.neucom.2024.127679 |
| Remote Sensing Scene Classification Using Multi-Domain Sematic High-Order Network (2024; title spelling as previously retrieved, verify) | Multiscale and spatial features | https://doi.org/10.1016/j.imavis.2024.104948 |
| High-Performance Scene Classification in Remote Sensing Imagery Using a Custom Deep CNN Architecture (2026) | CNN architecture and selected benchmark classes | https://www.nature.com/articles/s41598-025-34176-z |

## D. Lightweight models and efficiency

| Publication (candidate) | Relevance | Link |
|---|---|---|
| Lightweight Deep Learning Models for Aerial Scene Classification: A Comprehensive Survey (2025) | Architecture complexity and computational cost | https://doi.org/10.1016/j.engappai.2024.109859 |
| Driving Efficiency in Aerial Scene Classification: Insights from Data Augmentation, Image Processing, and Multiscale Convolutional Neural Network Models (2025/2026; confirm formal year) | Compact CNN, augmentation and accuracy/parameter trade-offs | https://doi.org/10.1016/j.engappai.2025.112654 |
| MDC-MobileNetV3: A Lightweight Multi-Scale Hierarchical Attention Network for Remote Sensing Scene Classification (2026) | Lightweight architecture and interpretability | https://pmc.ncbi.nlm.nih.gov/articles/PMC13364384/ |

Do not import published benchmark accuracies as our results. Verify differences in resolution, label sets, partition ratios, augmentation, pretraining, hyperparameter search and hardware. Recent studies matching our exact conventional HOG–SVM and CAE–SVM pipelines are underrepresented; explicitly record this gap rather than imply the modern alternatives are identical.

## E. Foundational and historical references (pre-2020; not part of contemporary research evidence)

- Yang, Y. & Newsam, S. (2010). Bag-of-Visual-Words and Spatial Extensions for Land-Use Classification. ACM SIGSPATIAL GIS. https://doi.org/10.1145/1869790.1869829 — likely dataset foundation; original UC Merced 21 classes ×100, 256×256 RGB. Coursework shapes differ; provenance unconfirmed.
- Cheng, G., Han, J. & Lu, X. (2017). Remote Sensing Image Scene Classification: Benchmark and State of the Art. Proceedings of the IEEE 105(10), 1865–1883. https://doi.org/10.1109/JPROC.2017.2675998 — overview of handcrafted and learned representations. Manuscript: https://arxiv.org/abs/1703.00121
- Dalal, N. & Triggs, B. (2005). Histograms of Oriented Gradients for Human Detection. CVPR, 886–893. https://doi.org/10.1109/CVPR.2005.177 — foundational HOG, cells, blocks, normalisation; different application.
- Cortes, C. & Vapnik, V. (1995). Support-Vector Networks. Machine Learning 20, 273–297. https://doi.org/10.1007/BF00994018 — margin and nonlinear classification theory.
- Hsu, C.-W. & Lin, C.-J. (2002). A Comparison of Methods for Multiclass Support Vector Machines. IEEE Transactions on Neural Networks 13(2), 415–425. https://doi.org/10.1109/72.991427 — multiclass extension.
- Semi-Supervised Ground-to-Aerial Adaptation with Heterogeneous Features Learning for Scene Classification (2018). ISPRS International Journal of Geo-Information 7(5), 182. https://doi.org/10.3390/ijgi7050182 — aerial handcrafted descriptors in a domain-adaptation setting.
- Masci, J., Meier, U., Ciresan, D. & Schmidhuber, J. (2011). Stacked Convolutional Auto-Encoders for Hierarchical Feature Extraction. ICANN, 52–59. https://doi.org/10.1007/978-3-642-21735-7_7 — convolutional autoencoder foundation.
- Othman et al. (2016). Using Convolutional Features and a Sparse Autoencoder for Land-Use Scene Classification. International Journal of Remote Sensing 37(10), 1977–1995. https://doi.org/10.1080/01431161.2016.1171928 — pretrained convolutional features plus sparse AE, not identical to our CAE.
- Scene Classification Based on a Hierarchical Convolutional Sparse Auto-Encoder for High Spatial Resolution Imagery (2017). International Journal of Remote Sensing 38(2). https://doi.org/10.1080/01431161.2016.1266059 — application-specific CAE comparison.
- Nogueira, K., Penatti, O.A.B. & dos Santos, J.A. (2017). Towards Better Exploiting Convolutional Neural Networks for Remote Sensing Scene Classification. Pattern Recognition 61. https://doi.org/10.1016/j.patcog.2016.07.001 — training from scratch vs pretrained feature extraction/fine tuning.
- Hu, F., Xia, G.-S., Hu, J. & Zhang, L. (2015). Transferring Deep Convolutional Neural Networks for the Scene Classification of High-Resolution Remote Sensing Imagery. Remote Sensing 7(11), 14680–14707. https://doi.org/10.3390/rs71114680 — transfer learning under limited data.
- Jolliffe, I.T. & Cadima, J. (2016). Principal Component Analysis: A Review and Recent Developments. Philosophical Transactions of the Royal Society A. https://doi.org/10.1098/rsta.2015.0202 — PCA/eigenvectors/SVD.
- A Comparative Study of Sampling Analysis in the Scene Classification of Optical High-Spatial Resolution Remote Sensing Imagery (2015). https://doi.org/10.3390/rs71114988 — sample selection.

Additional historical context from the introduction discussion (retain for provenance, not the main contemporary review): Lu & Weng (2007), https://doi.org/10.1080/01431160600746456; Cheng & Han (2016), https://doi.org/10.1016/j.isprsjprs.2016.03.014; Xia et al. (2017), https://doi.org/10.1109/TGRS.2017.2685945; Ma et al. (2015), https://repository.uwl.ac.uk/id/eprint/1732/; Liu (2015), https://doi.org/10.3389/fenvs.2015.00045; Big Earth Data: Disruptive Changes in Earth Observation Data Management and Analysis? (2019), https://pmc.ncbi.nlm.nih.gov/articles/PMC7455055/; supervised pixel-based land-cover classification meta-analysis (2016), https://www.sciencedirect.com/science/article/pii/S0034425716300578. These are historical reading candidates only.

Use Dalal & Triggs for original HOG attribution, Cortes & Vapnik for SVM, Hsu & Lin for multiclass SVM, Masci et al. for CAE, and Yang & Newsam for original dataset attribution only if coursework provenance is confirmed. Older methods remain legitimate; recency applies to the main research evidence.

## F. Textbook foundations

- Bishop, C.M. (2006). *Pattern Recognition and Machine Learning*. Springer. ISBN 978-0-387-31073-2.
- James, G., Witten, D., Hastie, T., Tibshirani, R. & Taylor, J. (2023). *An Introduction to Statistical Learning with Applications in Python*. Springer. https://doi.org/10.1007/978-3-031-38747-0

Sections below were mapped from the supplied editions' contents in our previous discussion. Printed book pages, not PDF viewer positions; consult the specific pages before citing substantive claims.

| Topic | James et al. | Bishop |
|---|---|---|
| Classification and generalisation | §§2.1.4–2.2, pp. 25–34 onwards | Ch. 1, pp. 1–3; §1.3, p. 32 |
| Validation and cross-validation | §5.1, p. 202 | §1.3, p. 32 |
| Regression | Ch. 3, p. 69 | Ch. 3, p. 137 |
| K-means, GMM, EM | §12.4.1, p. 521 (K-means) | §§9.1, 9.2, 9.4, pp. 424, 430, 450 |
| PCA | §12.2, p. 504 | §12.1, p. 561 |
| LDA | §4.4, p. 146 | §§4.1.4–4.1.6, pp. 186–191 |
| SVM and multiclass SVM | Ch. 9, p. 367; §9.4, p. 383 | §§6.2, 7.1, 7.1.3, pp. 294, 326, 338 |
| Neural networks and backpropagation | §§10.1–10.2, p. 400; §10.7.1, p. 428 | §§5.1–5.3, pp. 227–241 |
| CNN and augmentation | §§10.3, 10.3.4, pp. 406, 411 | §§5.5.5–5.5.6, pp. 265–267 |
| Autoencoder fundamentals | — | §12.4.2, p. 592 (autoassociative neural networks) |
| Early stopping | — | §5.5.2, p. 259 |

James et al. supports intuition and Python practice; Bishop supports mathematical development; original algorithm papers and contemporary peer-reviewed research support attribution and application claims. No textbook PDF redistributed.

## G. Software references

- scikit-image HOG example: https://scikit-image.org/docs/stable/auto_examples/features_detection/plot_hog.html
- HOG API: https://scikit-image.org/docs/stable/api/skimage.feature.html#skimage.feature.hog
- scikit-learn SVC: https://scikit-learn.org/stable/modules/generated/sklearn.svm.SVC.html
- scikit-learn common pitfalls: https://scikit-learn.org/stable/common_pitfalls.html

## H. Reading priorities and critical appraisal

Start with Cheng et al. (2020), the 2023 review/meta-analysis, the 2024 comprehensive survey, the 2023 scarcity-of-labels review, the 2025 lightweight models survey, and the 2026 traditional-to-generative survey. Then read the targeted experimental studies in the context of each model. Confirm eligibility and metadata as part of reading.

For each paper record: complete citation/DOI, research question, method, assumptions, dataset and resolution, partition, external training data, metrics, computational cost, principal result, limitations, and exact claim/page useful for our report. Distinguish authors' results, our interpretation, and our own experimental results. Do not claim full-text appraisal until completed.

Provisional research question: To what extent can computationally economical handcrafted and learned feature representations provide effective aerial scene classification under limited training data and reduced spatial resolution? Foundation models and transformers provide contemporary context, not additional required experiments. Harvard author–date citations are provisional pending the university's prescribed style.

## I. Targeted SVM selection evidence (2026-12-09)

See [classifier selection decision](08-svm-selection.md) for the checked publisher/PubMed passages from Huang & Hu (2026), Kupidura, Kępa & Krawczyk (2024), and Petrovska et al. (2020), and their limitations. This targeted verification does not establish the remaining bibliography as verified; exact PDF page locations and full appraisal are outstanding.

## J. HOG mathematical formulation (added 2026-12-09)

- Ghaffari, S., Soleimani, P., Li, K.F. & Capson, D.W. (2020). *A Novel Hardware–Software Co-Design and Implementation of the HOG Algorithm*. Sensors, 20(19), article 5655. https://doi.org/10.3390/s20195655. [Publication record](https://pubmed.ncbi.nlm.nih.gov/33023233/). Peer-reviewed methodological reference for Section 3.3 of the coursework report. Reading locator from our prior discussion: §2.1, pp. 3–4, especially equations (1)–(4) for gradient components, magnitude and orientation. Bibliographic metadata rechecked on 2026-12-09; publisher and PMC full-text access failed during this update, so recheck the exact equation/page locators against the PDF before submission. Distinguish the paper's hardware-oriented HOG variant from the actual scikit-image implementation; do not use its performance results as evidence of aerial-scene classification accuracy.
