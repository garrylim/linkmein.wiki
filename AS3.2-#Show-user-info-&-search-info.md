## 1. Update your `userService` calss to retieve user profile information

update the `userService` class and create a new method name as `retrieveAllUserProfile`
```javascript

public List<User> retrieveAllUserProfile() {
	return userRepository.findAll();
}
```
## 2. Update the `CommonController` Class to retrieve user info

we have to create a method to use `userService` class function to `retrieveAllUserProfile()` return user information
```javascript
// get dashboard page
		@GetMapping("/homepage")
		public String getDashboardPage() {
		public String getDashboardPage(Model model) {
			List<User> users = Service.retrieveAllUserProfile();
			model.addAttribute("users", users);
			return "homepage";
		}
```
in my code my homepage is dashboard page so here i changed `@getmapping` located to `/homepage`

## 3. now i will create a table in my `dashboard` page 
```html
<table class="table card-body text-center">
        <thead>
          <tr>
            <th scope="col">#</th>
            <th scope="col">Username</th>
            <th scope="col">Email</th>
          </tr>
        </thead>
        <tbody>
          <c:if test="${not empty users}">
          <c:forEach var="user" items="${users}">
          <tr>
            <th scope="row">${user.id}</th>
            <td>${user.username}</td>
            <td>${user.email}</td>
          </tr>
          </c:forEach>
          </c:if>
        </tbody>
      </table>
```

## 4. Now is our search info function

now i have to update my dashboard page and add a search bar in the dashboard
```javascript
<section>
        	<div class="container">
				<c:url var="search_url" value="/dashboard" />
				<%@ taglib prefix="form" uri="http://www.springframework.org/tags/form" %>
                    <form:form role="search" action="${search_url}" method="post">
                        <div class="input-group">
                            	<input class="form-control" name="keyword" type="search" placeholder="Search" aria-label="Search">
                            	<button class="btn btn-success me-2" type="submit">Search</button>
                        </div>
                    </form:form>
            </div>
        </section>
```

## 5. Next Update your `userRepository` file create a query for search by keyword
```javascript
@Query(value = "SELECT s FROM User s WHERE s.username LIKE '%' || :keyword || '%'"
			+ " OR s.email LIKE '%' || :keyword || '%'"
			+ " OR s.firstname LIKE '%' || :keyword || '%'"
			+ " OR s.lastname LIKE '%' || :keyword || '%'"
			+ " OR s.company LIKE '%' || :keyword || '%'"
			+ " OR s.city LIKE '%' || :keyword || '%'"
			+ " OR s.country LIKE '%' || :keyword || '%'"
			)
	public List<User> search(@Param("keyword") String keyword);
```

## 6. Configure your `userService.java` file
our search function is very stright-foward we just have to defined a query of search it will work

```
public List<User> search(String keyword) {
		return userRepository.search(keyword);
	}
```

## 7. Update your `CommonController.java`
```
@PostMapping("/dashboard")
	public void search(Model model, HttpServletRequest request) {
		String keyword = request.getParameter("keyword");
		List<User> users = userService.search(keyword);
		Integer count = users.size();
		
		model.addAttribute("count", count);
		model.addAttribute("users", users);
		//return "dashboard";
	}
```

## 8. This is full demo of the function
![search](https://user-images.githubusercontent.com/40072417/197806022-2264c0c2-ea6e-4201-84ad-439e369d00e3.gif)
