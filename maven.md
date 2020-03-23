## Algunos comandos de maven para ejecutar el ciclo de vida de la app:

- Corregir formato:

`
mvn spring-javaformat:apply
`
 
- Validar clases java:

`    
mvn -B validate --file pom.xml
`
- Correr tests:

`
mvn -B test --file pom.xml
`

- Crear .jar:

`
mvn -B package -DskipTests --file pom.xml
`

- Ejecutar la aplicación:

`
mvn -Dspring.profiles.active=development -DskipTests spring-boot:run
`