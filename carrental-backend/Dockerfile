FROM eclipse-temurin:17-jdk
WORKDIR /app
# Copy the built Spring Boot fat jar into the image
COPY target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java","-jar","app.jar"]