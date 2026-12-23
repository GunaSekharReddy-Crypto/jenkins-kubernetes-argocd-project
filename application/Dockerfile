
FROM eclipse-temurin:21-jre-alpine

WORKDIR /app

COPY target/jenkins-cicd-project-1.0-SNAPSHOT.jar app.jar

EXPOSE 8081

CMD ["java", "-jar", "app.jar", "--server.port=8081"]
