# 💎 Bijoux – Jewelry E-Commerce Website

## 📌 Project Overview

**Bijoux** is a web-based e-commerce platform designed for selling jewelry online. It provides customers with a simple and elegant shopping experience where they can browse jewelry products, explore categories, create an account, add products to their shopping cart, and place orders.

The website also includes an administration panel that allows the administrator to manage products and view customer orders.

The project is developed using fundamental web technologies, including HTML, CSS, JavaScript, PHP, and MySQL.

## 🎯 Project Objectives

The main objectives of this project are to:

- Develop a functional online jewelry store.
- Create a responsive and user-friendly interface.
- Implement user registration and authentication.
- Manage products and categories.
- Build a shopping cart system.
- Handle customer orders.
- Connect the website to a MySQL database.
- Provide an administration panel for managing the store.

## ✨ Main Features

### 1. Homepage
- Attractive homepage with a jewelry-themed design.
- Navigation menu.
- Featured products.
- Jewelry categories.

### 2. Product Management
- Display available jewelry products.
- Show product names, images, and prices.
- Browse products by category.

### 3. User Authentication
- Customer registration.
- User login and logout.
- Password validation.
- Session-based authentication.

### 4. Shopping Cart
- Add products to the shopping cart.
- Increase or decrease product quantities.
- Remove products from the cart.
- Automatically calculate the total price.
- Update cart information using AJAX.

### 5. Order Management
- Allow authenticated customers to place orders.
- Store order information in the database.
- Save the products associated with each order.

### 6. Administration Panel
- Administrator login.
- Add new products.
- Delete existing products.
- View customer orders.
- Manage the store's products.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling and responsive design |
| JavaScript | Interactive features and form validation |
| PHP | Backend development and server-side processing |
| MySQL | Database management |
| phpMyAdmin | Database administration |
| AJAX (Fetch API) | Asynchronous shopping cart updates |
| XAMPP | Local development server |
| Visual Studio Code | Code editor |

## 📂 Project Structure

```text
bijoux/
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
├── images/
│
├── includes/
│   ├── config.php
│   ├── functions.php
│   ├── header.php
│   └── footer.php
│
├── index.php
├── register.php
├── login.php
├── logout.php
├── products.php
├── cart.php
├── order.php
├── admin.php
├── add_to_cart.php
├── update_cart.php
├── process_order.php
├── admin_add_product.php
├── admin_delete_product.php
│
└── bijoux_db.sql
```

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### Step 1: Install XAMPP

Download and install XAMPP.

Start the following services from the XAMPP Control Panel:

- Apache
- MySQL

### Step 2: Copy the Project

Place the project folder inside the XAMPP `htdocs` directory.

Example:

```text
C:\xampp\htdocs\bijoux
```

### Step 3: Create the Database

1. Open your browser.
2. Visit http://localhost/phpmyadmin
3. Click on **New**.
4. Create a database named `bijoux_db`.
5. Select the database.
6. Click on the **Import** tab.
7. Choose the `bijoux_db.sql` file.
8. Click **Import** or **Go** to execute the SQL file.

### Step 4: Configure the Database

Check the database connection settings in:

`includes/config.php`

For a standard XAMPP installation, the configuration is usually:

- Host: localhost
- Username: root
- Password: (empty)
- Database: bijoux_db

### Step 5: Run the Website

Open your browser and visit:

http://localhost/bijoux/

The website should now be accessible locally.

## 👤 Administrator Access

If the provided database contains the default administrator account, use:

- **Email:** admin@bijoux.com
- **Password:** admin123

The administrator can access the administration panel to manage products and view orders.

**Note:** Change the default administrator password before using the application outside a local testing environment.

## 🔒 Security and Validation

The project includes basic security and validation mechanisms, such as:

- Password validation.
- Session-based authentication.
- Server-side form processing.
- Database interaction using PHP.
- Client-side form validation using JavaScript.

Additional production-level security measures, such as CSRF protection, stricter input validation, and secure password handling, should be implemented before public deployment.

## 🚀 Future Improvements

Possible improvements include:

- Online payment integration.
- Product search and filtering.
- Product reviews and ratings.
- Customer profile management.
- Order tracking.
- Improved security.
- More advanced responsive design.

## 📚 Conclusion

Bijoux is an educational e-commerce project that demonstrates how to build a dynamic online shopping website using PHP and MySQL.

It combines frontend development, backend programming, database management, user authentication, and shopping cart functionality in one project.

The project provides practical experience in developing a complete web application without using a frontend framework.

---

**Project Name:** Bijoux – Jewelry E-Commerce Website  
**Project Type:** Web Development / E-Commerce  
**Environment:** Localhost (XAMPP)  
**Database:** MySQL  
**Status:** Educational Project
