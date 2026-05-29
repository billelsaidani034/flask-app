# my python app 
This project builds a Flask web application that displays a random cat Gif every time the page is reloaded. The backend is powered by Python and Flask, which selcts a pre-defined in from a list and sends it to the frontend uses Html in an index.html template to display the image nicely and allow refreshing. The entire app is package in a Docker container base on Alpine Python for easy deployment.
# How it works
1-To get started, first install `Docker` by following the link to the official download page "https://docs.docker.com/get-started/get-docker/".

2-clone this repo using "git clone" command.
```bash
git clone https://github.com/Saidani-B/MyPythonApp.git
```
3-once you have Docker running, build and run your application by: "docker compose up --build"
```bash
docker compose up --build
```
4-to make sure it's all working just open your browser and go to localhost on port `8888` and you should see a random cat gif app
