## 1. Create an Entity Package and Entity Class Named User.java
Create an entity Package named as `com.example.demo.entity` in `src/main/java`.

Then create a class name `User.java` and fill in the code below
```javascript
package com.example.demo.entity;

import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.Table;

@Entity
@Table(name = "user")
public class User {
	
	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Integer id;
	
	private String username;
	private String email;
	private String password;
	private String firstname;
	private String lastname;
	private String company;
	private String city;
	private String country;
```

Then in the code right-click and select generate Getters and Setters. (Full code will be something like below)
```javascript
package com.example.demo.entity;

import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.Table;

@Entity
@Table(name = "user")
public class User {
	
	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Integer id;
	
	private String username;
	private String email;
	private String password;
	private String firstname;
	private String lastname;
	private String company;
	private String city;
	private String country;
	
	
	public Integer getId() {
		return id;
	}
	public void setId(Integer id) {
		this.id = id;
	}
	public String getUsername() {
		return username;
	}
	public void setUsername(String username) {
		this.username = username;
	}
	public String getEmail() {
		return email;
	}
	public void setEmail(String email) {
		this.email = email;
	}
	public String getPassword() {
		return password;
	}
	public void setPassword(String password) {
		this.password = password;
	}
	public String getFirstname() {
		return firstname;
	}
	public void setFirstname(String firstname) {
		this.firstname = firstname;
	}
	public String getLastname() {
		return lastname;
	}
	public void setLastname(String lastname) {
		this.lastname = lastname;
	}
	public String getCompany() {
		return company;
	}
	public void setCompany(String company) {
		this.company = company;
	}
	public String getCity() {
		return city;
	}
	public void setCity(String city) {
		this.city = city;
	}
	public String getCountry() {
		return country;
	}
	public void setCountry(String country) {
		this.country = country;
	}
	
}
```

## 2. Go to phpMyAdmin Create a table for User
go to the sql query and type in
```mysql
create table `user` (
    id int not null auto_increment,
    username varchar(255) not null,
    email varchar(255) not null,
    password varchar(64) not null,
    firstname varchar(255),
    lastname varchar(255),
    company varchar(255),
    city varchar(100),
    country varchar(100),
    primary key (id)
);
```

## 3. Create a Package & Class for Repository
Same in the `src/main/java` create a new Package named as `com.example.demo.userRepository`

Then Create a new class in the created package named as `userRepository.java` and fill in the code below
```javascript
package com.example.demo.UserRepository;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.stereotype.Repository;

import com.example.demo.entity.User;

@Repository
public interface UserRepository extends JpaRepository<User, Integer> {

	@Query("SELECT u FROM User u where u.email = :email")
	public User findUserByEmail(String email);
}
```

## 4. Create new Package & Class for `userService`
```javascript
package com.example.demo.UserService;

import javax.transaction.Transactional;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import com.example.demo.UserRepository.UserRepository;
import com.example.demo.entity.User;

@Service
@Transactional
public class UserService {

	@Autowired
	private UserRepository userRepository;
	
	// save, update user object
	public void saveUser(User user) {
		userRepository.save(user);
	}
}
```

## 5. Create registration page as `Signup.jsp`
Below i will show the form element and the method triggered as `/process_signup` when processing the registration.
```html
<div class="card mt-5" style="width: 20rem; margin: auto;">
        <div class="card-body text-center">
            <form class="mb-4" action="/process_signup" method="post" modelattribute="user"> //this 2 line
<input type="hidden" name="${_csrf.parameterName}" value="${_csrf.token}" /> //this 2 line 
                <h1 class="mb-4">Sign up</h1>
                <div class="form-group mt-2">
                    <label for="username" class="visually-hidden">username</label>
                    <input type="text"  name="username" id="username" class="form-control" placeholder="Username" required autofocus>
                </div>
                <div class="form-group mt-2">
                    <label for="email" class="visually-hidden">email</label>
                    <input type="email" name="email" id="email" class="form-control" placeholder="Email" required>
                </div>
                <div class="form-group mt-2 mb-5">
                    <label for="password" class="visually-hidden">password</label>
                    <input type="password" name="password" id="password" class="form-control" placeholder="Password">
                </div>
                <div class="form-group d-grid gap-2">
                    <button class="btn btn-success w-100">Sign up with email</button>
                </div>
                <footer class="mt-5 text-muted">&copy; 2022. <a>Made by Garry</a>
                </footer>
            </form>
```

## 6. Update your Controller class for the (/process_signup) method
```javascript
package com.example.demo.controller;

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
	
	@PostMapping("/process_signup")
	public String registerUser(Model model, @ModelAttribute("user") User user) {
		userService.saveUser(user); // we dont have any checking if user exist for now, but later
		return "/signin";
	}
}
```

## 7. Last Run your Application to test the process
Run your application. Try to perform signup for a new user if it successful, check your database user table you should able to see your created user information.

Here is my Full Demostrate:

![assignment1 demo (1)](https://user-images.githubusercontent.com/40072417/196383388-61744187-7b61-47a8-b3ff-8b51952b85c1.gif)
