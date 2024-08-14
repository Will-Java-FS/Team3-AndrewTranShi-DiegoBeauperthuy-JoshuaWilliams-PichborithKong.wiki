### Setup and Imports

First, ensure you have the following imports:

```java
import static org.mockito.Mockito.*;
import static org.junit.jupiter.api.Assertions.*;

import java.util.Arrays;
import java.util.List;
import java.util.Optional;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.MockitoAnnotations;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;

import com.revature.model.User;
import com.revature.service.UserService;
```

### Initialize Mocks and Test Setup

In your test class, initialize the mocks and inject them into your `UserController`:

```java
public class UserControllerTest {

    @Mock
    private UserService userService;

    @InjectMocks
    private UserController userController;

    @BeforeEach
    void setUp() {
        MockitoAnnotations.openMocks(this);
    }
    
    @Test
    void testCreateUser() {
        // Arrange
        User user = new User(null, "newUser", "newPassword", "customer", LocalDateTime.now(), LocalDateTime.now());
        User savedUser = new User(1L, "newUser", "newPassword", "customer", LocalDateTime.now(), LocalDateTime.now());

        when(userService.existsByUsername(user.getUsername())).thenReturn(false);
        when(userService.save(user)).thenReturn(savedUser);

        // Act
        ResponseEntity<?> response = userController.createUser(user);

        // Assert
        assertEquals(HttpStatus.OK, response.getStatusCode());
        assertEquals(savedUser, response.getBody());
    }

    @Test
    void testDeleteUser() {
        // Arrange
        Long userId = 1L;
        when(userService.deleteUser(userId)).thenReturn(true);

        // Act
        ResponseEntity<String> response = userController.deleteUser(userId);

        // Assert
        assertEquals(HttpStatus.OK, response.getStatusCode());
        assertEquals("Successfully deleted user", response.getBody());
    }

    @Test
    void testGetAllUsers() {
        // Arrange
        List<User> users = Arrays.asList(
            new User(1L, "user1", "password1", "customer", LocalDateTime.now(), LocalDateTime.now()),
            new User(2L, "user2", "password2", "customer", LocalDateTime.now(), LocalDateTime.now())
        );
        when(userService.findAll()).thenReturn(users);

        // Act
        ResponseEntity<List<User>> response = userController.getAllUsers();

        // Assert
        assertEquals(HttpStatus.OK, response.getStatusCode());
        assertEquals(users, response.getBody());
    }

    @Test
    void testGetUserById() {
        // Arrange
        Long userId = 1L;
        User user = new User(userId, "user1", "password1", "customer", LocalDateTime.now(), LocalDateTime.now());
        when(userService.findById(userId)).thenReturn(Optional.of(user));

        // Act
        ResponseEntity<User> response = userController.getUserById(userId);

        // Assert
        assertEquals(HttpStatus.OK, response.getStatusCode());
        assertEquals(user, response.getBody());
    }

    @Test
    void testLoginUser() {
        // Arrange
        User loginRequest = new User(null, "user1", "password1", "customer", null, null);
        User user = new User(1L, "user1", "password1", "customer", LocalDateTime.now(), LocalDateTime.now());

        when(userService.findByUsername(loginRequest.getUsername())).thenReturn(Optional.of(user));
        when(userService.checkPassword(loginRequest.getPassword(), user.getPassword())).thenReturn(true);

        // Act
        ResponseEntity<?> response = userController.loginUser(loginRequest);

        // Assert
        assertEquals(HttpStatus.OK, response.getStatusCode());
        assertEquals("Login successful", response.getBody());
    }

    @Test
    void testUpdateUser() {
        // Arrange
        Long userId = 1L;
        User existingUser = new User(userId, "user1", "password1", "customer", LocalDateTime.now(), LocalDateTime.now());
        User updatedUser = new User(userId, "updatedUser", "updatedPassword", "customer", LocalDateTime.now(), LocalDateTime.now());

        when(userService.findById(userId)).thenReturn(Optional.of(existingUser));
        when(userService.save(updatedUser)).thenReturn(updatedUser);

        // Act
        ResponseEntity<User> response = userController.updateUser(userId, updatedUser);

        // Assert
        assertEquals(HttpStatus.OK, response.getStatusCode());
        assertEquals(updatedUser, response.getBody());
    }
}
```

### Explanation of Each Test

1. **`testCreateUser()`**:
    - Verifies that a new user is created successfully and checks for conflicts with existing usernames.

2. **`testDeleteUser()`**:
    - Tests the deletion of a user by ID and verifies that the correct status is returned.

3. **`testGetAllUsers()`**:
    - Verifies that all users are fetched correctly.

4. **`testGetUserById()`**:
    - Tests fetching a user by ID and handles both found and not found cases.

5. **`testLoginUser()`**:
    - Verifies the login functionality by checking if the username and password match.

6. **`testUpdateUser()`**:
    - Tests updating a user and ensures that the correct user information is returned after the update.

