# ML Model API 🚀

A Machine Learning Model Deployment project built using FastAPI, Docker, and Scikit-Learn.

## Features

* REST API built with FastAPI
* Dockerized application
* Machine Learning prediction endpoint
* Interactive Swagger UI documentation

## Tech Stack

* Python
* FastAPI
* Scikit-Learn
* Docker

## Run with Docker

Build the image:

docker build -t ml-api .

Run the container:

docker run -p 8000:8000 ml-api

## API Endpoints

GET /

POST /predict

## Sample Request

{
"sepal_length": 5.1,
"sepal_width": 3.5,
"petal_length": 1.4,
"petal_width": 0.2
}

## Sample Response

{
"prediction": 0
}

## Author

Lavanya Kummari
