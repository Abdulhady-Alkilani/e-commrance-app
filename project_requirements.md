# Backend & Admin Panel Blueprint: Single-Vendor E-Commerce with Manual Payment

## 1. Project Overview
**Goal:** Build a robust Backend API and Admin Panel for a single-vendor e-commerce system.
**Scope:** Laravel API (for mobile app consumption) + FilamentPHP Panel (for Admin & Vendor management).
**Key Workflow:** 
1.  **Admin** uploads "Sham Cash" QR Code via settings.
2.  **User** (via API) places an order and **uploads a payment receipt image**.
3.  **Vendor** (via Filament) views the receipt, verifies payment, and updates order status.

## 2. Technology Stack
*   **Framework:** Laravel 12.x
*   **Admin Panel:** FilamentPHP v3.
*   **Database:** MySQL.
*   **Authentication:** Laravel Sanctum (API), Session (Filament).
*   **Storage:** Local (public disk) or S3.
*   **Notifications:** Firebase Cloud Messaging (Backend logic only).
*   **Mail:** SMTP (for OTP).

---

## 3. Database Schema (DBML)
*Instruction: Use this to generate migrations and models.*

```dbml
// 1. Users & Auth
Table users {
  id integer [primary key, increment]
  name varchar
  email varchar [unique]
  phone varchar [unique]
  password varchar
  role enum('admin', 'vendor', 'user') [default: 'user']
  avatar varchar [nullable]
  fcm_token varchar [nullable]
  email_verified_at timestamp [nullable]
  created_at timestamp
  updated_at timestamp
}

Table verification_codes {
  id integer [primary key, increment]
  email varchar
  code varchar
  expires_at timestamp
  created_at timestamp
}

// 2. System Settings (Dynamic Key-Value Store)
Table system_settings {
  id integer [primary key, increment]
  key varchar [unique] // e.g., 'sham_cash_qr', 'contact_phone'
  value text // Stores image path or text data
  description varchar [nullable]
  created_at timestamp
  updated_at timestamp
}

// 3. Catalog
Table categories {
  id integer [primary key, increment]
  name varchar
  image varchar [nullable]
  is_active boolean [default: true]
  created_at timestamp
  updated_at timestamp
}

Table products {
  id integer [primary key, increment]
  category_id integer
  name varchar
  description text
  price decimal(10, 2)
  stock integer [default: 0]
  main_image varchar
  external_link varchar [nullable] // Youtube or Telegram link
  is_active boolean [default: true]
  created_at timestamp
  updated_at timestamp
}

Table product_images {
  id integer [primary key, increment]
  product_id integer
  image_path varchar
  created_at timestamp
}

// 4. Shopping Logic
Table carts {
  id integer [primary key, increment]
  user_id integer
  created_at timestamp
  updated_at timestamp
}

Table cart_items {
  id integer [primary key, increment]
  cart_id integer
  product_id integer
  quantity integer
  created_at timestamp
  updated_at timestamp
}

Table favorites {
  user_id integer
  product_id integer
  created_at timestamp
  primary key (user_id, product_id)
}

// 5. Orders & Payments
Table orders {
  id integer [primary key, increment]
  user_id integer
  total_amount decimal(10, 2)
  shipping_address text
  shipping_phone varchar
  notes text [nullable]
  status enum('unpaid', 'paid', 'shipped', 'delivered', 'shipping_issue') [default: 'unpaid']
  payment_receipt_image varchar [nullable] // CRITICAL: Uploaded by user via API
  created_at timestamp
  updated_at timestamp
}

Table order_items {
  id integer [primary key, increment]
  order_id integer
  product_id integer
  quantity integer
  price decimal(10, 2)
  created_at timestamp
}

// Relations
Ref: products.category_id > categories.id
Ref: product_images.product_id > products.id [delete: cascade]
Ref: carts.user_id - users.id
Ref: cart_items.cart_id > carts.id [delete: cascade]
Ref: cart_items.product_id > products.id
Ref: orders.user_id > users.id
Ref: order_items.order_id > orders.id [delete: cascade]
Ref: order_items.product_id > products.id
```
---

## Step 4: Professional API Architecture (Standardization)

**Objective:** Build a clean, secure, and maintainable API using Laravel best practices to ensure smooth integration with Flutter.

### 4.1. Form Requests (Validation Layer)
*Instruction: Create separate Request classes to keep controllers clean and handle validation logic.*

*   **Create `Auth/RegisterRequest`:**
    *   Rules: `name` (string), `email` (required|email|unique:users), `phone` (required|unique:users), `password` (required|min:6).
*   **Create `Order/StoreOrderRequest` (Crucial):**
    *   **Objective:** Validate the order submission and the payment receipt image.
    *   **Rules:**
        *   `shipping_address`: `required|string|max:500`.
        *   `shipping_phone`: `required|string`.
        *   `payment_receipt_image`: `required|file|image|mimes:jpeg,png,jpg|max:5120`. (Max 5MB).
    *   **Note:** Ensure this request handles `multipart/form-data`.

### 4.2. API Resources (Transformation Layer)
*Instruction: Use API Resources to control the JSON output format and handle media URLs.*

*   **Create `ProductResource`:**
    *   **Image Handling:** Return full URLs for images, not relative paths.
        ```php
        'main_image' => asset('storage/' . $this->main_image),
        ```
    *   **Relationships:** Include `'category'` via `new CategoryResource($this->whenLoaded('category'))`.
*   **Create `OrderResource`:**
    *   Format Status: `'status_label' => ucfirst($this->status)`.
    *   Format Date: `'created_at' => $this->created_at->toIso8601String()`.
    *   **Payment Image:** `'payment_receipt_url' => asset('storage/' . $this->payment_receipt_image)`.

### 4.3. Controller Implementation (Business Logic)
*   **`OrderController@store` Logic:**
    *   Use `DB::transaction` to ensure data integrity.
    *   **Step 1:** Upload the image: `$path = $request->file('payment_receipt_image')->store('receipts', 'public');`
    *   **Step 2:** Calculate Total from Cart.
    *   **Step 3:** Create Order with status `unpaid` and save `$path`.
    *   **Step 4:** Move Cart items to Order Items.
    *   **Step 5:** Return `new OrderResource($order)`.

---

## Step 5: Automated API Documentation (Scribe)

**Objective:** Generate interactive API documentation for the mobile development team.

### 5.1. Setup Scribe
1.  **Install:** `composer require --dev knuckleswtf/scribe`.
2.  **Publish Config:** `php artisan vendor:publish --tag=scribe-config`.
3.  **Config (`config/scribe.php`):**
    *   Set `type` to `'static'` (generates HTML in `public/docs`).
    *   Enable `auth` (Bearer Token).

### 5.2. Annotation Strategy
*Instruction: Add DocBlocks to Controllers so Scribe generates accurate examples.*

*   **Example for `OrderController`:**
    ```php
    /**
     * Submit Order with Receipt
     * 
     * Creates a new order from the user's cart and uploads the Sham Cash receipt.
     * 
     * @group Orders
     * @authenticated
     * @bodyParam shipping_address string required The delivery address. Example: Damascus, Street 1.
     * @bodyParam payment_receipt_image file required The screenshot of the payment.
     */
    public function store(StoreOrderRequest $request) { ... }
    ```

### 5.3. Generation
*   Run `php artisan scribe:generate`.
*   Verify docs at `http://your-app.test/docs`.

---

## Step 6: Final Configuration & Security

### 6.1. Route Organization (`routes/api.php`)
*   **Public Routes:** `register`, `login`, `categories`, `products`, `settings` (QR Code).
*   **Protected Routes (`auth:sanctum`):**
    *   `cart/*`
    *   `favorites/*`
    *   `orders/*` (Store, Index, Show).
    *   `profile`

### 6.2. Error Handling (JSON)
*   Ensure `bootstrap/app.php` (Laravel 11) is configured to return JSON for exceptions when the request expects JSON.
*   **Validation Errors (422):** Must return a structured errors object for Flutter forms to parse.

### 6.3. Testing (Feature Tests)
*   Create `tests/Feature/OrderFlowTest.php`.
*   **Scenario:** Authenticated user submits an order with a fake image.
*   **Assertions:**
    *   Database has the order.
    *   Storage has the file (`Storage::disk('public')->assertExists(...)`).
    *   Cart is empty after order.