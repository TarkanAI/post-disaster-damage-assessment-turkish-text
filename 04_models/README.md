# 4. Models and hyperparameters

## Table S7. Models and their main hyperparameters

| Model | Family | Main hyperparameters |
| --- | --- | --- |
| Logistic regression (LR) | Classical machine learning | Default settings (L2 regularization, C = 1.0, lbfgs solver) |
| Decision tree (DT) | Classical machine learning | Maximum depth 200; at least 2 samples per leaf, at least 6 samples to split; best-split criterion |
| Random forest (RF) | Classical machine learning | 60 trees; maximum depth 100; at least 2 samples per leaf, at least 7 samples to split |
| Support vector machine (SVM) | Classical machine learning | RBF kernel; C = 2.0; tolerance 0.01; at most 40,000 iterations |
| k-nearest neighbors (k-NN) | Classical machine learning | k = 5; Euclidean distance; uniform weighting |
| Multilayer perceptron (MLP) | Classical machine learning | Single hidden layer with 1200 neurons; ReLU; Adam; regularization coefficient 0.03; at most 3,000 iterations |
| Gradient boosting (GB) | Classical machine learning | 100 trees; learning rate 0.1; maximum depth 8; at least 2 samples to split; subsampling 1.0 |
| XGBoost | Classical machine learning | 100 trees; learning rate 0.1; maximum depth 10; L2 = 1; row and column subsampling 1.0 |
| CatBoost | Classical machine learning | 100 iterations; learning rate 0.1; depth 10; L2 leaf = 3; feature fraction 1.0 |
| GRU / BiGRU | Recurrent (RNN) | Four recurrent layers (1024-1024-512-256), ReLU; dropout 0.2 after each layer; Adam, learning rate 1e-4; batch size 1,024; 300 epochs, the best epoch is selected by validation F1 |
| LSTM / BiLSTM | Recurrent (RNN) | Same architecture and settings as GRU / BiGRU |
| BERTurk-32k / BERTurk-128k | Transformer | End-to-end fine-tuning; AdamW, learning rate 2e-5, weight decay 0.01 (excluding layer normalization and bias terms); β₁ = 0.9, β₂ = 0.999, ε = 1e-6; training batch size 32, evaluation batch size 16; 20 epochs |
