# Country Data
Describing what's in the code/data subdirectory.

## Dependencies
- Python3.x
- Pandas -- install with `python -m pip install pandas`
- xlrd (Used by Pandas to read xlsx files) -- install with `python -m pip install xlrd`
- The data filed named: `SE4ALLEXCEL.xlsx`


## How to run
- Type `python data_converter.py` (This will create a JSON file in the directory the code is in) 

## What it does
- Selects appropriate rows to keep (Currently electricity access rural/total)
- Creates new columns that contain the time series data from a given country (These are lists of time series data -> lists of lists)
- Creates new and clean DataFrame with only 3 columns: 
    - ["COUNTRY.CODE", "ACCESS.ELECTRICITY.RURAL", "ACCESS.ELECTRICITY.TOT"]
- Converts that DataFrame into a JSON with 'records' layout (Meaning that each row of the DataFrame is a dictionary in the JSON file)