# Data Preprocessing Functions

This documentation contains a collection of data preprocessing functions that can be used for converting and encoding columns in a pandas DataFrame.

## Table of Contents
1. [Convert Timedelta Columns](#convert_timedelta_columns)
2. [Convert Datetime Columns](#convert_datetime_columns)
3. [Convert String to Integer Columns](#convert_string_to_int_columns)
4. [Convert Hours to Seconds Columns](#convert_hours_to_seconds_columns)
5. [Convert Requested Memory String to Float](#convert_req_mem_string_to_float)
6. [Label Encode Columns](#label_encode_columns)
7. [One-hot Encode Columns](#one_hot_encode_columns)
8. [One-hot Encode with 'Other'](#onehot_with_other)

<a name="convert_timedelta_columns"></a>
### Convert Timedelta Columns
```python
def convert_timedelta_columns(df, columns):
    """
    Convert a Timedelta column to integer number of seconds.
    
    Parameters:
    - df (pandas.DataFrame): The DataFrame where the Timedelta columns will be converted.
    - columns (List[str]): A list of the columns to be converted.
    """
```

<a name="convert_datetime_columns"></a>

### Convert Datetime Columns
```python
def convert_datetime_columns(df, columns):
    """
    Convert a Datetime column to integer number of seconds since UNIX epoch time.
    
    Parameters:
    - df (pandas.DataFrame): The DataFrame where the Datetime columns will be converted.
    - columns (List[str]): A list of the columns to be converted.
    """
```
<a name="convert_string_to_int_columns"></a>

### Convert String to Integer Columns
```python
def convert_string_to_int_columns(df, columns):
    """
    Convert strings to integers in pandas DataFrame columns.
    
    Parameters:
    - df (pandas.DataFrame): The DataFrame where the columns will be converted.
    - columns (List[str]): A list of the columns to be converted.
    """
```
<a name="convert_hours_to_seconds_columns"></a>

### Convert Hours to Seconds Columns
```python
def convert_hours_to_seconds_columns(df, columns):
    """
    Convert a column of hours (Float) to integer # of seconds.
    
    Parameters:
    - df (pandas.DataFrame): The DataFrame where the columns will be converted.
    - columns (List[str]): A list of the columns to be converted.
    """
```
<a name="convert_req_mem_string_to_float"></a>

### Convert Requested Memory String to Float
```python
def convert_req_mem_string_to_float(df):
    """
    Normalize the requested memory column to number of Megabytes.
    
    Parameters:
    - df (pandas.DataFrame): The DataFrame where the column will be converted.
    """
```
<a name="label_encode_columns"></a>

### Label Encode Columns
```python
def label_encode_columns(df, columns):
    """
    Label encode a categorical column in a DataFrame and save the encoding as a list in a new column.
    
    Parameters:
    - df (pandas.DataFrame): The DataFrame where the categorical columns will be encoded.
    - columns (List[str]): A list of the columns to be encoded.
    """
```
<a name="one_hot_encode_columns"></a>

### One-hot Encode Columns
```python
def one_hot_encode_columns(df, columns):
    """
    One-hot encode a categorical column in a DataFrame and save the encoding as a list in a new column.
    
    Parameters:
    - df (pandas.DataFrame): The DataFrame where the categorical columns will be encoded.
    - columns (List[str]): A list of the columns to be encoded.
    """
```
<a name="onehot_with_other"></a>

### One-hot Encode with 'Other'
```python
def onehot_with_other(df, columns, n_values):
    """
    One-hot encode a categorical column in a DataFrame and save the encoding as a list in a new column.
    This function differs from the one_hot_encode_columns function in that not all instances of a 
    feature are given a separate feature. Rather, only the n most prevalent instance in each column are
    given a feature, and the rest are gruped together as 'other'.
    
    Parameters:
    - df (pandas.DataFrame): The DataFrame where the categorical columns will be encoded.
    - columns (List[str]): A list of the columns to be encoded.
    - n_values (List[int]): A list of the n values for each column (see description above)
    
    Returns:
    - encoded_columns (dict): A dictionary with keys as the original column names and values as lists of
    encoded column names generated after one-hot encoding.
    """
```
### Helper function for onehot_with_other:

```python
def encode_other(column, instance, top_n):
    """
    A helper function for onehot_with_other. This function codes all instances not in the top n
    instances as 'other'.
    
    Parameters:
    - column (str): The name of the column being encoded
    - instance (str): The name of the instance being checked
    - top_n (List[str]): A list of the top n instances of the feature being encoded
    
    Returns:
    - str: Either the instance name or the column name + '_other'
    """
```

[Back to top](#top)