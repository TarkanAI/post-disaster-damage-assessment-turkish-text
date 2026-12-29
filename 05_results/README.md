# 5. Detailed results

## Table S8. S1 Disaster relevance: weighted F1 under the three preprocessing configurations

| Model | P0 | P1 | P2 | Best |
| --- | ---: | ---: | ---: | ---: |
| BERTurk-128k | 0.9160 | 0.9150 | 0.9089 | 0.9160 |
| BERTurk-32k | 0.9145 | 0.9148 | 0.9098 | 0.9148 |
| LSTM | 0.9081 | 0.9109 | 0.9046 | 0.9109 |
| BiGRU | 0.9086 | 0.9105 | 0.9050 | 0.9105 |
| BiLSTM | 0.9080 | 0.9103 | 0.9052 | 0.9103 |
| GRU | 0.9089 | 0.9101 | 0.9050 | 0.9101 |
| SVM | 0.9016 | 0.9035 | 0.9003 | 0.9035 |
| GB | 0.8906 | 0.8924 | 0.8912 | 0.8924 |
| XGBoost | 0.8884 | 0.8909 | 0.8914 | 0.8914 |
| CatBoost | 0.8869 | 0.8901 | 0.8879 | 0.8901 |
| RF | 0.8627 | 0.8611 | 0.8658 | 0.8658 |
| MLP | 0.8361 | 0.8350 | 0.8367 | 0.8367 |
| LR | 0.8271 | 0.8233 | 0.8263 | 0.8271 |
| k-NN | 0.8067 | 0.8137 | 0.8254 | 0.8254 |
| DT | 0.7660 | 0.7671 | 0.7710 | 0.7710 |

## Table S9. S2 Building mention: weighted F1 under the three preprocessing configurations

| Model | P0 | P1 | P2 | Best |
| --- | ---: | ---: | ---: | ---: |
| BERTurk-128k | 0.9724 | 0.9722 | 0.9702 | 0.9724 |
| BERTurk-32k | 0.9712 | 0.9693 | 0.9671 | 0.9712 |
| BiGRU | 0.9424 | 0.9458 | 0.9467 | 0.9467 |
| GRU | 0.9424 | 0.9441 | 0.9465 | 0.9465 |
| BiLSTM | 0.9426 | 0.9448 | 0.9462 | 0.9462 |
| LSTM | 0.9407 | 0.9438 | 0.9462 | 0.9462 |
| SVM | 0.9372 | 0.9400 | 0.9437 | 0.9437 |
| XGBoost | 0.9172 | 0.9200 | 0.9282 | 0.9282 |
| CatBoost | 0.9167 | 0.9207 | 0.9251 | 0.9251 |
| GB | 0.9152 | 0.9213 | 0.9249 | 0.9249 |
| MLP | 0.9156 | 0.9225 | 0.9193 | 0.9225 |
| RF | 0.8972 | 0.9034 | 0.9085 | 0.9085 |
| LR | 0.8894 | 0.8944 | 0.9009 | 0.9009 |
| DT | 0.8188 | 0.8277 | 0.8359 | 0.8359 |
| k-NN | 0.7972 | 0.8000 | 0.8247 | 0.8247 |

## Table S10. S3 Disaster type: weighted F1 under the three preprocessing configurations

| Model | P0 | P1 | P2 | Best |
| --- | ---: | ---: | ---: | ---: |
| BERTurk-128k | 0.8885 | 0.8882 | 0.8705 | 0.8885 |
| BERTurk-32k | 0.8729 | 0.8707 | 0.8706 | 0.8729 |
| SVM | 0.8182 | 0.8267 | 0.8389 | 0.8389 |
| BiGRU | 0.8211 | 0.8330 | 0.8386 | 0.8386 |
| GRU | 0.8166 | 0.8268 | 0.8301 | 0.8301 |
| BiLSTM | 0.8098 | 0.8198 | 0.8249 | 0.8249 |
| MLP | 0.8139 | 0.8202 | 0.8231 | 0.8231 |
| LSTM | 0.7999 | 0.8154 | 0.8182 | 0.8182 |
| GB | 0.7500 | 0.7620 | 0.7723 | 0.7723 |
| XGBoost | 0.7476 | 0.7574 | 0.7719 | 0.7719 |
| CatBoost | 0.6962 | 0.7129 | 0.7291 | 0.7291 |
| RF | 0.6761 | 0.6898 | 0.7090 | 0.7090 |
| k-NN | 0.6503 | 0.6663 | 0.7086 | 0.7086 |
| DT | 0.4956 | 0.5203 | 0.5453 | 0.5453 |

## Table S11. S4 damage level – earthquake: accuracy, weighted F1, precision, recall, and QWK in the P2 configuration

| Model | Accuracy | F1 | Precision | Recall | QWK |
| --- | ---: | ---: | ---: | ---: | ---: |
| BERTurk-128k | 0.8869 | 0.8864 | 0.8895 | 0.8869 | 0.9673 |
| BERTurk-32k | 0.8851 | 0.8859 | 0.8894 | 0.8851 | 0.9646 |
| SVM | 0.8307 | 0.8305 | 0.8341 | 0.8307 | 0.9458 |
| BiGRU | 0.8295 | 0.8298 | 0.8318 | 0.8295 | 0.9402 |
| MLP | 0.8295 | 0.8284 | 0.8298 | 0.8295 | 0.9299 |
| XGBoost | 0.8095 | 0.8082 | 0.8101 | 0.8095 | 0.9039 |
| GRU | 0.8007 | 0.8013 | 0.8057 | 0.8007 | 0.9322 |
| CatBoost | 0.7932 | 0.7922 | 0.8012 | 0.7932 | 0.8999 |
| RF | 0.7901 | 0.7878 | 0.7924 | 0.7901 | 0.9067 |
| k-NN | 0.7827 | 0.7817 | 0.7827 | 0.7827 | 0.8913 |
| BiLSTM | 0.7733 | 0.7750 | 0.7803 | 0.7733 | 0.9326 |
| GB | 0.7701 | 0.7690 | 0.7741 | 0.7701 | 0.8585 |
| LSTM | 0.7233 | 0.7242 | 0.7294 | 0.7233 | 0.9164 |
| DT | 0.5684 | 0.5722 | 0.5849 | 0.5684 | 0.6795 |

## Table S12. S4 damage level – flood: accuracy, weighted F1, precision, recall, and QWK in the P2 configuration

| Model | Accuracy | F1 | Precision | Recall | QWK |
| --- | ---: | ---: | ---: | ---: | ---: |
| BERTurk-32k | 0.8915 | 0.8921 | 0.8980 | 0.8915 | 0.9689 |
| BERTurk-128k | 0.8791 | 0.8795 | 0.8883 | 0.8791 | 0.9633 |
| BiGRU | 0.8584 | 0.8585 | 0.8599 | 0.8584 | 0.9532 |
| SVM | 0.8443 | 0.8442 | 0.8464 | 0.8443 | 0.9423 |
| MLP | 0.8328 | 0.8334 | 0.8387 | 0.8328 | 0.9378 |
| GRU | 0.8292 | 0.8297 | 0.8320 | 0.8292 | 0.9492 |
| GB | 0.8136 | 0.8135 | 0.8140 | 0.8136 | 0.9059 |
| BiLSTM | 0.8100 | 0.8105 | 0.8128 | 0.8100 | 0.9470 |
| XGBoost | 0.8094 | 0.8089 | 0.8091 | 0.8094 | 0.9051 |
| RF | 0.7937 | 0.7936 | 0.7964 | 0.7937 | 0.8881 |
| CatBoost | 0.7844 | 0.7839 | 0.7862 | 0.7844 | 0.8909 |
| k-NN | 0.7631 | 0.7614 | 0.7689 | 0.7631 | 0.8733 |
| LSTM | 0.7592 | 0.7597 | 0.7631 | 0.7592 | 0.9302 |
| DT | 0.5743 | 0.5754 | 0.5798 | 0.5743 | 0.6681 |

## Table S13. S4 damage level – storm: accuracy, weighted F1, precision, recall, and QWK in the P2 configuration

| Model | Accuracy | F1 | Precision | Recall | QWK |
| --- | ---: | ---: | ---: | ---: | ---: |
| BERTurk-128k | 0.9299 | 0.9301 | 0.9316 | 0.9299 | 0.9786 |
| BERTurk-32k | 0.9281 | 0.9282 | 0.9291 | 0.9281 | 0.9764 |
| BiGRU | 0.9127 | 0.9129 | 0.9138 | 0.9127 | 0.9654 |
| GRU | 0.9043 | 0.9042 | 0.9055 | 0.9043 | 0.9626 |
| SVM | 0.9008 | 0.9007 | 0.9025 | 0.9008 | 0.9609 |
| BiLSTM | 0.8973 | 0.8975 | 0.8990 | 0.8973 | 0.9636 |
| MLP | 0.8913 | 0.8911 | 0.8940 | 0.8913 | 0.9531 |
| XGBoost | 0.8815 | 0.8811 | 0.8829 | 0.8815 | 0.9399 |
| GB | 0.8798 | 0.8795 | 0.8817 | 0.8798 | 0.9358 |
| CatBoost | 0.8787 | 0.8791 | 0.8862 | 0.8787 | 0.9325 |
| LSTM | 0.8717 | 0.8724 | 0.8754 | 0.8717 | 0.9523 |
| RF | 0.8728 | 0.8723 | 0.8768 | 0.8728 | 0.9255 |
| k-NN | 0.8686 | 0.8691 | 0.8737 | 0.8686 | 0.9173 |
| DT | 0.7213 | 0.7225 | 0.7261 | 0.7213 | 0.7260 |

## Table S14. S4 damage level – fire: accuracy, weighted F1, precision, recall, and QWK in the P2 configuration

| Model | Accuracy | F1 | Precision | Recall | QWK |
| --- | ---: | ---: | ---: | ---: | ---: |
| BERTurk-128k | 0.9107 | 0.9105 | 0.9125 | 0.9107 | 0.9732 |
| BERTurk-32k | 0.8995 | 0.8995 | 0.9009 | 0.8995 | 0.9674 |
| BiGRU | 0.8509 | 0.8501 | 0.8531 | 0.8509 | 0.9545 |
| MLP | 0.8391 | 0.8383 | 0.8432 | 0.8391 | 0.9460 |
| SVM | 0.8352 | 0.8371 | 0.8432 | 0.8352 | 0.9441 |
| XGBoost | 0.8293 | 0.8299 | 0.8341 | 0.8293 | 0.9233 |
| GRU | 0.8240 | 0.8246 | 0.8282 | 0.8240 | 0.9476 |
| CatBoost | 0.8181 | 0.8193 | 0.8271 | 0.8181 | 0.9165 |
| RF | 0.8122 | 0.8140 | 0.8210 | 0.8122 | 0.9126 |
| GB | 0.8109 | 0.8118 | 0.8170 | 0.8109 | 0.9042 |
| BiLSTM | 0.8089 | 0.8093 | 0.8151 | 0.8089 | 0.9431 |
| k-NN | 0.8011 | 0.8014 | 0.8052 | 0.8011 | 0.9215 |
| LSTM | 0.7794 | 0.7791 | 0.7833 | 0.7794 | 0.9311 |
| DT | 0.6487 | 0.6514 | 0.6628 | 0.6487 | 0.7422 |

## Table S15. Per-class performance of the best models (P2)

| Task | Model | Class | Precision | Recall | F1 | Instances |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| S1 Relevance | BERTurk-32k | irrelevant | 0.933 | 0.917 | 0.925 | 23,945 |
| S1 Relevance | BERTurk-32k | relevant | 0.874 | 0.897 | 0.885 | 15,308 |
| S1 Relevance | BERTurk-32k | Macro average |  |  | 0.905 |  |
| S2 Building mention | BERTurk-128k | present | 0.976 | 0.975 | 0.975 | 12,487 |
| S2 Building mention | BERTurk-128k | absent | 0.961 | 0.963 | 0.962 | 8,124 |
| S2 Building mention | BERTurk-128k | Macro average |  |  | 0.969 |  |
| S3 Disaster type | BERTurk-32k | unspecified | 0.582 | 0.654 | 0.616 | 1,860 |
| S3 Disaster type | BERTurk-32k | earthquake | 0.840 | 0.852 | 0.846 | 5,145 |
| S3 Disaster type | BERTurk-32k | other | 0.938 | 0.943 | 0.941 | 1,197 |
| S3 Disaster type | BERTurk-32k | storm | 0.954 | 0.951 | 0.952 | 2,804 |
| S3 Disaster type | BERTurk-32k | multiple | 0.663 | 0.477 | 0.555 | 507 |
| S3 Disaster type | BERTurk-32k | flood | 0.953 | 0.893 | 0.922 | 2,794 |
| S3 Disaster type | BERTurk-32k | fire | 0.960 | 0.965 | 0.962 | 3,300 |
| S3 Disaster type | BERTurk-32k | Macro average |  |  | 0.828 |  |
| S4 Damage – earthquake | BERTurk-128k | 1 – undamaged | 0.974 | 0.943 | 0.958 | 316 |
| S4 Damage – earthquake | BERTurk-128k | 2 – slight | 0.901 | 0.940 | 0.920 | 319 |
| S4 Damage – earthquake | BERTurk-128k | 3 – moderate | 0.827 | 0.845 | 0.836 | 322 |
| S4 Damage – earthquake | BERTurk-128k | 4 – heavy | 0.820 | 0.769 | 0.794 | 303 |
| S4 Damage – earthquake | BERTurk-128k | 5 – collapse | 0.908 | 0.930 | 0.919 | 341 |
| S4 Damage – earthquake | BERTurk-128k | Macro average |  |  | 0.885 |  |
| S4 Damage – flood | BERTurk-32k | 1 – undamaged | 0.977 | 0.952 | 0.964 | 666 |
| S4 Damage – flood | BERTurk-32k | 2 – slight | 0.880 | 0.930 | 0.904 | 660 |
| S4 Damage – flood | BERTurk-32k | 3 – moderate | 0.895 | 0.843 | 0.868 | 669 |
| S4 Damage – flood | BERTurk-32k | 4 – heavy | 0.786 | 0.903 | 0.841 | 660 |
| S4 Damage – flood | BERTurk-32k | 5 – very heavy/unusable | 0.942 | 0.830 | 0.883 | 671 |
| S4 Damage – flood | BERTurk-32k | Macro average |  |  | 0.892 |  |
| S4 Damage – storm | BERTurk-128k | 1 – undamaged | 0.987 | 0.961 | 0.974 | 640 |
| S4 Damage – storm | BERTurk-128k | 2 – slight | 0.929 | 0.934 | 0.931 | 587 |
| S4 Damage – storm | BERTurk-128k | 3 – moderate | 0.894 | 0.910 | 0.902 | 510 |
| S4 Damage – storm | BERTurk-128k | 4 – heavy | 0.917 | 0.901 | 0.909 | 574 |
| S4 Damage – storm | BERTurk-128k | 5 – collapse | 0.914 | 0.939 | 0.926 | 542 |
| S4 Damage – storm | BERTurk-128k | Macro average |  |  | 0.928 |  |
| S4 Damage – fire | BERTurk-128k | 1 – undamaged | 0.967 | 0.939 | 0.953 | 310 |
| S4 Damage – fire | BERTurk-128k | 2 – slight | 0.927 | 0.930 | 0.928 | 300 |
| S4 Damage – fire | BERTurk-128k | 3 – moderate | 0.903 | 0.912 | 0.907 | 306 |
| S4 Damage – fire | BERTurk-128k | 4 – heavy | 0.869 | 0.828 | 0.848 | 303 |
| S4 Damage – fire | BERTurk-128k | 5 – collapse | 0.889 | 0.944 | 0.915 | 304 |
| S4 Damage – fire | BERTurk-128k | Macro average |  |  | 0.910 |  |

## Table S16. Fold-wise paired comparison of the BERTurk versions (P2)

| Task | Best | Second | Difference (mean ± SD) | Smallest – largest difference | Folds ahead | Relative improvement (%) |
| --- | --- | --- | --- | --- | --- | --- |
| S1 Relevance | BERTurk-32k (P2) | BERTurk-128k (P2) | 0.0009 ± 0.0014 | −0.0008 – +0.0024 | 3/5 | +0.9 |
| S2 Building mention | BERTurk-128k (P2) | BERTurk-32k (P2) | 0.0030 ± 0.0016 | +0.0005 – +0.0049 | 5/5 | +9.1 |
| S3 Disaster type | BERTurk-32k (P2) | BERTurk-128k (P2) | 0.0001 ± 0.0034 | −0.0027 – +0.0040 | 2/5 | +0.1 |
| S4 Damage – earthquake | BERTurk-128k (P2) | BERTurk-32k (P2) | 0.0005 ± 0.0122 | −0.0121 – +0.0179 | 2/5 | +0.5 |
| S4 Damage – flood | BERTurk-32k (P2) | BERTurk-128k (P2) | 0.0126 ± 0.0130 | −0.0084 – +0.0245 | 4/5 | +10.4 |
| S4 Damage – storm | BERTurk-128k (P2) | BERTurk-32k (P2) | 0.0019 ± 0.0084 | −0.0072 – +0.0145 | 3/5 | +2.6 |
| S4 Damage – fire | BERTurk-128k (P2) | BERTurk-32k (P2) | 0.0111 ± 0.0176 | −0.0035 – +0.0399 | 3/5 | +11.0 |

## Table S17. Mean F1 change due to the preprocessing steps, by model family

| Task | FastText-based: cleaning (P1−P0) | FastText-based: stopword (P2−P1) | BERTurk: cleaning (P1−P0) | BERTurk: stopword (P2−P1) |
| --- | ---: | ---: | ---: | ---: |
| S1 Relevance | +0.0015 | −0.0002 | −0.0004 | −0.0056 |
| S2 Building mention | +0.0043 | +0.0053 | −0.0011 | −0.0021 |
| S3 Disaster type | +0.0129 | +0.0133 | −0.0013 | −0.0089 |
| Damage – earthquake | +0.0032 | −0.0104 | +0.0002 | −0.0069 |
| Damage – flood | +0.0128 | −0.0247 | −0.0001 | −0.0232 |
| Damage – storm | +0.0055 | −0.0051 | −0.0008 | −0.0026 |
| Damage – fire | +0.0212 | +0.0013 | +0.0042 | −0.0064 |
| Mean | +0.0088 | −0.0030 | +0.0001 | −0.0079 |

## Table S18. Comparison of the task-specific models with zero-shot commercial LLMs

| Task | Metric | This study | GPT-5.5 | Gemini 3.1 Pro | Claude Opus 4.8 |
| --- | --- | ---: | ---: | ---: | ---: |
| S1 Relevance | Macro F1 | 0.905 | 0.842 | 0.831 | 0.814 |
| S2 Building mention | Macro F1 | 0.969 | 0.904 | 0.885 | 0.893 |
| S3 Disaster type | Macro F1 | 0.828 | 0.821 | 0.809 | 0.814 |
| S4 Damage – earthquake | Macro F1 | 0.885 | 0.813 | 0.796 | 0.817 |
| S4 Damage – flood | Macro F1 | 0.892 | 0.734 | 0.752 | 0.757 |
| S4 Damage – storm | Macro F1 | 0.928 | 0.875 | 0.885 | 0.898 |
| S4 Damage – fire | Macro F1 | 0.910 | 0.836 | 0.826 | 0.855 |
| S4 Damage – earthquake | QWK | 0.9673 | 0.9507 | 0.9469 | 0.9526 |
| S4 Damage – flood | QWK | 0.9689 | 0.9249 | 0.9342 | 0.9375 |
| S4 Damage – storm | QWK | 0.9786 | 0.9624 | 0.9700 | 0.9743 |
| S4 Damage – fire | QWK | 0.9732 | 0.9506 | 0.9522 | 0.9621 |

## Table S19. End-to-end performance estimated from the stage performances (P2)

| Damage task | Stage performances (S1 × S2 × S3 × S4) | Estimated end-to-end performance |
| --- | --- | ---: |
| Earthquake | 0.9098 × 0.9702 × 0.8706 × 0.8864 | 0.6811 |
| Flood | 0.9098 × 0.9702 × 0.8706 × 0.8921 | 0.6855 |
| Storm | 0.9098 × 0.9702 × 0.8706 × 0.9301 | 0.7147 |
| Fire | 0.9098 × 0.9702 × 0.8706 × 0.9105 | 0.6997 |

## Table S20. Inference times and resource usage of the text models for 1,000 texts (CPU only)

| Model | Embedding (s) | Inference (s) | Total (s) | Peak memory (MB) | Disk (MB) |
| --- | ---: | ---: | ---: | ---: | ---: |
| DT | 0.0825 | 0.0007 | 0.0832 | 7,511 | 0.14 |
| RF | 0.0819 | 0.0046 | 0.0865 | 7,516 | 6.38 |
| CatBoost | 0.0809 | 0.0047 | 0.0856 | 7,524 | 4.05 |
| LR | 0.0799 | 0.0071 | 0.0870 | 7,553 | <0.01 |
| XGBoost | 0.0799 | 0.0081 | 0.0880 | 7,535 | 2.52 |
| GB | 0.0829 | 0.0119 | 0.0948 | 7,446 | 9.69 |
| MLP | 0.0832 | 0.0218 | 0.1049 | 7,504 | 6.39 |
| k-NN | 0.0822 | 0.1539 | 0.2360 | 7,679 | 21.56 |
| LSTM | 0.0825 | 0.4111 | 0.4936 | 8,469 | 203.27 |
| GRU | 0.0814 | 0.4540 | 0.5354 | 8,453 | 152.57 |
| SVM | 0.0821 | 0.5126 | 0.5947 | 7,533 | 8.24 |
| BiLSTM | 0.0830 | 0.7742 | 0.8573 | 8,438 | 562.52 |
| BiGRU | 0.0842 | 0.8942 | 0.9784 | 8,428 | 422.11 |
| BERTurk-32k | 0.1034 | 39.0155 | 39.1189 | 2,574 | 422.26 |
| BERTurk-128k | 0.1019 | 39.2641 | 39.3660 | 2,548 | 703.51 |

## Table S21. Location extraction performance with Gemma 3 4B (synthetic test set of 303 records)

| Field | Precision | Recall | F1 |
| --- | ---: | ---: | ---: |
| Province | 0.883 | 0.556 | 0.683 |
| District | 0.852 | 0.859 | 0.855 |
| Neighborhood | 0.851 | 0.878 | 0.864 |
| Street | 0.818 | 0.918 | 0.865 |
| Building number | 0.925 | 1.000 | 0.961 |
| Mean | 0.866 | 0.842 | 0.846 |

## Table S22. Inference cost of location extraction with Gemma 3 4B on CPU (303 records)

| Metric | Value |
| --- | --- |
| Model | unsloth/gemma-3-4b-it (Gemma3ForConditionalGeneration; 4.30 billion parameters) |
| Inference library | Hugging Face Transformers 5.5.4; PyTorch 2.11.0 |
| Numerical precision | BF16; no quantization |
| Decoding | Greedy; at most 110 new tokens |
| Batch size / threads | 8 / 20 |
| Mean input / output tokens per record | 767 / 45 |
| Total inference time (s) | 2,539 |
| Mean time per record (s) | 8.38 |
| Records processed per hour | 430 |
| Peak memory (MB) | 10,942 |
| Disk (MB) | 8,202 |
| Valid JSON outputs | 303 / 303 |
