# Flutter E-Commerce App

A mobile e-commerce prototype built with **Flutter** and **Dart**. It provides a shopping interface where users can browse products, search by name, filter by category, manage a cart and wishlist, and go through a demo checkout flow.

The project uses **Provider** for state management and a local, sample product catalog. It is intended as a learning and portfolio project, not a production-ready online store.

## Features

- **Product catalog:** Browse products with images, descriptions, categories, and prices.
- **Search and filters:** Search for products by name and filter listings by category.
- **Product details:** View individual product information and add items to the cart or wishlist.
- **Shopping cart:** Add or remove products, update quantities, and calculate the cart total.
- **Wishlist:** Save favorite products and remove them later.
- **Demo checkout:** Enter customer and delivery details, review the order, and submit a simulated order.
- **Local sign-up and login:** Basic account screens using `shared_preferences` for demonstration purposes.
- **Support UI:** Screens for chat-style messages and feedback submission.

## Tech Stack

| Technology | Purpose |
| --- | --- |
| Flutter and Dart | Cross-platform mobile UI and application logic |
| Provider / ChangeNotifier | State management for products, cart, and wishlist |
| SharedPreferences | Local storage for the demo login flow |
| Carousel Slider | Promotional banner carousel |
| Material Design | UI components and navigation |

The product catalog is defined locally in `lib/providers/product_provider.dart`. Product images are loaded from external URLs, so an internet connection may be needed for them to appear.

## Getting Started

### Prerequisites

- Flutter SDK installed and configured
- Dart SDK compatible with `>=3.4.4 <4.0.0` (as specified in `pubspec.yaml`)
- Android emulator or a connected Android device; iOS builds require macOS and Xcode

### Run locally

1. Clone this repository or download its ZIP file.
2. Open the project folder in VS Code, Android Studio, or a terminal.
3. Install dependencies and launch the app:

   ```bash
   flutter pub get
   flutter run
   ```

4. Choose a connected device or emulator if prompted.

> **Dependency note:** The current `pubspec.yaml` lists `provider`, `shared_preferences`, and `carousel_slider` under `dev_dependencies`, although the app imports them at runtime. For a properly organized Flutter project, move those packages under `dependencies` and run `flutter pub get` again.

## Project Structure

```text
lib/
├── main.dart                 # App setup, providers, routes
├── constants/               # Shared UI colors
├── models/                  # Product and cart item models
├── providers/               # Product, cart, wishlist state
├── widgets/                 # Product cards, filters, form fields
└── views/
    ├── auth/                # Login and signup
    ├── home/                # Product listing and search
    ├── product/             # Product details
    ├── cart/                # Shopping cart
    ├── wishlist/            # Saved products
    ├── checkout/            # Demo checkout
    ├── profile/             # Profile screen
    └── support/             # Support and feedback screens
```

## Screenshots

Screenshots have not been added to the repository yet. Suggested screenshots to include are the **home screen**, **product details**, **cart**, **wishlist**, and **checkout**. Once captured, store them in a `screenshots/` folder and link them here.

## Current Limitations

- Products are **hard-coded sample data**; there is no live inventory or product-management API.
- The checkout is a **simulation**: it does not process payments, save orders to a server, or create real purchases.
- Authentication is for **demonstration only**. The current implementation stores email and password locally with `SharedPreferences`; it is **not secure for real user accounts**. Do not use a real password when testing.
- The support chat is a local message interface, not a live customer-support service.
- Some profile menu destinations, such as orders, coupons, and settings, require route implementations.
- Some product images depend on third-party URLs and may become unavailable.

## Possible Improvements

- Add secure authentication and a backend/database for users, products, and orders.
- Integrate a real product API and persistent cart or wishlist storage.
- Add proper checkout validation, order history, and a payment gateway.
- Improve error handling, loading states, responsive layouts, and automated tests.
- Complete profile navigation and customer-support functionality.

## Author

**Layba Huda Shahid**  
GitHub: [H-Layba](https://github.com/H-Layba)

---

*This README describes the features visible in the source code. The app has not been run or end-to-end tested as part of this documentation review.*
