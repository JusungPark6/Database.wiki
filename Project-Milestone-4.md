

- Retool didn't work: 
* MySQL wouldn't import, connection error
* docker filled up var lib storage

- Docker filled up var lib storage: deleted docker directory from var lib

- temporary failure in name resolution: added dns to hostname

- name or service not known: added ip and hostname to hosts


1. Backend Development:
Update packages:
sudo apt update && sudo apt upgrade
Backend Framework - Using Flask:
Install Flask and MySQL Python library:
sudo apt install python3-pip
pip3 install Flask Flask-MySQL

Set up Flask and MySQL connection:
from flask import Flask, jsonify, request
from flaskext.mysql import MySQL
app = Flask(__name__)
mysql = MySQL(app)

2. Frontend Setup:
Setting Up Chess Libraries:
Navigate to your project directory and create a static folder. Inside this folder, download the necessary JS and CSS files for chess.js and chessboard.js.
Created index.html, app.js to handle the frontend and user interactive features.


mkdir project
app.py with fetch functions
static folder with chess and chessboard information: https://cdnjs.com/libraries/chessboard-js
* used wget on 
* https://cdnjs.cloudflare.com/ajax/libs/chess.js/0.10.2/chess.js
* https://cdnjs.cloudflare.com/ajax/libs/chessboard-js/1.0.0/chessboard-1.0.0.css
* https://cdnjs.cloudflare.com/ajax/libs/chessboard-js/1.0.0/chessboard-1.0.0.js

added chessboard functionality
* based off https://chessboardjs.com/docs documentation and FEN strings
* added two buttons to click through each game, convert the moves PGN text to FEN strings, put them in an array and made it so the arrows traversed through the array and the position was re-displayed on the chessboard each time
