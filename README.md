<div align="center">

# 🍽️ Salto — Restaurant Management System

### A modern, full-stack food-ordering platform for customers and restaurant admins.

[![Live Demo](https://img.shields.io/badge/Live_Demo-salto--rose.vercel.app-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://salto-rose.vercel.app)

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Sequelize](https://img.shields.io/badge/Sequelize-52B0E7?style=flat-square&logo=sequelize&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)

</div>

---

## About

Salto is a full-stack restaurant management system that delivers a modern ordering
experience for two distinct audiences: **customers** browsing and ordering food, and
**administrators** managing the menu and fulfilling orders. It is optimized for both desktop
and mobile, and was built following software-engineering best practices with complete
documentation and Jira-tracked delivery.

**[▶ Try the live demo](https://salto-rose.vercel.app)**

---

## ✨ Key features

### 🛒 Customer module
- Browse food by category — Pizza, Burger, BBQ, Beverages, and more
- Place orders and choose a payment method
- A **food-recommendation engine** that suggests items in the cart
- Full personal **order history**

### 🧑‍🍳 Admin portal
- Add and remove food items, with images
- Category-based menu management
- Update order status through its lifecycle: **Processing → Out for Delivery → Delivered**
- Monitor all active and past orders

### 🔒 Authentication
- JWT-based login for both admins and customers
- Role-based access control separating the two portals

---

## 🛠️ Tech stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React.js, Tailwind CSS, React Router |
| **Backend** | Node.js (Express), Sequelize ORM |
| **Database** | PostgreSQL |
| **Hosting** | Vercel (frontend), Render (backend) |
| **Design** | Figma |
| **Project management** | Jira |

---

## 🧪 Testing & documentation

Salto was engineered as a documented, spec-driven project rather than just an app:

- Unit tests for core modules, with test cases covering both admin and customer flows
- Full SE documentation: **SRS, SDS, RMMM**, and test-case documents
- **ER diagram** and architecture models

---

## 👥 Team

- **Muzaffar Ali** — Responsive customer UI (React), RESTful API (Sequelize + PostgreSQL), food-recommendation engine
- **Sahir Hassan** — System documentation (SRS, SDS, test cases), JWT auth & role-based access, payment workflow and order-history UI
- **Abdul Tawab Junejo** — Admin portal for food & order management, version control (GitHub) & CI/CD setup, Jira board and backend debugging
- **Fakhurddin Junejo** — Contributor

---

<div align="center">

**Salto** · Built with React · Node/Express · PostgreSQL

[Live Demo](https://salto-rose.vercel.app)

</div>
