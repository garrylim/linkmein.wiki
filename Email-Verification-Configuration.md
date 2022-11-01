## 1. Add to the Pom.xml
```javascript
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-mail</artifactId>
</dependency>
```

## 2. Add your email details to `application properties`
```javascript
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=bryanisawesome209@gmail.com	
spring.mail.password=2001Bryan
spring.mail.username=wko.007007@gmail.com	
spring.mail.password=uqwobekweiydynjf
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

## 3. Add the verification code to the `UserRepository.java`
```javascript
@Query("SELECT u FROM User u WHERE u.verificationCode = ?1")
public User findUserByVerificationCode(String code);
```

## 4. Next we have to update the `User.java`
```javascript
@Column(name = "verification_code", length = 64)
private String verificationCode;

private boolean enabled;

// Generate Getters and Setters

```

## 5. Then we have to update the `userService.java`
```
 public class Service {

	private static String siteURL = "http://localhost:8080";

	@Autowired
	private UserRepository userRepository;
	

	@Autowired
    private PasswordEncoder passwordEncoder;
     
    @Autowired
    private JavaMailSender mailSender;
    
    
	
	// save, update user object
	private JavaMailSender mailSender;

	// save/update user object
```

## 6. Update the controller.java
```javascript
private String getSiteURL(HttpServletRequest request) {
    String siteURL = request.getRequestURL().toString();
    return siteURL.replace(request.getServletPath(), "");
}  
 
@GetMapping("/verify")
public String verifyUser(@Param("code") String code) {
    if (Service.verify(code)) {
        return "verify_success";
    } else {
    	
    }
        return "verify_fail";
}
```

## Last we have to Create a new JSP File for verify_fail and verify_sucess

this is verify_fail
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Registration | Thank You</title>
    <link rel="stylesheet" href="assets/css/main.css" />
	<link rel="stylesheet" href="assets/css/bootstrap.min.css" />
  </head>
  <body>

<div class="container text-center">
    <h3>Sorry, we could not verify account. It maybe already verified,
        or verification code is incorrect.</h3>
</div>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.1/dist/js/bootstrap.bundle.min.js" integrity="sha384-u1OknCvxWvY5kfmNBILK2hRnQC3Pr17a+RTT6rIHI7NnikvbZlHgTPOOmMi466C8" crossorigin="anonymous"></script>
  </body>
</html>
```

this is verify_success
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Registration | Thank You</title>
    <link rel="stylesheet" href="assets/css/main.css" />
	<link rel="stylesheet" href="assets/css/bootstrap.min.css" />
  </head>
  <body>

<div class="container text-center">
    <h3>Congratulations, your account has been verified.</h3>
    <h4><a href="/signin">Click here to Login</a></h4>
</div>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.1/dist/js/bootstrap.bundle.min.js" integrity="sha384-u1OknCvxWvY5kfmNBILK2hRnQC3Pr17a+RTT6rIHI7NnikvbZlHgTPOOmMi466C8" crossorigin="anonymous"></script>
  </body>
</html>
```

## The demo video will be here


![verification](https://user-images.githubusercontent.com/40072417/199262617-cd2dcece-1e27-4dae-a525-dec9db90970d.gif)
