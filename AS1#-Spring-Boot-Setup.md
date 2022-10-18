## 1. Generate project with Spring Initializr > `start.spring.io`

Add these dependencies to your project :

* Spring Web

* Spring Boot DevTools

* MySQL Driver

* Spring Data JPA

## 2. Download Eclipse
Installation Step:
1. After installed the eclipse installer click to run.

2. Pick the `Eclipse IDE for Enterprise Java and Web Developers`

3. Proceed the installation

## 3. Prepare project for eclipse IDE
Unzip the project you generated. Open Eclipse development import the file as existing Mavern project.

Then Right-click and build your pom.xml file.

## 4. Configure your `application.properties`
Create a new schema for your database accordingly. Example i created my database schema as `linkmein`
in phpMyAdmin since im using XAMPP.

**NOTE:**
In the code **MUST** ensure that your username and password for databse are same as your phpMyAdmin username and password.

```eclipse
spring.datasource.url=jdbc:mysql://localhost:3306/linkmein
spring.datasource.username=root
spring.datasource.password=12345
spring.datasource.driver=com.mysql.cj.jdbc.Driver
spring.jpa.properties.hibernate.dialect = org.hibernate.dialect.MySQLInnoDBDialect

spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.format_sql=true

spring.mvc.view.prefix: /WEB-INF/jsp/
spring.mvc.view.suffix: .jsp
```

**Additional**

How to configure XAMPP phpMyAdmin user and password refer to `phpMyAdmin user configuration` wiki page.

## 5. Creating your Homepage, Login page, Signup page
First create a directoreis (`webapp` , `WEB-INF` , `jsp`) in `src` > `main` directory by this project directory structure
```
src > main > webapp > WEB-INF > jsp
```

Then copy all your frontend `.html` file into (`webapp` > `WEB-INF` > `jsp`)directory.
Rename your `.html` pages file to `.jsp` files.