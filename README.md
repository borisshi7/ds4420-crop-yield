# Crop yield prediction - DS 4420 Project

## How to run it
Run the `proj.ipynb` directly. The dataset is included in this repo, so no need to download anything else. The original dataset is the [crop yield prediction dataset](https://www.kaggle.com/datasets/patelris/crop-yield-prediction-dataset) from Kaggle. 

```
crop_yield = pd.get_dummies(crop_yield_group_mean, columns=['Area', 'Item'], dtype=int)
# crop_yield = pd.get_dummies(crop_yield, columns=['Area', 'Item'], dtype=int)
```

This code is included in the second block. Uncommenting only the **first** line runs the model on the dataset **WITH** cleaned data (repeated rows merged). Uncommenting only the **second** line runs the model on the dataset **WITHOUT** cleaned data. Details are in the project report. 

`w1, b1, w2, b2, losses, y_hat_test = training(3000, 0.01)` (code block 12) is where I adjusted the hyper parameters. I experimented on both 2000 epochs and 3000 epochs, and discussed about the difference in the model performance in the report. 

Whenever there's a change in code, please "run all". This ensures consistent results produced by the random number generator. 

## Introduction and Motivation
In this project, I investigated the approach of using a multilayer perceptron to predict a country's crop yield for a given year based on its average temperature, average rainfall amount, and the amount of pesticides sprayed. Predicting crop yield has always been an important matter. It's important to know the crop yield based on the current amount of pesticides sprayed to adjust the amount of pesticides that will be sprayed in the future to increase the crop yield. The country itself can plan to import or export crops based on the predicted crop yield for the year. 