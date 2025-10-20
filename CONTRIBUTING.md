# 🤝 Contributing to ShopEase

First off, thank you for considering contributing to ShopEase! It's people like you that make ShopEase such a great tool.

---

## 📋 Table of Contents

- [Code of Conduct](#-code-of-conduct)
- [Getting Started](#-getting-started)
- [How Can I Contribute?](#-how-can-i-contribute)
- [Development Process](#-development-process)
- [Style Guidelines](#-style-guidelines)
- [Commit Guidelines](#-commit-guidelines)
- [Pull Request Process](#-pull-request-process)
- [Community](#-community)

---

## 📜 Code of Conduct

This project and everyone participating in it is governed by our Code of Conduct. By participating, you are expected to uphold this code.

### Our Pledge

We pledge to make participation in our project a harassment-free experience for everyone, regardless of:

- Age
- Body size
- Disability
- Ethnicity
- Gender identity and expression
- Level of experience
- Nationality
- Personal appearance
- Race
- Religion
- Sexual identity and orientation

### Our Standards

**Positive behavior includes:**

- Using welcoming and inclusive language
- Being respectful of differing viewpoints
- Gracefully accepting constructive criticism
- Focusing on what is best for the community
- Showing empathy towards other community members

**Unacceptable behavior includes:**

- Trolling, insulting/derogatory comments, and personal attacks
- Public or private harassment
- Publishing others' private information without permission
- Other conduct which could reasonably be considered inappropriate

---

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- A code editor (VS Code, Sublime Text, Atom, etc.)
- Git installed on your machine
- Basic knowledge of HTML, CSS, and JavaScript

### Setting Up Your Development Environment

1. **Fork the Repository**

   - Click the "Fork" button at the top right of the repository page

2. **Clone Your Fork**

   ```bash
   git clone https://github.com/YOUR-USERNAME/shopease.git
   cd shopease
   ```

3. **Add Upstream Remote**

   ```bash
   git remote add upstream https://github.com/ORIGINAL-OWNER/shopease.git
   ```

4. **Start Development Server**

   ```bash
   # Using Python
   python -m http.server 8000

   # Or using Node.js
   npx http-server -p 8000
   ```

5. **Open in Browser**
   ```
   http://localhost:8000
   ```

---

## 💡 How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check the existing issues to avoid duplicates.

**When reporting a bug, include:**

- **Clear title and description**
- **Steps to reproduce** the issue
- **Expected behavior** vs **actual behavior**
- **Screenshots** (if applicable)
- **Browser and OS** information
- **Console errors** (if any)

**Bug Report Template:**

```markdown
**Describe the bug**
A clear description of what the bug is.

**To Reproduce**
Steps to reproduce the behavior:

1. Go to '...'
2. Click on '...'
3. Scroll down to '...'
4. See error

**Expected behavior**
What you expected to happen.

**Screenshots**
If applicable, add screenshots.

**Environment:**

- Browser: [e.g. Chrome 120]
- OS: [e.g. Windows 11]
- Device: [e.g. Desktop, iPhone 12]

**Additional context**
Any other context about the problem.
```

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues.

**When suggesting an enhancement, include:**

- **Clear title and description**
- **Use case** - Why is this enhancement needed?
- **Proposed solution** - How should it work?
- **Alternatives considered** - What other solutions did you think about?
- **Mockups or examples** (if applicable)

**Enhancement Template:**

```markdown
**Is your feature request related to a problem?**
A clear description of the problem.

**Describe the solution you'd like**
A clear description of what you want to happen.

**Describe alternatives you've considered**
Other solutions or features you've considered.

**Additional context**
Mockups, examples, or other context.
```

### Your First Code Contribution

Unsure where to begin? Look for issues labeled:

- `good first issue` - Good for newcomers
- `help wanted` - Extra attention needed
- `beginner friendly` - Easy to tackle

### Pull Requests

1. Fork the repo and create your branch from `main`
2. Make your changes
3. Test your changes thoroughly
4. Update documentation if needed
5. Submit a pull request

---

## 🔧 Development Process

### Branching Strategy

We use a simple branching model:

- `main` - Production-ready code
- `develop` - Development branch (if applicable)
- `feature/feature-name` - New features
- `bugfix/bug-name` - Bug fixes
- `hotfix/issue-name` - Urgent fixes

### Creating a Branch

```bash
# For a new feature
git checkout -b feature/add-search-functionality

# For a bug fix
git checkout -b bugfix/fix-cart-count

# For a hotfix
git checkout -b hotfix/fix-login-error
```

### Making Changes

1. **Make your changes** in your branch
2. **Test thoroughly** - Check all affected functionality
3. **Update documentation** - Keep docs in sync with code
4. **Add comments** - Explain complex logic
5. **Follow style guidelines** - Keep code consistent

### Testing Your Changes

**Manual Testing Checklist:**

- [ ] Test on Chrome, Firefox, and Safari
- [ ] Test on desktop and mobile
- [ ] Test all affected features
- [ ] Check browser console for errors
- [ ] Verify localStorage operations
- [ ] Test with empty/full cart
- [ ] Test logged in/logged out states
- [ ] Check responsive design

**Test Scenarios:**

```javascript
// Example test scenarios

// Test 1: Add product to cart (logged in)
1. Login with test account
2. Navigate to products page
3. Click "Add to Cart" on any product
4. Verify cart count increases
5. Navigate to cart page
6. Verify product appears in cart

// Test 2: Add product to cart (logged out)
1. Logout if logged in
2. Navigate to products page
3. Click "Add to Cart" on any product
4. Verify alert appears
5. Verify redirected to login page

// Test 3: Update cart quantity
1. Add product to cart
2. Navigate to cart page
3. Click "+" button
4. Verify quantity increases
5. Verify total updates
6. Click "-" button
7. Verify quantity decreases
```

### Keeping Your Fork Updated

```bash
# Fetch upstream changes
git fetch upstream

# Merge upstream changes
git checkout main
git merge upstream/main

# Update your feature branch
git checkout feature/your-feature
git rebase main
```

---

## 📝 Style Guidelines

### JavaScript Style Guide

**General Principles:**

- Use ES6+ features
- Prefer `const` over `let`, avoid `var`
- Use arrow functions for callbacks
- Use template literals for strings
- Use destructuring where appropriate
- Keep functions small and focused

**Examples:**

```javascript
// ✅ Good
const getProducts = () => {
  const products = JSON.parse(localStorage.getItem("products")) || [];
  return products;
};

const renderProduct = (product) => {
  const { id, name, price, image } = product;
  return `
        <div class="product-card">
            <h3>${name}</h3>
            <p>$${price.toFixed(2)}</p>
        </div>
    `;
};

// ❌ Bad
function getProducts() {
  var products = JSON.parse(localStorage.getItem("products"));
  if (products == null) {
    products = [];
  }
  return products;
}

function renderProduct(product) {
  return '<div class="product-card"><h3>' + product.name + "</h3></div>";
}
```

**Naming Conventions:**

- Functions: `camelCase` (e.g., `getProducts`, `renderCart`)
- Variables: `camelCase` (e.g., `currentUser`, `cartItems`)
- Constants: `UPPER_SNAKE_CASE` (e.g., `MAX_ITEMS`, `API_URL`)
- Classes: `PascalCase` (e.g., `ProductCard`, `ShoppingCart`)

**Comments:**

```javascript
// ✅ Good - Explain WHY, not WHAT
// Ensure products exist in localStorage to prevent rendering errors
if (!localStorage.getItem("products")) {
  initializeProducts();
}

// ❌ Bad - Obvious comment
// Get products from localStorage
const products = getProducts();
```

### HTML Style Guide

**General Principles:**

- Use semantic HTML5 elements
- Use meaningful IDs and classes
- Keep markup clean and readable
- Use data attributes for custom data
- Indent nested elements

**Examples:**

```html
<!-- ✅ Good -->
<section id="products" class="section">
  <div class="container">
    <h2 class="section-title">Our Products</h2>
    <div class="product-grid" id="products-grid"></div>
  </div>
</section>

<!-- ❌ Bad -->
<div id="products">
  <div>
    <div>Our Products</div>
    <div id="products-grid"></div>
  </div>
</div>
```

### CSS Style Guide

**General Principles:**

- Use CSS custom properties for theming
- Use BEM naming (optional but recommended)
- Group related properties
- Use shorthand properties
- Mobile-first responsive design

**Examples:**

```css
/* ✅ Good */
.product-card {
  /* Positioning */
  position: relative;

  /* Display & Box Model */
  display: flex;
  flex-direction: column;
  padding: 16px;
  margin: 8px;

  /* Typography */
  font-size: 16px;
  color: var(--text-dark);

  /* Visual */
  background: white;
  border: 1px solid var(--border-color);
  border-radius: 8px;

  /* Animation */
  transition: transform 0.3s ease;
}

.product-card:hover {
  transform: translateY(-4px);
}

/* ❌ Bad */
.product-card {
  background: white;
  position: relative;
  color: #333;
  border-radius: 8px;
  display: flex;
  padding: 16px;
  border: 1px solid #ccc;
  margin: 8px;
  font-size: 16px;
  flex-direction: column;
}
```

### File Organization

```
shopease/
├── index.html          # Main HTML (keep clean, minimal inline JS)
├── script.js           # All JavaScript logic
├── styles.css          # All styles
├── README.md           # User documentation
├── DEVELOPER_GUIDE.md  # Developer documentation
├── API_REFERENCE.md    # API documentation
├── CONTRIBUTING.md     # This file
└── CHANGELOG.md        # Version history
```

---

## 💬 Commit Guidelines

### Commit Message Format

We follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**

- `feat` - New feature
- `fix` - Bug fix
- `docs` - Documentation changes
- `style` - Code style changes (formatting, no logic change)
- `refactor` - Code refactoring
- `perf` - Performance improvements
- `test` - Adding or updating tests
- `chore` - Maintenance tasks

**Examples:**

```bash
# Feature
git commit -m "feat(cart): add quantity adjustment buttons"

# Bug fix
git commit -m "fix(auth): resolve login redirect issue"

# Documentation
git commit -m "docs(readme): update installation instructions"

# Refactor
git commit -m "refactor(products): simplify product rendering logic"

# Multiple changes
git commit -m "feat(search): add product search functionality

- Add search input to header
- Implement search filtering logic
- Update products page to show search results
- Add search result count display

Closes #123"
```

### Commit Best Practices

- **Write clear, descriptive messages**
- **Keep commits atomic** - One logical change per commit
- **Commit often** - Small, frequent commits are better
- **Reference issues** - Use `Closes #123` or `Fixes #456`
- **Use present tense** - "Add feature" not "Added feature"

---

## 🔄 Pull Request Process

### Before Submitting

1. **Update your branch** with latest `main`

   ```bash
   git fetch upstream
   git rebase upstream/main
   ```

2. **Test thoroughly** - See testing checklist above

3. **Update documentation** - Keep docs in sync

4. **Run code checks** (if applicable)

   ```bash
   # Lint your code
   npm run lint

   # Format your code
   npm run format
   ```

### Creating a Pull Request

1. **Push your branch** to your fork

   ```bash
   git push origin feature/your-feature
   ```

2. **Open a Pull Request** on GitHub

3. **Fill out the PR template**

**PR Template:**

```markdown
## Description

Brief description of changes.

## Type of Change

- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update

## How Has This Been Tested?

Describe the tests you ran.

## Checklist

- [ ] My code follows the style guidelines
- [ ] I have performed a self-review
- [ ] I have commented my code where needed
- [ ] I have updated the documentation
- [ ] My changes generate no new warnings
- [ ] I have tested on multiple browsers
- [ ] I have tested responsive design

## Screenshots (if applicable)

Add screenshots to demonstrate changes.

## Related Issues

Closes #123
```

### PR Review Process

1. **Automated checks** run (if configured)
2. **Maintainers review** your code
3. **Address feedback** if requested
4. **Approval** from maintainer(s)
5. **Merge** into main branch

### After Your PR is Merged

1. **Delete your branch**

   ```bash
   git branch -d feature/your-feature
   git push origin --delete feature/your-feature
   ```

2. **Update your fork**

   ```bash
   git checkout main
   git pull upstream main
   git push origin main
   ```

3. **Celebrate!** 🎉 You've contributed to ShopEase!

---

## 🌟 Recognition

Contributors will be recognized in:

- README.md contributors section
- CHANGELOG.md for their contributions
- GitHub contributors page

---

## 📞 Community

### Getting Help

- **GitHub Issues** - For bugs and feature requests
- **Discussions** - For questions and general discussion
- **Email** - support@shopease.com (demo email)

### Stay Updated

- **Watch** the repository for updates
- **Star** the repository if you find it useful
- **Follow** the project for announcements

---

## 📄 License

By contributing to ShopEase, you agree that your contributions will be licensed under the MIT License.

---

## 🙏 Thank You!

Your contributions make ShopEase better for everyone. We appreciate your time and effort!

**Happy coding!** 🚀
