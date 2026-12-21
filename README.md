# Cartify – Curated Essentials E-Commerce Platform

Cartify is a full-stack e-commerce web application developed using Python and Flask. It provides product browsing, user authentication, shopping cart management, Razorpay payment integration, order management, and automatic inventory updates after successful payment verification.

## Features

- **Product Catalog:** Browse 13 curated products with categories, search, and filtering.
- **User Authentication:** Register, log in, and log out securely using hashed passwords.
- **Product Details:** Individual product pages with descriptions, pricing, and quantity selection.
- **Shopping Cart:** Add, remove, and update product quantities.
- **Stock Validation:** Check available inventory when adding products and checking out.
- **Razorpay Integration:** Server-side payment order creation and HMAC signature verification.
- **Order Management:** Save customer orders and individual purchased products.
- **Automatic Inventory Updates:** Deduct product stock after successful payment verification.
- **Responsive Interface:** E-commerce interface built with HTML, CSS, JavaScript, and Jinja2.

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Flask |
| Database | SQLite |
| ORM | Flask-SQLAlchemy |
| Authentication | Flask-Login, Werkzeug |
| Payment Gateway | Razorpay SDK |
| Frontend | HTML, CSS, JavaScript |
| Templating | Jinja2 |
| Server | Gunicorn |
| Version Control | Git and GitHub |
| Deployment | Render (planned) |

## Project Structure

```text
Cartify/
├── main.py
├── models.py
├── application.py
├── Procfile
├── requirements.txt
├── .gitignore
├── .env.example
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── static/
│   └── css/
│       └── style.css
│
└── templates/
    ├── base.html
    ├── index.html
    ├── product.html
    ├── cart.html
    ├── checkout.html
    ├── order_success.html
    ├── login.html
    └── register.html
```

## Local Installation

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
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

Create a `.env` file in the project root:

```env
SECRET_KEY=your-secret-key
RAZORPAY_KEY_ID=your-razorpay-key-id
RAZORPAY_KEY_SECRET=your-razorpay-key-secret
DATABASE_URL=sqlite:///store.db
```

Use Razorpay Test Mode credentials for development.

Never commit your `.env` file or expose your API secret.

### 5. Run the application

```bash
python main.py
```

Open:

```text
http://127.0.0.1:5000
```

## Database Models

Cartify uses Flask-SQLAlchemy with four database models:

| Model | Purpose |
|---|---|
| User | Stores customer account information |
| Product | Stores product information, prices, and stock |
| Order | Stores order totals and payment information |
| OrderItem | Stores individual products and quantities within an order |

The OrderItem model preserves the price at the time of purchase.

## Payment Workflow

```text
Customer adds products to cart
          ↓
Customer proceeds to checkout
          ↓
Backend validates products and stock
          ↓
Flask creates Razorpay order
          ↓
Customer completes payment
          ↓
Backend verifies Razorpay signature
          ↓
Backend verifies payment details
          ↓
Order is marked as paid
          ↓
Product stock is deducted
          ↓
Cart is cleared
          ↓
Order confirmation page
```

## Development Status

**Implemented and locally tested:**

- Product browsing and cart functionality.
- User authentication.
- Product quantity management.
- Checkout and Razorpay payment integration.
- Payment signature verification.
- Order and OrderItem database records.
- Automatic stock deduction after successful payment.

**Remaining work:**

- Additional payment failure and duplicate-callback security testing.
- GitHub repository setup.
- Production database configuration.
- Cloud deployment and production testing.

## Environment Variables

| Variable | Description |
|---|---|
| `SECRET_KEY` | Flask application secret |
| `RAZORPAY_KEY_ID` | Razorpay public API key |
| `RAZORPAY_KEY_SECRET` | Razorpay secret API key |
| `DATABASE_URL` | Database connection string |

## Author

**Tushar Kumar**

Full-Stack Developer | Python | Flask | SQL | Web Development

---

**Cartify – A Full-Stack E-Commerce Project**