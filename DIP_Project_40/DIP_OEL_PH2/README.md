# Digital Image Processing - OEL Project (PH2 Dataset)

This project implements an automated pipeline for skin lesion segmentation and classification using the PH2 Dataset.

## Project Structure

- `DIP_OEL_Solution.ipynb`: The main Jupyter Notebook containing all the code and analysis.
- `requirements.txt`: List of Python dependencies.

## Setup Instructions

### 1. Install Dependencies
Run the following command to install the required libraries:
```bash
pip install -r requirements.txt
```

### 2. Dataset Configuration
You need to download the PH2 dataset and place it in the project directory. The notebook expects the following directory structure:

```
DIP_OEL_PH2/
│
├── DIP_OEL_Solution.ipynb
├── requirements.txt
│
└── PH2Dataset/
    ├── PH2_dataset.xlsx  <-- The Excel file with labels
    └── PH2_Dataset_images/
        ├── imd002/
        │   ├── imd002_Dermoscopic_Image/
        │   │   └── imd002.bmp
        │   └── imd002_lesion/
        │       └── imd002_lesion.bmp
        ├── imd003/
        └── ...
```

### 3. Running the Project
Open the notebook using Jupyter Lab or VS Code:
```bash
jupyter lab DIP_OEL_Solution.ipynb
```
Or simply open it in VS Code.

## Features
1. **Segmentation**:
   - Hair removal using BlackHat morphology.
   - Otsu's thresholding for lesion segmentation.
   - Evaluation metrics: Accuracy, Sensitivity, Specificity, Dice Coefficient.

2. **Classification**:
   - Feature extraction (Color, Shape).
   - Machine Learning models (SVM, Random Forest, KNN).
   - 80/20 Train/Test split.

## Notes
- Ensure the Excel file path in the notebook matches your local file name.
- If you don't have the dataset yet, the notebook includes fallback code to run a demonstration with dummy data (for the classification part).
