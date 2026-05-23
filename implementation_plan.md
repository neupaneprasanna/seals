# SEALS — Premium Shoe E-Commerce Website Blueprint

## 1. Brand Identity & Design Language

The entire visual language is anchored to the SEALS logo and its signature teal.

| Token | Value | Usage |
|---|---|---|
| **Primary** | `#00778d` | Logo, CTAs, active states, links |
| **Primary Dark** | `#005a6b` | Hover states, footer, dark accents |
| **Primary Light** | `#e0f4f7` | Subtle backgrounds, badges, chips |
| **Accent** | `#ff6b35` | Sale tags, urgency indicators, "Add to Cart" |
| **Neutral 900** | `#0f1114` | Body text, headings |
| **Neutral 700** | `#3a3f47` | Secondary text |
| **Neutral 200** | `#e8eaed` | Borders, dividers |
| **Neutral 50** | `#f8f9fa` | Page backgrounds |
| **Surface** | `#ffffff` | Cards, modals |
| **Error** | `#dc3545` | Validation errors |
| **Success** | `#28a745` | In-stock, success messages |

**Typography** — Google Fonts:
- **Headings**: `Outfit` (700, 600) — modern geometric sans-serif
- **Body**: `Inter` (400, 500) — excellent readability
- **Accent / Price**: `Space Grotesk` (700) — techy, premium feel

---

## 2. Tech Stack

```mermaid
graph LR
  subgraph Frontend
    A["Next.js 15 (App Router)"]
    B[Vanilla CSS + CSS Modules]
    C[Framer Motion]
    D[Zustand — State]
  end

  subgraph Backend
    E["Python FastAPI"]
    F[Motor — Async MongoDB Driver]
    G[Pydantic — Validation]
    H[PyJWT — Auth]
  end

  subgraph Services
    I["MongoDB Atlas"]
    J[Cloudinary — Images]
    K["Stripe / Khalti — Payments"]
    L[Resend — Emails]
  end

  A --> E
  E --> I
  E --> J
  E --> K
  E --> L
```

> [!IMPORTANT]
> **Why Next.js for Frontend?** You get server-side rendering (SSR) for SEO, image optimization, file-based routing, and API route proxying — all critical for an e-commerce site. The backend remains fully Python/FastAPI.

> [!NOTE]
> **Why NOT Flask?** FastAPI is async-native, auto-generates OpenAPI docs, has built-in Pydantic validation, and is 3–5x faster than Flask for I/O-bound workloads (database queries, image uploads). Perfect for an e-commerce API.

---

## 3. Complete Page Map & Visual Design

### 3.1 Loading Screen (Splash)

The first thing users see. The SEALS SVG logo animates in:

```
┌─────────────────────────────────────┐
│                                     │
│                                     │
│          ┌─────────────┐            │
│          │  SEALS LOGO  │  ← SVG    │
│          │  (animated)  │           │
│          └─────────────┘            │
│                                     │
│        ━━━━━━━━━━━━━━━━━━           │
│         progress bar (teal)         │
│                                     │
│      "Step into something new"      │
│                                     │
└─────────────────────────────────────┘
```

**Animation Sequence** (2.5s total):
1. **0–0.8s** — Logo SVG paths draw in stroke-by-stroke (stroke-dashoffset animation)
2. **0.8–1.4s** — Paths fill with `#00778d` (opacity transition on fill)
3. **1.4–2.0s** — Tagline fades up, progress bar slides to 100%
4. **2.0–2.5s** — Entire screen scales up slightly and fades out → reveals homepage

---

### 3.2 Homepage

```
┌──────────────────────────────────────────────────────────────┐
│  NAVBAR                                                      │
│  ┌──────┐  Home  Shop  Collections  About  ···  🔍  👤  🛒  │
│  │ LOGO │                                                    │
│  └──────┘                                                    │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  HERO SECTION (full viewport height)                         │
│  ┌────────────────────────────────────────────────────────┐  │
│  │                                                        │  │
│  │   Large lifestyle shoe image                           │  │
│  │   with parallax scrolling                              │  │
│  │                                                        │  │
│  │   ┌─────────────────────────────┐                      │  │
│  │   │  NEW COLLECTION 2026        │                      │  │
│  │   │  ━━━━━━━━━━━━━━━━━━━━━━     │                      │  │
│  │   │  Walk the Future.           │                      │  │
│  │   │                             │                      │  │
│  │   │  [Shop Now ➜]  [Explore]    │                      │  │
│  │   └─────────────────────────────┘                      │  │
│  │                                                        │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  CATEGORY STRIPS (horizontally scrollable cards)             │
│  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐          │
│  │Casual│  │Sports│  │Formal│  │Boots │  │ Kids │          │
│  └──────┘  └──────┘  └──────┘  └──────┘  └──────┘          │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  FEATURED PRODUCTS  (4-column grid, 2-col on mobile)         │
│  "Handpicked for You"                                        │
│  ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐                    │
│  │ 📸    │ │ 📸    │ │ 📸    │ │ 📸    │                    │
│  │ Name  │ │ Name  │ │ Name  │ │ Name  │                    │
│  │ $120  │ │ $89   │ │ $150  │ │ $200  │                    │
│  │ ★★★★☆│ │ ★★★★★│ │ ★★★★☆│ │ ★★★☆☆│                    │
│  └───────┘ └───────┘ └───────┘ └───────┘                    │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  MARQUEE BANNER — Brand logos / "Free Shipping Over $75"     │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  SPLIT FEATURE SECTION (image left, text right)              │
│  ┌──────────────────┬─────────────────────┐                  │
│  │                  │  WHY SEALS?          │                  │
│  │  Lifestyle       │  ✓ Handcrafted       │                  │
│  │  Image           │  ✓ Eco-Friendly      │                  │
│  │                  │  ✓ 30-Day Returns    │                  │
│  │                  │  [Learn More]        │                  │
│  └──────────────────┴─────────────────────┘                  │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  TESTIMONIALS CAROUSEL                                       │
│  ← "Best shoes I've ever owned..." — Sarah K. →             │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  NEWSLETTER SIGNUP                                           │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  Get 15% off your first order                          │  │
│  │  [email@example.com        ] [Subscribe]               │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│  FOOTER                                                      │
│  Logo | Shop | Support | Policies | Socials | © 2026         │
└──────────────────────────────────────────────────────────────┘
```

**Key Interactions:**
- Navbar becomes sticky + glassmorphic on scroll (backdrop-filter: blur)
- Hero has Ken Burns slow-zoom on image
- Product cards: image scales on hover, quick "Add to Cart" overlay slides up
- Category cards tilt on hover (subtle 3D perspective transform)
- Elements animate-in on scroll (intersection observer)

---

### 3.3 Shop / Catalog Page

```
┌──────────────────────────────────────────────────────────────┐
│  NAVBAR (sticky, glassmorphic)                               │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  Page Header: "All Shoes"  (with breadcrumbs)                │
│  Home > Shop                                                 │
│                                                              │
│  ┌─────────────┬────────────────────────────────────────────┐│
│  │ FILTERS     │  Sort: [Popular ▼]   Showing 48 results   ││
│  │             │                                            ││
│  │ Category    │  ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐  ││
│  │  ☑ Casual   │  │ 📸    │ │ 📸    │ │ 📸    │ │ 📸    │  ││
│  │  ☐ Sports   │  │ Name  │ │ Name  │ │ Name  │ │ Name  │  ││
│  │  ☐ Formal   │  │ $120  │ │ $89   │ │ $150  │ │ $200  │  ││
│  │             │  └───────┘ └───────┘ └───────┘ └───────┘  ││
│  │ Price Range │                                            ││
│  │ $0 ━━●━━ $500│ ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐  ││
│  │             │  │ 📸    │ │ 📸    │ │ 📸    │ │ 📸    │  ││
│  │ Size        │  │ Name  │ │ Name  │ │ Name  │ │ Name  │  ││
│  │ [6][7][8]…  │  │ $120  │ │ $89   │ │ $150  │ │ $200  │  ││
│  │             │  └───────┘ └───────┘ └───────┘ └───────┘  ││
│  │ Color       │                                            ││
│  │ 🔴🔵⚫⚪🟤  │  [Load More]                               ││
│  │             │                                            ││
│  │ Brand       │                                            ││
│  │  ☐ SEALS    │                                            ││
│  │  ☐ Partner  │                                            ││
│  └─────────────┴────────────────────────────────────────────┘│
│                                                              │
│  On Mobile: Filters collapse into a bottom-sheet drawer      │
└──────────────────────────────────────────────────────────────┘
```

---

### 3.4 Product Detail Page

```
┌──────────────────────────────────────────────────────────────┐
│  Home > Shop > Running > Air Stride Pro                      │
│                                                              │
│  ┌─────────────────────┬─────────────────────────────────┐   │
│  │                     │                                 │   │
│  │  ┌───────────────┐  │  SEALS                          │   │
│  │  │               │  │  Air Stride Pro                 │   │
│  │  │  Main Product │  │  ★★★★☆ (128 reviews)           │   │
│  │  │  Image        │  │                                 │   │
│  │  │  (zoomable)   │  │  $149.00  ̶$̶1̶9̶9̶.̶0̶0̶  -25%      │   │
│  │  │               │  │                                 │   │
│  │  └───────────────┘  │  Color:                         │   │
│  │                     │  [⚫] [⚪] [🔵] [🔴]             │   │
│  │  Thumbnails:        │                                 │   │
│  │  [img1][img2][img3] │  Size:                          │   │
│  │  [360° View]        │  [7] [8] [9] [10] [11]         │   │
│  │                     │  📏 Size Guide                  │   │
│  │                     │                                 │   │
│  │                     │  Qty: [- 1 +]                   │   │
│  │                     │                                 │   │
│  │                     │  [████ ADD TO CART ████]         │   │
│  │                     │  [♡ Add to Wishlist]            │   │
│  │                     │                                 │   │
│  │                     │  ✓ Free shipping over $75       │   │
│  │                     │  ✓ 30-day free returns          │   │
│  │                     │  ✓ 1-year warranty              │   │
│  └─────────────────────┴─────────────────────────────────┘   │
│                                                              │
│  ┌─────────┬───────────┬──────────┐                          │
│  │ Details │ Specs     │ Reviews  │  ← Tabs                  │
│  ├─────────┴───────────┴──────────┤                          │
│  │ Lightweight. Responsive.       │                          │
│  │ Designed for runners who       │                          │
│  │ demand the best...             │                          │
│  └────────────────────────────────┘                          │
│                                                              │
│  YOU MAY ALSO LIKE                                           │
│  ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐                    │
│  │  ...  │ │  ...  │ │  ...  │ │  ...  │                    │
│  └───────┘ └───────┘ └───────┘ └───────┘                    │
└──────────────────────────────────────────────────────────────┘
```

---

### 3.5 Cart Page

```
┌──────────────────────────────────────────────────────────────┐
│  YOUR CART (3 items)                                         │
│                                                              │
│  ┌──────────────────────────────────┬─────────────────────┐  │
│  │ ┌─────┐ Air Stride Pro           │  Order Summary      │  │
│  │ │ IMG │ Size: 10 | Color: Black  │                     │  │
│  │ └─────┘ Qty: [- 1 +]   $149.00  │  Subtotal   $387.00 │  │
│  │                         [Remove] │  Shipping   FREE    │  │
│  │ ─────────────────────────────────│  Tax        $31.00  │  │
│  │ ┌─────┐ Urban Walker             │  ─────────────────  │  │
│  │ │ IMG │ Size: 9 | Color: Brown   │  Total     $418.00  │  │
│  │ └─────┘ Qty: [- 1 +]   $119.00  │                     │  │
│  │                         [Remove] │  [Promo Code      ] │  │
│  │ ─────────────────────────────────│                     │  │
│  │ ┌─────┐ Classic Formal           │  [██ CHECKOUT ███]  │  │
│  │ │ IMG │ Size: 10 | Color: Tan    │                     │  │
│  │ └─────┘ Qty: [- 1 +]   $119.00  │  🔒 Secure Checkout │  │
│  │                         [Remove] │  Visa MC Stripe     │  │
│  └──────────────────────────────────┴─────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

---

### 3.6 Other Pages (Brief)

| Page | Key Elements |
|---|---|
| **Checkout** | Multi-step: Shipping → Payment (Stripe Elements) → Confirmation. Progress bar at top. |
| **User Dashboard** | Order history, track shipment, saved addresses, wishlist, account settings |
| **About** | Brand story, team, manufacturing process with parallax images |
| **Contact** | Contact form + Google Maps embed + social links |
| **Admin Panel** | `/admin` — Product CRUD, order management, analytics dashboard, user management |
| **Auth Pages** | Login / Register with social login options, glass-card centered design |
| **404 Page** | Fun animated shoe walking off screen + "Back to Home" CTA |

---

## 4. Project Structure

### 4.1 Frontend (`/frontend`)

```
frontend/
├── public/
│   ├── seals-logo.svg              ← your SVG logo
│   ├── favicon.ico
│   └── fonts/
├── src/
│   ├── app/
│   │   ├── layout.js               ← root layout (navbar + footer)
│   │   ├── page.js                 ← homepage
│   │   ├── loading.js              ← SEALS animated loader
│   │   ├── shop/
│   │   │   ├── page.js             ← catalog
│   │   │   └── [slug]/
│   │   │       └── page.js         ← product detail
│   │   ├── cart/
│   │   │   └── page.js
│   │   ├── checkout/
│   │   │   └── page.js
│   │   ├── auth/
│   │   │   ├── login/page.js
│   │   │   └── register/page.js
│   │   ├── account/
│   │   │   ├── page.js             ← dashboard
│   │   │   ├── orders/page.js
│   │   │   └── wishlist/page.js
│   │   ├── about/page.js
│   │   ├── contact/page.js
│   │   ├── admin/
│   │   │   ├── page.js             ← admin dashboard
│   │   │   ├── products/page.js
│   │   │   ├── orders/page.js
│   │   │   └── users/page.js
│   │   └── not-found.js            ← 404
│   │
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Navbar.js
│   │   │   ├── Footer.js
│   │   │   └── MobileMenu.js
│   │   ├── home/
│   │   │   ├── Hero.js
│   │   │   ├── CategoryStrip.js
│   │   │   ├── FeaturedProducts.js
│   │   │   ├── BrandFeature.js
│   │   │   ├── Testimonials.js
│   │   │   └── Newsletter.js
│   │   ├── shop/
│   │   │   ├── ProductCard.js
│   │   │   ├── FilterSidebar.js
│   │   │   ├── FilterDrawer.js     ← mobile bottom sheet
│   │   │   └── SortDropdown.js
│   │   ├── product/
│   │   │   ├── ImageGallery.js
│   │   │   ├── ProductInfo.js
│   │   │   ├── SizeSelector.js
│   │   │   ├── ColorPicker.js
│   │   │   ├── ReviewSection.js
│   │   │   └── RelatedProducts.js
│   │   ├── cart/
│   │   │   ├── CartItem.js
│   │   │   └── OrderSummary.js
│   │   ├── ui/
│   │   │   ├── Button.js
│   │   │   ├── Badge.js
│   │   │   ├── Skeleton.js
│   │   │   ├── Toast.js
│   │   │   ├── Modal.js
│   │   │   └── StarRating.js
│   │   └── loading/
│   │       └── SplashScreen.js     ← animated SVG loader
│   │
│   ├── styles/
│   │   ├── globals.css             ← design tokens, resets
│   │   ├── variables.css           ← CSS custom properties
│   │   ├── animations.css          ← keyframes library
│   │   └── [ComponentName].module.css
│   │
│   ├── store/
│   │   ├── cartStore.js            ← Zustand
│   │   ├── authStore.js
│   │   └── wishlistStore.js
│   │
│   ├── lib/
│   │   ├── api.js                  ← fetch wrapper for FastAPI
│   │   ├── constants.js
│   │   └── utils.js
│   │
│   └── hooks/
│       ├── useScrollAnimation.js
│       └── useMediaQuery.js
│
├── next.config.js
├── package.json
└── jsconfig.json
```

### 4.2 Backend (`/backend`)

```
backend/
├── app/
│   ├── main.py                     ← FastAPI app entry
│   ├── config.py                   ← settings (env vars)
│   ├── database.py                 ← Motor MongoDB connection
│   │
│   ├── models/
│   │   ├── user.py                 ← Pydantic schemas
│   │   ├── product.py
│   │   ├── order.py
│   │   ├── review.py
│   │   └── cart.py
│   │
│   ├── routes/
│   │   ├── auth.py                 ← register, login, refresh
│   │   ├── products.py             ← CRUD + search + filter
│   │   ├── cart.py
│   │   ├── orders.py
│   │   ├── reviews.py
│   │   ├── users.py
│   │   ├── wishlist.py
│   │   ├── upload.py               ← Cloudinary image uploads
│   │   └── admin.py                ← admin-only endpoints
│   │
│   ├── middleware/
│   │   ├── auth.py                 ← JWT verification
│   │   └── cors.py
│   │
│   ├── services/
│   │   ├── payment.py              ← Stripe integration
│   │   ├── email.py                ← Resend transactional emails
│   │   └── cloudinary.py
│   │
│   └── utils/
│       ├── hashing.py              ← bcrypt
│       ├── tokens.py               ← JWT create/verify
│       └── pagination.py
│
├── requirements.txt
├── .env
└── Dockerfile
```

---

## 5. Database Schema (MongoDB Collections)

### `users`
```json
{
  "_id": "ObjectId",
  "name": "string",
  "email": "string (unique, indexed)",
  "password_hash": "string",
  "role": "customer | admin",
  "phone": "string",
  "addresses": [
    {
      "label": "Home",
      "street": "string",
      "city": "string",
      "state": "string",
      "zip": "string",
      "country": "string",
      "is_default": true
    }
  ],
  "wishlist": ["ObjectId (product refs)"],
  "created_at": "datetime",
  "updated_at": "datetime"
}
```

### `products`
```json
{
  "_id": "ObjectId",
  "name": "Air Stride Pro",
  "slug": "air-stride-pro (unique, indexed)",
  "description": "string",
  "short_description": "string",
  "category": "running | casual | formal | boots | kids",
  "brand": "SEALS",
  "price": 149.00,
  "compare_at_price": 199.00,
  "currency": "USD",
  "images": [
    { "url": "cloudinary_url", "alt": "string", "is_primary": true }
  ],
  "colors": [
    { "name": "Black", "hex": "#000000", "images": ["url1", "url2"] }
  ],
  "sizes": [
    { "value": "10", "stock": 25 },
    { "value": "11", "stock": 0 }
  ],
  "tags": ["new-arrival", "sale", "bestseller"],
  "specs": {
    "material": "Mesh + Rubber",
    "weight": "280g",
    "sole": "EVA Foam"
  },
  "rating_avg": 4.2,
  "rating_count": 128,
  "is_featured": true,
  "is_active": true,
  "created_at": "datetime",
  "updated_at": "datetime"
}
```

### `orders`
```json
{
  "_id": "ObjectId",
  "order_number": "SEALS-20260523-XXXX",
  "user_id": "ObjectId",
  "items": [
    {
      "product_id": "ObjectId",
      "name": "Air Stride Pro",
      "image": "url",
      "size": "10",
      "color": "Black",
      "quantity": 1,
      "price": 149.00
    }
  ],
  "shipping_address": { "...address object" },
  "subtotal": 149.00,
  "shipping_cost": 0,
  "tax": 11.92,
  "total": 160.92,
  "status": "pending | confirmed | shipped | delivered | cancelled",
  "payment": {
    "method": "stripe",
    "transaction_id": "pi_xxxxx",
    "status": "paid"
  },
  "tracking_number": "string",
  "created_at": "datetime",
  "updated_at": "datetime"
}
```

### `reviews`
```json
{
  "_id": "ObjectId",
  "product_id": "ObjectId (indexed)",
  "user_id": "ObjectId",
  "user_name": "string",
  "rating": 5,
  "title": "Best running shoe",
  "comment": "string",
  "is_verified_purchase": true,
  "created_at": "datetime"
}
```

---

## 6. API Endpoints

### Authentication
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Create account |
| POST | `/api/auth/login` | Login → JWT tokens |
| POST | `/api/auth/refresh` | Refresh access token |
| POST | `/api/auth/forgot-password` | Send reset email |
| POST | `/api/auth/reset-password` | Reset with token |

### Products
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/products` | List (paginated, filterable, sortable) |
| GET | `/api/products/{slug}` | Single product by slug |
| GET | `/api/products/featured` | Featured products |
| GET | `/api/products/categories` | List categories |
| POST | `/api/products` | Create product (admin) |
| PUT | `/api/products/{id}` | Update product (admin) |
| DELETE | `/api/products/{id}` | Delete product (admin) |

### Cart
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/cart` | Get user cart |
| POST | `/api/cart/items` | Add item |
| PUT | `/api/cart/items/{id}` | Update quantity |
| DELETE | `/api/cart/items/{id}` | Remove item |

### Orders
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/orders` | Place order |
| GET | `/api/orders` | User order history |
| GET | `/api/orders/{id}` | Order details |
| PUT | `/api/orders/{id}/status` | Update status (admin) |

### Reviews
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/products/{id}/reviews` | List reviews |
| POST | `/api/products/{id}/reviews` | Add review (auth) |

### Wishlist
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/wishlist` | Get wishlist |
| POST | `/api/wishlist/{product_id}` | Toggle wishlist |

---

## 7. Mobile-First Responsive Strategy

> [!IMPORTANT]
> Every page must be fully functional and beautiful on mobile. This is non-negotiable.

| Breakpoint | Name | Layout Changes |
|---|---|---|
| `< 480px` | Mobile S | Single column, bottom nav, stacked everything |
| `480–768px` | Mobile L | 2-col product grid, hamburger menu |
| `768–1024px` | Tablet | Sidebar filters become collapsible drawer |
| `1024–1440px` | Desktop | Full layout, 3–4 col grids, sticky sidebar |
| `> 1440px` | Wide | Max-width container, centered content |

**Mobile-Specific Features:**
- Sticky bottom navigation bar (Home, Shop, Cart, Account)
- Filter drawer slides up from bottom (sheet-style)
- Swipeable product image gallery
- Touch-friendly size selectors (large tap targets, min 44px)
- Cart accessible as slide-out panel from right

---

## 8. SEO & Performance

### SEO
- Dynamic `<title>` and `<meta description>` per page via Next.js metadata API
- Structured data (JSON-LD) for products → rich snippets in Google
- Semantic HTML (`<main>`, `<article>`, `<nav>`, `<section>`)
- Image alt tags auto-populated from product names
- Sitemap generation (`next-sitemap`)
- Open Graph + Twitter Card meta tags for social sharing

### Performance
- Next.js `<Image>` component with automatic WebP conversion and lazy loading
- Cloudinary transformations (auto-resize, auto-format, auto-quality)
- CSS Modules → zero unused CSS shipped per page
- Skeleton loading states for every data-fetching component
- Intersection Observer for scroll-triggered animations (no layout shift)
- MongoDB indexes on `slug`, `category`, `price`, `tags`, `created_at`

---

## 9. Deployment Architecture

```mermaid
graph TB
  subgraph Production
    A["Vercel (Frontend)"] --> B["Railway / Render (Backend)"]
    B --> C["MongoDB Atlas (Database)"]
    B --> D["Cloudinary (Images)"]
    B --> E["Stripe (Payments)"]
    B --> F["Resend (Emails)"]
  end

  subgraph Development
    G["localhost:3000 (Next.js)"] --> H["localhost:8000 (FastAPI)"]
    H --> I["MongoDB local / Atlas free tier"]
  end
```

| Service | Provider | Cost |
|---|---|---|
| Frontend hosting | Vercel | Free tier (hobby) |
| Backend hosting | Railway or Render | Free tier → $5/mo |
| Database | MongoDB Atlas | Free tier (512MB) |
| Image CDN | Cloudinary | Free tier (25GB) |
| Payments | Stripe | 2.9% + 30¢ per transaction |
| Email | Resend | Free tier (100 emails/day) |
| Domain | Namecheap / GoDaddy | ~$12/year |

---

## 10. Development Phases & Timeline

### Phase 1 — Foundation (Week 1–2)
- [ ] Initialize Next.js frontend + FastAPI backend
- [ ] Set up MongoDB Atlas + Motor connection
- [ ] Build the design system (CSS variables, global styles, font loading)
- [ ] Create the SEALS animated loading screen
- [ ] Build the Navbar, Footer, and MobileMenu components
- [ ] Implement auth (register / login / JWT)

### Phase 2 — Core Shopping (Week 3–4)
- [ ] Homepage (Hero, Categories, Featured, Testimonials, Newsletter)
- [ ] Product catalog page with filters/sorting
- [ ] Product detail page (gallery, sizes, colors, add-to-cart)
- [ ] Cloudinary image upload integration

### Phase 3 — Commerce (Week 5–6)
- [ ] Cart functionality (Zustand store + API)
- [ ] Checkout flow + Stripe payment integration
- [ ] Order placement and confirmation page
- [ ] User dashboard (order history, addresses, wishlist)
- [ ] Review system

### Phase 4 — Admin & Polish (Week 7–8)
- [ ] Admin panel (product CRUD, order management, analytics)
- [ ] Email notifications (order confirmation, shipping updates)
- [ ] 404 page, About page, Contact page
- [ ] Mobile testing and responsive fixes
- [ ] SEO optimization (metadata, sitemap, structured data)
- [ ] Performance audit (Lighthouse score target: 90+)
- [ ] Deploy to production

---

## 11. Verification Plan

### Automated Tests
- **Backend**: `pytest` + `httpx` for API endpoint testing
- **Frontend**: Run `npm run build` to catch compilation errors
- **Lighthouse**: Target 90+ on Performance, Accessibility, SEO, Best Practices

### Manual Verification
- Test every page at all 5 breakpoints (Chrome DevTools device emulation)
- Complete a full purchase flow: browse → add to cart → checkout → payment → order confirmation
- Test loading screen animation on slow 3G throttling
- Verify admin panel CRUD operations
- Cross-browser testing: Chrome, Firefox, Safari, Edge

---

## Open Questions

> [!IMPORTANT]
> **Payment Gateway**: You mentioned this is likely for Nepal (based on your system locale). Do you want to integrate **Khalti** or **eSewa** alongside or instead of Stripe for local payments?

> [!IMPORTANT]
> **Currency**: Should the site display prices in **NPR (Nepali Rupees)**, **USD**, or support **multi-currency**?

> [!IMPORTANT]
> **Product Data**: Do you already have shoe product data (names, images, prices), or should I create seed data / a script to populate the database with sample products?

> [!IMPORTANT]
> **Authentication**: Do you want social login (Google / Facebook) in addition to email/password?

> [!IMPORTANT]
> **Scope for v1**: Should the **Admin Panel** be included in the first version, or do you want to focus on the customer-facing storefront first and add admin later?
