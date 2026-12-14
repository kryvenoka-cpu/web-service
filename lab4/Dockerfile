FROM eclipse-temurin:17-jre

WORKDIR /app

# jar, зібраний командою mvn package
COPY target/credit-0.0.3-SNAPSHOT.jar app.jar

# Порт сервісу credit (server.port у application.yml)
EXPOSE 8082

ENTRYPOINT ["java", "-jar", "app.jar"]
