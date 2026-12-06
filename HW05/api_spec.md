
# E-Commerce API Documentation

**Base URL:** `http://localhost:3000`

**Content-Type:** `application/json`

---

## 1. Authentication APIs

### 1.1 Login

- **Method:** POST
- **Endpoint:** `/api/login`
- **Description:** Authenticate user and return JWT token.

**Headers:**

| Key | Value | Required |
|---|---|---|
| Content-Type | application/json | Yes |

**Request Body:**

| Field | Type | Required | Description |
|---|---|---|---|
| email | string | Yes | User email |
| password | string | Yes | User password |

**Example Request:**

```json
{
  "email": "user001@gmail.com",
  "password": "Password123"
}
```

**Success Response: 200 OK**

```json
{
  "message": "Login successful",
  "token": "jwt_token",
  "user": {
    "id": 1,
    "name": "User 001",
    "email": "user001@gmail.com",
    "role": "user"
  }
}
```

**Error Responses:**

| Status Code | Description |
|---|---|
| 401 | Invalid email or password |
| 403 | Account is locked |

```json
{
  "error": "Invalid email or password"
}
```

---

## 2. Cart APIs

### 2.1 Get Cart

- **Method:** GET
- **Endpoint:** `/api/cart`
- **Description:** Retrieve the authenticated user's shopping cart.
- **Authentication:** Bearer Token Required.

**Headers:**

| Key | Value | Required |
|---|---|---|
| Authorization | Bearer {token} | Yes |

**Path Parameters:** None.

**Query Parameters:** None.

**Request Body:** None.

**Success Response: 200 OK**

```json
[
  {
    "productId": 1,
    "quantity": 2
  }
]
```

**Error Responses:**

| Status Code | Description |
|---|---|
| 401 | Unauthorized |
| 403 | Invalid or expired token |

---

### 2.2 Add Product to Cart

- **Method:** POST
- **Endpoint:** `/api/cart`
- **Description:** Add a product to the authenticated user's shopping cart.
- **Authentication:** Bearer Token Required.

**Headers:**

| Key | Value | Required |
|---|---|---|
| Authorization | Bearer {token} | Yes |
| Content-Type | application/json | Yes |

**Request Body:**

| Field | Type | Required | Description |
|---|---|---|---|
| productId | integer | Not validated | Product ID |
| quantity | integer | Not validated | Product quantity |

**Example Request:**

```json
{
  "productId": 1,
  "quantity": 2
}
```

**Success Response: 200 OK**

```json
{
  "message": "Added to cart"
}
```

---

## 3. Checkout API

### 3.1 Checkout

- **Method:** POST
- **Endpoint:** `/api/checkout`
- **Description:** Create a new order for the authenticated user.
- **Authentication:** Bearer Token Required.

**Headers:**

| Key | Value | Required |
|---|---|---|
| Authorization | Bearer {token} | Yes |
| Content-Type | application/json | Yes |

**Request Body:**

| Field | Type | Required | Description |
|---|---|---|---|
| total_amount | number | Not validated | Total order amount |
| shipping_address | string | Not validated | Delivery address |

**Example Request:**

```json
{
  "total_amount": 200000,
  "shipping_address": "123 Nguyen Trai, HCMC"
}
```

**Success Response: 200 OK**

```json
{
  "message": "Checkout successful",
  "orderId": 101
}
```

**Error Responses:**

| Status Code | Description |
|---|---|
| 500 | Database error |

---

## 4. Order APIs

### 4.1 Get My Orders

- **Method:** GET
- **Endpoint:** `/api/orders/my-orders`
- **Description:** Retrieve all orders belonging to the authenticated user.
- **Authentication:** Bearer Token Required.

**Headers:**

| Key | Value | Required |
|---|---|---|
| Authorization | Bearer {token} | Yes |

**Path Parameters:** None.

**Query Parameters:** None.

**Request Body:** None.

**Success Response: 200 OK**

```json
[
  {
    "id": 101,
    "user_id": 1,
    "total_amount": 200000,
    "status": "pending",
    "shipping_address": "123 Nguyen Trai, HCMC"
  }
]
```

---

### 4.2 Get Order Details

- **Method:** GET
- **Endpoint:** `/api/orders/{id}`
- **Description:** Retrieve details of a specific order.
- **Authentication:** Not required by current implementation.

**Path Parameters:**

| Parameter | Type | Required | Description |
|---|---|---|---|
| id | integer | Yes | Order ID |

**Query Parameters:** None.

**Request Body:** None.

**Example Request:**

```http
GET /api/orders/101
```

**Success Response: 200 OK**

```json
{
  "id": 101,
  "user_id": 1,
  "total_amount": 200000,
  "status": "pending",
  "shipping_address": "123 Nguyen Trai, HCMC"
}
```

**Error Responses:**

| Status Code | Description |
|---|---|
| 404 | Order not found |

---

### 4.3 Cancel Order

- **Method:** PUT
- **Endpoint:** `/api/orders/{id}/cancel`
- **Description:** Cancel an existing order belonging to the authenticated user.
- **Authentication:** Bearer Token Required.

**Headers:**

| Key | Value | Required |
|---|---|---|
| Authorization | Bearer {token} | Yes |

**Path Parameters:**

| Parameter | Type | Required | Description |
|---|---|---|---|
| id | integer | Yes | Order ID |

**Query Parameters:** None.

**Request Body:** None.

**Example Request:**

```http
PUT /api/orders/101/cancel
```

**Success Response: 200 OK**

```json
{
  "message": "Order canceled successfully"
}
```

**Error Responses:**

| Status Code | Description |
|---|---|
| 401 | Unauthorized |
| 403 | Invalid or expired token |
| 404 | Order not found |
| 400 | Cannot cancel this order |

**Business Rules:**

- Orders with status `delivered` cannot be canceled.
- Orders with status `canceled` cannot be canceled again.
- Other statuses are allowed by the current implementation.

---

## 5. E2E Workflow API Sequence

| Step | API | Method | Required Data | Extracted Data |
|---|---|---|---|---|
| 1 | `/api/login` | POST | email, password | token, user.id |
| 2 | `/api/cart` | GET | token | Cart items |
| 3 | `/api/cart` | POST | token, productId, quantity | message |
| 4 | `/api/checkout` | POST | token, total_amount, shipping_address | orderId |
| 5 | `/api/orders/my-orders` | GET | token | Order list |
| 6 | `/api/orders/{id}` | GET | orderId | Order details |
| 7 | `/api/orders/{id}/cancel` | PUT | token, orderId | Cancellation result |

---

## 6. Dynamic Variables for JMeter

| Variable | Source | Usage |
|---|---|---|
| email | users.csv | Login |
| password | users.csv | Login |
| token | Login response | Authorization header |
| productId | CSV data | Add to cart |
| quantity | CSV data | Add to cart |
| total_amount | CSV data | Checkout |
| shipping_address | CSV data | Checkout |
| orderId | Checkout response | Get order details and cancel order |

**JMeter Requirements:**

- Use JSON Extractor to extract `token` and `orderId`.
- Use CSV Data Set Config to load test data.
- Use HTTP Header Manager for Authorization.
- Use Response Assertions to validate expected status codes and response content.
- Use extracted `orderId` dynamically in subsequent order requests.
