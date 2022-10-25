# Edt pofile page configuration steps

## 1. Configure your controller file `CommonController.java` for profile page and update profile function here i will show the code 

```javascript
//this is to get your profile page
	@GetMapping("/profile")
	public String getProfilePage(Model model, @RequestParam("id") Integer user_id) {
		User user = userService.getUserById(user_id); //this should link to your service file
		model.addAttribute("user", user);
		return "profile";
		}

//this is to create a function to let you update your user profile and save the data into database
@PostMapping("/update-profile")  
    public String updateUserProfile(Model model, @ModelAttribute("user") User tmp, @RequestParam("id") Integer user_id) {
        User user = userService.getUserById(user_id);

        user.setFirstname(tmp.getFirstname());
        user.setLastname(tmp.getLastname());
        user.setCompany(tmp.getCompany());
        user.setCity(tmp.getCity());
        user.setCountry(tmp.getCountry());

        userService.saveUser(user);

        return "homepage";  //back to the page you want
    }

```

## 1.2 After you configured the controller file you have to add this code in your userService.java file 

```javascript
public User getUserById(Integer id) {
		return userRepository.findById(id).get();
	}
```
**NOTE** :this is to let your profile page and update profile function to get the user with user ID in the database (if you dint assign this your controller will get an error)

## 2. Now we have to create a `profile.jsp` page here i will show an example of code
```html
<section class="container col-lg-4" style="margin-top: 100px;">

   <form class="form-group" action="/update-profile" method="post" modelAttribute="user">
      	<input type="hidden" name="${_csrf.parameterName}" value="${_csrf.token}" />
    <div class="mb-3">
      <label class="form-label">ID: </label>
      <input class="form-control" name="id" value="${user.id}" aria-label="Store ID" readonly="true"/>
    </div>

    <div class="mb-3">
      <label class="form-label">*Username: </label>
      <input type="text" class="form-control" name="username" id="username" value="${user.username}" aria-label="username"
       />
    </div>

    <div class="mb-3">
      <label class="form-label">*Email: </label>
      <input type="email" class="form-control" name="email" id="email" value="${user.email}" aria-label="email"
       />
    </div>

    <div class="mb-3">
      <label class="form-label">*First Name: </label>
      <input class="form-control" name="firstname" id="firstname" value="${user.firstname}" aria-label="first name"
       />
    </div>

    <div class="mb-3">
      <label class="form-label">*Last Name: </label>
      <input class="form-control" name="lastname" id="lastname" value="${user.lastname}" aria-label="last name"
       />
    </div>

    <div class="mb-3">
      <label class="form-label">*Company: </label>
      <input class="form-control" name="company" id="company" value="${user.company}" aria-label="company"
       />
    </div>

    <div class="mb-3">
      <label class="form-label">*City: </label>
      <input class="form-control" name="city" id="city" value="${user.city}" aria-label="country"
       />
    </div>

    <div class="mb-3">
      <label class="form-label">*Country: </label>
      <input class="form-control" name="country" id="country" value="${user.country}" aria-label="country"
       />
    </div>
    
    <div class="mb-3">
      <label class="form-label" for="customFile">Profile photo</label>
      <input type="file" name="img" class="form-control" id="customFile" value="" />
    </div>
    
    <div class="py-5">
      <a href="/" class="btn btn-danger">Cancel</a>
      <button type="submit" class="btn btn-success">Update</button>
    </div>
  </form>

</section>
```

## 3. lastly we have to configure our `SecurityConfig.java` file for allowing permit for the profile pages we just created here is the code you have to add in.
```javascript
.antMatchers(HttpMethod.GET, "/profile").permitAll()
```

## 4. After you done everything run your code as application and this is the demo of my code

![edit](https://user-images.githubusercontent.com/40072417/197797855-8f28aeae-6405-477d-bc61-36bd238d5f56.gif)



