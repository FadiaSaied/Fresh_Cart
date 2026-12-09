# E-Commerce Web Application 🛍️

A responsive E-Commerce web application built with **Angular 22, TypeScript, and Tailwind CSS**, featuring user authentication, product browsing, shopping cart management, wishlist, and order tracking.

🚀 Live Demo

https://e-commerce-fadia-saied.vercel.app/



## 📌 Features

### 🔐 Authentication
- User Registration and Login
- Forgot Password and Change Password
- Form validation for authentication forms
- User session management
- Logout functionality

### ⚙️ Angular Features & Architecture
- Used TypeScript Interfaces to define data models and ensure type safety across the application.
- Implemented HTTP Interceptors for:
  - Global error handling.
  - Loading state management.
  - HTTP request header configuration.
- Implemented Route Guards to protect restricted routes based on authentication status.
- Used Angular Services to organize application logic and handle API communication.
- Integrated REST APIs to manage application data.

### 🏠 Home Page
- Responsive navigation bar
- Image slider
- Product categories display
- Featured products section

### 🛒 Products
- Browse and display product listings
- View product details
- Add products to the shopping cart
- Add products to the wishlist

### 📂 Categories
- Display available categories
- Browse category details
- View products belonging to a specific category

### 🏷️ Brands
- Display available brands
- View brand details
- Browse products associated with a specific brand

### 🛍️ Shopping Cart
- Display cart items
- Update product quantities
- Remove individual products
- Clear the entire cart
- Automatically calculate the total price based on cart updates

### ❤️ Wishlist
- Display wishlist products
- Add products to the wishlist
- Remove products from the wishlist

### 📦 Orders
- Display the user's order history

### 📱 Responsive Design
- Responsive layouts for desktop, tablet, and mobile devices

## 🛠️ Technologies Used
- Angular 22
- TypeScript
- Tailwind CSS
- HTML5
- REST API Integration
- Angular Routing
- Reactive Forms & Form Validation

## ⚙️ Installation & Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/FadiaSaied/e-commerce.git
   ```

2. Navigate to the project directory:

   ```bash
   cd e-commerce
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Run the development server:

   ```bash
   ng serve
   ```

5. Open `http://localhost:4200` in your browser.





---

*Developed as part of my Front-End Development learning journey to practice building responsive web applications with Angular and REST API integration.*
