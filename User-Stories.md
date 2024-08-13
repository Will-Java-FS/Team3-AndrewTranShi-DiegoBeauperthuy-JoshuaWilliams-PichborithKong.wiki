## **Order Management**

### **User Login**

<details>
<summary>For Customers</summary>

- **As a** customer,
- **I want** to log in to the application using my credentials,
- **So that** I can access and manage my orders, reservations, and view my order history.

**API Endpoint:**
- `POST /login`: Authenticates a customer and provides a JWT token for secure access to customer-specific features.

</details>

<details>
<summary>For Staff</summary>

- **As a** staff member,
- **I want** to log in to the application using my staff credentials,
- **So that** I can access and manage customer orders, update menu items, and perform administrative tasks.

**API Endpoint:**
- `POST /login`: Authenticates a staff member and provides a JWT token for secure access to staff-specific features.

</details>

### **Customer Operations**

<details>
<summary>View Menu</summary>

- **As a** customer,
- **I want** to view the menu with details like price, description, and type,
- **So that** I can see all available dishes and make informed choices before placing an order.

**API Endpoint:**
- `GET /menu`: Retrieves all menu items available in the bistro, including details such as dish names, types, prices, and descriptions.

</details>

<details>
<summary>Order from Menu</summary>

- **As a** customer,
- **I want** to place an order from the menu by selecting dishes,
- **So that** I can enjoy my chosen meals at the bistro.

**API Endpoint:**
- `POST /orders`: Submits a new order with selected menu items for processing.

</details>

<details>
<summary>Edit My Order</summary>

- **As a** customer,
- **I want** to edit my order before it is finalized,
- **So that** I can change my meal selections if I change my mind.

**API Endpoint:**
- `PUT /orders/{id}`: Updates an existing order before it is finalized or prepared.

</details>

<details>
<summary>Reserve/Cancel a Table</summary>

- **As a** customer,
- **I want** to reserve or cancel a table for a specific date and time,
- **So that** I can ensure seating availability when I arrive or cancel my reservation if my plans change.

**API Endpoints:**
- `POST /reservations`: Creates a new reservation for a specific date and time.
- `DELETE /reservations/{id}`: Cancels an existing reservation.

</details>

### **Administrator (Staff) Controls**

<details>
<summary>View Orders</summary>

- **As an** administrator,
- **I want** to view all current and past orders,
- **So that** I can oversee the order process, track order statuses, and ensure everything is running smoothly.

**API Endpoint:**
- `GET /orders`: Retrieves all orders, with details like customer information, order status, and items ordered.

</details>

<details>
<summary>Add or Edit Menu Food Item</summary>

- **As an** administrator,
- **I want** to add new food items to the menu or edit existing items,
- **So that** I can keep the menu up-to-date with new dishes or changes in dish details like price or description.

**API Endpoints:**
- `POST /menu`: Adds a new food item to the menu, specifying details such as name, type, price, and description.
- `PUT /menu/{id}`: Updates an existing food item in the menu by modifying its details.

</details>

<details>
<summary>Cancel or Delete Orders</summary>

- **As an** administrator,
- **I want** to cancel or delete customer orders when necessary,
- **So that** I can manage order changes, handle issues like customer cancellations, or remove erroneous entries.

**API Endpoint:**
- `DELETE /orders/{id}`: Cancels or deletes an existing order based on its ID.

</details>

<details>
<summary>Change Order Status to Settled or Unsettled</summary>

- **As an** administrator,
- **I want** to update the status of orders to indicate whether they are settled (paid) or unsettled (unpaid),
- **So that** I can keep track of payment statuses and ensure that all orders are properly accounted for.

**API Endpoint:**
- `PUT /orders/{id}/status`: Updates the payment status of an order (settled or unsettled).

</details>

### **Quick Reorder Feature**

- **As a** returning customer,
- **I want** to quickly reorder a previous meal with a single click,
- **So that** I can save time and easily reorder my favorite meals without having to browse through the entire menu.

**API Endpoint:**
- `POST /orders/reorder/{previousOrderId}`: Reorders a previous meal using the details of a past order.

### **Place Orders and Reservations**

- **As a** customer,
- **I want** to place orders and make reservations simultaneously,
- **So that** I can ensure that my table and meals are ready when I arrive, providing a seamless dining experience.

**API Endpoints:**
- `POST /orders`: Places a new order.
- `POST /reservations`: Creates a new reservation for a specific date and time.

---

## **Staff Management**

### **Access and Manage Operational Data**

- **As a** staff member,
- **I want** to access and manage data related to food, orders, reservations, and dining tables,
- **So that** I can efficiently handle customer requests, update menus, manage orders, and ensure smooth operations.

**API Endpoints:**
- `GET /orders`: Retrieves all current orders.
- `GET /menu`: Retrieves all menu items.
- `POST /menu`: Adds a new food item to the menu.
- `PUT /menu/{id}`: Updates an existing food item in the menu.
- `POST /reservations`: Creates a new reservation.
- `DELETE /reservations/{id}`: Cancels an existing reservation.

---

## **Administration**

### **Control User Roles and Permissions**

- **As an** administrator,
- **I want** to control user roles and permissions through JWT authentication,
- **So that** sensitive operations are secured, and users have access only to the actions relevant to their role, ensuring security and proper access control.

**API Endpoints:**
- `POST /users/roles`: Assigns roles to users.
- `GET /users`: Retrieves a list of users with their roles.
- `PUT /users/{id}/roles`: Updates a user's roles.

---