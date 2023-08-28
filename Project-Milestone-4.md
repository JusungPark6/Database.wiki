# Database: Chess Game Visualizer
___

<img width="899" alt="Screenshot 2023-08-28 at 6 33 13 PM" src="https://github.com/JusungPark6/Database/assets/56177373/fe622543-efe9-40dd-b83f-3d03b323c698">

## Database Features and Enhancements: frontend and visualization
___
Since my database contained a bunch of information of chess games, I wanted a way for the chess games to be visualized cleanly on a frontend platform. Since my database contained the list of moves, I knew if I could implement a pgn chess game reader/viewer, I would be able to use that data to display onto an already set up pgn system to visualize the games. However, I ran into trouble as the only one I could find that talked about implementing such a system into one's own frontend had a very confusing documentation, and very little of it ([website](https://www.lutanho.net/pgn/pgnviewer.html)). 

I created an Ubuntu instance on EC2 and an Amazon RDS database which I then linked with my EC2 instance. I changed the security settings by adding an inbound rule which allowed the database and instance to be accessed from other IP addresses. This was critical in connecting the RDS to MySQL Workbench, which was something I had a lot of trouble with at the start of the project.

**The whole process of creating and setting up my RDS and linking it with MySQL Workbench took about 6 hours to troubleshoot**

To create my frontend, I looked into low-code or no-code frontend platforms and came across Retool, at the suggestion of my friend Selena who had used it with great success and minimal obstacles. However, I ran into a lot of problems trying to work with Retool. I used Retool's documentation to set up Retool, which used Docker, and connect it to my instance. I first launched the instance using the standard key-pair that I used for class labs. Then I ran the commands to download Docker, namely Docker Engine and Docker Compose, then ran Docker Compose. All the commands are below.
```
ssh -i Downloads/jusungpark-gc-pem.pem ubuntu@<public-ip-address>
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo \
  "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo docker run hello-world
sudo apt-get update
sudo apt-get install docker-compose-plugin
docker compose version
cd retool-onpremise-master
sudo docker-compose up -d
sudo docker-compose ps
```
Sites: 
https://docs.retool.com/data-sources/quickstarts/database/mysql
https://docs.docker.com/engine/install/ubuntu/
https://docs.docker.com/compose/install/linux/#install-using-the-repository
https://medium.com/@TimvanBaarsen/how-to-connect-to-the-docker-host-from-inside-a-docker-container-112b4c71bc66

Then I went to  http://<public-ip-address>:3000/auth/login where it brought me to this page.


[Retool]<img width="1463" alt="Screenshot 2023-08-26 at 8 54 57 PM" src="https://github.com/JusungPark6/Database/assets/56177373/3652155b-918a-4f58-9f1e-fcf394990de6">


I created an account and began trying to create the frontend.

 
<img width="1466" alt="Screenshot 2023-08-26 at 8 55 41 PM" src="https://github.com/JusungPark6/Database/assets/56177373/d24c3fb5-af13-4974-aac5-8af1f824b6ae">
<img width="1466" alt="Screenshot 2023-08-27 at 8 35 41 PM" src="https://github.com/JusungPark6/Database/assets/56177373/c975ad07-6cf7-43ca-b6c6-f48d3e8ab30a">


However, I ran into problems. I could not connect to MySQL Workbench no matter what I tried, as it kept giving me connection errors, so I tried to connect the RDS to Retool to try to import my database through that. It did not work. All the importation methods in Retool required a method that I did not have, such as uploading a .csv file, for using a Postgre script to create the database within Retool. I went to MySQL Workbench  and that used a Data export dump to create a sql file that contained the migration. I tried to used the sql file in Retool to migrate my database but still did not work. I consulted my friend Selena who was the one who recommended Retool to try to fix the problems, and she did help me get past a lot of obstacles, I ran into a critical problem. As I kept retrying Docker compose, it had filled up the storage on my disk, specifically the var/lib file.

<img width="422" alt="Screenshot 2023-08-28 at 12 10 09 AM" src="https://github.com/JusungPark6/Database/assets/56177373/bec9414b-d7b9-4014-90b0-c865802602b1">

<img width="1268" alt="Screenshot 2023-08-28 at 12 09 57 AM" src="https://github.com/JusungPark6/Database/assets/56177373/17826519-8742-4246-ba69-816dfbda4777">



Due to the full storage, I was unable to do anything more with Docker, and decided I should take a different path, deleting Docker from the folder and freeing up a lot of storage.



<img width="1265" alt="Screenshot 2023-08-28 at 12 09 42 AM" src="https://github.com/JusungPark6/Database/assets/56177373/b59239a4-e5b5-4b94-9311-67bf4ff6ef75">

Sites:
https://linuxconfig.org/resolving-the-no-space-left-on-device-error-on-linux

**The process of trying to use Retool and Docker took approximately 6-8 hours.**




On my terminal, I started all getting the message "temporary failure in name resolution" every time I ran a command using "sudo". I fixed this by adding a DNS to the hostname file, and after which I got a different error "name or service not known", which I fixed by adding my private IP of the instance I was working with and the EC2 hostname to the hosts file.

<img width="447" alt="Screenshot 2023-08-28 at 12 20 32 AM" src="https://github.com/JusungPark6/Database/assets/56177373/96eb6ccf-8002-419a-baf5-7b74279b7731">

Sites:
https://askubuntu.com/questions/91543/apt-get-update-fails-to-fetch-files-temporary-failure-resolving-error
https://askubuntu.com/questions/185070/why-do-i-get-hostname-name-or-service-not-known-error




I was disappointed that Docker and Retool didn't work, especially after committing countless hours to them, but I decided to go the more coding-heavy direction and code up my own frontend and backend for the web application.

I found Flask, a lightweight and flexible Python web framework that provides tools and features that make it easy to create web applications in Python. To set up the backend and the relevant packages, I ran the following code below:

```
sudo apt update && sudo apt upgrade
Backend Framework - Using Flask:
Install Flask and MySQL Python library:
sudo apt install python3-pip
pip3 install Flask Flask-MySQL
```

In my app.py file, I set up the Flask and MySQL connection with the following lines of code.
```
from flask import Flask, jsonify, request, render_template
from flaskext.mysql import MySQL
import mysql.connector
import pymysql

app = Flask(__name__)
```
I ran the app using the commands `export FLASK_APP=app.py` to update the app.py file, and then `flask run --host=0.0.0.0` to launch it. the 0.0.0.0 host IP allowed the app to launch of every available IP address, and gave this output: 
 * Serving Flask app 'app.py'
 * Debug mode: off
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on all addresses (0.0.0.0)
 * Running on http://<my.local.ip.address>:5000
 * Running on http://<my.insance.private.ip.address>:5000

I then went to http://<my.instance.public.ip.address>:5000 to view the web app.

In app.py, I filled it with fetch functions to reference the JavaScript and populate the tables I had created with the database entities as well as set up the function to run SQL queries for the database on the frontend side as well as a chessboard visualization feature.

For the frontend setup, I found chess libraries which I downloaded into a static folder using the command `wget`.
```
wget https://cdnjs.cloudflare.com/ajax/libs/chess.js/0.10.2/chess.js
wget https://cdnjs.cloudflare.com/ajax/libs/chessboard-js/1.0.0/chessboard-1.0.0.css
wget https://cdnjs.cloudflare.com/ajax/libs/chessboard-js/1.0.0/chessboard-1.0.0.js
```
Sites:
https://chessboardjs.com/

<img width="374" alt="Screenshot 2023-08-28 at 12 36 58 AM" src="https://github.com/JusungPark6/Database/assets/56177373/1b8087c3-e97c-4f9e-a044-357249191e71">

Using these files and their documentation, I could create an interactive chessboard on my web application. I had to change the directory referenced that the JavaScript file used to fetch the .png files for the chess pieces, but that wasn't too difficult.

I then created index.html, app.js to handle the frontend and user interactive features.

I added a chessboard functionality in my JavaScript file, where one could click on a game in the Game Details table, the wide one in the second row of tables, and the game would be able to be clicked through and visualized on the chessboard. Based off https://chessboardjs.com/docs documentation this chess and chessboard used FEN strings to display chess positions, which are different from the PGN text I had hoped to use. However, they had a function where you could convert PGN to FEN and I used that to create an array which each item in the array was the position at each move of the game. This array was reset every time a new game was clicked on. I added two buttons to click through each game, and  the arrows traversed through the array and the position was re-displayed on the chessboard each time.

Finally, I stylized the web application with some basic CSS and using the Bootstrap Stylesheet to give the tables a cleaner and more modern look.

**Creating the frontend and web app from scratch and coding everything took around 12 hours**

# [Here](https://youtu.be/4OuYdEgY27w) is the video demonstration of the web app, from viewing the tables, the chessboard functionality, and a SQL query box to query through the databases.





# Answering Queries from Milestone 1
___
These were four questions that I answered using the database. There are slight changes in the questions due to my manipulation of the data post-import processing.
1. In all the games, what were the number of moves and ratings of opponents of players playing with black pieces, where the moves started off with 1. e4 c5?
2. In all the games, give me a list of the first four moves that were played in each game that had the highest win rate for white, and what was the win rate for all of the 4 move openers?
3. What are the most popular time increments for games played by players in the rating ranges <2000, 2000-2049, 2050-2099, 2100-2149, 2150-2199, 2200-2249, 2250-2299, 2300-2349, 2350-2399, and 2400 and above and how often where they played?
4. What were the most popular next 5 sequences of moves after 1. d4 d5 2. c4 where white won and played an opponent rated above 2000?

Query 1: [Script for Query 1](https://github.com/JusungPark6/Database/blob/main/Milestone4Query1.sql)
<img width="1051" alt="Screenshot 2023-08-28 at 7 24 58 PM" src="https://github.com/JusungPark6/Database/assets/56177373/fcbf9b98-d3bb-426a-bd3b-0c9cab75c2e2">

Query 2: [Script for Query 2](https://github.com/JusungPark6/Database/blob/main/Milestone4Query2.sql)
<img width="1246" alt="Screenshot 2023-08-28 at 6 30 21 PM" src="https://github.com/JusungPark6/Database/assets/56177373/f92c2fa7-cc56-4e8f-8f2a-18567529b6b7">

Query 3: [Script for Query 3](https://github.com/JusungPark6/Database/blob/main/Milestone4Query3.sql)
<img width="1332" alt="Screenshot 2023-08-28 at 6 30 36 PM" src="https://github.com/JusungPark6/Database/assets/56177373/49e60b77-69ad-4468-a363-4afa6c94a55b">


Query 4: [Script for Query 4](https://github.com/JusungPark6/Database/blob/main/Milestone4Query4.sql)
<img width="1243" alt="Screenshot 2023-08-28 at 6 31 03 PM" src="https://github.com/JusungPark6/Database/assets/56177373/fbbd8747-847b-40f0-abd2-b99b2be7ec07">

