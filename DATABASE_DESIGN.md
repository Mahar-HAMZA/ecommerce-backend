# Database Design Specification

## 1. Overview

The application utilizes MySQL for persistent storage, with Spring Data JPA/Hibernate managing the Object-Relational Mapping (ORM).

> **Important:** This document differentiates between **confirmed schema details** and specifications that **require cross-verification** against the current entity definitions within the source code. This document does not constitute a SQL migration script.

## 2. Entity: Category

The `Category` entity is defined in `com.hamza.ecommerce_backend.category.entity`.

**Confirmed Schema Mappings:**

| Field | JPA Type / Mapping | Constraint / Description |
| :--- | :--- | :--- |
| `id` | `Long` / Generated Identity | Primary Key. |
| `categoryName` | `String` | Not Null, Unique, Length=100. |
| `description` | `String` | Nullable. |
| `status` | `CategoryStatus` / Stored as String | Enum Values: `ACTIVE`, `INACTIVE`. Length=20. |
| `createdAt` | Timestamp | Set by Hibernate `@CreationTimestamp`. |
| `updatedAt` | Timestamp | Set by Hibernate `@UpdateTimestamp`. |

## 3. Entity: Product

The Product module supports search, filtering by price, and filtering by category.

**Verification Checklist (Review `product/entity/Product.java`):**
*   [ ] Confirmed exact table and column names.
*   [ ] Verified primary key generation strategy.
*   [ ] Verified Product Name, Price (Precision), Stock Quantity, and Timestamp fields.
*   [ ] **Critically Review:** The relationship mapping to `Category` (`ManyToOne`) and the owning side of that relationship.
*   [ ] Verified constraints (Not Null, Unique, Precision, Length).

## 4. Orders Feature Entities

The Orders module employs the `Order` and `OrderItem` entities.

### 4.1 Entity: Order

Accesses the order table and coordinates user and order item relationships.

**Verification Checklist (Review `order/entity/Order.java`):**
*   [ ] Confirmed exact table and column names.
*   [ ] Verified relationship mapping to `User` (`ManyToOne`).
*   [ ] Verified relationship mapping to `OrderItem` (`OneToMany`), including `cascade` and `orphanRemoval` settings.
*   [ ] Verified Total Amount field precision and the Status Enum mapping.
*   [ ] **Fetch Type Review:** Ensure fetch types (Lazy vs Eager) do not cause `LazyInitializationExceptions` or JSON serialization issues.

### 4.2 Entity: OrderItem

Maps individual line items within an order.

**Verification Checklist (Review `order/entity/OrderItem.java`):**
*   [ ] Verified table name and column names.
*   [ ] Verified relationship mapping to `Order` (`ManyToOne`).
*   [ ] Verified relationship mapping to `Product` (`ManyToOne`).
*   [ ] Verified Quantity, Unit Price, and Subtotal fields (Precision).
*   [ ] **Foreign Key Behavior:** Ensure that deleting an order or product does not result in orphaned order items incorrectly.

## 5. Entity: User

The User module leverages the `User` and `UserRepository` for registration and security functions.

**Verification Checklist (Review `user/entity/User.java`):**
*   [ ] Verified exact table and column names.
*   [ ] Verified constraints (Not Null, Unique) on fields like email.
*   [ ] **Security Review:** Ensure password storage leverages strong encoding and is strictly excluded from API DTOs.
*   [ ] Verified Role Enum mapping (observed values: `ADMIN`, `CUSTOMER`).
*   [ ] Review relationships to other domains (e.g., Cart or Order).

## 6. Domain Relationship Model

The system logic implies the following domain relationships:

1.  A **User** can place zero or many **Orders**.
2.  An **Order** contains one or many **OrderItems**.
3.  Each **OrderItem** references a single **Product**.
4.  A **Product** must belong to a single **Category**, and a **Category** can organize many **Products**.

*(The exact cardinality, foreign key naming, cascade rules, fetch strategies, and optionality must be validated against the active JPA annotations.)*

## 7. Conceptual ER Diagram (ERD)

The diagram below serves as a starting point. Verify all relationships against the code before finalizing.

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : referenced_by
    CATEGORY ||--o{ PRODUCT : groups