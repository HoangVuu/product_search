# Quick Order – Product Search & Cart

A simple React Native (Expo) mobile screen for pharmacy staff to search products and create a quick order. Built with TypeScript.

## How to Run the App

**Prerequisites:** Node.js (v18+), npm, and [Expo Go](https://expo.dev/go) on your device (or iOS/Android simulator).

```bash
# Install dependencies (if not already done)
npm install

# Start the development server
npm start
```

Then:

- **iOS:** Press `i` in the terminal or scan the QR code with the Camera app and open in Expo Go.
- **Android:** Press `a` in the terminal or scan the QR code with Expo Go.
- **Web:** Run `npm run web` (or press `w` after `npm start`).

```bash
# Run unit tests
npm test
```

## Project Structure & State/Logic Organization

```
src/
├── types/
│   └── product.ts          # Product, CartItems, CartSummary types
├── data/
│   ├── products.json       # Sample product data
│   └── products.ts         # getProducts(), getCategories()
├── logic/
│   ├── cartLogic.ts        # clampQuantity(), computeCartSummary() — pure, testable
│   └── filterLogic.ts      # filterProducts() — search + category
├── hooks/
│   ├── useCart.ts          # Cart state, AsyncStorage persistence, updateQty/setQty
│   ├── useDebounce.ts      # useDebounce(value, ms)
│   └── useFilteredProducts.ts  # Debounced search + category filter
├── components/
│   ├── ProductCard.tsx     # Product row with name, category, price, Rx badge, +/- qty
│   ├── SearchBar.tsx       # Text input for search
│   ├── CategoryFilter.tsx  # Horizontal category chips
│   ├── CartSummary.tsx     # Total SKUs, quantity, amount
│   └── EmptyState.tsx      # No-results message
└── screens/
    └── QuickOrderScreen.tsx  # Composes hooks + components
```

**State & logic separation:**

- **UI:** Components are presentational; they receive props and callbacks (no direct AsyncStorage or cart math).
- **State:** `QuickOrderScreen` holds local state for search and category; cart state lives in `useCart`, which also handles persistence.
- **Logic:** All cart totals and filtering live in `src/logic/*.ts` (pure functions, no React). Hooks (`useCart`, `useFilteredProducts`) wire data and side effects; components only render.

## Features

- **Product list:** Name, category, price; “Rx” badge when `isPrescription === true`.
- **Search:** Case-insensitive by name; **debounced** (300 ms).
- **Filter:** Category chips (All, Pain Relief, Antibiotic, Supplement, Allergy, Gastro).
- **Cart:** +/- per product; quantity clamped 0–99; only items with qty > 0 count toward SKUs, total quantity, and total amount.
- **Empty state:** Message when no products match or when product list is empty.
- **Persistence:** Cart saved to AsyncStorage and restored on app reload.
- **Tests:** Unit tests for `clampQuantity` and `computeCartSummary` in `__tests__/cartLogic.test.ts`.

## Trade-offs & Possible Improvements

- **Data:** Products are loaded from a static JSON file. With more time: API layer, loading/error states, and maybe React Query or SWR.
- **Cart:** Single screen only; no “place order” or checkout. Next step: order submission and clear-cart action.
- **Accessibility:** Basic labels; could add more `accessibilityLabel`/`accessibilityHint` and test with screen readers.
- **Performance:** FlatList is used for the product list; for very large lists, consider virtualization tuning or pagination.
- **Error handling:** AsyncStorage errors are ignored; could add retry and user-facing toast.
- **Testing:** Only cart logic is unit-tested; filter logic and hooks could get tests (e.g. with React Testing Library) for extra coverage.

## License

Private / demo use.
