# base image of maven stage 
FROM maven:3.10-eclipse-temurin-21 AS builder 

# workdir path 
WORKDIR /app 

# source code copy in /app 
COPY pom.xml /app/pom.xml 
COPY .m2 ~/.m2
COPY src /app/src 

# Build maven java app 
RUN mvn clean install 

# Base application java image
FROM openjdk:28-ea-21-jdk-slim 

WORKDIR /app 

# copy jar from stage image 
COPY --from=builder /app/target/studentapp*.jar /app/app.jar 

# RUN java app jar 
CMD ["java", "-jar", "app.jar"]