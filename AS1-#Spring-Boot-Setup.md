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

```javascript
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

## 6. Add JSTL and Custom Tag Libary in to every pages code
JSP pages work with JSTL tag libary. So add the following lines after `<!doctype html>`
before opening of `<html>` each of .jsp pages:
```
<%@ taglib prefix="spring" uri="http://www.springframework.org/tags"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
```

7.Configuer Servlet Dispatcher on main `Application.java`
Go to your `src/main/java`

look for your `(project name)Application.java` file and make sure your main program is prepared for SpringBootServletInitializer

Now change the `Application.java` file code to:
```javascript
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.builder.SpringApplicationBuilder;
import org.springframework.boot.web.servlet.support.SpringBootServletInitializer;

@SpringBootApplication
public class DemoApplication extends SpringBootServletInitializer {
	
	@Override
	protected SpringApplicationBuilder configure(SpringApplicationBuilder application) {
		return application.sources(DemoApplication.class);
	}

	public static void main(String[] args) {
		SpringApplication.run(DemoApplication.class, args);
	}
}
```

**NOTE**

Dont remove the `package com.example.xxx;` as known as  first line.

## 8. Create Controller package and a Controller Class for Routing setup
Create a package for Controller. Then create a Class named CommonController then fill in this code.
```javascript
package com.example.demo.controller;  //(change the demo to your project name)

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.PostMapping;

import com.example.demo.UserService.UserService;
import com.example.demo.entity.User;

@Controller
public class CommonController {
	
	@Autowired
	private UserService userService;
	
	@GetMapping("/")
	public String signin() {
		return "signin";
	}
	
	@GetMapping("/signup")
	public String signUp() {
		return "signup";
	}

	@GetMapping("/homepage")
	public String homePage() {
		return "homepage";
	}
}
```

## 9. Update (TomCat) Dependencies on pom.xml
```javascript
<dependency>
    		<groupId>org.apache.tomcat.embed</groupId>
    		<artifactId>tomcat-embed-jasper</artifactId>
    		<version>9.0.44</version>
		</dependency>
		<dependency>
    		<groupId>javax.servlet</groupId>
    		<artifactId>jstl</artifactId>
    		<version>1.2</version>
		</dependency>
```

## 10. Run Application
right-click your main program, then `Run As` > `2 Java Application`


![task1](https://user-images.githubusercontent.com/40072417/196373016-0b2ca0db-ed18-4e2b-a245-8b79e92088af.gif)

