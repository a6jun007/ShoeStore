# ShoeStore 👟

A full-featured e-commerce web application built with **Django** and **SQLite**, designed with a normalized relational database schema, server-side session cart management, and customized administrative workflows.

---

## 🚀 Key Features

- **Normalized Relational Schema:** Structured database models for `Product`, `Category`, `Cart`, and `CartItem` utilizing foreign key constraints and Django migrations for data integrity[cite: 1].
- **Session-Based Shopping Cart:** Persistent guest and authenticated cart tracking powered by Django sessions, supporting real-time item additions, quantity updates, and server-side running total calculations[cite: 1].
- **Product Discovery:** Dynamic category filtering, keyword search queries, and paginated product listings for smooth catalog browsing[cite: 1].
- **Custom Authentication & Admin:** Extended Django's `AbstractUser` with a custom user model and tailored the Django Admin interface for streamlined inventory and order management[cite: 1].

---

## 🛡️ Security & Backend Architecture Highlights

- **Server-Side Pricing Integrity:** Cart subtotals and order totals are calculated strictly on the backend from database records rather than trusting client-side payloads[cite: 1].
- **Built-in Web Protections:** Leverages Django's ORM parameterized queries to prevent SQL Injection (SQLi), template auto-escaping against Cross-Site Scripting (XSS), and middleware-enforced CSRF tokens on state-changing requests.
- **Custom User Model Foundation:** Configured a custom user model from project inception to allow scalable authentication and role-based access control (RBAC)[cite: 1].

---

## 🛠️ Tech Stack

- **Backend:** Python, Django[cite: 1]
- **Database:** SQLite3 (Django ORM)[cite: 1]
- **Frontend:** HTML5, CSS3, Django Template Language (DTL)

---

## ⚙️ Local Setup & Installation

1. **Clone the repository**
   ```bash
   git clone [https://github.com/a6jun007/ShoeStore.git](https://github.com/a6jun007/ShoeStore.git)
   cd ShoeStore
