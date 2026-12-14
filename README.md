# 🛍️ ShopEase – E-Commerce Storefront

## 📌 Project Overview

ShopEase is a responsive e-commerce storefront developed using React.js. It allows users to browse products, search for items, filter products by category, view product details, and manage a shopping cart.

The application uses the free Fake Store API to fetch real product information dynamically.

This project is developed as part of **Milestone Project 2 – E-Commerce Storefront (React)**.

## 🎯 Objectives

- Build a responsive e-commerce website using React.
- Understand React components, props, and state.
- Fetch product data using API integration.
- Implement navigation using React Router.
- Manage shopping cart using Context API.
- Store cart information using LocalStorage.
- Create a user-friendly shopping experience.

## ✨ Features
![alt text](<Screenshot 2026-12-14 084424.png>)
![alt text](<Screenshot 2026-12-14 084424-1.png>)
### Core Features
- Display products dynamically from Fake Store API.
- Product listing with images, titles, prices, and ratings.
- Individual product details page.
- Add products to shopping cart.
- Increase and decrease product quantities.
- Remove products from cart.
- Automatically calculate total price.
- Display live cart item count.
- Loading and error handling.
- Responsive design.

### Additional Features
- Search products by title.
- Filter products by category.
- Sort products by price (low to high and high to low).
- Save cart data using LocalStorage.
- Empty cart message.
- Custom 404 Not Found page.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| JavaScript | Application logic |
| HTML5 | Website structure |
| CSS3 | Styling and responsive design |
| Vite | Development environment |
| React Router DOM | Page navigation |
| Context API | Cart state management |
| LocalStorage | Cart persistence |
| Fake Store API | Product data |
| Git & GitHub | Version control |

## 🌐 API Integration

**API Base URL:** https://fakestoreapi.com

Endpoints used:

- GET `/products` – Fetch all products.
- GET `/products/:id` – Fetch a single product.
- GET `/products/categories` – Fetch all categories.
- GET `/products/category/:categoryName` – Fetch products by category.

## 📂 Project Structure

```text
shopease/
│
├── public/
│
├── src/
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── ProductCard.jsx
│   │   ├── SearchBar.jsx
│   │   ├── CategoryFilter.jsx
│   │   └── Footer.jsx
│   │
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── ProductDetails.jsx
│   │   ├── Cart.jsx
│   │   └── NotFound.jsx
│   │
│   ├── context/
│   │   └── CartContext.jsx
│   │
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
│
├── .gitignore
├── package.json
└── README.md
```

## ⚙️ Installation and Setup

### Step 1: Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the project folder

```bash
cd shopease
```

### Step 3: Install dependencies

```bash
npm install
```

### Step 4: Start the development server

```bash
npm run dev
```

### Step 5: Open in browser

```text
http://localhost:5173/
```

## 📸