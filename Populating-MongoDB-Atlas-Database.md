To import data into a MongoDB Atlas Database, you will need:
- Mongo shell
- Have the Mongo shell bin folder in your path environment variable (For Windows that is, for Mac/Linux it may be different)
- IP Access to the cluster (Check on the MongoDB Atlas dashboard by looking at the Network Access, link should be on the left under the Security section)
- Primary Host Address (Typically there's 3 hosts that make up the cluster)
- Database name
- Collection name
- File type/name (if it's a JSON, you may want to specify the layout of the JSON, with the country data, we used a jsonArray layout)
- Username (different from the login username)
- Password

Use the 'mongoimport' command from the command line and specify the options. For the country data, we used the following command:

`mongoimport --host <primary host address> --db <db name> --collection countries --drop --type json --file country_electricity.json --jsonArray --authenticationDatabase admin --ssl --username <username> --password <password>`

(Note that the --drop option means we overwrite the previous collection, instead of adding to it)

We highly recommend this video tutorial by MongoDB themselves:
https://www.youtube.com/watch?v=tpz-6Trd1UI