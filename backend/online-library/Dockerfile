# -----------------------------
# Stage 1: Build Java App (Maven)
# -----------------------------
FROM maven:3.9.6-eclipse-temurin-21 AS build

WORKDIR /app

COPY pom.xml .
RUN mvn dependency:go-offline

COPY src ./src
RUN mvn clean package -DskipTests


# -----------------------------
# Stage 2: Run Spring Boot App
# -----------------------------
FROM eclipse-temurin:21-jdk

WORKDIR /app

# Install netcat (required for wait-for-it.sh)
RUN apt-get update && apt-get install -y netcat-openbsd && apt-get clean

# Copy jar and wait script
COPY --from=build /app/target/*.jar app.jar
COPY wait-for-it.sh wait-for-it.sh
RUN chmod +x wait-for-it.sh

EXPOSE 8081

# Start Spring Boot AFTER MySQL is ready
ENTRYPOINT ["./wait-for-it.sh", "mysql:3306", "--", "java", "-jar", "app.jar", "--server.port=8081"]
