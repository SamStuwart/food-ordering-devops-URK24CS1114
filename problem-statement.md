# Online Food Ordering System — Problem Statement

## Project name
Online Food Ordering System

## Problem statement
Customers often need a convenient way to discover restaurants, compare food menus, place orders, make online payments, and follow delivery progress in one place. Restaurants need a central platform to maintain their details and menus, receive incoming orders, and manage preparation. Delivery partners need to receive assigned tasks and update delivery status, while administrators need to oversee users, restaurants, and orders. The Online Food Ordering System brings these activities together in a single platform and provides a consistent order journey from browsing through delivery. The system should be designed so that it can be tested, released, monitored, and maintained reliably using DevOps practices.

## Target users
- **Customer:** Registers and logs in, browses restaurants and menus, adds food to a cart, places and pays for orders, and tracks delivery.
- **Restaurant:** Manages restaurant details and menu items, receives orders, and accepts and prepares them.
- **Delivery partner:** Accepts delivery tasks and updates delivery status.
- **Administrator:** Manages users, restaurants, and orders.

## Eight application features
1. **User accounts:** Registration, login, and profile management.
2. **Restaurant listing:** Browse and search restaurants.
3. **Food menu:** View food items, descriptions, and prices.
4. **Shopping cart:** Add, remove, and change item quantities.
5. **Order placement:** Provide an address, confirm the order, and receive an order ID.
6. **Online payment:** Select a payment method and view transaction status.
7. **Order tracking:** Track the states received, preparing, picked up, and delivered.
8. **Delivery management:** Assign a delivery partner and update delivery progress.

## High-level application components
- **Frontend:** Customer-facing web or mobile interface, with role-based screens for restaurant staff, delivery partners, and administrators.
- **Backend:** Application/API layer implementing accounts, restaurant and menu management, cart, order placement, payment coordination, tracking, and delivery management.
- **Database:** Shared persistent data store for users, restaurants, menu items, carts, orders, payment transaction references/statuses, and delivery details.

> Technology note: The module specifies the frontend, backend, and database responsibilities but does not mandate particular programming languages, frameworks, database products, or cloud providers. Select those according to course/faculty instructions.
