# FarmStand — Backend

> A location-based farm discovery platform — find farms near you, explore their products, check availability, and connect with local farm owners.

🚧 **Currently in Development**

---

## What is FarmStand?

FarmStand is a hyperlocal farm discovery app. Users can browse farms within a 50km radius, filter by category (vegetables, dairy, fruits, etc.), check real-time open/closed status, rate farms, and save favorites. Farm owners manage their own listings — working hours, product categories, and farm details — all through the backend.

---

## My Role

I designed and built the **entire backend** from scratch — architecture, APIs, location services, notification system, admin panel, email system, and all business logic.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | NestJS |
| Database | MongoDB (Mongoose) |
| Auth | JWT · Passport.js · bcrypt |
| Email | Nodemailer · @nestjs-modules/mailer · Handlebars templates |
| Notifications | Firebase Admin SDK (FCM) |
| File Uploads | Multer |
| Real-time | WebSockets (Socket.io) |
| API Docs | Swagger |
| Language | TypeScript |

---

## Key Features I Built

### Authentication System
- Secure registration and login with **JWT + Passport.js**
- Password hashing with **bcrypt**
- Password reset via **email link** (Nodemailer + Handlebars email templates)
- Token-based session management

### Farm Management
- Farm owners create and manage full farm profiles — name, location, description, categories, photos
- **Working hours management** — set open/closed schedules per day
- Real-time **open now / closed** status based on working hours
- Category tagging — vegetables, dairy, fruits, and more

### Location-Based Discovery
- Home screen shows farms within a **50km radius** of the user
- **Filter by category** — users narrow results by farm type
- Location-aware feed sorted by proximity

### Ratings & Reviews
- Users rate and review farms they've visited
- Farm rating aggregation and display

### Favourites
- Users save farms to a **personal favourites list**
- Full favourites management — add, remove, view saved farms

### Notifications
- **Firebase Cloud Messaging (FCM)** integration for push notifications
- Event-driven notification system using NestJS EventEmitter

### Subscription System
- Subscription module for premium farm owner features

### Admin Panel
- Full admin APIs for platform management — user management, farm moderation, content oversight

### Contact & Legal
- Contact us system with email forwarding via Nodemailer
- Legal pages module (terms, privacy policy)

### Block & Report
- User blocking system
- Report user functionality for safety and moderation

---

## Architecture Highlights

- Fully modular NestJS architecture — 15+ feature modules with clean separation of concerns
- MongoDB + Mongoose with schema-level validation
- Geospatial queries for 50km radius farm discovery
- Firebase Admin SDK integration for push notifications
- Handlebars-based email templating system
- Swagger API documentation auto-generated
- Multer-based file upload pipeline for farm images
- Event-driven architecture using NestJS EventEmitter for decoupled notifications

---

> *Currently in active development. Code is proprietary. Happy to discuss architecture decisions, schema design, and implementation details in interviews.*
