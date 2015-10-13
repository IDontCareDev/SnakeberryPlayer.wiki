## Prerequisites
* webserver installed on your Pi (e.g. nginx or apache) 
* php package with php5-curl (the application uses curl requests)
* Snakeberry installed on your Pi and running

## Installation
1. Download the project from GitHub (direct or to your own computer)
2. Unzip the application (if downloaded zipped)
3. Edit the two attributes (server and port) in the config.php
4. Move the files to your www directory on your Pi

Now you should have access to the hosted application by http://YOUR-HOSTNAME/snakeberry-player (or the directory you hosted the application)