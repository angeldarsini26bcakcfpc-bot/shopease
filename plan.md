# ShopEase Project Plan

## 1. Project overview

ShopEase is a student-friendly online shop for affordable stationery, tech accessories, and everyday essentials. The first version is a front-end learning project: it uses sample product data, mock accounts, and browser storage. It does not charge real payments or require a server.

### Goals

- Help college students find products using search and category/price filters.
- Let shoppers add products to a cart and place a demo order.
- Require shoppers to sign in or create an account before checkout.
- Let signed-in shoppers review their past orders and open an order's details.
- Work well on both mobile and desktop, with practical accessibility built in.

### Agreed first-version decisions

- Keep the existing React + Vite JavaScript project.
- Include Home, Product List, Product Detail, Cart, Checkout, Login, Sign Up, Order History, and Order Details pages.
- On mobile, show products in a two-column grid and put filters in a slide-out panel.
- Use practical accessibility basics: keyboard access, visible focus, labels, useful error messages, and sufficient contrast.
- Make checkout a demo flow. It creates an order but does not process a real payment.
- Use React state, sample data, localStorage, and mock login instead of a backend.
- Require an account before checkout.
- **Still undecided:** whether cart and order history should persist across browser visits or only for the current browser session. The recommended beginner-friendly default is localStorage persistence.

## 2. Scope

### Included

- Responsive shared header/navigation and footer.
- Product catalog with search and category/price filters.
- Product details with description, price, image, stock indication, and add-to-cart action.
- Cart quantity editing, item removal, subtotal, and empty-cart state.
- Sign Up and Login demo forms.
- Account-required demo checkout and order confirmation.
- Order history list and individual order details.
- Loading-free sample-data experience with useful empty and error states.

### Not included in the first version

- Real user accounts, password security, or server-side authentication.
- Real payments, shipping-provider integration, or inventory synchronization.
- Admin tools, product management, or a backend database.
- Order cancellation, returns, or email notifications.

## 3. Pages and routes

Use React Router so pages have clear URLs and browser back/forward navigation works. Add it as a dependency during the routing step.

| Page | Suggested route | Main purpose |
|---|---|---|
| Home | `/` | Introduce ShopEase, show featured categories/products, and link to browsing. |
| Product List | `/products` | Search and filter the catalog, then open a product. |
| Product Detail | `/products/:productId` | Show one product and allow adding a chosen quantity to cart. |
| Cart | `/cart` | Review items, change quantities, remove items, and continue to checkout. |
| Checkout | `/checkout` | Collect demo delivery/contact details and create an order; redirect guests to Login. |
| Login | `/login` | Start a mock signed-in session. Link to Sign Up. |
| Sign Up | `/signup` | Create a mock account for the current browser. Link to Login. |
| Order History | `/orders` | List the signed-in shopper's orders, newest first. |
| Order Details | `/orders/:orderId` | Show items, totals, delivery details, and status for one order. |
| Not Found | `*` | Explain that a requested page does not exist and link back to Home. |

Protect Checkout, Order History, and Order Details with a simple signed-in check. If a visitor is signed out, send them to Login and return them to the intended page after mock sign-in. In this front-end demo, this is a navigation convenience, not security.

## 4. Suggested folder structure

This is the target structure as the project grows. Keep the existing Vite entry files (`src/main.jsx`, `src/App.jsx`, `src/index.css`, and `src/App.css`) and move or split code gradually rather than restructuring everything at once.

```text
shopease/
├── public/
│   ├── images/
│   └── icons.svg
├── src/
│   ├── app/
│   │   ├── App.jsx
│   │   └── routes.jsx
│   ├── assets/
│   │   └── products/
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Header.jsx
│   │   │   ├── Footer.jsx
│   │   │   └── PageLayout.jsx
│   │   ├── products/
│   │   │   ├── ProductCard.jsx
│   │   │   ├── ProductGrid.jsx
│   │   │   ├── ProductSearch.jsx
│   │   │   ├── ProductFilters.jsx
│   │   │   └── FilterDrawer.jsx
│   │   ├── cart/
│   │   │   ├── CartItem.jsx
│   │   │   └── OrderSummary.jsx
│   │   └── common/
│   │       ├── Button.jsx
│   │       ├── FormField.jsx
│   │       ├── EmptyState.jsx
│   │       └── ProtectedRoute.jsx
│   ├── pages/
│   │   ├── HomePage.jsx
│   │   ├── ProductListPage.jsx
│   │   ├── ProductDetailPage.jsx
│   │   ├── CartPage.jsx
│   │   ├── CheckoutPage.jsx
│   │   ├── LoginPage.jsx
│   │   ├── SignUpPage.jsx
│   │   ├── OrderHistoryPage.jsx
│   │   ├── OrderDetailsPage.jsx
│   │   └── NotFoundPage.jsx
│   ├── context/
│   │   ├── AuthContext.jsx
│   │   └── CartContext.jsx
│   ├── data/
│   │   └── products.js
│   ├── hooks/
│   │   └── useLocalStorage.js
│   ├── utils/
│   │   ├── currency.js
│   │   └── validation.js
│   ├── styles/
│   │   └── (optional shared styles)
│   ├── main.jsx
│   └── index.css
├── index.html
├── package.json
└── README.md
```

Do not create every folder before it is needed. Add a component or utility when a page needs it, and keep a small component close to its feature if that makes it easier to understand.

## 5. Component responsibilities

- **`App` / route configuration:** set up the router, shared providers, and page routes.
- **`PageLayout`:** render the shared header, main page area, and footer.
- **`Header`:** provide navigation, a cart item count, and Login or account links.
- **`ProductSearch`:** accept a search phrase and report it to the product list page.
- **`ProductFilters` / `FilterDrawer`:** choose category and price filters; the drawer must work with keyboard and touch.
- **`ProductCard`:** show a product summary and link to its detail page.
- **`ProductGrid`:** render product cards responsively.
- **`OrderSummary`:** show subtotal and, if introduced, clearly labeled demo shipping/tax amounts.
- **`AuthContext`:** expose the current mock user and sign-in/sign-out actions.
- **`CartContext`:** expose cart items and add, update, remove, and clear actions.
- **`ProtectedRoute`:** redirect signed-out visitors away from account-required pages.
- **`EmptyState`:** give helpful next steps for an empty cart or order history.
- **Page components:** compose feature components and handle page-level state and messages.

## 6. Data model

Use plain JavaScript objects and arrays first; add TypeScript only if the project later needs it. Store product and order IDs as stable strings.

### Product

```js
{
  id: "notebook-a5",
  name: "A5 Notebook",
  description: "Ruled pages for class notes.",
  category: "stationery",
  price: 3.99,
  image: "/images/notebook-a5.jpg",
  stock: 25
}
```

Suggested categories: `stationery`, `tech`, and `daily-essentials`. Keep prices as numbers in one documented currency, and format them through a shared currency utility.

### User (mock only)

```js
{
  id: "user-001",
  name: "Sample Student",
  email: "student@example.test"
}
```

Do not store real passwords or sensitive personal information in localStorage. For a beginner demo, sign-up can validate fields and create a mock signed-in user; clearly label this as a demo rather than secure authentication.

### Cart item

```js
{
  productId: "notebook-a5",
  quantity: 2
}
```

Derive product names and prices from the catalog using `productId`; do not maintain a second editable copy of product details in the cart.

### Order

```js
{
  id: "order-2026-001",
  userId: "user-001",
  items: [
    { productId: "notebook-a5", quantity: 2, unitPrice: 3.99 }
  ],
  subtotal: 7.98,
  status: "placed",
  createdAt: "2026-12-28T12:00:00.000Z",
  delivery: {
    name: "Sample Student",
    email: "student@example.test",
    addressLine: "1 College Road",
    city: "Example City",
    postalCode: "12345"
  }
}
```

An order should save the unit price at purchase time so that later product-price changes do not rewrite old order totals. Include only the delivery fields the demo actually asks the user to enter.

## 7. State and browser storage

- Keep the product catalog as local sample data in `src/data/products.js`.
- Use `AuthContext` for the mock signed-in user and `CartContext` for cart operations.
- Keep search phrase, selected filters, and open/closed filter drawer state local to the Product List page.
- Derive the cart subtotal from catalog prices and quantities; avoid storing values that can be calculated.
- Save order records when the demo checkout succeeds; show only the current user's orders.
- Use a small `useLocalStorage` helper only after basic React state works, so persistence remains understandable.
- Choose storage behavior before implementing persistence: the exact lifetime (across browser visits versus current session) remains undecided. Recommended default: persist cart, mock user, and orders in localStorage, with a clear "Sign out" action.
- Browser storage is for this local demo only. It is not a safe place for real credentials, payment data, or sensitive customer information.

## 8. Build steps

### Step 1: Confirm setup and run the starter

1. Open a terminal in the project folder.
2. Run `npm install` if dependencies are not installed.
3. Run `npm run dev` and open the local URL Vite prints.
4. Run `npm run lint` and `npm run build` once to learn the existing project checks.
5. Keep the current React + Vite JavaScript setup; replace the starter screen in small steps.

### Step 2: Plan the visual foundation

1. Choose a simple color palette, readable type sizes, spacing scale, and button styles.
2. Make shared CSS variables in `src/index.css`.
3. Define responsive page width and spacing for phone, tablet, and desktop.
4. Check text contrast and visible keyboard focus as styles are added.

### Step 3: Create shared layout and routing

1. Add React Router.
2. Create the shared header, footer, and page layout.
3. Add placeholder page components for each agreed route.
4. Add a Not Found page and verify navigation and browser back/forward behavior.

### Step 4: Add sample product data and browsing

1. Create a small catalog with several products across all three categories.
2. Build ProductCard and ProductGrid.
3. Add search, category filtering, and a simple price range filter.
4. Build Product Detail with a clear add-to-cart button.
5. Make the mobile catalog a two-column grid; open filters in a slide-out drawer with a close button and clear labels.

### Step 5: Implement cart behavior

1. Create CartContext with add, update quantity, remove, and clear actions.
2. Prevent invalid quantities and do not allow quantities above available sample stock.
3. Show a cart count in the header and calculate subtotal from current products.
4. Add empty-cart and unavailable-product states.
5. Test that cart changes are reflected in every relevant page.

### Step 6: Add mock sign-up and login

1. Create accessible forms with labels, required-field checks, and helpful inline errors.
2. Add mock sign-up and sign-in actions to AuthContext.
3. Show the signed-in state in the header and provide sign-out.
4. Explain in the UI or README that authentication is simulated and not secure.

### Step 7: Build checkout and order pages

1. Protect Checkout and order routes so they require a mock signed-in user.
2. If a visitor starts checkout while signed out, send them to Login and then back to Checkout.
3. Collect only the demo delivery/contact details needed to create an order.
4. Show a final order summary and a clear "Place demo order" action; do not request payment-card details.
5. On success, create an order, clear the cart, and link to Order Details.
6. Build Order History and Order Details, including empty states and invalid/missing order handling.

### Step 8: Add responsive behavior and accessibility checks

1. Test the header, forms, cart, and order pages at phone, tablet, and desktop widths.
2. Ensure the filter drawer can be opened and closed by keyboard, has a useful accessible name, and does not trap users unexpectedly.
3. Verify logical heading order, semantic buttons/links, form labels, visible focus, and clear validation feedback.
4. Ensure status or success messages are announced to assistive technology where appropriate.
5. Check contrast and avoid relying on color alone to communicate status.

### Step 9: Verify and document

1. Run `npm run lint` and fix issues introduced by the work.
2. Run `npm run build` and confirm it succeeds.
3. Manually test the core flow: browse → detail → add to cart → sign up/login → checkout → order confirmation → order history → order details.
4. Test empty cart, empty order history, invalid form input, unknown product, unknown order, and signed-out checkout.
5. Update `README.md` with setup commands, demo limitations, routes, and the chosen storage behavior.

## 9. Definition of done

- All agreed pages and navigation routes are present.
- Product search and filters work, including the mobile filter drawer.
- Cart changes and totals are correct.
- A signed-out visitor cannot place a demo order; they can create a mock account or log in.
- Demo checkout creates an order, clears the cart, and makes the order visible in history and details.
- Forms and navigation are usable by keyboard and have labels, visible focus, and clear errors.
- Empty and invalid states guide the shopper toward a next step.
- `npm run lint` and `npm run build` pass.
- The README clearly states that authentication and checkout are mock/demo behavior.