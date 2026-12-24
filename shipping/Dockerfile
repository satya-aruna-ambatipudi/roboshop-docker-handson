FROM maven:3.10-amazoncorretto-25
WORKDIR /app
EXPOSE 8080
COPY pom.xml .
COPY src ./src/
RUN mvn clean package
RUN mv target/shipping.jar shippingjar
CMD ["java","-jar","shippingjar"]