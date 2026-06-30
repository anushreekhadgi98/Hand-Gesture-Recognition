# Hand Gesture Recognition using Support Vector Machine (SVM)

## Overview

This project implements a Hand Gesture Recognition system using the Support Vector Machine (SVM) algorithm. The model classifies different hand gestures from images, enabling gesture-based human-computer interaction.

## Objective

Develop a machine learning model that accurately recognizes and classifies hand gestures from image data using Support Vector Machine (SVM).

## Dataset

- **Dataset:** LeapGestRecog
- **Source:** Kaggle
- **Link:** https://www.kaggle.com/datasets/gti-upm/leapgestrecog

### Gesture Classes

- Palm
- L
- Fist
- Fist Moved
- Thumb
- Index
- OK
- Palm Moved
- C
- Down

## Technologies Used

- Python
- Jupyter Notebook
- OpenCV
- NumPy
- Scikit-learn
- Matplotlib

## Machine Learning Algorithm

- Support Vector Machine (SVM)
- Kernel: Linear

## Project Workflow

1. Import required libraries
2. Load hand gesture images
3. Resize images to 64 × 64 pixels
4. Convert images to grayscale
5. Flatten images into feature vectors
6. Assign gesture labels
7. Perform train-test split
8. Train the SVM classifier
9. Predict gesture classes
10. Evaluate model performance

## Project Structure

```
Hand-Gesture-Recognition/
│
├── week4.ipynb
├── README.md
├── requirements.txt
├── hand_gesture_svm.pkl
└── images/
```

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/Hand-Gesture-Recognition.git
```

Install the required packages:

```bash
pip install -r requirements.txt
```

## Usage

1. Download the LeapGestRecog dataset.
2. Update the dataset path in the notebook.
3. Run all notebook cells.
4. Train the SVM model.
5. Test the model on hand gesture images.

## Results

The SVM model was successfully trained to classify multiple hand gesture classes using image preprocessing and supervised machine learning techniques.

**Model Evaluation**

- Algorithm: Support Vector Machine (SVM)
- Kernel: Linear
- Train-Test Split: 80:20
- Accuracy: **(Add your accuracy here after evaluation)**

## Future Improvements

- Use Histogram of Oriented Gradients (HOG) features.
- Train on all participant folders (00–09).
- Experiment with RBF kernel.
- Compare SVM with Random Forest and K-Nearest Neighbors.
- Build a real-time webcam-based gesture recognition system.

## Author

**Anushree Khadgi**

## License

This project is developed for educational and internship purposes.