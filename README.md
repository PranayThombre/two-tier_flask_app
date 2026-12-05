# Two-Tier Flask Application with MySQL Using Docker Compose

A containerized two-tier web application built using **Python Flask, MySQL, Docker, and Docker Compose**. The application allows users to submit messages through a web interface, stores them in a MySQL database, and dynamically displays previously submitted messages.

This project demonstrates practical knowledge of containerization, multi-container orchestration, database connectivity, persistent storage, Docker networking, container health checks, and application deployment.

The application is packaged into separate containers for the Flask application and MySQL database, making the services independently manageable and easier to deploy across different environments.

---

## Project Overview

| Category | Details |
|---|---|
| Project Name | Two-Tier Flask Application with MySQL |
| Project Type | Cloud & DevOps |
| Architecture | Two-Tier Architecture |
| Programming Language | Python |
| Application Framework | Flask |
| Database | MySQL 8.4 |
| Containerization | Docker |
| Orchestration | Docker Compose |
| Application Server | Gunicorn |
| Database Connector | PyMySQL |
| Base Image | Python 3.13 Slim |
| Application Port | 5000 |
| Database Port | 3306 (internal container port) |

### Key Features

- Flask-based web application with a modern user interface.
- MySQL database integration for persistent message storage.
- Separate Docker containers for application and database.
- Docker Compose for multi-container orchestration.
- Custom Docker network for service-to-service communication.
- Docker named volume for persistent database storage.
- MySQL health checks to manage service startup dependencies.
- Flask application health endpoint.
- Gunicorn application server with two worker processes.
- Non-root user execution inside the application container.
- Environment-variable-based database configuration.

---

## Architecture

The project implements a two-tier architecture consisting of an application tier and a database tier.

### Architecture Diagram

```text
                 USER / WEB BROWSER
                         |
                         |
                    HTTP Request
                         |
                         v
              +----------------------+
              |   FLASK APPLICATION  |
              |                      |
              |  Python + Flask      |
              |  Gunicorn Server     |
              |  PyMySQL             |
              |                      |
              |  Docker Container    |
              |  Port: 5000          |
              +----------------------+
                         |
                         |
                  SQL Operations
                         |
                         v
              +----------------------+
              |    MYSQL DATABASE   |
              |                      |
              |     MySQL 8.4        |
              |     Database        |
              |     devops           |
              |                      |
              |     Docker Volume    |
              |     mysql-data       |
              |                      |
              |  Docker Container    |
              +----------------------+

              Docker Network: twotier
```

### Application Workflow

1. A user opens the application through a web browser using port 5000.
2. Flask receives the incoming HTTP request.
3. The application connects to MySQL using PyMySQL.
4. When the user opens the homepage, Flask retrieves previously stored messages from the database.
5. The messages are rendered using the Jinja2 template engine.
6. When the user submits a new message, JavaScript sends a POST request to the Flask `/submit` endpoint.
7. Flask executes an SQL INSERT query and stores the message in MySQL.
8. The application returns a JSON response.
9. JavaScript dynamically updates the message list without reloading the entire page.

---

## Technologies and Tools Explained

### 1. Python and Flask

Flask is a lightweight Python web framework used to develop the application.

Responsibilities:
- Handle HTTP requests.
- Define application routes.
- Connect to the MySQL database.
- Execute database queries.
- Render HTML templates.
- Return JSON responses.

### 2. MySQL

MySQL is the relational database used to store application messages.

The project uses:
- MySQL 8.4.
- Database name: `devops`.
- Table name: `messages`.

Database structure:

| Column | Data Type | Description |
|---|---|---|
| id | INT | Automatically incrementing primary key |
| message | TEXT | Stores submitted messages |

### 3. Docker

Docker packages the Flask application and its dependencies into a container image.

Benefits:
- Consistent application environment.
- Dependency isolation.
- Portability.
- Simplified deployment.
- Independent application execution.

### 4. Docker Compose

Docker Compose manages multiple containers through a single YAML configuration file.

In this project, it manages:
- MySQL service.
- Flask application service.
- Custom Docker network.
- Persistent database volume.
- Service startup dependencies.
- Health checks.
- Restart policy.

### 5. Gunicorn

Gunicorn is a production-oriented WSGI application server used to run the Flask application.

The project starts Gunicorn with two worker processes:

```bash
gunicorn --bind 0.0.0.0:5000 --workers 2 app:app
```

### 6. PyMySQL

PyMySQL is a Python library that allows Flask to communicate with MySQL.

It is used to:
- Establish database connections.
- Execute SQL queries.
- Insert messages.
- Retrieve stored messages.
- Commit database transactions.

---

## Project Repository Structure

```text
two-tier_flask_app/
│
├── app.py
│
├── Dockerfile
│
├── docker-compose.yml
│
├── message.sql
│
├── requirements.txt
│
└── template/
    │
    └── index.html
```

### Important Files Explained

| File | Responsibility |
|---|---|
| `app.py` | Flask application, routes, database connectivity and SQL operations |
| `Dockerfile` | Builds the Flask application Docker image |
| `docker-compose.yml` | Defines and manages Flask and MySQL containers |
| `message.sql` | Initializes the messages database table |
| `requirements.txt` | Contains Python application dependencies |
| `template/index.html` | Frontend interface for submitting and displaying messages |

### Important Application Routes

| Route | HTTP Method | Functionality |
|---|---|---|
| `/` | GET | Retrieves messages from MySQL and renders the homepage |
| `/submit` | POST | Inserts a new message into MySQL and returns JSON |
| `/health` | GET | Returns application health status |

Example health response:

```json
{
  "status": "ok"
}
```

Note: The `/health` endpoint deliberately does not check MySQL connectivity. It checks whether the Flask application is responding.

---

# Installation and Deployment Guide

## Prerequisites

Before running the project, install the following tools:

- Docker Engine or Docker Desktop.
- Docker Compose plugin (Compose V2).
- Git.
- Web browser.
- Basic knowledge of Linux commands.

Verify Docker installation:

```bash
docker --version
```

Verify Docker Compose:

```bash
docker compose version
```

Verify Git:

```bash
git --version
```

---

## Step 1: Clone the GitHub Repository

Clone the project:

```bash
git clone https://github.com/PranayThombre/two-tier_flask_app.git
```

Navigate into the project directory:

```bash
cd two-tier_flask_app
```

Check the project files:

```bash
ls -la
```

Expected files include:

```text
app.py
Dockerfile
docker-compose.yml
message.sql
requirements.txt
template/
```

## Step 2: Understand Docker Compose Configuration

The `docker-compose.yml` file defines two services:

**MySQL service**

- Uses MySQL 8.4 image.
- Creates the `devops` database by default.
- Configures database credentials through environment variables.
- Mounts a named volume for persistent storage.
- Mounts `message.sql` for initial table creation.
- Includes a health check.

**Flask application service**

- Builds the application image using the Dockerfile.
- Exposes application port 5000.
- Connects to MySQL using the Docker service name `mysql`.
- Waits for MySQL to become healthy.
- Uses the custom `twotier` network.
- Includes an application health check.
- Uses an automatic restart policy.

## Step 3: Configure Database Credentials

For a local demonstration, the Compose file provides default credentials.

For a better practice, create a `.env` file in the project root:

```env
MYSQL_ROOT_PASSWORD=ChangeThisRootPassword
MYSQL_DATABASE=devops
MYSQL_USER=admin
MYSQL_PASSWORD=ChangeThisAppPassword
```

Make sure the credentials are appropriate for your environment.

Do not upload `.env` files containing real passwords to GitHub.

Also note that changing these variables does not automatically change credentials inside an already initialized MySQL data volume. Existing databases may require a separate credential update.

## Step 4: Build the Docker Image and Start Containers

Run:

```bash
docker compose up --build
```

This command performs the following operations:

1. Reads the Compose configuration.
2. Builds the Flask Docker image.
3. Downloads the MySQL 8.4 image if it is not available locally.
4. Creates the Docker network.
5. Creates the MySQL persistent volume.
6. Starts the MySQL container.
7. Waits for the MySQL health check.
8. Starts the Flask application container.

To run the services in the background:

```bash
docker compose up --build -d
```

## Step 5: Verify Running Containers

Check running containers:

```bash
docker ps
```

Expected services:

```text
mysql
flask-app
```

Check container status:

```bash
docker compose ps
```

Check application logs:

```bash
docker compose logs flask-app
```

Check MySQL logs:

```bash
docker compose logs mysql
```

View logs continuously:

```bash
docker compose logs -f
```

## Step 6: Access the Application

Open the following URL in your browser:

```text
http://localhost:5000
```

You should see the Flask application interface.

You can:

1. Enter a message.
2. Click the Send Message button.
3. Submit multiple messages.
4. View previously submitted messages.

Messages are stored in MySQL and retrieved when the homepage is loaded.

## Step 7: Verify Database Storage

Access the MySQL container:

```bash
docker exec -it mysql mysql -uadmin -p
```

Enter the database password configured in your `.env` file.

Select the database:

```sql
USE devops;
```

Check the table:

```sql
SHOW TABLES;
```

View stored messages:

```sql
SELECT * FROM messages;
```

You should see the messages submitted through the web application.

## Step 8: Verify Docker Network

List Docker networks:

```bash
docker network ls
```

Inspect the project network:

```bash
docker network inspect two-tier_flask_app_twotier
```

Docker Compose generally prefixes network and volume names with the project directory name. Verify the actual names using `docker network ls` and `docker volume ls`.

Both services should be connected to the same application network.

## Step 9: Verify Persistent Storage

List Docker volumes:

```bash
docker volume ls
```

Inspect the database volume:

```bash
docker volume inspect two-tier_flask_app_mysql-data
```

The named volume stores MySQL data independently of the container lifecycle.

To test persistence:

1. Submit some messages.
2. Stop and remove the containers:

```bash
docker compose down
```

3. Start the application again:

```bash
docker compose up -d
```

4. Open the application and verify the previous messages.

The messages should remain available because the named volume is preserved.

## Step 10: Stop the Application

Stop and remove containers and the Compose network:

```bash
docker compose down
```

To also delete the database volume:

```bash
docker compose down -v
```

**Important:** The `-v` option deletes the database's persistent volume and therefore removes the stored database data. Use it only when you intentionally want a fresh database.

---

# Dockerfile Explanation

The Dockerfile defines how the Flask application image is built.

### Base Image

```dockerfile
FROM python:3.13-slim
```

Uses a lightweight Python 3.13 image to reduce unnecessary operating-system packages.

### Working Directory

```dockerfile
WORKDIR /app
```

Sets `/app` as the working directory inside the container.

### Install Dependencies

```dockerfile
COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt
```

Copies the dependency file and installs the required Python libraries.

### Copy Application Code

```dockerfile
COPY . .
```

Copies the application source code into the image.

### Non-Root User

```dockerfile
RUN useradd --system --no-create-home appuser

USER appuser
```

Creates a dedicated system user and runs the application without root privileges.

This follows the principle of least privilege.

### Expose Application Port

```dockerfile
EXPOSE 5000
```

Documents the port used by the Flask application.

### Health Check

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:5000/health')"
```

Checks whether the application health endpoint is responding.

### Run Gunicorn

```dockerfile
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "app:app"]
```

Starts Gunicorn with two workers and makes the application available on port 5000 inside the container.

---

# Docker Compose Concepts Implemented

| Docker Concept | Implementation | Purpose |
|---|---|---|
| Services | `mysql`, `flask-app` | Manages separate application components |
| Custom Network | `twotier` | Allows communication between containers |
| Named Volume | `mysql-data` | Preserves database information |
| Port Mapping | `5000:5000` | Exposes Flask to the host |
| Environment Variables | MYSQL configuration | Externalizes database settings |
| Health Check | MySQL and Flask | Monitors container health |
| depends_on | MySQL service health condition | Controls application startup dependency |
| Restart Policy | `restart: always` | Restarts the Flask container when stopped |

### Why Is a Custom Docker Network Required?

The Flask container communicates with MySQL using:

```text
MYSQL_HOST=mysql
```

Here, `mysql` is the Docker Compose service name.

Docker's internal DNS resolves the service name to the appropriate container IP address.

Therefore, the application does not need to use a hardcoded database container IP address.

### Why Is a Docker Volume Required?

Containers have their own writable filesystem layers. Data stored only inside a container can be lost when the container is removed.

A named volume provides persistent storage for the MySQL database.

The project uses:

```yaml
volumes:
  - mysql-data:/var/lib/mysql
```

This keeps database files outside the container's lifecycle.

---

# Application Configuration

The Flask application reads database configuration from environment variables.

| Variable | Default in Flask | Purpose |
|---|---|---|
| `MYSQL_HOST` | localhost | MySQL hostname |
| `MYSQL_PORT` | 3306 | MySQL port |
| `MYSQL_USER` | default_user | Database username |
| `MYSQL_PASSWORD` | default_password | Database password |
| `MYSQL_DB` | default_db | Database name |
| `FLASK_DEBUG` | Disabled | Enables Flask debug mode when set to `1` |

**Important:** Docker Compose overrides the Flask defaults and supplies `mysql` as the database hostname, `admin` as the default application user, and `devops` as the default database name.

The application should not use Flask debug mode in a production environment.

---

# Testing and Verification

Use the following commands to verify the project.

### 1. Check Application Response

```bash
curl http://localhost:5000/health
```

Expected output:

```json
{"status":"ok"}
```

### 2. Check Homepage

```bash
curl http://localhost:5000/
```

The command should return the rendered HTML page.

### 3. Submit a Test Message

```bash
curl -X POST http://localhost:5000/submit \
  -d "new_message=Testing Docker Flask Application"
```

Expected response:

```json
{
  "message": "Testing Docker Flask Application"
}
```

### 4. Verify Database Records

```bash
docker exec -it mysql mysql -uadmin -p devops
```

Run:

```sql
SELECT * FROM messages;
```

### 5. Verify Container Status

```bash
docker compose ps
```

Check the health status of both containers.

---

# Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| Port 5000 already in use | Another application uses the port | Change the host port mapping |
| Flask cannot connect to MySQL | Incorrect hostname or credentials | Verify environment variables and Docker network |
| MySQL container is unhealthy | Incorrect credentials or initialization problem | Inspect MySQL logs |
| Messages disappear | Database volume was deleted | Preserve the named volume |
| Application fails to start | Python dependency or configuration issue | Inspect application logs |
| Database access denied | Incorrect database username or password | Verify MySQL credentials |
| Docker image build fails | Dockerfile or dependency issue | Check build logs and requirements |
| Application container is unhealthy | Flask application is not responding | Check Gunicorn logs and `/health` endpoint |

Useful debugging commands:

```bash
docker compose logs -f
```

```bash
docker compose ps
```

```bash
docker inspect flask-app
```

```bash
docker inspect mysql
```

```bash
docker network ls
```

---

# Security and Production Considerations

This project demonstrates several useful security practices, but it is a learning and demonstration application rather than a fully production-hardened deployment.

### Implemented Practices

- Application runs using a non-root Linux user.
- Database configuration is externalized through environment variables.
- Flask runs using Gunicorn rather than the development server.
- Database data is stored in a persistent volume.
- Flask health checks use a dedicated endpoint.

### Recommended Improvements

For a production-oriented implementation, consider:

1. Store database credentials in AWS Secrets Manager or another secrets management solution.
2. Avoid default database credentials.
3. Do not expose MySQL port 3306 publicly.
4. Add HTTPS using a reverse proxy or load balancer.
5. Implement database backups and recovery procedures.
6. Add application-level validation for submitted messages.
7. Add connection retry and timeout handling.
8. Use image scanning tools to identify container vulnerabilities.
9. Add CI/CD automation using Jenkins or GitHub Actions.
10. Deploy the application using AWS ECS or Amazon EKS when required.

---

