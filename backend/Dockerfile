# Image légère Java 17 (JRE seulement, basée sur Alpine)
FROM eclipse-temurin:17-jre-alpine

WORKDIR /app

# Le .jar est construit par Maven (mvn package) avant le docker build
COPY target/*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
