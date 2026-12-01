---
layout: post
title: "Day 5: Connecting a Flask App to MySQL with Docker Compose"
date: 2026-12-01 15:46:00 +0300
categories: [docker, python, flask, mysql]
tags: [docker-compose, containers, volumes, networking]
---

Moving from running a single web server container to orchestrating a Python (**Flask**) application alongside a **MySQL** database brings together the core building blocks of real-world containerized development. Instead of relying on a prebuilt static web server image like `httpd:2.4`, Day 5 focuses on building a custom application image from a `Dockerfile`, passing database settings through environment variables, connecting services over a Docker Compose network, and persisting database data with a named volume.

## Project Structure

Inside the `Day5` project directory, the multi-service setup is organized into four core files:

* `app.py` — Flask web application that connects to MySQL and queries database metadata at `/`
* `requirements.txt` — Python package dependencies (`Flask` and `mysql-connector-python`)
* `Dockerfile` — Build instructions for packaging the Python application image
* `docker-compose.yml` — Service definitions for the web app and MySQL database, plus the named volume

## Building the Custom Flask Image

A `Dockerfile` defines how Docker builds a custom image step by step from a base image:

* **`FROM`**: Starts from an official base image such as `python:3.12-slim`.
* **`WORKDIR`**: Sets `/app` as the working directory inside the container.
* **`COPY`**: Copies `requirements.txt` first so Docker caches installed packages when only application code changes, then copies `app.py`.
* **`RUN`**: Installs dependencies from `requirements.txt` during image build (`pip install --no-cache-dir -r requirements.txt`).
* **`EXPOSE`**: Documents port `5000` as the port the Flask application listens on inside the container.
* **`CMD`**: Specifies the default startup command (`["python", "app.py"]`).

In `app.py`, `@app.route("/")` maps requests to the homepage handler, `os.environ.get(...)` reads runtime environment variables, `mysql.connector.connect(...)` opens the database connection, `cursor.execute(...)` runs the SQL query, and `app.run(host="0.0.0.0", port=5000)` listens on all container interfaces.

## Environment Variables and Container Networking

Rather than hardcoding database credentials or hostnames inside `app.py`, configuration values (`DB_HOST`, `DB_USER`, `DB_PASSWORD`, and `DB_NAME`) are defined under `environment:` in `docker-compose.yml` and read in Python at runtime.

When `docker compose up -d --build` runs:

1. Docker builds the custom Flask image using `build: .` and pulls `mysql:8.0`.
2. Compose creates a project bridge network (`day5_default`) and attaches both containers (`day5-flask-web` and `day5-mysql-db`).
3. Docker's embedded DNS resolves the database service name (such as `db` or `database`, matching `DB_HOST`) to its container IP on the network.

Because user-defined Compose networks resolve service names automatically via internal DNS, the Flask app does not need a hardcoded container IP address.

## Persisting MySQL Data with a Named Volume

Containers are ephemeral, so database files should not live only inside a container's writable layer:

* **Named volume (`db-data:/var/lib/mysql`)**: Stores MySQL data in Docker-managed storage mounted at MySQL's `/var/lib/mysql` directory. When containers are stopped or removed with `docker compose down`, the data in `db-data` remains intact unless explicitly removed (for example, via `docker compose down -v`).
* **Bind mount (`./:/app`)**: Maps a local host directory directly into a container path, which is useful for local code/file workflows rather than database storage.

## Lifecycle & Cleanup Takeaways

* `docker compose stop` halts running containers while leaving the containers and project network in place.
* `docker compose down` stops and removes containers and the project network while preserving named volumes by default.

Building and connecting two containers with Docker Compose turns isolated pieces into a working multi-service stack—and verifying each layer step by step makes troubleshooting much faster when something goes wrong.
