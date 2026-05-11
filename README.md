# PSUSphere Dockerized Application

This repository contains the containerized version of the PSUSphere project. It is designed to be portable and easy to run on any machine with Docker installed.

## 🚀 Getting Started

### Prerequisites
* [Docker Desktop](https://docker.com) installed on your machine.
* Git (to clone the repository).

---

## 🛠️ For Developers (Building from Source)
Use this method if you want to build the image locally and make changes to the code.

1. **Clone the repository:**
   ```bash
   git clone <your-repository-url>
   cd PSUSPHERE-DOCKER-ASSIGNMENT
   ```

2. **Build and Run the project:**
   ```bash
   docker-compose up --build -d
   ```

3. **Initial Setup (First time only):**
   ```bash
   docker-compose exec web python manage.py migrate
   docker-compose exec web python manage.py createsuperuser
   docker-compose exec web python manage.py collectstatic --noinput
   ```

---

## 📦 For Clients (Pulling from Docker Hub)
Use this method if you just want to run the application without needing the source code.

1. **Navigate to the client folder:**
   ```bash
   cd for_client
   ```

2. **Run the application:**
   ```bash
   docker-compose up -d
   ```
   *This command will automatically pull the latest image from [Docker Hub](https://docker.com).*

3. **Initial Setup:**
   ```bash
   docker-compose exec web python manage.py migrate
   docker-compose exec web python manage.py createsuperuser
   ```

---

## 🌐 Access the Application
Once the containers are running, you can access the project at:
* **Web App:** [http://localhost:8000](http://localhost:8000)
* **Admin Panel:** [http://localhost:8000/admin](http://localhost:8000/admin)

## 📁 Project Structure
* `Dockerfile`: Blueprint for the Django image.
* `docker-compose.yml`: Developer configuration for building locally.
* `for_client/docker-compose.yml`: Client configuration for pulling from Docker Hub.
* `.dockerignore`: Files excluded from the Docker build for optimization.
