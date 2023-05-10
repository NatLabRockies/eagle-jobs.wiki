# Feature Selection and Data Manipulation Functions

This documentation provides a guide to using the following functions to manipulate data and select features for a machine learning model:

## Table of Contents
1. [Select Features](#1-select-features)
2. [Group Data by Feature](#2-group-data-by-feature)
3. [Split by Submit Time](#3-split-by-submit-time)
4. [Select Time Window](#4-select-time-window)
5. [Get Recent Jobs](#5-get-recent-jobs)
6. [Normalize Columns](#6-normalize-columns)
7. [Get Similar Jobs](#7-get-similar-jobs)
8. [Train Test Split](#8-train-test-split)

<a name="1-select-features"></a>

### Select Features

```python
def select_features(df: pd.DataFrame, features: List[str], hashed: bool = False, encodings: Optional[List[str]] = None) -> pd.DataFrame:
    '''
    Filter a pandas DataFrame based on selected features and optional hashing or encoding.
    
    Encodings are provided as a list of options (label encoding, one-hot encoding, and/or embedding).
    
    Parameters:
    - df (pandas.DataFrame): The pandas DataFrame to be filtered.
    - features (List[str]): A list of the selected features.
    - hashed (Boolean): Whether to retrieve hashed features. Default is False.
    - encodings (List[str]): A list of encoding types to retrieve. Default is None.
    
    Returns:
    - pandas.DataFrame: The filtered pandas DataFrame.
    '''
```
<a name="2-group-data-by-feature"></a>

### Group Data by Feature
```python
def group_data_by_feature(df: pd.DataFrame, feature: str) -> dict:
    '''
    Group a pandas DataFrame by a feature.
    
    Parameters:
    - df (pandas.DataFrame): The DataFrame to be grouped.
    - feature (str): The name of the column to group the DataFrame by.
    
    Returns:
    - dict: A dictionary of DataFrames, where the keys are the unique values in the 
    specified column and the values are the corresponding DataFrames grouped by those values.
    '''
```
<a name="3-split-by-submit-time"></a>

### Split by Submit Time
```python
def split_by_submit_time(df: pd.DataFrame, submit_time: int or float) -> Tuple[pd.DataFrame, pd.DataFrame]:
    '''
    Split a pandas DataFrame by a submission time.
    
    This functioon takes a pandas DataFrame and an integer as input parameters.
    It splits the DataFrame into two DataFrames, where one DataFrame has all rows
    where the value in the 'submit_time' column is less than or equal to the integer
    and one DataFrame where the value in the 'submit_time' column is greater than
    the integer.
    
    Parameters:
    - df (pandas.DataFrame): The DataFrame to be split.
    - submit_time (int or float): The submission time used to split the DataFrame. It is a float
    if it has been normalized.
    
    Returns:
    - Tuple (pandas.DataFrame, pandas.DataFrame): A tuple of two DataFrames, where the first 
    one contains the rows where the value in the 'submit_time' column is less than or equal to 
    the input integer and the second one contains the rows where the value in the 'submit_time' 
    column is greater than the input integer.
    '''
```
<a name="4-select-time-window"></a>

### Select Time Window
```python
def select_time_window(df: pd.DataFrame, start_time: int or float, end_time: int or float) -> pd.DataFrame:
    '''
    Select the rows in a pandas DataFrame where submit_time is between start_time and end_time.
    
    Parameters:
    - df (pandas.DataFrame): The DataFrame where the rows need to be selected.
    - start_time (int or float): The start time used to filter the DataFrame (# of seconds since UNIX Epoch time,
    may be normalized).
    - end_time (int or float): The end time used to filter the DataFrame (# of seconds since UNIX Epoch time, 
    may be normalized).
    
    Returns:
    - pandas.DataFrame: A DataFrame that contains only the rows where the value in the
    'submit_time' column is greater than or equal to start_time and less than or equal to
    end_time.
    '''
```
<a name="5-get-recent-jobs"></a>

### Get Recent Jobs
```python
def get_recent_jobs(df: pd.DataFrame, feature: str, feature_value: str, t: int or float, n: int) -> pd.DataFrame:
    '''
    Get the n most recent jobs for a pandas DataFrame, filtered by a feature, submitted before time t.
    
    This function takes a pandas DataFrame, a feature, a feature value, a time t, and a 
    number of jobs n as input and returns the most recent n jobs from that feature, with the  
    feature value, submitted before time t. For this function to work correctly, the DataFrame
    must be sorted by submit time.
    
    Parameters:
    - df (pandas.DataFrame): The DataFrame containing the jobs.
    - feature (str): The feature (user/account/group) we are filtering with.
    - feature_value (str): The user/account/group whose recent jobs need to be selected.
    - t (int or float): The time (# of seconds since UNIX epoch time) before which the jobs were submitted. It
    is a flat if it has been normalized.
    - n (int): The number f recent jobs that need to be selected.
    
    Returns:
    - pandas.DataFrame: A DataFrame that contains the most recent n jobs from the user,
    submitted before time t.
    '''
```
<a name="6-normalize-columns"></a>

### Normalize Columns
```python
def normalize_columns(df: pd.DataFrame, columns: List[str], method: str = "StandardScaler") -> Tuple[pd.DataFrame, StandardScaler, MinMaxScaler or RobustScaler]:
    '''
    Normalize a set of columns in a Pandas DataFrame using sklearn StandardScaler, MinMaxScaler, or RobustScaler.
    
    Parameters:
    - df (pd.DataFrame): The pandas DataFrame.
    - columns (List[str]): List of columns to normalize.
    - method (str): Method of normalization. Can be either "StandardScaler", "MinMaxScaler", or "RoobustScaler". 
    Default is "StandardScaler".
    
    Returns:
    - Tuple[pd.DataFrame, StandardScaler, MinMaxScaler, or RobustScaler]: Tuple of DataFrame with normalized columns and the scaler 
    object used for normalization.
    '''
```
<a name="7-get-similar-jobs"></a>

### Get Similar Jobs
```python
def get_similar_jobs(df: pd.DataFrame, job_id: int, similarity_threshold: float = 0.8) -> pd.DataFrame:
    '''
    As compared to a specific job in a pandas DataFrame, retrieve the n most similar jobs.
    
    For best results, the features should be normalized. Results can be filtered by a feature value 
    (e.g. for a single user). Features can be weighted to adjust their relative importance in the 
    similarity calculation. The order of the returned jobs is indeterminate.
    
    Parameters:
    - df (pd.DataFrame): The DataFrame containing all the jobs.
    - job_index (int): The index of the job to compare with other jobs.
    - features (List[str]): A list of the features to use in the similarity calculation.
    - n (int): The number of similar jobs to return. Default is 1.
    - weights (Optional[List[float]]): A list of weights to apply to each feature. Default is None.
    - filter_feature (Optional[str]): The feature used to filter the results. Default is None.
    - filter_feature_val (Optional[str]): The value of the filter feature. Default is None.
    
    Returns:
    - pd.DataFrame: A DataFrame containing the similarity scores between the specified job and
    all other jobs in the DataFrame.
    '''
```
<a name="8-train-test-split"></a>

### Train Test Split
```python
def train_test_split(df: pd.DataFrame, split_time: int or float) -> Tuple[pd.DataFrame, pd.DataFrame]:
    '''
    Split a pandas DataFrame by a specific split time.
    
    This functioon takes a pandas DataFrame and a split time as input parameters.
    It splits the DataFrame into two DataFrames, where one DataFrame has all rows
    where the value in the 'end_time' column is less than or equal to the split time
    and one DataFrame where the value in the 'submit_time' column is greater than
    the split time. This simulates a real situation, where we can know the run time
    of jobs that have already ended by the split time, and use this knowledge to
    predict the runtime of jobs that are submitted after the split time.
    
    Parameters:
    - df (pandas.DataFrame): The DataFrame to be split.
    - split_time (int or float): The time used to split the DataFrame. It is a float
    if it has been normalized.
    
    Returns:
    - Tuple (pandas.DataFrame, pandas.DataFrame): A tuple of the train and test dataframes
    '''
```

[Back to top](#top)