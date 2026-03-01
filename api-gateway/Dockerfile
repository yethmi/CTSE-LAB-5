FROM maven:3.9.6-eclipse-temurin-21 AS builder
WORKDIR /workspace

# Copy Maven files first for dependency caching
COPY pom.xml mvnw ./
COPY .mvn .mvn
COPY src ./src



# Build the application (skip tests to speed up builds; remove -DskipTests to run tests)
RUN mvn -B -DskipTests package

FROM eclipse-temurin:21-jdk-jammy
WORKDIR /app

# Copy the built jar from the builder stage
COPY --from=builder /workspace/target/*.jar app.jar

ENTRYPOINT ["java","-jar","app.jar"]