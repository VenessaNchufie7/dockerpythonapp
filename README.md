# dockerpythonapp

A simple Python application containerized with Docker.

## What is this

This repository contains a minimal Python app wrapped inside a Docker container.  
It’s useful as a starting template for Docker-izing small Python scripts or demo projects, or as a learning sandbox to understand how Python + Docker integration works.

## Project structure

```
/
├── Dockerfile
├── app.py
└── requirements.txt
```

- `app.py` — the Python application entrypoint  
- `requirements.txt` —python dependency
- `Dockerfile` — Docker instructions to build and run the app inside a container  

## How to build & run

### Build the Docker image

docker build -t dockerpythonapp .

### Run the Docker container

docker run --rm dockerpythonapp

## Why use Docker

Containerizing a Python application ensures a consistent runtime environment regardless of the host OS.  
As described in Docker’s official documentation for Python apps, Docker lets you avoid “works on my machine” issues, simplifies deployment, and isolates dependencies cleanly. :contentReference[oaicite:1]{index=1}

ng / tests / documentation as project grows.

