![Coverage](https://img.shields.io/badge/Lines-87%25-green)
![Coverage](https://img.shields.io/badge/Branches-75%25-yellow)

# Statement of Technical Exercise
```
You are a new Developer in an online product sales company. The company sells three types of products: high-end phones, mid-range phones, and laptops.
Your Product Manager asks you to develop a program that calculates a consumer’s shopping cart total.
There are two types of clients:
1.	Individual clients, identified by a client ID, first name, and last name
2.	Professional clients, identified by a client ID, company name, intra-community VAT number (optional), business registration number, and annual revenue
For individuals, the high-end phone model costs €1500, the mid-range model costs €800, and the laptop costs €1200.
For professional clients with annual revenue greater than €10 million, the high-end phone costs €1000, the mid-range phone costs €550, and the laptop costs €900.
For professional clients with annual revenue below €10 million, the high-end phone costs €1150, the mid-range phone costs €600, and the laptop costs €1000.
Calculate, for a given client, the total cost of their shopping cart, knowing that it may contain multiple quantities of each of the three products.

Make sure to implement tests — failing to do so will result in disqualification
```

# Project Overview
- This project implements an online product sales system that calculates shopping cart totals for individual and professional clients.
- The system handles different product types 
  - high-end phones
  - mid-range phones
  - laptops
- It applies 
  - customized pricing rules based on client type and revenue, 
  - supports currency conversion based on user billing address, and 
  - performs real-time stock validation.
- It exposes REST APIs for 
  - client management 
  - product retrieval 
  - pricing calculation 
  - cart operations 

# Features
- Client Management (Individual and Professional)
- Different Pricing rules depending on
  - Individual clients
  - Professional client with revenue > €10 million
  - Professional client with revenue < €10 million
- Product catalog for 3 product types
  - High-end Phones
  - Mid-range Phones
  - Laptops
- Shopping Cart Management
- Real-time stock Validation
- Currency conversion based on user billing address
- Clear Json APIs for integration
- Modular Service based architecture

# Tech Stack
- Language: Java 21
- Framework: Spring Boot 4
- Build Tool: Maven
- Database: H2 (In-memory for simplicity)
- Testing: JUnit 5, Mockito

# Price Logic Explanation

| Client Type                  | Annual Revenue           | High-end Phone | Mid-range Phone | Laptop |
|------------------------------|--------------------------|----------------|-----------------|--------|
| Individual Client            | N/A                      | €1500          | €800            | €1200  |
| Professional Client (Tier-1) | ≤ €10 million            |  €1150         | €600            | €1000  |
| Professional Client (Tier-2) | greater than €10 million | €1000          | €550            | €900   |

# Real-Time Stock Validation Approach
- Inventory is checked at
  - Add to cart
  - Update quantity
- Atomic DB updates avoid reselling

# Currency Conversion Approach
- User billing address determines currency
- Exchange rates fetched from external API
- All prices are stored in EUR internally
- Conversion applied at display

# Assumptions and Constraints
- VAT does not affect product pricing in this implementation
- Prices are fixed as per the [pricing logic](#price-logic-explanation) above
- Stock levels are managed in real-time
- Currency conversion rates are fetched live
- No payment gateway implementation; focus is on cart total calculation
- Inventory of the products is stored centrally and updated in real-time

# System Architecture

<details>
<summary>System Architecture</summary>

![View SVG](architecture/SystemArchitecture.svg)

## Services
    
- gateway-service
  - **Spring Cloud Gateway** for routing
  - **Spring Security** for JWT authentication
  - Validates all incoming requests
    - Extract JWT from `Authorization: Bearer <token>`
    - Validates issuer, expiry, and signature
    - Build Authentication object with roles/claims for downstream services
    - Forward request to downstream services with following metadata in the headers
      - user identity `X-User-Id`, 
      - user roles `X-User-Roles`, 
      - user type `X-User-Type`
  - Routes:
    - `/auth/**` -> Client Service
    - `/clients/**` -> Client Service
    - `/products/**` -> Product Service
    - `/cart/**` -> Product Service
- client-service
  - Exposes `POST /auth/login` – given username/password, authenticates and returns JWT
  - Manages client data (individual and professional)
  - Exposes REST APIs for client CRUD operations
  - Stores client information in H2 database
- product-service
  - Exposes `/products/**` and `/cart/**` service

## JWT Token Contents
- Standard Claims
  - `sub` - username
  - `exp` - expiry timestamp
  - `iat` - issued at timestamp
  - `iss` - issuer
  - `aud` - audience
- Custom Claims
  - `roles` - list of user roles (e.g., ROLE_USER, ROLE_ADMIN)
  - `userType` - type of user (e.g., individual, professional)
</details>

# Flow Diagram

<details>
<summary>Flow Diagram</summary>

![View SVG](architecture/FlowDiagram.svg)

</details>

# Database Architecture
<details>
 <summary>Client Service</summary>

![View SVG](architecture/Client.svg)

</details>
<details>
 <summary>Product Service</summary>

![View SVG](architecture/Product.svg)

</details>

# Contributor
📧 [Chandan Ray](mailto:chandan.ray@capco.com)

# Run Book
1. Clone the repository: 
    - SSH:   `git clone git@github.com:capco-technical-assignment/online-product-sales.git`
    - Https: `git clone https://github.com/capco-technical-assignment/online-product-sales.git`
2. Move inside the local repository: `cd online-product-sales`
2. Run command `git submodule update --init --recursive`
3. Build the project: `mvn clean install`
4. Run the application: 
   - `mvn -pl client spring-boot:run`
   - `mvn -pl gateway spring-boot:run`
   - `mvn -pl ProductSales spring-boot:run`
5. Access the application at 
   - Gateway -> `http://localhost:8080`
   - Client -> `http://localhost:8081`
   - Product -> `http://localhost:8082`
