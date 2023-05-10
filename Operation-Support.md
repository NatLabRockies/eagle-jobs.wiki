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
def select_time_window(df: pd.DataFrame, start_time:int or float, end_time: int or float) -> pd.DataFrame:
    '''
    Select a time window from a pandas DataFrame.
    
    This function takes a pandas DataFrame and two integers as input parameters.
    It returns a DataFrame with all rows where the value in the 'submit_time' column
    is between the start_time and end_time (inclusive).
    
    Parameters:
    - df (pandas.DataFrame): The DataFrame to be filtered.
    - start_time (int or float): The starting time of the time window. It is a float
    if it has been normalized.
    - end_time (int or float): The ending time of the time window. It is a float
    if it has been normalized.
    
    Returns:
    - pandas.DataFrame: The filtered DataFrame containing rows within the specified time window.
    '''
```
<a name="5-get-recent-jobs"></a>

### Get Recent Jobs
```python
def get_recent_jobs(df: pd.DataFrame, days: int) -> pd.DataFrame:
    '''
    Retrieve jobs from a pandas DataFrame that were submitted within the last 'days' days.
    
    Parameters:
    - df (pandas.DataFrame): The DataFrame containing job data.
    - days (int): The number of days to look back.
    
    Returns:
    - pandas.DataFrame: The filtered DataFrame containing jobs submitted within the specified number of days.
    '''
```
<a name="6-normalize-columns"></a>

### Normalize Columns
```python
def normalize_columns(df: pd.DataFrame, columns: List[str], method: str = 'min_max') -> pd.DataFrame:
    '''
    Normalize specified columns in a pandas DataFrame using a specified method.
    
    Parameters:
    - df (pandas.DataFrame): The DataFrame containing the columns to be normalized.
    - columns (List[str]): A list of column names to be normalized.
    - method (str): The normalization method to be applied. Supported values are 'min_max' and 'z_score'. Defaults to 'min_max'.
    
    Returns:
    - pandas.DataFrame: The DataFrame with the specified columns normalized.
    '''
```
<a name="7-get-similar-jobs"></a>

### Get Similar Jobs
```python
def get_similar_jobs(df: pd.DataFrame, job_id: int, similarity_threshold: float = 0.8) -> pd.DataFrame:
    '''
    Retrieve jobs from a pandas DataFrame that are similar to a specified job based on a similarity threshold.
    
    Parameters:
    - df (pandas.DataFrame): The DataFrame containing job data.
    - job_id (int): The job ID to find similar jobs for.
    - similarity_threshold (float): The similarity threshold to use for determining similar jobs. Defaults to 0.8.
    
    Returns:
    - pandas.DataFrame: The filtered DataFrame containing jobs similar to the specified job based on the similarity threshold.
    '''
```
<a name="8-train-test-split"></a>

### Train Test Split
```python
def train_test_split(df: pd.DataFrame, split_time: int or float) -> Tuple[pd.DataFrame, pd.DataFrame]:
    '''
    Split a pandas DataFrame into training and testing sets based on a split time.
    
    Parameters:
    - df (pandas.DataFrame): The DataFrame to be split.
    - split_time (int or float): The time used to split the DataFrame. It is a float
    if it has been normalized.
    
    Returns:
    - Tuple (pandas.DataFrame, pandas.DataFrame): A tuple of two DataFrames, where the first one contains the rows
    where the value in the 'submit_time' column is less than or equal to the split_time, and the second one contains the rows where the value in the 'submit_time' column is greater than the split_time.
    '''
```

[Back to top](#top)