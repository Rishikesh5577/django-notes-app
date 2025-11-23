Simple Notes App for TWS Community

A simple and user-friendly notes application built using React and Django, containerized with Docker, and deployable with Nginx as a reverse proxy.

Requirements

Python 3.9

Node.js

React

Installation
1. Clone the Repository
git clone https://github.com/Rishikesh5577/django-notes-app.git
cd django-notes-app

2. Build the Docker Image
docker build -t notes-app .

3. Run the Docker Container
docker run -d -p 8000:8000 notes-app:latest

Nginx Setup (Reverse Proxy)
Install Nginx
sudo apt-get update
sudo apt-get install nginx

Start and Enable Nginx
sudo systemctl start nginx
sudo systemctl enable nginx
