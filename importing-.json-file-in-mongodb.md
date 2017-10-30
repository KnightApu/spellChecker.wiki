Links:
//1st link describes all. This helped.
https://zaiste.net/posts/importing_json_into_mongodb/

cd to the directory where there is json file. and then write following mongoimport command.

mongoimport --db <db-name> --collection <coll-name> --type json --file seed.json --jsonArray

mongoimport --db apuBase --collection restaurants --drop --file BengaliDictionary.json --jsonArray


Other Helpful link:

https://stackoverflow.com/questions/30380751/importing-json-from-file-into-mongodb-using-mongoimport

https://docs.mongodb.com/getting-started/shell/import-data/

