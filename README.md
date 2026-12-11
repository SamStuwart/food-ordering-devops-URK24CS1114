# Online Food Ordering System — DevOps Module 1

**Student name:** [Enter your name]  
**Register number:** [Enter your register number]  
**Course:** 24CS2018 — DevOps  
**Module:** 1 — Fundamentals of DevOps

This repository contains the Module 1 analysis, architecture designs, and DevOps workflow for an Online Food Ordering System.

## Repository contents

```text
.
├── README.md
├── documentation/
│   ├── problem-statement.md
│   ├── api-gateway-and-practices.md
│   └── architecture-comparison.md
└── diagrams/
    ├── devops-workflow.png
    ├── devops-workflow.drawio
    ├── monolithic-architecture.png
    ├── monolithic-architecture.drawio
    ├── microservices-architecture.png
    └── microservices-architecture.drawio
```

## Application scope
The platform connects customers, restaurants, delivery partners, and administrators. Its eight features are user accounts, restaurant listing, food menu, shopping cart, order placement, online payment, order tracking, and delivery management.

## Architecture overview
- **Monolithic:** One integrated food-ordering application is deployed as a single unit and uses a shared database.
- **Microservices:** An API Gateway routes client requests to User, Restaurant, Menu, Cart, Order, Payment, Delivery, and Notification services.
- **DevOps workflow:** Source code is stored in Git/GitHub, integrated through CI, built and tested, packaged, then released through CD to production.

## Diagrams
PNG files are provided for quick viewing. Matching `.drawio` files are included so the diagrams can be edited using diagrams.net (Draw.io).

## Before submission
- Replace the student name and register-number placeholders.
- Confirm the repository name follows `food-ordering-devops-REGNO`.
- Check that all PNG diagrams are readable and all `.drawio` files open.
- Push the complete project to your individual GitHub repository and submit its URL as instructed by the faculty.
