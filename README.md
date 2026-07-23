# AI\_ML\_Course\_Practical\_Application\_1



This is a repository for the Practical Application 2 in Module 11 of Berkeley Haas AI/ML Course



### 1\. Project Title: What drives the Price of a Car?

* This application reads the data from vehicles.csv, performs data preparation, data cleanup, builds a variety of supervised learning models, and provides the recommendations of the best model as well as the biggest driving factors of the used car prices.

### 2\. Notebook link

* The link for the notebook file: https://github.com/chinarkulkarni/AI_ML_Course_Practical_Application_2/blob/main/prompt_II.ipynb

### 3\. Data Overview:

* The spreadsheet data/vehicles.csv comes from Kaggle.
* It provides a list of vehicles from a used car dealership, along with a wide range of factors that could affect the price of the used cars.
* The price column is the result column that denotes the actual selling price of the used car, and is the field that we have tried to predict based on the factors provided.

### 4\. Data Analysis methodology:

* The data is read, cleaned up and analyzed using the python libraries Pandas, Seaborn and NumPy.
* Data cleanup for missing fields is done using fillna() and dropna() methods of the Pandas library.
* Various Bar charts, Heatmaps and Boxplots are plotted to observe the trends of the fields like year, odometer, condition, title status, etc.

### 5\. Data Modeling Techniques Used:

#### * Multiple Linear Regression
#### * Polynomial Feature Engineering
#### * Sequential Feature Selection
#### * Scaled Ridge Regression with GridSearch Hyperparameters
#### * Scaled Lasso Regression

### 6\. Here are the findings made during the data analysis:

* The Ridge Regression with Alpha = 0.1 was determined to be the best model for price prediction.
* Lasso Regression also provided equally good results, however the objective did not converge with the default number of iterations of 1000. Hence, it was deemed to be highly complex with a large number of iterations required for convergence.
* Here are the biggest determining factors for the used car price:

  #### * Year
  #### * Cylinders
  #### * Odometer
  #### * Fuel
  #### * Transmission
  #### * Size
  #### * Drive
  #### * Type

