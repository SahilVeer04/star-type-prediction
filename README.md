# Star Type Prediction

## Goal
Predict 6 star types from temperature, luminosity, radius and absolute magnitude.

## Data
"Star dataset to predict star types" from Kaggle: 240 stars, 40 of each type.

## Method
- Checked for missing values and duplicates (none found)
- Cleaned star colour names (19 spellings grouped into 7 colours)
- Plotted a Hertzsprung-Russell diagram
- Trained a Random Forest on the four numeric features (80/20 stratified split)

## Results
- Test accuracy: 100% (48 stars)
- 5-fold cross-validation on the training data: 100%
- Most important feature: radius, followed by absolute magnitude

![HR diagram](hr_diagram.png)
![Confusion matrix](confusion_matrix.png)
![Feature importance](feature_importance.png)

## Limitations
The dataset is small, balanced and the types are well separated,
so performance on real survey data is likely to be lower.

## How to run
    pip install -r requirements.txt
    jupyter notebook StarType_Prediction.ipynb
