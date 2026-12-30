# Blinkit Clone — Project Plan

## 1. Project brief
Blinkit Clone is a quick-commerce React web app for ordering groceries and daily essentials with a fast, mobile-first UI. There is no backend — product data comes from a local JSON file (`products.json`), while the cart, mock user session, and past orders are stored in `localStorage`.

## 2. Pages and routes
| Route | Page | Purpose |
| :--- | :--- | :--- |
| `/` | Home | Delivery ETA/location bar, promo banner, category strips, featured products |
| `/products` | Product List | Browse all groceries with search, category filter, and price sort |
| `/products/:id` | Product Detail | Product image, unit/weight, price, description, quantity, Add to Cart |
| `/cart` | Cart | Review items, update qty (+/-), remove items, subtotal, delivery fee, total |
| `/checkout` | Checkout | 3-step flow: delivery address, mock payment, order review |
| `/login` | Login / Register | Mock login stored in `localStorage` |
| `/order/:id` | Order Confirmation | Order ID, estimated delivery time, order summary, Continue Shopping |
| `/orders` | Order History | List of past orders loaded from `localStorage` |
| `*` | 404 Not Found | Friendly error message with a link back to Home |

## 3. Tech stack
Vite + React, Tailwind CSS, shadcn/ui, React Router, Context API, `localStorage`

## 4. Folder structure
```text
src/
├── components/   # Navbar (with location & search), Footer, Layout, ProductCard, FilterBar, CartItem, CheckoutForm
├── pages/        # Home, Products, ProductDetail, Cart, Checkout, Login, OrderConfirmation, OrderHistory, NotFound
├── context/      # CartContext, AuthContext
├── data/         # products.json (Fruits & Veg, Dairy, Snacks, Beverages, Household)
└── assets/       # Product images and banners