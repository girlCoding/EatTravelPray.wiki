Certainly! Here's a simplified example of how you can structure the back-end using Spring Boot for the "EatTravelPray" website. Keep in mind that this example covers basic functionality, and in a real-world scenario, you would need to add more features, error handling, security measures, and database interactions.

1. **User Entity:**

```java
@Entity
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String username;
    private String email;
    private String password; // Encrypted password
    
    // Constructors, getters, setters
}
```

2. **Adventure Entity:**

```java
@Entity
public class Adventure {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String title;
    private String description;
    private Double price;
    
    // Constructors, getters, setters
}
```

3. **BlogPost Entity:**

```java
@Entity
public class BlogPost {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String title;
    private String content;
    private LocalDateTime createdDateTime;
    
    @ManyToOne
    private User author;
    
    // Constructors, getters, setters
}
```

4. **Repositories:**

```java
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByUsername(String username);
}

public interface AdventureRepository extends JpaRepository<Adventure, Long> {
}

public interface BlogPostRepository extends JpaRepository<BlogPost, Long> {
    List<BlogPost> findByAuthor(User author);
}
```

5. **Services:**

```java
@Service
public class UserService {
    @Autowired
    private UserRepository userRepository;

    public User createUser(User user) {
        // Perform password encryption and validation if needed
        return userRepository.save(user);
    }

    // Other methods as needed
}

@Service
public class AdventureService {
    @Autowired
    private AdventureRepository adventureRepository;

    public List<Adventure> getAllAdventures() {
        return adventureRepository.findAll();
    }

    // Other methods as needed
}

@Service
public class BlogPostService {
    @Autowired
    private BlogPostRepository blogPostRepository;

    public List<BlogPost> getBlogPostsByUser(User user) {
        return blogPostRepository.findByAuthor(user);
    }

    // Other methods as needed
}
```

6. **Controllers:**

```java
@RestController
@RequestMapping("/users")
public class UserController {
    @Autowired
    private UserService userService;

    @PostMapping("/register")
    public ResponseEntity<User> registerUser(@RequestBody User user) {
        User createdUser = userService.createUser(user);
        return new ResponseEntity<>(createdUser, HttpStatus.CREATED);
    }

    // Other endpoints for user-related operations
}

@RestController
@RequestMapping("/adventures")
public class AdventureController {
    @Autowired
    private AdventureService adventureService;

    @GetMapping
    public ResponseEntity<List<Adventure>> getAllAdventures() {
        List<Adventure> adventures = adventureService.getAllAdventures();
        return new ResponseEntity<>(adventures, HttpStatus.OK);
    }

    // Other endpoints for adventure-related operations
}

@RestController
@RequestMapping("/blog")
public class BlogPostController {
    @Autowired
    private BlogPostService blogPostService;

    @GetMapping("/{username}")
    public ResponseEntity<List<BlogPost>> getUserBlogPosts(@PathVariable String username) {
        // Retrieve user by username
        // User user = userService.getUserByUsername(username);
        
        // For this example, let's assume you have the user object
        List<BlogPost> blogPosts = blogPostService.getBlogPostsByUser(user);
        return new ResponseEntity<>(blogPosts, HttpStatus.OK);
    }

    // Other endpoints for blog-related operations
}
```

Remember that this is a basic example and doesn't cover aspects like authentication, security, validation, error handling, and advanced database interactions. In a real-world scenario, you would need to implement these aspects to create a secure and robust website.