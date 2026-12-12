---
layout: post
title:  "From UML to Implementation"
date:   2026-12-11 20:03:00 -0600
categories: Java
---

## Taking a UML Diagram to a Real Java Database

The UML diagrams in the previous post provide a blueprint for turning the Inteliwatches website into a working Java application. They define the main domain objects, the relationships between users and orders, and the sequence of actions that must occur during checkout. The next step is to implement those diagrams in stages, beginning with the database model and then connecting it to the web application's services.

The class diagram shows which objects need to become tables and which objects need to become service classes. For example, Product, SmartWatch, Cart, Order, Payment, and Shipment represent data that must be stored and maintained, while CartService, InventoryService, OrderService, and PaymentService represent operations that coordinate several parts of the system. Following the UML should help keep the implementation consistent and make it easier to identify missing fields or workflows before adding application code.

## Design Phase

The domain model begins with a shared User base class and separate Customer, Admin, and SupportAgent roles. A customer can own addresses, a cart, a wishlist, orders, reviews, support tickets, and notifications, while administrators manage products, promotions, orders, reviews, and reports. Support agents handle support tickets and can reply to or close them, giving the system clear responsibilities for each type of user.

Products are organized by category and brand, and a ProductImage record stores images separately so a single product can display several pictures. SmartWatch extends Product with watch-specific fields such as battery life, water resistance, GPS, sensors, LTE, operating system, and available straps or colors. CartItem and OrderItem preserve a quantity and purchase-time unit price, which prevents later product price changes from rewriting the value of an existing cart or order.

The checkout sequence is also a useful starting point for implementation. The application will verify the customer's token, load and validate the cart, reserve inventory, create an order, and send a payment request to an external gateway. If payment succeeds, the system will record the payment and mark the order as paid; if it fails or stock becomes unavailable, it will cancel or release the appropriate resources instead of leaving an order in an uncertain state.

## Design Decisions

Each state in the order lifecycle should be enforced rather than treated as an ordinary text label. An order begins as PENDING, moves to PAID after payment is captured, and then progresses through PROCESSING and SHIPPED before reaching DELIVERED or becoming part of a return. Invalid transitions, such as moving directly from PENDING to SHIPPED or updating a refunded order, should be rejected by the OrderService.

The database and Java model should also distinguish between stock on hand, reserved stock, and available stock. When checkout begins, InventoryService will reserve quantities so two customers do not purchase the same product at the same time. A successful payment will commit the reservation, while a failed payment or cancelled order will release it back to inventory.

Finally, the implementation should keep responsibilities separate. The web API should handle requests and responses, service classes should enforce business rules, and repository or database code should manage persistence. External systems such as payment gateways, shipping carriers, and email providers should communicate with the application through clear service boundaries so they can be tested and replaced without rewriting the complete checkout process.
