# Rails REST API

> REST API with Ruby on Rails, Devise, PostgreSQL, and Sidekiq

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
Ruby, Rails, MySQL, Redis, Active Job

## 🏗️ Architecture
Backend service with Ruby, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/rails-rest-api
cd rails-rest-api

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
