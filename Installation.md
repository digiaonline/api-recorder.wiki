# Database configuration
This program requires a database to run properly. Add your db configuration in src/main/resources/application.properties

spring.datasource.url=[YOUR DB URL]
spring.datasource.username=[YOUR USERNAME]
spring.datasource.password=[YOUR DB PASSWORD]

# Building the app
`gradlew bootJar`

Building requires Java 1.8. The jar is generated under build\libs