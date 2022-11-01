## 1. We have to update the `userService.java` file
```javascript
	public void generateResetPasswordToken(String email, String siteURL) 
			throws UnsupportedEncodingException, MessagingException {
```
this is when a user submit a request to reset password, the application will generate a random reset password token that can make sure user who got the email from database can change password.

## 2. Update your `userRepository.java` 
we have to declare new function in the repository for reseting password
```javascript
public interface CustomerRepository extends CrudRepository<Customer, Integer> {
 
    @Query("SELECT c FROM Customer c WHERE c.email = ?1")
    public Customer findByEmail(String email); 
     
    public Customer findByResetPasswordToken(String token);
}
```

## 3. Then Update the `userService` class
```javascript
@Service
@Transactional
public class CustomerServices {
 
    @Autowired
    private CustomerRepository customerRepo;
     
 
    public void updateResetPasswordToken(String token, String email) throws CustomerNotFoundException {
        Customer customer = customerRepo.findByEmail(email);
        if (customer != null) {
            customer.setResetPasswordToken(token);
            customerRepo.save(customer);
        } else {
            throw new CustomerNotFoundException("Could not find any customer with the email " + email);
        }
    }
     
    public Customer getByResetPasswordToken(String token) {
        return customerRepo.findByResetPasswordToken(token);
    }
     
    public void updatePassword(Customer customer, String newPassword) {
        BCryptPasswordEncoder passwordEncoder = new BCryptPasswordEncoder();
        String encodedPassword = passwordEncoder.encode(newPassword);
        customer.setPassword(encodedPassword);
         
        customer.setResetPasswordToken(null);
        customerRepo.save(customer);
    }
}
```

## 4. Next create the forget password page
```html
<!doctype html>
<%@ taglib prefix="spring" uri="http://www.springframework.org/tags"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Forgot Password</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.0/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-gH2yIJqKdNHPEq0n4Mqa/HGKIhSkIHeL5AyhkYV8i59U5AR6csBvApHHNl/vI1Bx" crossorigin="anonymous">
  </head>
  <body>
  
    <form class="mt-5" action="/forgot-password" method="post">
    <input type="hidden" name="${_csrf.parameterName}"
						value="${_csrf.token}" />
    
        <div class="card" style="width: 20rem; margin: auto;">
            <div class="card-body text-center">
                <span class="navbar-brand mt-1 h1">Linked<span class="text-primary">Me</span>In</span>
                <h4 class="mb-4">Forgot Password</h4>
                <p>Please enter your registered email.<p>
                <div class="form-group mt-2 mb-4">
                    <label for="email" class="visually-hidden">email</label>
                    <input type="email" name="email" id="email" class="form-control" placeholder="Email" required autofocus>
                </div>
                
                <div class="form-group d-grid gap-2">
                    <button type="submit" class="btn btn-primary w-100"> Send</button>
                    
                    <c:if test="${error_success != null}">
                    <div class="alert alert-success" role="alert">
  						${error_success}
					</div>
					</c:if>
					<c:if test="${error_warning != null}">
                    <div class="alert alert-warning" role="alert">
  						${error_warning}
					</div>
					</c:if>
                </div>
     
                <footer class="mt-5 text-muted">&copy; 2022. <a href="/">linkedMeIn</a> portal.<br/>
```