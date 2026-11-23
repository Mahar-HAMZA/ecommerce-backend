# E-Commerce Platform REST API Documentation

**Version:** 1.0 (Draft)
**Base URL:** `http://localhost:8080` (Confirm port/context-path via `application.properties`)

## 1. Overview

This document provides a comprehensive specification for the REST API endpoints exposed by the E-Commerce Backend Service. This service handles core functionalities including product catalog management, user lifecycle management, and order processing.

> **Disclaimer:** This documentation is derived from active development snapshots. DTO field names, required parameters, and response schemas must be cross-verified with the corresponding source code (`controllers`, `services`, `DTOs`) before consumption in production environments.

## 2. Authentication & Access Control

The API employs role-based access control (RBAC) configured within the Spring Security layer.

### 2.1 Public Endpoints
No authentication is required for the following operations:
*   `POST /users/register`: User account creation.
*   `POST /users/login`: User authentication.
*   `GET /api/products/**`: Product retrieval and catalog browsing.
*   `GET /api/categories/**`: Category listing.

### 2.2 Privileged Endpoints (ADMIN Role Required)
Operations below require an authenticated session with `ADMIN` authority:
*   **Categories:** Create (`POST`), Update (`PUT`), Delete (`DELETE`) categories.
*   **Products:** Create (`POST`), Update (`PUT`), Delete (`DELETE`) products.
*   **Orders:** Status updates (`PUT`).

### 2.3 Authenticated Endpoints
Other routes, specifically those related to orders (retrieval and creation), require basic user authentication. The Order Service implements additional business rules to ensure users can only access their respective order data, while administrators retain full visibility.

*(Note: Verify JWT implementation details—token issuance via `/login` and requirement in `Authorization` header—with the current security configuration.)*

## 3. Users Feature

These endpoints facilitate user account management and authentication.

| Method | Endpoint | Description | Access |
| :--- | :--- | :--- | :--- |
| `POST` | `/users/register` | Registers a new system user. | Public |
| `POST` | `/users/login` | Authenticates a user and issues credentials. | Public |

*(Review `UserCreateDTO` and `LoginDTO` for required request body schemas.)*

## 4. Products Feature

The product feature provides capabilities to search, filter, and manage the product catalog.

### 4.1 Product Catalog Search and Filtering

`GET /api/products`

Retrieve a list of products supporting flexible query parameters for searching, filtering, and pagination.

**Query Parameters:**

| Parameter | Data Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `pageNumber` | `integer` | `0` | Zero-based page index. |
| `pageSize` | `integer` | `10` | Results per page (subject to service validation). |
| `sortBy` | `string` | `price` | Sorting field (Allowed: `price`, `productName`, `createdAt`, `id`). |
| `direction` | `string` | `DESC` | Sorting direction (`ASC`, `DESC`). |
| `search` | `string` | — | Optional search term matched against product name. |
| `minPrice` | `decimal` | — | Optional minimum price filter. |
| `maxPrice` | `decimal` | — | Optional maximum price filter. |
| `categoryId` | `long` | — | Optional category ID filter. |

**Example Invocation:**

`GET /api/products?pageNumber=0&pageSize=10&sortBy=price&direction=DESC&minPrice=100`

### 4.2 Product Administrative Operations

These endpoints manage the product inventory and require an `ADMIN` role.

| Method | Endpoint | Description | Access |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/products` | Creates a new product. | `ADMIN` |
| `PUT` | `/api/products/{id}` | Updates an existing product. | `ADMIN` |
| `DELETE` | `/api/products/{id}` | Deletes a product by ID. | `ADMIN` |

*(Refer to `ProductCreateDTO` and corresponding Update DTO for precise JSON request body schemas.)*

## 5. Categories Feature

Provides capability to organize products into logical categories.

| Method | Endpoint | Description | Access |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/categories` | Lists all categories. | Public |
| `GET` | `/api/categories/{id}`| Retrieves a single category by ID. | Public |
| `POST` | `/api/categories` | Creates a new category. | `ADMIN` |
| `PUT` | `/api/categories/{id}` | Updates an existing category. | `ADMIN` |
| `DELETE` | `/api/categories/{id}`| Deletes a category by ID. | `ADMIN` |

*(Note: Verify conditional mappings in `CategoryController.java` before deployment.)*

## 6. Orders Feature

Facilitates the processing and management of customer orders.

### 6.1 Create Order

`POST /api/orders`

Processes a new order request. Access is restricted to authenticated users.

**Request Body Schema (OrderCreateDTO):**
*   `items`: Array (Non-empty)
    *   `productId`: `Long` (Required)
    *   `quantity`: `Integer` (Required, positive value)

**Business Logic:** The service calculates subtotals and the grand total, validates and reduces product inventory, and persists the order associated with the authenticated user context.

### 6.2 Administrative Operations

| Method | Endpoint | Description | Access |
| :--- | :--- | :--- | :--- |
| `PUT` | `/api/orders/{id}` | Updates the status of an order. | `ADMIN` |

*(Refer to `OrderStatusUpdateDTO` and the `OrderStatus` enum for permitted values.)*

### 6.3 Customer/Admin Operations

| Method | Endpoint | Description | Access |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/orders/{id}` | Retrieves a single order by ID. | Authenticated (Ownership/Admin) |
| `GET` | `/api/orders` | Lists all relevant orders. | Authenticated (Ownership/Admin) |

**Notes:** Orders are sorted by creation time descending. Customers see their orders, while Administrators see all.

## 7. Error Handling

The API returns a shared error response structure, defined by `CategoryExceptionResponse` within the Global Exception Handler (`@RestControllerAdvice`).

**Shared Response Fields:**
*   `statusCode`: HTTP status code matching the condition.
*   `message`: Descriptive error message.

**Handling Conditions:**
*   `400 Bad Request`: Validation failures (DTOs), malformed JSON, query parameter type mismatches (e.g., `pageNumber=abc`).
*   `401 Unauthorized`: Authentication failures (invalid credentials or token).
*   `403 Forbidden`: Authorization failures (insufficient permissions, ownership check).
*   `404 Not Found`: Requested resource does not exist.
*   `500 Internal Server Error`: Generic internal system errors.

*(Verification: Confirm precise response structure against the runtime implementation.)*

## 8. Related Documentation

*   [Database Design Specification](DATABASE_DESIGN.md)
*   [Software Architecture Overview](ARCHITECTURE.md)
*   [Testing Strategy](TESTING.md)
*   [Project Requirements](REQUIREMENTS.md)