# 📖 ShopEase API Reference

Complete reference for all JavaScript functions, objects, and data structures in the ShopEase application.

---

## 📋 Table of Contents

- [Data Structures](#-data-structures)
- [Product Functions](#-product-functions)
- [Cart Functions](#-cart-functions)
- [Authentication Functions](#-authentication-functions)
- [Navigation Functions](#-navigation-functions)
- [Sidebar Functions](#-sidebar-functions)
- [Rendering Functions](#-rendering-functions)
- [Utility Functions](#-utility-functions)
- [Event Handlers](#-event-handlers)
- [Constants](#-constants)

---

## 📊 Data Structures

### Product Object

```typescript
interface Product {
  id: number; // Unique identifier
  name: string; // Product name
  price: number; // Price in USD
  image: string; // Image URL
  description: string; // Product description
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

---

### Cart Item Object

```typescript
interface CartItem {
  id: number; // Product ID
  name: string; // Product name
  price: number; // Product price
  image: string; // Product image URL
  quantity: number; // Quantity in cart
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

---

### User Object

```typescript
interface User {
  name: string; // Full name
  email: string; // Email address (unique)
  password: string; // Password (plain text - demo only!)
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

---

## 🛍️ Product Functions

### `initializeProducts()`

Initializes the product catalog in localStorage. If products are missing, empty, or invalid, resets to the default product list.

**Signature:**

```javascript
function initializeProducts(): void
```

**Usage:**

```javascript
initializeProducts();
```

**Behavior:**

- Checks if `products` exists in localStorage
- Validates that products is a non-empty array
- If invalid, overwrites with default product list
- Handles JSON parsing errors

---

### `getProducts()`

Retrieves the product list from localStorage.

**Signature:**

```javascript
function getProducts(): Product[]
```

**Returns:**

- `Product[]` - Array of product objects
- Falls back to hardcoded `products` array if localStorage is empty

**Usage:**

```javascript
const products = getProducts();
console.log(products.length); // 18
```

---

### `renderProductCard(product)`

Generates HTML markup for a single product card.

**Signature:**

```javascript
function renderProductCard(product: Product): string
```

**Parameters:**

- `product` (Product) - Product object to render

**Returns:**

- `string` - HTML string for product card

**Usage:**

```javascript
const product = { id: 1, name: "Product", price: 99.99, ... };
const html = renderProductCard(product);
document.getElementById('container').innerHTML = html;
```

**Generated HTML Structure:**

```html
<div class="product-card" onclick="viewProduct(1)">
  <img src="..." alt="Product Name" />
  <div class="product-info">
    <h3>Product Name</h3>
    <p>Description...</p>
    <div class="product-price">$99.99</div>
    <button class="btn-primary" onclick="tryAddToCart(1)">Add to Cart</button>
  </div>
</div>
```

---

### `renderProducts(page, category)`

Renders all products on the products page with optional category filtering.

**Signature:**

```javascript
function renderProducts(page?: number, category?: string): void
```

**Parameters:**

- `page` (number, optional) - Page number (currently unused, shows all products)
- `category` (string, optional) - Category to filter by

**Usage:**

```javascript
// Show all products
renderProducts();

// Show products page 1
renderProducts(1);

// Show electronics only
renderProducts(1, "electronics");
```

**Behavior:**

- Loads products from localStorage
- Applies category filter if provided
- Renders product cards to `#products-grid`
- Clears pagination (shows all items)
- Shows "No products available" if empty

---

### `renderFeaturedProducts()`

Renders the first 6 products as featured products on the home page.

**Signature:**

```javascript
function renderFeaturedProducts(): void
```

**Usage:**

```javascript
renderFeaturedProducts();
```

**Behavior:**

- Gets first 6 products
- Renders to `#featured-products`
- Initializes banner slider with product images

---

### `viewProduct(id)`

Opens the sidebar and displays product details for quick view.

**Signature:**

```javascript
function viewProduct(id: number): void
```

**Parameters:**

- `id` (number) - Product ID to view

**Usage:**

```javascript
viewProduct(5);
```

**Behavior:**

- Renders product details in sidebar
- Opens sidebar
- Shows product image, name, description, price, and "Add to Cart" button

---

### `renderProductDetails(productId)`

Renders detailed product view on the product details page.

**Signature:**

```javascript
function renderProductDetails(productId: number): void
```

**Parameters:**

- `productId` (number) - Product ID to display

**Usage:**

```javascript
renderProductDetails(5);
```

**Behavior:**

- Finds product by ID
- Renders large product image and full details
- Updates `lastViewedProductId` variable
- Shows "Product not found" if invalid ID

---

## 🛒 Cart Functions

### `getCart()`

Retrieves the shopping cart from localStorage.

**Signature:**

```javascript
function getCart(): CartItem[]
```

**Returns:**

- `CartItem[]` - Array of cart item objects
- Empty array `[]` if cart doesn't exist

**Usage:**

```javascript
const cart = getCart();
console.log(cart.length); // Number of unique items
```

---

### `saveCart(cart)`

Saves the shopping cart to localStorage and updates the cart count badge.

**Signature:**

```javascript
function saveCart(cart: CartItem[]): void
```

**Parameters:**

- `cart` (CartItem[]) - Array of cart items to save

**Usage:**

```javascript
const cart = getCart();
cart.push(newItem);
saveCart(cart);
```

**Side Effects:**

- Saves to localStorage as `'cart'`
- Calls `updateCartCount()` to update UI

---

### `addToCart(productId)`

Adds a product to the shopping cart. **Requires user to be logged in.**

**Signature:**

```javascript
function addToCart(productId: number): void
```

**Parameters:**

- `productId` (number) - ID of product to add

**Usage:**

```javascript
addToCart(5);
```

**Behavior:**

- Checks if user is logged in (redirects to login if not)
- Finds product by ID
- If product already in cart, increases quantity
- If new product, adds with quantity 1
- Saves cart and shows success alert

**Security:**

- Requires authentication
- Validates product exists

---

### `tryAddToCart(productId)`

Safe wrapper for `addToCart()` that handles authentication checks.

**Signature:**

```javascript
function tryAddToCart(productId: number): void
```

**Parameters:**

- `productId` (number) - ID of product to add

**Usage:**

```javascript
tryAddToCart(5);
```

**Behavior:**

- Checks if user is logged in
- Shows alert if not logged in
- Redirects to login page after 200ms
- Calls `addToCart()` if authenticated

---

### `removeFromCart(productId)`

Removes a product from the shopping cart.

**Signature:**

```javascript
function removeFromCart(productId: number): void
```

**Parameters:**

- `productId` (number) - ID of product to remove

**Usage:**

```javascript
removeFromCart(5);
```

**Behavior:**

- Filters out product from cart
- Saves updated cart
- Re-renders cart if on cart page

---

### `updateQuantity(productId, change)`

Updates the quantity of a product in the cart.

**Signature:**

```javascript
function updateQuantity(productId: number, change: number): void
```

**Parameters:**

- `productId` (number) - ID of product to update
- `change` (number) - Amount to change quantity by (+1 or -1)

**Usage:**

```javascript
updateQuantity(5, 1); // Increase by 1
updateQuantity(5, -1); // Decrease by 1
```

**Behavior:**

- Finds product in cart
- Adjusts quantity by `change`
- If quantity becomes 0 or negative, removes product
- Saves cart and re-renders if on cart page

---

### `updateCartCount()`

Updates the cart count badge in the navigation.

**Signature:**

```javascript
function updateCartCount(): void
```

**Usage:**

```javascript
updateCartCount();
```

**Behavior:**

- Calculates total items (sum of all quantities)
- Updates all elements with class `.cart-count`
- Shows total number of items, not unique products

---

### `renderCart()`

Renders the shopping cart page with all items and order summary.

**Signature:**

```javascript
function renderCart(): void
```

**Usage:**

```javascript
renderCart();
```

**Behavior:**

- If cart is empty, shows empty state
- If cart has items, shows:
  - Cart items with images, names, prices
  - Quantity controls (+/- buttons)
  - Remove buttons
  - Order summary with subtotal and total
  - Checkout button
- Binds checkout button to redirect to contact page

---

### `emptyCartIfNotLoggedIn()`

Clears the cart if no user is logged in. Security feature.

**Signature:**

```javascript
function emptyCartIfNotLoggedIn(): void
```

**Usage:**

```javascript
emptyCartIfNotLoggedIn();
```

**Behavior:**

- Checks if user is logged in
- If not logged in and cart has items, empties cart
- Updates cart count

**Called:**

- On page load
- After logout

---

## 👤 Authentication Functions

### `handleLogin()`

Sets up the login form event listener.

**Signature:**

```javascript
function handleLogin(): void
```

**Usage:**

```javascript
handleLogin();
```

**Behavior:**

- Attaches submit event to `#login-form`
- Validates email and password
- Checks credentials against stored users
- If valid:
  - Saves user to `currentUser` in localStorage
  - Shows success alert
  - Updates navigation
  - Redirects to home page
- If invalid:
  - Shows error message

**Automatically called on page load.**

---

### `handleRegister()`

Sets up the registration form event listener.

**Signature:**

```javascript
function handleRegister(): void
```

**Usage:**

```javascript
handleRegister();
```

**Behavior:**

- Attaches submit event to `#register-form`
- Validates all fields
- Checks password confirmation
- Checks email uniqueness
- If valid:
  - Adds user to `users` array in localStorage
  - Shows success message
  - Redirects to login after 1.2s
- If invalid:
  - Shows appropriate error message

**Automatically called on page load.**

---

### `doLogout()`

Logs out the current user and clears their cart.

**Signature:**

```javascript
function doLogout(): void
```

**Usage:**

```javascript
doLogout();
```

**Behavior:**

- Removes `currentUser` from localStorage
- Shows logout alert
- Updates navigation (Login/Logout toggle)
- Updates add to cart buttons
- Clears cart (calls `emptyCartIfNotLoggedIn()`)
- Redirects to home page

---

### `updateUserNav()`

Updates the navigation link to show "Login" or "Logout" based on authentication state.

**Signature:**

```javascript
function updateUserNav(): void
```

**Usage:**

```javascript
updateUserNav();
```

**Behavior:**

- Checks if user is logged in
- If logged in:
  - Changes link text to "Logout"
  - Updates onclick to call `doLogout()`
- If not logged in:
  - Changes link text to "Login"
  - Updates onclick to show login page

---

## 🧭 Navigation Functions

### `showPage(page)`

Navigates to a specific page (section) in the single-page application.

**Signature:**

```javascript
function showPage(page: string): void
```

**Parameters:**

- `page` (string) - Page identifier

**Valid Pages:**

- `'home'` - Home page
- `'products'` - Products page
- `'product-details'` - Product details page
- `'cart'` - Shopping cart
- `'contact'` - Contact form
- `'login'` - Login form
- `'register'` - Registration form

**Usage:**

```javascript
showPage("products");
showPage("cart");
```

**Behavior:**

- Hides all sections (removes `.active` class)
- Shows target section (adds `.active` class)
- Updates navigation (highlights active link)
- Calls page-specific render function:
  - `home` → `renderFeaturedProducts()`
  - `products` → `renderProducts(1)`
  - `product-details` → `renderProductDetails(lastViewedProductId)`
  - `cart` → `renderCart()`
- Updates add to cart buttons based on auth state

---

## 📱 Sidebar Functions

### `openSidebar()`

Opens the product sidebar.

**Signature:**

```javascript
function openSidebar(): void
```

**Usage:**

```javascript
openSidebar();
```

**Behavior:**

- Adds `.open` class to sidebar
- Shows overlay
- Sidebar slides in from left

---

### `closeSidebar()`

Closes the product sidebar.

**Signature:**

```javascript
function closeSidebar(): void
```

**Usage:**

```javascript
closeSidebar();
```

**Behavior:**

- Removes `.open` class from sidebar
- Hides overlay
- Sidebar slides out to left

---

### `toggleSidebar()`

Toggles the sidebar open/closed state.

**Signature:**

```javascript
function toggleSidebar(): void
```

**Usage:**

```javascript
toggleSidebar();
```

**Behavior:**

- If open, closes sidebar
- If closed, opens sidebar

---

### `renderSidebarCategories()`

Renders the category list in the sidebar.

**Signature:**

```javascript
function renderSidebarCategories(): void
```

**Usage:**

```javascript
renderSidebarCategories();
```

**Behavior:**

- Analyzes products to derive categories
- Uses keyword mapping:
  - `electronics` - headphone, smart, usb, webcam, monitor, etc.
  - `accessories` - backpack, stand, tripod, case, hub
  - `home` - lamp
  - `gaming` - gaming, chair, keyboard
  - `wearables` - watch
  - `mobile` - phone, charger, power bank
- Renders clickable category items
- Clicking category filters products page

---

### `renderSidebarProduct(productId)`

Renders a single product's details in the sidebar for quick view.

**Signature:**

```javascript
function renderSidebarProduct(productId: number): void
```

**Parameters:**

- `productId` (number) - Product ID to display

**Usage:**

```javascript
renderSidebarProduct(5);
```

**Behavior:**

- Finds product by ID
- Updates sidebar header with product name
- Renders product image, name, description, price
- Shows "Add to Cart" button
- Shows "Product not found" if invalid ID

---

### `onSidebarCategoryClick(event, category)`

Handles category click in sidebar.

**Signature:**

```javascript
function onSidebarCategoryClick(event: Event, category: string): void
```

**Parameters:**

- `event` (Event) - Click event
- `category` (string) - Category name

**Usage:**

```javascript
onSidebarCategoryClick(event, "electronics");
```

**Behavior:**

- Stops event propagation
- Closes sidebar
- Navigates to products page
- Filters products by category

---

## 🎨 Rendering Functions

### `renderFeaturedProducts()`

See [Product Functions](#renderfeaturedproducts) above.

---

### `renderProducts(page, category)`

See [Product Functions](#renderproductspage-category) above.

---

### `renderProductCard(product)`

See [Product Functions](#renderproductcardproduct) above.

---

### `renderProductDetails(productId)`

See [Product Functions](#renderproductdetailsproductid) above.

---

### `renderCart()`

See [Cart Functions](#rendercart) above.

---

## 🔧 Utility Functions

### `capitalize(s)`

Capitalizes the first letter of a string.

**Signature:**

```javascript
function capitalize(s: string): string
```

**Parameters:**

- `s` (string) - String to capitalize

**Returns:**

- `string` - Capitalized string
- Returns original value if not a string

**Usage:**

```javascript
capitalize("electronics"); // 'Electronics'
capitalize("gaming"); // 'Gaming'
```

---

### `updateAddButtons()`

Updates all "Add to Cart" buttons based on authentication state.

**Signature:**

```javascript
function updateAddButtons(): void
```

**Usage:**

```javascript
updateAddButtons();
```

**Behavior:**

- Checks if user is logged in
- If logged in, clears button titles
- If not logged in, sets title to "Login required"
- Does not disable buttons (handled by `tryAddToCart`)

---

### `bindCheckoutButtons()`

Binds all checkout buttons to redirect to the contact page.

**Signature:**

```javascript
function bindCheckoutButtons(): void
```

**Usage:**

```javascript
bindCheckoutButtons();
```

**Behavior:**

- Finds all elements with class `.btn-checkout`
- Attaches click handler to show contact page
- Prevents default link behavior

---

## 🎬 Event Handlers

### `handleContactForm()`

Sets up the contact form event listener.

**Signature:**

```javascript
function handleContactForm(): void
```

**Usage:**

```javascript
handleContactForm();
```

**Behavior:**

- Attaches submit event to `#contact-form`
- Prevents default form submission
- Shows success message
- Resets form
- Hides success message after 3 seconds

**Automatically called on page load.**

---

## 🎠 Banner Functions

### `initBannerSlider(images)`

Initializes the hero banner slider with product images.

**Signature:**

```javascript
function initBannerSlider(images: string[]): void
```

**Parameters:**

- `images` (string[]) - Array of image URLs

**Usage:**

```javascript
const images = [
  "https://example.com/image1.jpg",
  "https://example.com/image2.jpg",
  "https://example.com/image3.jpg",
];
initBannerSlider(images);
```

**Behavior:**

- Builds banner slides from image URLs
- Starts auto-rotation (2-second interval)
- Clears previous timer if exists
- Calls `moveBanner()` to position slides

---

### `moveBanner()`

Moves the banner to show the current slide.

**Signature:**

```javascript
function moveBanner(): void
```

**Usage:**

```javascript
moveBanner();
```

**Behavior:**

- Calculates slide width
- Applies CSS transform to slide track
- Uses `bannerIndex` to determine position

---

## 📊 Constants

### `products`

Default product catalog array.

**Type:** `Product[]`

**Length:** 18 products

**Usage:**

```javascript
console.log(products.length); // 18
console.log(products[0].name); // "Wireless Headphones"
```

---

### `currentPage`

Currently active page identifier.

**Type:** `string`

**Default:** `'home'`

**Usage:**

```javascript
console.log(currentPage); // 'home', 'products', 'cart', etc.
```

---

### `lastViewedProductId`

ID of the last viewed product (for product details page).

**Type:** `number | null`

**Default:** `null`

**Usage:**

```javascript
console.log(lastViewedProductId); // 5
```

---

### `bannerIndex`

Current banner slide index.

**Type:** `number`

**Default:** `0`

**Usage:**

```javascript
console.log(bannerIndex); // 0, 1, 2, ...
```

---

### `bannerTimer`

Timer ID for banner auto-rotation.

**Type:** `number | null`

**Default:** `null`

**Usage:**

```javascript
clearInterval(bannerTimer); // Stop banner rotation
```

---

## 🌐 Global Exports

These functions are exposed on the `window` object for inline event handlers:

```javascript
window.addToCart = tryAddToCart;
window.removeFromCart = removeFromCart;
window.updateQuantity = updateQuantity;
window.renderProducts = (page) => {
  showPage("products");
  renderProducts(page);
};
```

**Usage in HTML:**

```html
<button onclick="addToCart(5)">Add to Cart</button>
<button onclick="removeFromCart(5)">Remove</button>
<button onclick="updateQuantity(5, 1)">+</button>
```

---

## 📝 localStorage Keys

| Key           | Type           | Description              |
| ------------- | -------------- | ------------------------ |
| `products`    | `Product[]`    | Product catalog          |
| `cart`        | `CartItem[]`   | Shopping cart items      |
| `users`       | `User[]`       | Registered users         |
| `currentUser` | `User \| null` | Currently logged-in user |

**Example:**

```javascript
// Get products
const products = JSON.parse(localStorage.getItem("products"));

// Get cart
const cart = JSON.parse(localStorage.getItem("cart"));

// Get current user
const user = JSON.parse(localStorage.getItem("currentUser"));
```

---

## 🔍 Type Definitions (TypeScript)

For TypeScript projects, here are the type definitions:

```typescript
// Product type
interface Product {
  id: number;
  name: string;
  price: number;
  image: string;
  description: string;
}

// Cart item type
interface CartItem {
  id: number;
  name: string;
  price: number;
  image: string;
  quantity: number;
}

// User type
interface User {
  name: string;
  email: string;
  password: string;
}

// Page type
type Page =
  | "home"
  | "products"
  | "product-details"
  | "cart"
  | "contact"
  | "login"
  | "register";

// Category type
type Category =
  | "electronics"
  | "accessories"
  | "home"
  | "gaming"
  | "wearables"
  | "mobile";
```

---

## 📚 Quick Reference

### Common Operations

```javascript
// Get all products
const products = getProducts();

// Get cart
const cart = getCart();

// Add product to cart (with login check)
tryAddToCart(5);

// Remove product from cart
removeFromCart(5);

// Update quantity
updateQuantity(5, 1); // Increase
updateQuantity(5, -1); // Decrease

// Navigate to page
showPage("products");

// Open/close sidebar
openSidebar();
closeSidebar();

// Check if user logged in
const user = JSON.parse(localStorage.getItem("currentUser"));
if (user) {
  console.log("Logged in as:", user.name);
}

// Logout
doLogout();

// Clear all data
localStorage.clear();
```

---

**Need more help?** Check the [README.md](README.md) or [DEVELOPER_GUIDE.md](DEVELOPER_GUIDE.md) for detailed explanations and examples.
