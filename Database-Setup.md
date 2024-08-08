## Creating and Populating Database Tables

This documentation provides a step-by-step guide for creating and populating three tables (`users`, `menu`, `orders`) in a PostgreSQL database.

### 1. Drop Existing Tables

Before creating the tables, the script drops any existing tables with the same names (`orders`, `menu`, `users`). This ensures that the database schema is created from scratch without any conflicts or redundancy.

```sql
DROP TABLE IF EXISTS orders;
DROP TABLE IF EXISTS menu;
DROP TABLE IF EXISTS users;
```

### 2. Create `users` Table

The `users` table stores user information, including their unique ID, username, password, role, and timestamps for when the record was created and last updated.

- **Columns:**
  - `user_id`: Unique identifier for each user, automatically generated.
  - `username`: The user's name, which must be unique.
  - `password`: The user's password.
  - `role`: The role of the user (e.g., customer, staff). Defaults to 'customer'.
  - `create_at`: Timestamp when the record is created, defaulting to the current time.
  - `update_at`: Timestamp when the record is last updated, defaulting to the current time.

```sql
CREATE TABLE users (
    user_id SERIAL PRIMARY KEY,
    username VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    role VARCHAR(100) DEFAULT 'customer' NOT NULL,
    create_at TIMESTAMP DEFAULT NOW(),
    update_at TIMESTAMP DEFAULT NOW()
);
```

### 3. Create `menu` Table

The `menu` table stores menu items, including their unique ID, name, type (e.g., food, drink, dessert), price, description, and timestamps.

- **Columns:**
  - `menu_id`: Unique identifier for each menu item, automatically generated.
  - `name`: The name of the menu item, which must be unique.
  - `type`: The category of the item (e.g., food, drink).
  - `price`: The price of the item with two decimal places.
  - `description`: A brief description of the menu item.
  - `create_at`: Timestamp when the record is created, defaulting to the current time.
  - `update_at`: Timestamp when the record is last updated, defaulting to the current time.

```sql
CREATE TABLE menu (
    menu_id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL UNIQUE,
    type VARCHAR(100),
    price NUMERIC(3, 2),
    description VARCHAR(255),
    create_at TIMESTAMP DEFAULT NOW(),
    update_at TIMESTAMP DEFAULT NOW()
);
```

### 4. Create `orders` Table

The `orders` table represents the relationship between users and the menu items they order. Each record links a user to a specific menu item.

- **Columns:**
  - `user_id`: References the `user_id` from the `users` table. Cascading updates and deletes ensure referential integrity.
  - `menu_id`: References the `menu_id` from the `menu` table. Cascading updates and deletes ensure referential integrity.
  - `create_at`: Timestamp when the record is created, defaulting to the current time.
  - `update_at`: Timestamp when the record is last updated, defaulting to the current time.
  - `UNIQUE (user_id, menu_id)`: Ensures that a user can only order a particular menu item once.

```sql
CREATE TABLE orders (
    user_id INT REFERENCES users(user_id) ON UPDATE CASCADE ON DELETE CASCADE,
    menu_id INT REFERENCES menu(menu_id) ON UPDATE CASCADE ON DELETE CASCADE,
    create_at TIMESTAMP DEFAULT NOW(),
    update_at TIMESTAMP DEFAULT NOW(),
    UNIQUE (user_id, menu_id)
);
```

### 5. Insert Data into `users` Table

The script inserts initial data into the `users` table. It includes both staff and customer records. The staff members are identified with the `role` set to 'staff'.

```sql
INSERT INTO users (username, password, role)
    VALUES 
        ('bo', '123', 'staff'), 
        ('andrew', '123', 'staff'), 
        ('joshua', '123', 'staff'), 
        ('diego', '123', 'staff');

INSERT INTO users (username, password)
    VALUES ('david', '123'), ('mike', '123'), ('robert', '123'), ('kevin', '123');
```

### 6. Insert Data into `menu` Table

The script inserts a set of menu items into the `menu` table, including foods, drinks, and desserts. Each item has a name, type, price, and description.

```sql
INSERT INTO menu (name, type, price, description) 
    VALUES
        ('Pizza', 'Food', 8.99, 'Delicious cheese pizza with a crispy crust'),
        ('Burger', 'Food', 6.99, 'Juicy beef burger with lettuce and tomato'),
        ('Pasta', 'Food', 7.99, 'Creamy Alfredo pasta with chicken'),
        ('Ice Cream', 'Dessert', 4.99, 'Vanilla ice cream with chocolate syrup'),
        ('Brownie', 'Dessert', 3.99, 'Rich chocolate brownie with nuts'),
        ('Soda', 'Drink', 1.99, 'Refreshing cola with ice'),
        ('Coffee', 'Drink', 2.49, 'Hot brewed coffee with a strong aroma'),
        ('Smoothie', 'Drink', 4.49, 'Mixed berry smoothie with a hint of honey'),
        ('Cake', 'Dessert', 5.49, 'Moist chocolate cake with layers of frosting'),
        ('Fries', 'Food', 2.99, 'Crispy French fries with a side of ketchup');
```

### 7. Insert Data into `orders` Table

The script inserts records into the `orders` table, representing the orders placed by users. Each record links a `user_id` to a `menu_id`.

```sql
INSERT INTO orders (user_id, menu_id)
    VALUES (8, 1), (8, 5), (8, 9), (5, 1), (5, 7), (6, 10), (6, 2), (6, 6), (7, 4), (7, 8), (7, 3);
```