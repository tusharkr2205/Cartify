# 🛒 Cartify – Full-Stack E-Commerce Platform

**Cartify** is a full-stack e-commerce web application built using Python and Flask. It provides an online shopping experience with user authentication, product browsing, shopping cart management, Razorpay payment integration, and order processing.

<p align="center">
  <a href="https://cartify-h0rk.onrender.com"><strong>🌐 Live Demo</strong></a> |
  <a href="https://github.com/tusharkr2205/Cartify"><strong>📂 GitHub Repository</strong></a>
</p>

---

## 🚀 Features

- **User Authentication:** Registration, login, and logout.
- **Product Catalogue:** Browse products with pricing and product details.
- **Shopping Cart:** Add, remove, and manage product quantities.
- **Checkout:** Streamlined checkout workflow.
- **Payment Integration:** Razorpay payment gateway integration.
- **Order Management:** Process and store customer orders.
- **Inventory Management:** Manage product stock during purchases.
- **Database Integration:** SQLite for local development and PostgreSQL for production.
- **Cloud Deployment:** Hosted on Render.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Backend Framework | Flask |
| Frontend | HTML, CSS, JavaScript |
| Template Engine | Jinja2 |
| Database | SQLite, PostgreSQL |
| ORM | Flask-SQLAlchemy, SQLAlchemy |
| Authentication | Flask-Login |
| Payment Gateway | Razorpay |
| Production Server | Gunicorn |
| Deployment | Render |
| Version Control | Git, GitHub |

## 🏗️ Application Architecture

Cartify follows a Flask-based web application architecture:

1. Users interact with the frontend through a browser.
2. Flask routes process incoming requests.
3. Flask-SQLAlchemy handles database operations.
4. User authentication is managed using Flask-Login.
5. Razorpay handles payment processing.
6. The backend manages orders and inventory.

## 💳 Payment Workflow

1. Customer selects products and adds them to the cart.
2. Customer proceeds to checkout.
3. Backend creates a Razorpay payment order.
4. Customer completes payment through Razorpay Checkout.
5. Backend verifies the payment response.
6. Order information is stored in the database.

## 📁 Project Structure

```text
Cartify/
│
├── main.py
├── models.py
├── application.py
├── requirements.txt
├── Procfile
├── runtime.txt
├── .gitignore
│
├── static/
│   └── css/
│
└── templates/
    ├── base.html
    ├── index.html
    ├── product.html
    ├── cart.html
    ├── checkout.html
    ├── login.html
    ├── register.html
    └── order_success.html
```

## ⚙️ Local Installation

### 1. Clone the repository

```bash
git clone https://github.com/tusharkr2205/Cartify.git
cd Cartify
```

### 2. Create a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the root directory:

```env
SECRET_KEY=your-secret-key
DATABASE_URL=sqlite:///store.db
RAZORPAY_KEY_ID=your-razorpay-key-id
RAZORPAY_KEY_SECRET=your-razorpay-key-secret
```

Use Razorpay Test Mode credentials during development.

**Important:** Never upload your `.env` file or expose secret API credentials on GitHub.

### 5. Run the application

```bash
python main.py
```

Open your browser:

```text
http://127.0.0.1:5000
```

If port 5000 is occupied on macOS, use port 5001:

```bash
python -c "from main import app; app.run(host='127.0.0.1', port=5001, debug=True)"
```

## ☁️ Deployment

Cartify is deployed using Render.

**Production configuration:**

- Hosting: Render
- Web server: Gunicorn
- Database: PostgreSQL
- Runtime: Python 3.13.5
- Configuration: Environment variables

**Build Command:**

```bash
pip install -r requirements.txt
```

**Start Command:**

```bash
gunicorn main:app
```

### Required Environment Variables

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL database connection |
| `SECRET_KEY` | Flask application secret |
| `RAZORPAY_KEY_ID` | Razorpay API key |
| `RAZORPAY_KEY_SECRET` | Razorpay API secret |
| `PYTHON_VERSION` | Python runtime version |

## 📚 Key Learning Outcomes

- Backend development using Flask.
- Building and integrating REST-style application routes.
- Relational database design and ORM operations.
- User authentication and session management.
- Third-party payment gateway integration.
- E-commerce cart and order workflows.
- Deployment of Python applications to cloud platforms.
- Git and GitHub version control.

## 👨‍💻 Author

**Tushar Kumar**

B.Tech – Electronics and Communication Engineering

Interested in Software Engineering, Backend Development, and Full-Stack Development.

- GitHub: [tusharkr2205](https://github.com/tusharkr2205)
- Project: [Cartify](https://github.com/tusharkr2205/Cartify)
- Live Application: [cartify-h0rk.onrender.com](https://cartify-h0rk.onrender.com)

---

⭐ If you find this project interesting, consider giving the repository a star!

**Cartify – Simplifying Online Shopping.**
