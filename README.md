# Plant Disease Recognition System

## Overview
This project is a deep learning–based Plant Disease Recognition System built with TensorFlow and Streamlit. The model classifies plant leaf images into multiple disease categories and healthy classes using a Convolutional Neural Network (CNN).

## Features
- Plant leaf disease classification from uploaded images
- Streamlit web application interface
- TensorFlow/Keras deep learning model
- Supports 38 plant disease/health classes
- Image upload and real-time prediction

## Project Structure

```text
.
├── Plant_disease (2).ipynb    # Model training notebook
├── plant_app.py               # Streamlit application
├── trained_model.h5           # Trained TensorFlow model (required)
├── leaf.jpg                   # Home page image (required)
└── README.md
```

## Dataset
The training notebook uses the PlantVillage/New Plant Diseases Dataset downloaded from Kaggle.

Dataset classes include:
- Apple diseases
- Cherry diseases
- Corn diseases
- Grape diseases
- Orange diseases
- Peach diseases
- Pepper diseases
- Potato diseases
- Strawberry diseases
- Tomato diseases
- Healthy plant classes

Total Classes: **38**

## Model Architecture
The notebook builds a CNN-based image classification model using:
- TensorFlow / Keras
- Convolutional layers
- Batch Normalization
- Pooling layers
- Dense layers
- Dropout regularization
- Early Stopping
- ReduceLROnPlateau

## Installation

### Clone Repository
```bash
git clone <repository-url>
cd plant-disease-recognition
```

### Install Dependencies
```bash
pip install tensorflow streamlit numpy
```

## Running the Application

Ensure the following files are available:
- `trained_model.h5`
- `leaf.jpg`

Start the Streamlit app:

```bash
streamlit run plant_app.py
```

Open the URL displayed in the terminal (usually http://localhost:8501).

## How to Use
1. Launch the Streamlit application.
2. Select **Disease Recognition** from the sidebar.
3. Upload a plant leaf image.
4. Click **Predict**.
5. View the predicted disease category.

## Training
The complete training workflow is available in:

```text
Plant_disease (2).ipynb
```

The notebook performs:
1. Dataset loading
2. Data preprocessing
3. Model creation
4. Model training
5. Validation
6. Performance evaluation
7. Model saving

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Streamlit
- Matplotlib
- Pandas
- Seaborn

## Future Improvements
- Disease treatment recommendations
- Confidence score display
- Model explainability (Grad-CAM)
- Mobile deployment
- API integration

## License
This project is intended for educational and research purposes.
