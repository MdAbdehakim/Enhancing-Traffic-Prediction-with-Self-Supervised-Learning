# Enhancing Traffic Prediction with Self-Supervised Learning

This project focuses on improving traffic flow prediction using Self-Supervised Learning techniques. It leverages SimCLR (Simple Contrastive Learning of Visual Representations) for pre-training a Graph Convolutional Network (GCN) combined with Long Short-Term Memory (LSTM) units.

## Project Overview

The core objective is to forecast traffic conditions by learning meaningful representations from unlabelled data before fine-tuning on specific traffic prediction tasks.

### Key Components

1.  **Data Processing**: 
    - Loads traffic data (train, validation, test).
    - Uses sliding window technique to create sequences for time series forecasting.
    - Transforms data into PyTorch tensors and DataLoaders.

2.  **Data Augmentation**:
    - Applies noise injection, scaling, and time-shifting to improve model generalization.

3.  **Model Architecture**:
    - **GCN-LSTM**: Combines Graph Convolutional Networks to capture spatial dependencies and LSTMs for temporal dependencies.
    - **SimCLR**: Used for self-supervised pre-training of the encoder.

4.  **Training Pipeline**:
    - **Pre-training**: SimCLR with NT-Xent loss.
    - **Evaluation**: Linear evaluation of learned representations.
    - **Fine-tuning**: Training the full model for the specific traffic flow prediction task.

## Files

- `Traffic_Prediction_with_Self_Supervised_Learning.ipynb`: The main Jupyter Notebook containing the code for data processing, model definition, training, and evaluation.
- `Enhancing Traffic Prediction with Self-Supervised Learning.pptx`: Presentation slides describing the project.

## Getting Started

1.  Clone the repository.
2.  Open the Jupyter Notebook `Traffic_Prediction_with_Self_Supervised_Learning.ipynb`.
3.  Ensure you have the necessary dependencies installed (PyTorch, NumPy, Matplotlib, Seaborn).
4.  Run the cells to execute the training and evaluation pipeline.

## Author

MdAbdehakim
