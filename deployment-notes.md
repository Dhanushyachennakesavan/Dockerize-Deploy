# Spring Boot Docker Deployment Guide

## Project Overview
This guide provides complete instructions for containerizing and deploying a Spring Boot application using Docker and Docker Compose.

---

## Prerequisites
- Docker (version 20.10+)
- Docker Compose (version 1.29+)
- Maven 3.8+ (for building)
- JDK 17+

### Installation Commands
```bash
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install docker.io docker-compose

# Start Docker service
sudo systemctl start docker
sudo usermod -aG docker $USER
```

---

## Project Structure
```
project-root/
├── Dockerfile              # Multi-stage build configuration
├── docker-compose.yml      # Service orchestration
├── pom.xml                 # Maven dependencies
├── src/                    # Spring Boot source code
│   ├── main/
│   │   ├── java/
│   │   │   └── com/app/    # Application packages
│   │   └── resources/
│   │       ├── application.properties
│   │       └── application-prod.properties
│   └── test/
└── .dockerignore           # Files to exclude from build
```

---

## Quick Start Guide

### 1. Build and Run with Docker Compose (Recommended)
```bash
# Navigate to project directory
cd /path/to/your/project

# Build the Docker image
docker-compose build

# Start all services (app + database)
docker-compose up -d

# View logs
docker-compose logs -f app

# Stop services
docker-compose down

# Stop and remove volumes
docker-compose down -v
```

### 2. Build Docker Image Manually
```bash
# Build the image
docker build -t springboot-app:1.0 .

# Run the container
docker run -d \
  --name springboot_app \
  -p 8080:8080 \
  -e SPRING_DATASOURCE_URL=jdbc:mysql://localhost:3306/springdb \
  -e SPRING_DATASOURCE_USERNAME=root \
  -e SPRING_DATASOURCE_PASSWORD=password \
  springboot-app:1.0
```

---

## Environment Variables

### Available Environment Variables
| Variable | Default | Description |
|----------|---------|-------------|
| SPRING_PROFILES_ACTIVE | prod | Active Spring profile |
| SPRING_DATASOURCE_URL | jdbc:mysql://db:3306/springdb | Database connection URL |
| SPRING_DATASOURCE_USERNAME | appuser | Database username |
| SPRING_DATASOURCE_PASSWORD | apppass123 | Database password |
| SPRING_JPA_HIBERNATE_DDL_AUTO | update | Hibernate schema generation |
| SERVER_PORT | 8080 | Application server port |

### Custom Environment Setup
Create a `.env` file in the project root:
```
SPRING_PROFILES_ACTIVE=prod
SPRING_DATASOURCE_USERNAME=admin
SPRING_DATASOURCE_PASSWORD=secure_password_123
DATABASE_NAME=myspringdb
```

Then update docker-compose.yml to use it:
```yaml
services:
  app:
    env_file: .env
```

---

## Accessing the Application

### Local Access
- **Application URL**: http://localhost:8080
- **Actuator Health**: http://localhost:8080/actuator/health
- **Database**: localhost:3306

### Verify Application is Running
```bash
# Check container status
docker ps

# Check application logs
docker logs springboot_app

# Test health endpoint
curl http://localhost:8080/actuator/health
```

---

## Database Management

### Connect to MySQL Container
```bash
# Access MySQL CLI
docker exec -it springboot_db mysql -uroot -p

# Inside MySQL:
SHOW DATABASES;
USE springdb;
SHOW TABLES;
```

### Backup Database
```bash
docker exec springboot_db mysqldump -uroot -p springdb > backup.sql
```

### Restore Database
```bash
docker exec -i springboot_db mysql -uroot -p springdb < backup.sql
```

---

## Cloud Deployment (Optional)

### Deploy to Heroku
```bash
# Login to Heroku
heroku login

# Create app
heroku create your-app-name

# Add MySQL addon
heroku addons:create cleardb:ignite

# Deploy
git push heroku main

# View logs
heroku logs --tail
```

### Deploy to DigitalOcean
1. Create a Droplet (Ubuntu 22.04 LTS)
2. SSH into your droplet
3. Install Docker and Docker Compose
4. Clone your repository
5. Set environment variables
6. Run `docker-compose up -d`
7. Configure Nginx as reverse proxy

### Deploy to Render
1. Push code to GitHub
2. Create new Web Service on render.com
3. Connect GitHub repository
4. Set environment variables
5. Deploy automatically on push

---

## Useful Docker Commands

```bash
# Build image with custom tag
docker build -t myapp:v1.0 .

# List all images
docker images

# List running containers
docker ps

# List all containers
docker ps -a

# View container logs
docker logs -f container_name

# Remove container
docker rm container_name

# Remove image
docker rmi image_name

# Execute command in container
docker exec -it container_name bash

# Stop container
docker stop container_name

# Start stopped container
docker start container_name

# Restart container
docker restart container_name

# View resource usage
docker stats
```

---

## Troubleshooting

### Issue: Application won't start
```bash
# Check logs
docker logs springboot_app

# Verify database connection
docker exec -it springboot_app curl http://localhost:8080/actuator/health
```

### Issue: Database connection refused
```bash
# Ensure database is running
docker ps | grep db

# Check database logs
docker logs springboot_db

# Restart database
docker restart springboot_db
```

### Issue: Port already in use
```bash
# Find process using port 8080
sudo lsof -i :8080

# Kill process
sudo kill -9 process_id

# Or use different port in docker-compose.yml
ports:
  - "8081:8080"
```

### Issue: Out of memory
```bash
# Increase Docker memory limit and restart containers
docker-compose down
docker-compose up -d
```

---

## Performance Optimization

### 1. Multi-stage Build
Already implemented in Dockerfile to reduce image size (~400MB → ~150MB)

### 2. Layer Caching
```dockerfile
# Good - caches dependencies
COPY pom.xml .
RUN mvn dependency:go-offline

COPY src ./src
RUN mvn clean package
```

### 3. Alpine Base Image
Uses `eclipse-temurin:17-jre-alpine` for smaller footprint

### 4. Health Checks
Configured in both Dockerfile and docker-compose.yml

---

## Security Best Practices

1. **Never commit secrets** - Use .env file (add to .gitignore)
2. **Use strong passwords** - Change default database credentials
3. **Enable HTTPS** - Use reverse proxy (Nginx) with SSL certificates
4. **Keep images updated** - Regularly update base images
5. **Run as non-root** - Add user in Dockerfile (optional)

```dockerfile
# Add non-root user
RUN useradd -m appuser
USER appuser
```

---

## Additional Resources

- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Reference](https://docs.docker.com/compose/compose-file/)
- [Spring Boot Docker Guide](https://spring.io/guides/gs/spring-boot-docker/)
- [Maven Docker Documentation](https://hub.docker.com/_/maven)

---

## Support & Next Steps

- Monitor application health with Prometheus/Grafana
- Implement CI/CD pipeline (GitHub Actions, GitLab CI)
- Add Kubernetes orchestration for scaling
- Implement logging (ELK Stack or similar)
- Setup automated backups for database

