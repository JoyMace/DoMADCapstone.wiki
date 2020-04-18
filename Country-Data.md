# Country Data
Describing what's in the code/data subdirectory.

## Dependencies
- Python3.x
- Pandas -- install with `python -m pip install pandas`
- Numpy -- install with `python -m pip install numpy`
- Jupyter Notebook -- works best via Anaconda (Numpy and Pandas should be installed by default in the Anaconda environment)

## Making the country statistics data file
- Type `python create_electricity_json.py` (This will create a JSON file in the output folder) 

## What create_electricity_json.py does
- Reads in the given data to a data frame
- Drops all rows pertaining to non-countries (i.e. regions like "Northern America", and demographics like "High income")
- Drops all rows that show data that isn't rural electricity access or total electricity access
- Write new data frame with correct country names to fit the country mongoose schema
- Write out the data frame as a JSON with 'record' orientation (In Mongo terms, as a JSON Array)
- Read it back in as a string to add the statistics properly
- Rewrite JSON with the correct representation of the country statistics

## Making all country names the same
The code for doing this is largely hard-coded, so please adapt it to your needs.
- Run Jupyter Notebook from Anaconda Prompt using the `jupyter notebook` command
- Navigate to correct directory
- Open up the "Making_HTML_Country_Lists.ipynb" notebook
- Run the cells