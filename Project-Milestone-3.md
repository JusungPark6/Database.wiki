# SQL Script for Schema Implementation
___

I used the tool "Forward Engineering" that made the creation of the schema much easier as I already had created the ERD model for my database. This tool generated the script to create the schema. However, I ran into an error "Error Code: 1822. Failed to add the foreign key constraint." This was fixed by ____.

<img width="895" alt="Screenshot 2023-08-15 at 7 45 24 PM" src="https://github.com/JusungPark6/Database/assets/56177373/5602c7d3-972b-4e6a-a1d6-a9f318968c72">
<img width="890" alt="Screenshot 2023-08-15 at 7 46 39 PM" src="https://github.com/JusungPark6/Database/assets/56177373/87493ec0-da78-4664-85c9-0bd131a16f4a">



Task 2: Import the Data into your Database
Using whichever method(s) you prefer, implement the data from your dataset into the database

On your project site, create a page/section that documents your approach

I then used the Table Data Import Wizard Tool to import my .csv data file into the schema I had created using the Forward Engineering Tool. Since I cut out a lot of unnecessary columns and changed columns names for clarity and normalization purposes, I made the according normalization changes in the .csv file pre-import so I didn't run into any importation problems when using the Table Data Import Wizard Tool. After the import process, I still had to clean up some data points and columns. Namely, I had created a username column that contained the usernames of all the players in the database

Include:
Description of the import method
Import code if relevant
Explanation of how you prepared your data- such as:
Did you update the data in csv or other format before import?
Did you decompose data after import?
What, if any, data changes did you have to make to address any issues?
SUBMIT: Link to the database implementation details on your project site

Task 3: Execute SQL Queries to answer one of the proposed question from Milestone 1
To demonstrate a successful database implementation, execute a SQL query to answer one of the questions from Milestone 1

Does not have to exactly match a question from Milestone 1
On your Project site, document the query 
On your Project site, document the results
Provide a brief description of the findings on the Project Site
Submit: Link to the query information on your Project Site