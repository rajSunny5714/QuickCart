# 🛒 QuickCart – Full Stack Grocery Delivery Platform

A modern, full-stack grocery delivery application designed to simplify online grocery shopping with seamless ordering, secure payments, admin management, delivery partner dashboards, and real-time order tracking.

QuickCart provides a complete grocery delivery ecosystem connecting customers, administrators, and delivery partners through a unified platform.

## 🚀 Features

### 👤 Customer Application
- User registration and secure login
- Browse grocery products and categories
- Search and filter products
- Product details and flash deals
- Shopping cart and quantity management
- Address management
- Secure checkout and online payments
- Order history and order tracking

### 🔐 Authentication & Authorization
- Secure user authentication
- Role-based access control (RBAC)
- Admin, Customer, and Delivery Partner roles
- Protected routes and APIs

### 🛠️ Admin Dashboard
- Manage grocery products
- Add, update, and delete products
- Manage customer orders
- Manage delivery partners
- Monitor inventory and low-stock products
- View order information

### 🚴 Delivery Partner Dashboard
- View assigned deliveries
- Manage delivery status
- Share live delivery location
- Update order progress

### 📍 Real-Time Order Tracking
- Track order status
- Delivery partner location sharing
- Live delivery updates
- Order progress monitoring

### ⚡ Background Jobs & Automation
- Automated background tasks using Inngest
- Automatic delivery partner assignment
- Scheduled tasks and notifications
- Low-stock alerts
- Automated promotional emails

### 💳 Payment Integration
- Stripe payment gateway
- Secure online checkout
- Payment status management

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript |
| Styling | Tailwind CSS |
| Routing | React Router |
| Backend | Node.js, Express.js |
| Database | PostgreSQL |
| Database Hosting | Neon |
| Background Jobs | Inngest |
| Payments | Stripe |
| API Communication | REST APIs |
| Version Control | Git, GitHub |

## 🏗️ System Architecture

```text
                 QUICKCART PLATFORM
                         |
          +--------------+--------------+
          |              |              |
       Customer         Admin       Delivery Partner
          |              |              |
          +--------------+--------------+
                         |
                  React Frontend
                         |
                    REST APIs
                         |
                  Express Server
                         |
          +--------------+--------------+
          |              |              |
      PostgreSQL      Stripe          Inngest
          |              |              |
      Order Data      Payments     Background Jobs
                         |
                 Live Order Tracking
```

## 📂 Main Modules

- Authentication & Authorization
- Product Management
- Shopping Cart
- Order Management
- Payment Processing
- Address Management
- Admin Management
- Delivery Partner Management
- Live Order Tracking
- Background Job Automation

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/rajSunny5714/quickcart-grocery-delivery.git
cd quickcart-grocery-delivery
```

### 2. Install Dependencies

Install frontend and backend dependencies separately.

```bash
cd client
npm install
```

```bash
cd ../server
npm install
```

### 3. Configure Environment Variables

Create `.env` files in the frontend and backend directories according to your project configuration.

Example backend environment variables:

```env
PORT=5000
DATABASE_URL=your_postgresql_connection_string
JWT_SECRET=your_jwt_secret
STRIPE_SECRET_KEY=your_stripe_secret_key
INNGEST_EVENT_KEY=your_inngest_event_key
INNGEST_SIGNING_KEY=your_inngest_signing_key
```

Example frontend environment variables:

```env
VITE_API_URL=http://localhost:5000
```

Never commit actual API keys, passwords, or database credentials.

### 4. Start the Backend

```bash
cd server
npm run dev
```

### 5. Start the Frontend

```bash
cd client
npm run dev
```

## 🔑 User Roles

| Role | Permissions |
|---|---|
| Customer | Browse products, place orders, make payments, track orders |
| Admin | Manage products, orders, inventory, and delivery partners |
| Delivery Partner | Manage assigned deliveries and share location |

## 📌 Future Enhancements

- AI-powered product recommendations
- Advanced analytics dashboard
- Push notifications
- Coupon and discount management
- Docker-based deployment
- CI/CD automation
- Cloud deployment and monitoring

## 🎯 Project Objective

The objective of QuickCart is to develop a real-world full-stack grocery delivery system that demonstrates modern frontend development, backend API design, database integration, authentication, payment processing, asynchronous background jobs, and real-time delivery tracking.

## 👨‍💻 Author

**Sunny Raj**

- GitHub: [@rajSunny5714](https://github.com/rajSunny5714)
- LinkedIn: [Sunny Raj](https://linkedin.com/in/sunny-raj-299401273)

---

⭐ If you find this project useful, consider giving it a star!

**Built with ❤️ using JavaScript, React, and PostgreSQL.**
