I will build my database from the 20 CSVs (I don't use them all) given in my Kaggle webpage for baseball data.\
Without manipulating the CSVs at all, I will import the interesting ones using MySQLWorkbench's "Table Data Import Wizard" function. \

After the importing process, I will have to do a bunch of manipulations beyond just removing/renaming certain columns. Using the team statistics CSV, I will have to create a new table with IDs for every distinct team. Similarly I need to create a new fielding positions table,  player nationality (birth country) table, and awards table. Other tables will use the primary keys of these tables. To achieve these extra tables, I will  find all the unique discrete values in these topics.

I also will remove all rows about award/HOF nominations for non-winners and anything manager related. This database will solely be about players and the winners.