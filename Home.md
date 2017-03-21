Welcome to the spring-boot wiki!

to run:
1. Start the Spring Boot web app:
project$ mvn spring-boot:run

Access http://localhost:8080

2. Maven package the project as an executable WAR file. A 18M++ WAR file will be generated in the target folder:
project$ mvn clean package
project$ java -jar target/spring-boot-web-jsp-1.0.war

Access http://localhost:8080

guide page: http://www.mkyong.com/spring-boot/spring-boot-hello-world-example-jsp/