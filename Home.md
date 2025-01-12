
# 📘 Project Documentation for "EduReserve"

Welcome to the **EduReserve** documentation! This document highlights the key methods, concepts, and approaches used in this project, providing a comprehensive guide.

---

## 🚀 **Key Components Overview**

This project consists of several key components that handle the **user registration**, **login system**, **inventory management**, and **basket functionality**. The project is built using **Spring Boot** and follows **RESTful principles** for handling requests and responses.

---

## 📂 **Controllers**

### 🔧 **UserController**

Handles user-related requests, including **user registration** and **session management** for logged-in users.

#### **Methods:**

```java
@PostMapping("/register")
public RedirectView createUser(@RequestParam("user") String name, 
                               @RequestParam("password") String password, 
                               @RequestParam("email") String email) {
    Users newUser = new Users();
    newUser.setName(name);
    newUser.setPassword(passwordEncoder.encode(password)); // Password hashing using BCrypt
    newUser.setEmail(email);
    userRepo.save(newUser);

    // Redirect to the login page after successful registration
    return new RedirectView("/login");
}
```
#### Description:

- Handles user registration.
- Uses BCryptPasswordEncoder to securely hash passwords before storing them in the database.
- Redirects users to the login page after a successful registration.

### 🔧 PageController
Manages the navigation flow of the application and handles requests to pages such as Inventory and Basket.

#### showInventoryPage Method
```java
Copy code
@GetMapping("/inventory")
public String showInventoryPage(@RequestParam(required = false) String category, Model model) {
    List<Toestellen> toestellenList;

    if (category != null && !category.isEmpty()) {
        toestellenList = toestelRepo.findAllByCategory(category); // Fetch by category
    } else {
        toestellenList = (List<Toestellen>) toestelRepo.findAll(); // Fetch all
    }

    model.addAttribute("toestellen", toestellenList);
    model.addAttribute("selectedCategory", category);
    return "inventory";
}
```
#### Description:

- Retrieves the list of Toestellen (devices) from the database.
- Supports optional filtering by category (e.g., audio, light, podium).
- Passes the retrieved list to the inventory.html template for rendering.

#### addToBasket Method
```java
Copy code
@GetMapping("/addToBasket")
public RedirectView addToBasket(@RequestParam("toestelId") Long toestelId) {
    Optional<Toestellen> optionalToestel = toestelRepo.findById(toestelId);

    if (optionalToestel.isPresent()) {
        Toestellen toestel = optionalToestel.get();
        Basket basketItem = new Basket();
        basketItem.setName(toestel.getName());
        basketItem.setToestel(toestel);
        basketRepo.save(basketItem);
    }

    return new RedirectView("/basket");
}
```
#### Description:

- Handles the addition of a Toestellen item to the user's basket.
- Retrieves the Toestellen object from the database by its ID.
- Creates a new Basket item and links it to the selected Toestellen.
- Saves the basket item to the database and redirects to the basket page.

## 📂 Models
### 📘 Users Model
The Users entity represents the registered users of the system.

#### Key Fields:
- id: Primary key (auto-generated).
- name: User's name.
- email: User's email address (used as a unique identifier).
- password: User's hashed password.
- dob: Date of birth.

```java
@Entity
public class Users {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private long id;

    private String name;
    private String email;
    private String password;
    private LocalDate dob;

    // Getters and Setters...
}
```
### 📘 Toestellen Model
The Toestellen entity represents the devices available in the inventory.

#### Key Fields:
- id: Primary key (auto-generated).
- name: Name of the device.
- category: Category of the device (e.g., audio, light, podium).
- uitleg: Description of the device.
- image: Path to the image file.
```java
@Entity
public class Toestellen {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private long id;

    private String name;
    private String category;
    private String uitleg;

    @Column(columnDefinition = "text")
    private String image;

    // Getters and Setters...
}

```
### 📘 Basket Model
The Basket entity represents the items added to the user's basket.

#### Key Fields:
- id: Primary key (auto-generated).
- name: Name of the device.
- reserved: Boolean flag indicating if the item is reserved.
```java
@Entity
public class Basket {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private boolean reserved;

    @ManyToOne
    @JoinColumn(name = "toestel_id", nullable = false)
    private Toestellen toestel;

    // Getters and Setters...
}
```
## 🛠️ Security Configuration
The application uses Spring Security for handling authentication and session management.

#### Key Configuration:
```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(authorize -> authorize
            .requestMatchers("/register", "/login").permitAll()
            .requestMatchers("/basket", "/inventory").authenticated()
            .anyRequest().authenticated()
        )
        .formLogin(form -> form
            .loginPage("/login")
            .defaultSuccessUrl("/inventory", true)
            .permitAll()
        )
        .logout(logout -> logout
            .logoutUrl("/logout")
            .logoutSuccessUrl("/login")
        )
        .csrf(csrf -> csrf.disable());

    return http.build();
}
```
## 📦 **DataLoader: Adding Dummy Data**

The **DataLoader** class is a **CommandLineRunner** component that runs at application startup and inserts **dummy data** into the **Toestellen (devices)** table if the database is empty. This ensures that the application has initial data for testing and demonstration purposes.

### 🔧 **Key Features:**
- Checks if the **Toestellen** table is empty before inserting data.
- Adds **devices** across different categories: `audio`, `light`, and `podium`.
- Helps developers and testers see how the inventory page works with preloaded items.

#### Example:
```java
@Component
public class DataLoader implements CommandLineRunner {

    private final ToestelRepo toestelRepo;

    public DataLoader(ToestelRepo toestelRepo) {
        this.toestelRepo = toestelRepo;
    }

    @Override
    public void run(String... args) throws Exception {
        if (toestelRepo.count() == 0) {
            Toestellen toestel1 = new Toestellen();
            toestel1.setName("Truss System");
            toestel1.setCategory("podium");
            toestel1.setUitleg("Modular structure to hang lighting and speakers");
            toestel1.setImage("");

            Toestellen toestel2 = new Toestellen();
            toestel2.setName("Stage Decks");
            toestel2.setCategory("podium");
            toestel2.setUitleg("Floor elements to build a raised stage");
            toestel2.setImage("");

 toestelRepo.save(toestel1);
 toestelRepo.save(toestel2);
       }
    }
}
```
## 🔗 **References**
- Spring Boot Documentation: https://spring.io/projects/spring-boot
- teacher video: https://ehb.instructuremedia.com/embed/b70df4a0-c46f-4b86-a845-e04124d60a31
- Alan Lands video:https://www.youtube.com/watch?v=X7pGCmVxx10&t=1401s
- ChatGPT: https://chatgpt.com/share/6783193d-83e0-8000-a570-6506d9d3fcba





