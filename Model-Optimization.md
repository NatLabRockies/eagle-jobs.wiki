# Optimize Model Parameters and Features

This documentation provides a guide to using the following functions to optimize different aspects of a machine learning model:

## Table of Contents
1. [Optimize Training Window](#optimize_training_window)
2. [Optimize Testing Window](#optimize_testing_window)
3. [Optimize Numerical Features](#optimize_numerical_features)
4. [Optimize Categorical Features](#optimize_categorical_features)
5. [Average Runtime Algorithm](#average_runtime_algorithm)
6. [Optimize Recent Jobs](#optimize_recent_jobs)
7. [Similar Jobs Algorithm](#similar_jobs_algorithm)
8. [Optimize Similar Jobs](#optimize_similar_jobs)

<a name="optimize_training_window"></a>

### Optimize Training Window

```python
def optimize_training_window(df, split_times, model_type='XGBoost'):
    """
    Optimize the training window for a given model type by evaluating its performance on 
    different training window sizes.
    
    Parameters:
    - df (pd.DataFrame): The input dataframe containing the data to be used for training 
      and testing the model.
    - split_times (list): A list of split times to be used for splitting the data into 
      training and testing sets.
    - model_type (str, optional): The type of model to be used for training and evaluation. 
      Supported values are 'XGBoost', 'NN', and 'TFIDF'. Defaults to 'XGBoost'.
    
    Returns:
    - tuple: A tuple containing two dictionaries, the first with the R2 score for each 
      combination of split time and training window size, and the second with the corresponding
      RMSE values.
    """
```
<a name="optimize_testing_window"></a>

### Optimize Testing Window
```python
def optimize_testing_window(df, split_times, training_window):
    """
    Optimize the testing window for an XGBoost model by evaluating its performance 
    on different testing window sizes.
    
    Parameters:
    - df (pd.DataFrame): The input dataframe containing the data to be used for 
      training and testing the model.
    - split_times (list): A list of split times to be used for splitting the data 
      into training and testing sets.
    - training_window (int): The size of the training window to be used for 
      training the model.
    
    Returns:
    - tuple: A tuple containing two dictionaries, the first with the R2 score for 
      each combination of split time and testing window size, and the second with 
      the corresponding RMSE values.
    """
```
<a name="optimize_numerical_features"></a>

### Optimize Numerical Features
```python
def optimize_numerical_features(df, split_times, training_window, testing_window):
    """
    Optimize the numerical features used in an XGBoost model by evaluating its 
    performance on different combinations of numerical features.
    
    Parameters:
    - df (pd.DataFrame): The input dataframe containing the data to be used for 
      training and testing the model.
    - split_times (list): A list of split times to be used for splitting the 
      data into training and testing sets.
    - training_window (int): The size of the training window to be used for 
      training the model.
    - testing_window (int): The size of the testing window to be used for 
      testing the model.
    
    Returns:
    - tuple: A tuple containing two dictionaries, the first with the R2 score 
      for each combination of split time and feature set, and the second with 
      the corresponding RMSE values.
    """
```
<a name="optimize_categorical_features"></a>

### Optimize Categorical Features
```python
def optimize_categorical_features(df, split_times, training_window, testing_window, numerical_features, encoding):
    """
    Optimize the categorical features used in an XGBoost model by evaluating 
    its performance on different combinations of numerical features.

    Parameters:
    - df (pd.DataFrame): The input dataframe containing the data to be used 
      for training and testing the model.
    - split_times (list): A list of split times to be used for splitting the 
      data into training and testing sets.
    - training_window (int): The size of the training window to be used for 
      training the model.
    - testing_window (int): The size of the testing window to be used for 
      testing the model.
    - numerical_features (list): A list of numerical features to be included 
      in the model.
    - encoding (str): The encoding technique to be used for categorical 
      features. Supported values are 'label', 'onehot', and 'target'.

    Returns:
    - tuple: A tuple containing two dictionaries, the first with the R2 score 
      for each combination of split time, feature set, and encoding type, and 
      the second with the corresponding RMSE values.
    """
```

<a name="average_runtime_algorithm"></a>

### Average Runtime Algorithm
```python
def average_runtime_algorithm(train_df, user_df, n):
    """
    Calculate the average runtime of jobs for a given user based on the last 
    'n' jobs. If no user-specific jobs are available, return the mean runtime 
    of all jobs in the training dataset.
    
    Parameters:
    - train_df (pd.DataFrame): The input dataframe containing the data to be 
      used for calculating the average runtime.
    - user_df (pd.DataFrame or None): A dataframe containing user-specific 
      data. If None or empty, the function uses the overall dataset for calculations.
    - n (int): The number of last jobs to consider for calculating the average 
      runtime.
    
    Returns:
    - float: The average runtime of the last 'n' jobs, either for a specific 
      user or for the overall dataset. If the user-specific dataframe is empty 
      or None, it returns a default value of 600.
    """
```
<a name="optimize_recent_jobs"></a>

### Optimize Recent Jobs
```python
def optimize_recent_jobs(df, split_time, n_max):
    """
    Optimize the number of recent jobs considered for predicting the job 
    runtime using the average runtime algorithm. Calculate the R2 score 
    and Root Mean Squared Error (RMSE) for each value of 'n' (number of 
    recent jobs) up to 'n_max' and return dictionaries containing these values.
    
    Parameters:
    - df (pd.DataFrame): The input dataframe containing the data to be used 
      for training and testing the average runtime algorithm.
    - split_time (str): The timestamp used for splitting the data into 
      training and testing sets.
    - n_max (int): The maximum number of recent jobs to consider for 
      optimizing the average runtime algorithm.
    
    Returns:
    - tuple: A tuple containing two dictionaries, the first with the R2 score 
      for each value of 'n' (number of recent jobs) up to 'n_max', and the 
      second with the corresponding RMSE values.
    """
```
<a name="similar_jobs_algorithm"></a>

### Similar Jobs Algorithm
```python
def similar_jobs_algorithm(train_df, user_jobs, job_row, n):
    """
    Calculate the average runtime of 'n' most similar jobs for a given job 
    using the Euclidean distance as a similarity measure. If there are less 
    than 'n' similar jobs available, consider all available jobs. If no 
    user-specific jobs are available, return the mean runtime of all jobs in 
    the training dataset.
    
    Parameters:
    - train_df (pd.DataFrame): The input dataframe containing the data to 
      be used for calculating the average runtime of similar jobs.
    - user_jobs (tuple or None): A tuple containing two arrays, the first 
      with feature values of the user-specific jobs, and the second with 
      the corresponding job indices. If None, the function uses the overall 
      dataset for calculations.
    - job_row (np.array): A numpy array containing the feature values of the 
      job for which the average runtime of similar jobs is to be calculated.
    - n (int): The number of most similar jobs to consider for calculating 
      the average runtime.
    
    Returns:
    - float: The average runtime of 'n' most similar jobs for the given job 
      for a specific user. If no user-specific jobs are available, it returns 
      the mean runtime of all jobs in the training dataset.
    """
```
<a name="optimize_similar_jobs"></a>

### Optimize Similar Jobs
```python
def optimize_similar_jobs(df, split_time, n_max):
    """
    Optimize the number of most similar jobs to consider for the similar_jobs_algorithm 
    up to 'n_max', considering a single testing window and a fixed training window.

    - df (pd.DataFrame): The input dataframe containing the data to be used for 
      optimizing the number of similar jobs.
    - split_time (str or pd.Timestamp): The time at which the dataset is split 
      into training and testing sets.
    - n_max (int): The maximum number of similar jobs to consider for optimization.

    Returns:
    - r2_dict (dict): A dictionary with keys as the number of similar jobs and 
      values as the corresponding r2 scores.
    - rmse_dict (dict): A dictionary with keys as the number of similar jobs and 
      values as the corresponding RMSE values.
    """
```

[Back to top](#top)