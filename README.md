# Customer Data Pipeline (Flask + FastAPI + PostgreSQL)
## Overview

I have built an end-to-end data pipeline using Flask, FastAPI, and PostgreSQL.

Flow:
Flask (Mock API) → FastAPI (Ingestion Service) → PostgreSQL → API Response

## Tech Stack

* Python
* Flask
* FastAPI
* PostgreSQL
* SQLAlchemy
* Docker & Docker Compose

## Features

* Flask API serving customer data from JSON file
* Pagination support in Flask API
* FastAPI ingestion service fetching data from Flask
* Upsert logic (insert + update)
* PostgreSQL database integration
* Fully dockerized setup

## How to Run

docker-compose up -d

## API Endpoints

Flask:

* /api/customers
* /api/customers/{id}
* /api/health

FastAPI:

* /api/ingest
* /api/customers
* /api/customers/{id}

## Testing

curl "http://localhost:5000/api/customers?page=1&limit=5"
curl -X POST http://localhost:8000/api/ingest
curl "http://localhost:8000/api/customers?page=1&limit=5"

## Output

* Data fetched from Flask
* Stored in PostgreSQL
* Returned via FastAPI
