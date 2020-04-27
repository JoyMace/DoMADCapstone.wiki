# Country Data
Instructions on how to load country data from spreadsheet and combine with ISO country naming conventions. All of this is found in `/code/data/`. make sure any data that is being dealt with it being stored in `/code/data/data/`.

### Dependencies
- Python 3.x
- [pycountry](https://pypi.org/project/pycountry/) - used for getting ISO country information
- [nltk](https://pypi.org/project/nltk/) - used for finding unknown countries
- [pymongo](https://pypi.org/project/pymongo/) - save data to database
    - [more documentation](https://api.mongodb.com/python/current/installation.html)
    - There might be one dependency for this. If it says a package isn't installed run pip install [package name]. If you do encounter this please remove this line and add it to this wiki

### Running

1. python country_data_to_json.py
2. python create_country_json.py
3. python combine_data.py
4. python createdropdown_options.py
5. python save_to_mongo.py

### `country_data_to_json.py` - Convert country data csv to json
The format should be that the first column is the country names and the other columns ar statistics. The file contains only values that should go into the statistics (Generally numerical values). This will construct the `CountryData.json` file which is just a JSON representation of the spreadsheet.

Files needed:
- `data/CountryData.csv`

Output:
- `data/CountryData.json`

### `create_country_json.py` - constructing the base for each country JSON
This will collect all the information for each country that is not supplied by CountryData.csv. It will either be able to automatically find the country, ask for confirmation, or ask for the correct 3 letter country code.
The data collected includes:
 - ISO 3166 country codes, country names, continent abbreviations, continent names
 - ISO 4217 currency codes and names
 - ISO 639 language codes and names

Files needed:
 - `data/CountryData.txt`
 - `data/iso-country-info.txt`
 - `data/iso-language-codes.txt`
 - `data/iso-currency-codes.txt`

Output:
 - `data/CountryJson.json`

### `combine_data.py` - combines country generated country information
combines the general country info form `create_country_json.py` and statistic info in `ciuntry_data_to_json.py`. This is just aggregating general and statistical information.

Files needed:
- `data/CountryData.txt`

Output:
- `data/final_country_data.json`

### `create_dropdown_options.py` - create country HTML dropdown
this will create HTML dropdowns for frontend. This will create:
 - Dropdown options with all countries
 - Dropdown options for each continent containing countries in that continent
 - Search location dropdown data

Files needed:
- `data/final_country_data.json`

Output:
- `data/dropdowns/...`

### `save_to_mongo.py` - save data to MongoDB Atlas
This script will save data to Mongo. Inside the script, there is an option to either save to test or DoMAD database. make sure to set this when you run the script.

Files needed:
- `data/final_country_data.json`
