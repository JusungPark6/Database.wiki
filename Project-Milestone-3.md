# SQL Script for Schema Implementation
___

## Creating the Schema

I used the tool "Forward Engineering" that made the creation of the schema much easier as I already had created the ERD model for my database. This tool generated the script to create the schema. However, I ran into an error "Error Code: 1822. Failed to add the foreign key constraint." This was fixed by making sure the attributes in my schema were referencing the correct attributes in other tables through the foreign keys. [Here](https://github.com/JusungPark6/Database/blob/main/schema_creation_script.sql) is the script that was created using the Forward Engineering Tool and what I used to create the database.

<img width="895" alt="Screenshot 2023-08-15 at 7 45 24 PM" src="https://github.com/JusungPark6/Database/assets/56177373/5602c7d3-972b-4e6a-a1d6-a9f318968c72">
<img width="890" alt="Screenshot 2023-08-15 at 7 46 39 PM" src="https://github.com/JusungPark6/Database/assets/56177373/87493ec0-da78-4664-85c9-0bd131a16f4a">



## Data Implementation

I then used the Table Data Import Wizard Tool to import my .csv data file into the schema I had created using the Forward Engineering Tool. Since I cut out a lot of unnecessary columns and changed columns names for clarity and normalization purposes, I made the according normalization changes in the .csv file pre-import so I thought I wouldn't run into any importation problems when using the Table Data Import Wizard Tool.
 
<img width="541" alt="Screenshot 2023-08-23 at 4 01 12 PM" src="https://github.com/JusungPark6/Database/assets/56177373/adf7851f-9062-4190-95c1-10d4540dc869">

However, I ran into a plethora of problems using the Table Data Import Wizard Tool.

Initially, I ran into the tool crashing every time I attempted to use the tool to import the .csv file. I fixed this my drastically reducing the amount of data points my .csv file had, which was very unfortunate, but the dataset had over 48,000 entities and I figured reducing the amount so that the tool would work would be a more effective trade-off than manually importing each one.

I then ran into this error: "Unhandled exception: 'ascii' codec can't decode byte 0xef in position 0: ordinal not in range(128)" and using this (https://stackoverflow.com/questions/71992180/mysql-error-unhandled-exception-ascii-codec-cant-decode-byte-0xef-in-positi) post for advice, I downloaded CotEditor to convert my .csv file into ASCII format. I also changed the import setting such that "," was the delimiter instead of the default ";" and the line endings to LF which is the default line ending in MacOS/Linux as opposed to CRLF, which was the default setting for the import tool and the Windows default setting. I then used the Table Data Import Wizard Tool and managed to import all the data into MySQL.

<img width="796" alt="Screenshot 2023-08-23 at 4 01 28 PM" src="https://github.com/JusungPark6/Database/assets/56177373/fb5128a1-1552-4df1-b602-61d058c781b0">

<img width="792" alt="Screenshot 2023-08-23 at 4 01 36 PM" src="https://github.com/JusungPark6/Database/assets/56177373/09f86159-00be-4cb0-bffc-d2087bede982">

<img width="200" alt="Screenshot 2023-08-23 at 4 18 48 PM" src="https://github.com/JusungPark6/Database/assets/56177373/8f9c9486-e6af-4780-bece-84eed26c6934">

After the import process, I still had to clean up some data points and columns. I had created a username attribute that contained the usernames of all the players in the database, which included all the black players and white players, with no duplicate players. Then, I created scripts to import all the data accordingly into the tables that I had created with the schema creation tool. I had to modify the column types for `result` and `moves` in the table `Game_details` as the original types I had created the columns as was not big enough to fit the data that was being imported into them. The queries used can be found [here](https://github.com/JusungPark6/Database/blob/main/DataImportScript.sql).

<img width="176" alt="Screenshot 2023-08-26 at 5 59 11 PM" src="https://github.com/JusungPark6/Database/assets/56177373/c2afe5b3-8090-4f4c-8868-578c182b4e3d">
<img width="213" alt="Screenshot 2023-08-26 at 5 59 02 PM" src="https://github.com/JusungPark6/Database/assets/56177373/591d76e2-3e86-447f-bdfc-912999f6b58e">
<img width="669" alt="Screenshot 2023-08-26 at 5 58 50 PM" src="https://github.com/JusungPark6/Database/assets/56177373/3d21a7de-7c4e-4cbe-acdd-3a3ac82a83d0">


## SQL Query Execution

A question I had asked in Milestone 1 was: In games between players rated above 2400, which opening after white played d4 did black have the greatest win rate with?

With the help of online resources, SQL documentation, and ChatGPT, I used [this](https://github.com/JusungPark6/Database/blob/main/Milestone1query.sql) query to find the answer to that question.

<img width="851" alt="Screenshot 2023-08-26 at 6 15 53 PM" src="https://github.com/JusungPark6/Database/assets/56177373/d281b585-5537-4078-b86e-605f5788426b">

Right now the query outputs the most winning response to white playing d4 as the first move, which is d5. It also outputs the total number of games played in the database with a 1. d4 d5 start, as well as how many of those games resulted in black winning, and the winning percentage of black if this opening is played.