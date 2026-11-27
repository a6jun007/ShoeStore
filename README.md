# ShoeStore 👟

A full-featured e-commerce web application built with **Django** and **SQLite**, designed with a normalized relational database schema, server-side session cart management, and customized administrative workflows.

---

## 🚀 Key Features

- **Normalized Relational Schema:** Structured database models for `Product`, `Category`, `Cart`, and `CartItem` utilizing foreign key constraints and Django migrations for data integrity.
- **Session-Based Shopping Cart:** Persistent guest and authenticated cart tracking powered by Django sessions, supporting real-time item additions, quantity updates, and server-side running total calculations.
- **Product Discovery:** Dynamic category filtering, keyword search queries, and paginated product listings for smooth catalog browsing.
- **Custom Authentication & Admin:** Extended Django's `AbstractUser` with a custom user model and tailored the Django Admin interface for streamlined inventory and order management.

---

## 🛡️ Security & Backend Architecture Highlights

- **Server-Side Pricing Integrity:** Cart subtotals and order totals are calculated strictly on the backend from database records rather than trusting client-side payloads.
- **Built-in Web Protections:** Leverages Django's ORM parameterized queries to prevent SQL Injection (SQLi), template auto-escaping against Cross-Site Scripting (XSS), and middleware-enforced CSRF tokens on state-changing requests.
- **Custom User Model Foundation:** Configured a custom user model from project inception to allow scalable authentication and role-based access control (RBAC).

---

## 🛠️ Tech Stack

- **Backend:** Python, Django
- **Database:** SQLite3 (Django ORM)
- **Frontend:** HTML5, CSS3, Django Template Language (DTL)

---

## ⚙️ Local Setup & Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/a6jun007/ShoeStore.git
   cd ShoeStore
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Apply database migrations**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

5. **Create a superuser (for Django Admin access)**
   ```bash
   python manage.py createsuperuser
   ```

6. **Run the development server**
   ```bash
   python manage.py runserver
   ```
   Open `http://127.0.0.1:8000/` in your browser.

---

## 📁 Project Structure

```text
ShoeStore/
├── manage.py
├── shoestore/          # Project settings, URLs, and WSGI/ASGI config
├── store/              # Product catalog, search, and pagination views/models
├── cart/               # Session-based cart logic and context processors
├── accounts/           # Custom user model and authentication workflows
├── templates/          # HTML templates
└── static/             # CSS, JS, and static assets
```

---

## 🔮 Future Enhancements

- Integrate a payment gateway (e.g., Razorpay/Stripe) with webhook signature verification.
- Migrate database from SQLite to PostgreSQL for production concurrency.
- Add rate limiting on authentication endpoints and implement automated unit/security tests.

---

## 👤 Author

**A Arjun**  
- GitHub: [@a6jun007](https://github.com/a6jun007)
- Email: rajeevarjun52@gmail.com