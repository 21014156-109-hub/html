# 🛍️ ShopEase - E-Commerce Web Application

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

A modern, fully-featured single-page e-commerce application built with vanilla JavaScript, HTML5, and CSS3. ShopEase provides a complete shopping experience with user authentication, shopping cart management, product browsing, and responsive design.

---

## 📋 Table of Contents

- [Features](#-features)
- [Demo](#-demo)
- [Installation](#-installation)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Architecture](#-architecture)
- [Data Structures](#-data-structures)
- [API Reference](#-api-reference)
- [Browser Support](#-browser-support)
- [Troubleshooting](#-troubleshooting)
- [FAQ](#-faq)
- [Contributing](#-contributing)
- [License](#-license)

---

## ✨ Features

### 🛒 **Shopping Experience**

- **18 Pre-loaded Products** across multiple categories (Electronics, Accessories, Gaming, etc.)
- **Product Grid View** with responsive card layout
- **Product Quick View** via sidebar for instant product details
- **Category Filtering** through sidebar navigation
- **Auto-rotating Hero Banner** showcasing featured products

### 🛍️ **Shopping Cart**

- Add/remove products with real-time updates
- Quantity adjustment (increase/decrease)
- Live cart count badge in navigation
- Subtotal and total calculation
- **Login-gated cart**: Users must authenticate to add items
- Cart persistence using localStorage
- Automatic cart clearing on logout

### 👤 **User Authentication**

- User registration with validation
- Secure login system
- Password confirmation during registration
- Email uniqueness validation
- Session management with localStorage
- Dynamic navigation (Login/Logout toggle)

### 📱 **Responsive Design**

- Mobile-first approach
- Breakpoints for desktop, tablet, and mobile
- Touch-friendly interface
- Hamburger menu for mobile navigation
- Full-width sidebar on mobile devices

### 🎨 **Modern UI/UX**

- Clean, professional design
- Smooth transitions and animations
- Hover effects on interactive elements
- Sticky header for easy navigation
- Card-based product layout
- Modal sidebar with overlay

### 📞 **Contact & Support**

- Contact form with validation
- Success/error message feedback
- Checkout flow redirects to contact page

---

## 🎬 Demo

### Key Pages

1. **Home Page**

   - Hero banner with auto-sliding product images
   - Featured products section (first 6 products)
   - Category cards (Electronics, Fashion, Home & Living, Beauty)

2. **Products Page**

   - Full product catalog (18 items)
   - Grid layout with responsive columns
   - Click any product to view details in sidebar

3. **Shopping Cart**

   - Empty cart state with "Continue Shopping" CTA
   - Cart items with quantity controls
   - Order summary with subtotal and total
   - Checkout button

4. **Contact Page**

   - Contact information display
   - Contact form with validation
   - Success message on submission

5. **Authentication Pages**
   - Login form with email/password
   - Registration form with full validation
   - Error/success message handling

---

## 🚀 Installation

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- A local web server (optional, but recommended)

### Quick Start

1. **Clone or Download the Repository**

   ```bash
   git clone <repository-url>
   cd shopease
   ```

2. **Open the Project**

   **Option A: Direct File Opening**

   ```bash
   # Simply open index.html in your browser
   open index.html  # macOS
   start index.html # Windows
   xdg-open index.html # Linux
   ```

   **Option B: Using a Local Server (Recommended)**

   Using Python:

   ```bash
   # Python 3
   python -m http.server 8000

   # Python 2
   python -m SimpleHTTPServer 8000
   ```

   Using Node.js (http-server):

   ```bash
   npx http-server -p 8000
   ```

   Using VS Code Live Server:

   - Install "Live Server" extension
   - Right-click on `index.html`
   - Select "Open with Live Server"

3. **Access the Application**
   ```
   http://localhost:8000
   ```

### Dependencies

The project has minimal dependencies:

- **OpenAI SDK** (`openai: ^6.5.0`) - Listed in package.json but not currently used

To install dependencies (if needed in future):

```bash
npm install
```

---

## 📖 Usage

### Getting Started

1. **Browse Products**

   - Navigate to the "Products" page from the header
   - Click the burger menu (☰) to view categories
   - Click any product card to view details in the sidebar

2. **User Registration**

   - Click "Login" in the navigation
   - Click "Register here" link
   - Fill in: Full Name, Email, Password, Confirm Password
   - Submit to create your account

3. **Login**

   - Click "Login" in the navigation
   - Enter your email and password
   - Click "Login" button

4. **Add Products to Cart**

   - **Important**: You must be logged in to add items
   - Click "Add to Cart" on any product card
   - View cart count update in navigation

5. **Manage Cart**

   - Navigate to "Cart" page
   - Use +/- buttons to adjust quantities
   - Click "Remove" to delete items
   - View real-time total updates

6. **Checkout**

   - Click "Proceed to Checkout" in cart
   - Fill out the contact form
   - Submit your order

7. **Logout**
   - Click "Logout" in navigation (appears when logged in)
   - Cart will be automatically cleared

---

## 📁 Project Structure

```
shopease/
│
├── index.html              # Main HTML structure
├── script.js               # Application logic and functionality
├── styles.css              # Complete styling and responsive design
├── package.json            # Project dependencies
├── package-lock.json       # Dependency lock file
├── README.md               # This documentation file
│
└── .vscode/
    └── settings.json       # VS Code editor configuration
```

### File Descriptions

#### `index.html` (Main Structure)

- **Header**: Navigation bar with logo, menu links, and cart count
- **Sidebar**: Product quick view and category navigation
- **Main Sections**:
  - Home (hero banner, featured products, categories)
  - Products (full product grid)
  - Product Details (individual product view)
  - Cart (shopping cart management)
  - Contact (contact form)
  - Login/Register (authentication forms)
- **Footer**: Company info, quick links, customer service

#### `script.js` (Application Logic)

- Product data array (18 products)
- localStorage management
- Cart operations (add, remove, update quantity)
- User authentication (login, register, logout)
- Page navigation (SPA routing)
- Rendering functions for all sections
- Sidebar functionality
- Banner slider logic
- Form validation and handling

#### `styles.css` (Styling)

- CSS custom properties (variables)
- Responsive grid layouts
- Component styling (cards, buttons, forms)
- Animations and transitions
- Media queries for responsive design
- Sidebar and overlay styles

---

## 🏗️ Architecture

### Application Type

**Single Page Application (SPA)** - All navigation happens client-side without page reloads.

### Design Pattern

**Component-Based Architecture** with separate rendering functions for each section.

### Data Flow

```
┌─────────────────────────────────────────────────────────┐
│                     User Interface                       │
│  (HTML Elements: Forms, Buttons, Product Cards)         │
└─────────────────┬───────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────┐
│                  Event Handlers                          │
│  (Click, Submit, Input Events)                          │
└─────────────────┬───────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────┐
│              Business Logic Functions                    │
│  (addToCart, login, register, updateQuantity)           │
└─────────────────┬───────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────┐
│                  localStorage API                        │
│  (Data Persistence Layer)                               │
└─────────────────┬───────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────┐
│               Rendering Functions                        │
│  (Update DOM with new data)                             │
└─────────────────────────────────────────────────────────┘
```

### Key Components

#### 1. **Product Management**

```javascript
// Product initialization and retrieval
initializeProducts(); // Loads default products into localStorage
getProducts(); // Retrieves products from localStorage
renderProductCard(); // Generates HTML for product cards
```

#### 2. **Cart Management**

```javascript
getCart(); // Retrieves cart from localStorage
saveCart(); // Saves cart to localStorage
addToCart(); // Adds product to cart (login required)
removeFromCart(); // Removes product from cart
updateQuantity(); // Updates product quantity
updateCartCount(); // Updates cart badge in navigation
```

#### 3. **Authentication**

```javascript
handleLogin(); // Processes login form
handleRegister(); // Processes registration form
doLogout(); // Logs out user and clears cart
updateUserNav(); // Updates navigation based on auth state
```

#### 4. **Navigation**

```javascript
showPage(); // SPA routing - shows/hides sections
viewProduct(); // Opens sidebar with product details
```

#### 5. **Sidebar**

```javascript
openSidebar(); // Opens sidebar
closeSidebar(); // Closes sidebar
renderSidebarCategories(); // Shows category list
renderSidebarProduct(); // Shows single product details
```

### State Management

All application state is managed through **localStorage**:

| Key           | Type   | Description                |
| ------------- | ------ | -------------------------- |
| `products`    | Array  | List of all products       |
| `cart`        | Array  | User's shopping cart items |
| `users`       | Array  | Registered user accounts   |
| `currentUser` | Object | Currently logged-in user   |

---

## 📊 Data Structures

### Product Object

```javascript
{
  id: Number,           // Unique product identifier
  name: String,         // Product name
  price: Number,        // Product price (USD)
  image: String,        // Product image URL (Pexels)
  description: String   // Product description
}
```

**Example:**

```javascript
{
  id: 1,
  name: "Wireless Headphones",
  price: 79.99,
  image: "https://images.pexels.com/photos/3825517/...",
  description: "Premium wireless headphones with noise cancellation..."
}
```

### Cart Item Object

```javascript
{
  id: Number,       // Product ID
  name: String,     // Product name
  price: Number,    // Product price
  image: String,    // Product image URL
  quantity: Number  // Quantity in cart
}
```

**Example:**

```javascript
{
  id: 1,
  name: "Wireless Headphones",
  price: 79.99,
  image: "https://images.pexels.com/photos/3825517/...",
  quantity: 2
}
```

### User Object

```javascript
{
  name: String,     // User's full name
  email: String,    // User's email (unique)
  password: String  // User's password (plain text - for demo only)
}
```

**Example:**

```javascript
{
  name: "John Doe",
  email: "john@example.com",
  password: "password123"
}
```

### Product Catalog

The application includes 18 products across multiple categories:

| ID  | Product Name        | Price   | Category    |
| --- | ------------------- | ------- | ----------- |
| 1   | Wireless Headphones | $79.99  | Electronics |
| 2   | Smart Watch         | $199.99 | Electronics |
| 3   | Laptop Backpack     | $49.99  | Accessories |
| 4   | USB-C Hub           | $34.99  | Electronics |
| 5   | Wireless Mouse      | $29.99  | Electronics |
| 6   | Phone Stand         | $19.99  | Accessories |
| 7   | Bluetooth Speaker   | $59.99  | Electronics |
| 8   | Webcam HD           | $89.99  | Electronics |
| 9   | Desk Lamp           | $39.99  | Home        |
| 10  | Keyboard Mechanical | $129.99 | Gaming      |
| 11  | Monitor 27 inch     | $299.99 | Electronics |
| 12  | External SSD        | $119.99 | Electronics |
| 13  | Gaming Chair        | $249.99 | Gaming      |
| 14  | Tablet 10 inch      | $349.99 | Electronics |
| 15  | Wireless Charger    | $24.99  | Accessories |
| 16  | Camera Tripod       | $44.99  | Accessories |
| 17  | Power Bank          | $39.99  | Accessories |
| 18  | HDMI Cable          | $14.99  | Accessories |

---

## 🔌 API Reference

### Core Functions

#### Product Functions

##### `initializeProducts()`

Initializes the product catalog in localStorage. If products are missing, empty, or invalid, resets to default product list.

```javascript
initializeProducts();
```

##### `getProducts()`

Retrieves the product list from localStorage.

```javascript
const products = getProducts();
// Returns: Array of product objects
```

##### `renderProductCard(product)`

Generates HTML for a product card.

```javascript
const html = renderProductCard(product);
// Parameters: product (Object)
// Returns: HTML string
```

##### `renderProducts(page, category)`

Renders all products on the products page with optional category filtering.

```javascript
renderProducts(1, "electronics");
// Parameters:
//   - page (Number): Page number (currently unused, shows all)
//   - category (String, optional): Filter by category
```

##### `viewProduct(id)`

Opens the sidebar and displays product details.

```javascript
viewProduct(5);
// Parameters: id (Number) - Product ID
```

#### Cart Functions

##### `getCart()`

Retrieves the shopping cart from localStorage.

```javascript
const cart = getCart();
// Returns: Array of cart item objects
```

##### `saveCart(cart)`

Saves the shopping cart to localStorage and updates cart count.

```javascript
saveCart(cart);
// Parameters: cart (Array) - Cart items array
```

##### `addToCart(productId)` / `tryAddToCart(productId)`

Adds a product to the cart. Requires user to be logged in.

```javascript
tryAddToCart(5);
// Parameters: productId (Number)
// Returns: void
// Side effects: Shows alert, redirects to login if not authenticated
```

##### `removeFromCart(productId)`

Removes a product from the cart.

```javascript
removeFromCart(5);
// Parameters: productId (Number)
```

##### `updateQuantity(productId, change)`

Updates the quantity of a cart item.

```javascript
updateQuantity(5, 1); // Increase by 1
updateQuantity(5, -1); // Decrease by 1
// Parameters:
//   - productId (Number)
//   - change (Number): Amount to change (+/-)
```

##### `updateCartCount()`

Updates the cart count badge in the navigation.

```javascript
updateCartCount();
```

##### `renderCart()`

Renders the shopping cart page with all items and totals.

```javascript
renderCart();
```

#### Authentication Functions

##### `handleLogin()`

Sets up the login form event listener.

```javascript
handleLogin();
// Automatically called on page load
```

##### `handleRegister()`

Sets up the registration form event listener.

```javascript
handleRegister();
// Automatically called on page load
```

##### `doLogout()`

Logs out the current user and clears the cart.

```javascript
doLogout();
```

##### `updateUserNav()`

Updates the navigation to show Login or Logout based on auth state.

```javascript
updateUserNav();
```

#### Navigation Functions

##### `showPage(page)`

Navigates to a specific page (section) in the SPA.

```javascript
showPage("products");
// Parameters: page (String)
// Valid values: 'home', 'products', 'product-details', 'cart', 'contact', 'login', 'register'
```

#### Sidebar Functions

##### `openSidebar()`

Opens the product sidebar.

```javascript
openSidebar();
```

##### `closeSidebar()`

Closes the product sidebar.

```javascript
closeSidebar();
```

##### `toggleSidebar()`

Toggles the sidebar open/closed state.

```javascript
toggleSidebar();
```

##### `renderSidebarCategories()`

Renders category list in the sidebar.

```javascript
renderSidebarCategories();
```

##### `renderSidebarProduct(productId)`

Renders a single product's details in the sidebar.

```javascript
renderSidebarProduct(5);
// Parameters: productId (Number)
```

#### Utility Functions

##### `capitalize(s)`

Capitalizes the first letter of a string.

```javascript
capitalize("electronics");
// Returns: 'Electronics'
```

##### `emptyCartIfNotLoggedIn()`

Clears the cart if no user is logged in.

```javascript
emptyCartIfNotLoggedIn();
```

---

## 🌐 Browser Support

ShopEase is compatible with all modern browsers:

| Browser | Version |
| ------- | ------- |
| Chrome  | 90+     |
| Firefox | 88+     |
| Safari  | 14+     |
| Edge    | 90+     |
| Opera   | 76+     |

### Required Features

- ES6 JavaScript support
- localStorage API
- CSS Grid and Flexbox
- CSS Custom Properties (variables)

---

## 🔧 Troubleshooting

### Common Issues and Solutions

#### **Issue: Products not displaying**

**Symptoms:**

- Empty product grid
- "No products available" message

**Solutions:**

1. Check browser console for errors
2. Clear localStorage and refresh:
   ```javascript
   localStorage.clear();
   location.reload();
   ```
3. Ensure JavaScript is enabled in browser
4. Check if `script.js` is loading correctly

---

#### **Issue: Cannot add items to cart**

**Symptoms:**

- "You must be logged in" alert appears
- Add to Cart button doesn't work

**Solutions:**

1. **Log in first** - Cart requires authentication
2. Check if user is logged in:
   ```javascript
   console.log(localStorage.getItem("currentUser"));
   ```
3. Try registering a new account
4. Clear localStorage and re-register

---

#### **Issue: Cart count not updating**

**Symptoms:**

- Cart badge shows wrong number
- Cart count doesn't change after adding items

**Solutions:**

1. Refresh the page
2. Check localStorage cart data:
   ```javascript
   console.log(localStorage.getItem("cart"));
   ```
3. Clear cart and re-add items:
   ```javascript
   localStorage.setItem("cart", "[]");
   location.reload();
   ```

---

#### **Issue: Login/Registration not working**

**Symptoms:**

- "Invalid email or password" error
- "Email already registered" error
- Form doesn't submit

**Solutions:**

1. Check if passwords match during registration
2. Verify email format is correct
3. Clear users data and try again:
   ```javascript
   localStorage.removeItem("users");
   localStorage.removeItem("currentUser");
   ```
4. Check browser console for validation errors

---

#### **Issue: Sidebar not opening**

**Symptoms:**

- Burger menu doesn't work
- Sidebar doesn't slide in
- Overlay doesn't appear

**Solutions:**

1. Check if JavaScript is loaded
2. Verify no console errors
3. Try clicking the close button (✕) and reopening
4. Refresh the page

---

#### **Issue: Images not loading**

**Symptoms:**

- Broken image icons
- Missing product images

**Solutions:**

1. Check internet connection (images are from Pexels CDN)
2. Verify no ad blockers are blocking images
3. Check browser console for 404 errors
4. Wait a few seconds for images to load

---

#### **Issue: Responsive design not working**

**Symptoms:**

- Layout broken on mobile
- Elements overlapping
- Sidebar full-width not working

**Solutions:**

1. Clear browser cache
2. Check viewport meta tag in HTML
3. Verify CSS is loading correctly
4. Try different screen sizes/devices

---

### Debug Mode

To enable detailed logging, open browser console and run:

```javascript
// Check products
console.log("Products:", JSON.parse(localStorage.getItem("products")));

// Check cart
console.log("Cart:", JSON.parse(localStorage.getItem("cart")));

// Check current user
console.log("Current User:", JSON.parse(localStorage.getItem("currentUser")));

// Check all users
console.log("All Users:", JSON.parse(localStorage.getItem("users")));
```

### Reset Application

To completely reset the application:

```javascript
// Clear all data
localStorage.clear();

// Reload page
location.reload();
```

---

## ❓ FAQ

### General Questions

**Q: Is this a real e-commerce site?**  
A: No, ShopEase is a demonstration project. No real transactions occur, and no payment processing is implemented.

**Q: Where is the data stored?**  
A: All data is stored locally in your browser's localStorage. Data persists between sessions but is specific to your browser.

**Q: Can I add my own products?**  
A: Currently, products are hardcoded in `script.js`. You can modify the `products` array to add/edit products.

**Q: Is my password secure?**  
A: **No.** Passwords are stored in plain text in localStorage. This is for demonstration purposes only. Never use this authentication system in production.

### Feature Questions

**Q: Why do I need to login to add items to cart?**  
A: This is a security feature to ensure carts are associated with user accounts. Anonymous carts are cleared on logout.

**Q: Can I checkout and pay?**  
A: No, there's no payment integration. The checkout button redirects to the contact form for demonstration purposes.

**Q: How many products can I add to cart?**  
A: There's no limit. You can add as many products as you want with any quantity.

**Q: Can I filter products by category?**  
A: Yes! Click the burger menu (☰) to see categories, then click any category to filter products.

**Q: Does the search function work?**  
A: There's no search function currently implemented. You can browse by category or view all products.

### Technical Questions

**Q: Can I use this code in my project?**  
A: Yes! This is open-source. Check the license section for details.

**Q: How do I add more products?**  
A: Edit the `products` array in `script.js`:

```javascript
const products = [
  // Add your product here
  {
    id: 19,
    name: "New Product",
    price: 99.99,
    image: "url",
    description: "Description",
  },
];
```

**Q: Can I integrate a real backend?**  
A: Yes! You would need to:

1. Replace localStorage calls with API calls
2. Implement proper authentication (JWT, sessions)
3. Add payment processing (Stripe, PayPal)
4. Set up a database (MongoDB, PostgreSQL)

**Q: Why is OpenAI SDK in package.json?**  
A: It's listed as a dependency but not currently used in the code. It may be for future features or was added for testing.

**Q: How do I deploy this?**  
A: You can deploy to:

- **GitHub Pages**: Push to GitHub and enable Pages
- **Netlify**: Drag and drop the folder
- **Vercel**: Import from Git
- **Any static host**: Upload all files

### Customization Questions

**Q: How do I change the color scheme?**  
A: Edit CSS variables in `styles.css`:

```css
:root {
  --primary-color: #2563eb; /* Change this */
  --primary-hover: #1d4ed8; /* And this */
}
```

**Q: How do I change the logo?**  
A: Edit the logo text in `index.html`:

```html
<div class="logo"><h1>YourBrand</h1></div>
```

**Q: Can I add more pages?**  
A: Yes! Add a new section in `index.html` and update the navigation logic in `script.js`.

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

### Reporting Bugs

1. Check if the bug is already reported in Issues
2. Create a new issue with:
   - Clear title and description
   - Steps to reproduce
   - Expected vs actual behavior
   - Screenshots (if applicable)
   - Browser and OS information

### Suggesting Features

1. Open an issue with the "enhancement" label
2. Describe the feature and its benefits
3. Provide examples or mockups if possible

### Pull Requests

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines

- Follow existing code style
- Comment complex logic
- Test on multiple browsers
- Update documentation for new features
- Keep commits atomic and descriptive

---

## 📄 License

This project is licensed under the **MIT License**.

```
MIT License

Copyright (c) 2025 ShopEase

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 🙏 Acknowledgments

- **Images**: Product images from [Pexels](https://www.pexels.com/) (free stock photos)
- **Icons**: Emoji icons used for burger menu and close buttons
- **Fonts**: System fonts (Segoe UI, Tahoma, Geneva, Verdana, sans-serif)

---

## 📞 Support

For questions, issues, or suggestions:

- **Email**: support@shopease.com (demo email)
- **GitHub Issues**: [Create an issue](https://github.com/yourusername/shopease/issues)
- **Documentation**: You're reading it! 📖

---

## 🗺️ Roadmap

Future enhancements planned:

- [ ] Search functionality
- [ ] Product reviews and ratings
- [ ] Wishlist feature
- [ ] Order history
- [ ] Real payment integration
- [ ] Backend API integration
- [ ] Admin dashboard
- [ ] Product inventory management
- [ ] Email notifications
- [ ] Social media sharing
- [ ] Multi-language support
- [ ] Dark mode theme
- [ ] Progressive Web App (PWA)
- [ ] Accessibility improvements (ARIA labels)

---

## 📊 Project Stats

- **Lines of Code**: ~1,200+
- **Files**: 3 main files (HTML, CSS, JS)
- **Products**: 18 pre-loaded items
- **Pages**: 7 sections (Home, Products, Cart, Contact, Login, Register, Product Details)
- **Functions**: 30+ JavaScript functions
- **Responsive Breakpoints**: 3 (Desktop, Tablet, Mobile)

---

## 🎓 Learning Resources

Built this project and want to learn more? Check out:

- [MDN Web Docs](https://developer.mozilla.org/) - HTML, CSS, JavaScript reference
- [JavaScript.info](https://javascript.info/) - Modern JavaScript tutorial
- [CSS-Tricks](https://css-tricks.com/) - CSS tips and techniques
- [Web.dev](https://web.dev/) - Modern web development best practices

---

<div align="center">

**Made with ❤️ by the ShopEase Team**

⭐ Star this repo if you found it helpful!

[Report Bug](https://github.com/yourusername/shopease/issues) · [Request Feature](https://github.com/yourusername/shopease/issues)

</div>
