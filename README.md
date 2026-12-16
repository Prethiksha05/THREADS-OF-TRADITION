<div align="center">

# 🧵 Threads of Tradition

### Bringing India's handloom heritage closer to the digital world

A full-stack demonstration platform that helps traditional artisans showcase handmade products with AI-assisted product captions, indicative price recommendations, and a customer-facing shopping portal.

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Backend-000000?style=for-the-badge&logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![HTML](https://img.shields.io/badge/HTML5-Frontend-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Frontend-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

</div>

---

## 📌 About the Project

**Threads of Tradition** is an academic full-stack prototype designed to connect Indian handloom and handmade artisans with customers through a simple digital platform.

Many artisans have limited access to online marketplaces and may find it difficult to create product descriptions or estimate a fair selling price. This project demonstrates how a digital platform can support product discovery and provide basic assistance during product listing.

The application includes separate experiences for artisans, customers, and administrators.

## ✨ Key Features

### 🎨 Artisan Portal
- Artisan registration and login.
- Artisan dashboard to view profile and uploaded products.
- Upload handmade product images with material and time-investment details.
- Generate product captions automatically.
- Receive an indicative product price range.
- Preview product information before listing.

### 🛍️ Shopping Portal
- Browse products listed by artisans.
- View product images, captions, material, and suggested price range.
- See artisan name, location, and verification status.
- View demo certificate identifiers.
- Filter products using available product attributes.

### 🛡️ Admin Dashboard
- Admin login.
- View artisan registrations and platform statistics.
- Review artisan verification status.
- Verify or reject artisan registrations.

### 🤖 AI-Assisted Services
- **Caption generation:** Template-based text generation that uses product material, artisan details, location, and time spent to create a marketing-style description.
- **Price recommendation:** Rule-based estimation using material base price, estimated labour, a handmade premium, and a time-based quality multiplier.

> **Important:** The caption and pricing features are lightweight rule/template-based demonstrations. They are not trained machine-learning models, professional appraisals, or guarantees of market value.

## 🧰 Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Backend | Python, Flask, Flask-CORS |
| Database | SQLite, Flask-SQLAlchemy |
| Authentication | Password hashing and token-based authentication |
| AI-assisted logic | Template-based caption generation, rule-based price recommendation |
| API style | REST endpoints |

## 🏗️ Project Structure

```text
threads-of-tradition/
├── backend/
│   ├── app.py                 # Flask application entry point
│   ├── models.py              # Database models
│   ├── auth.py                # Authentication utilities
│   ├── ai_services.py         # Caption and price recommendation logic
│   ├── requirements.txt       # Python dependencies
│   ├── routes/
│   │   ├── artisan_routes.py  # Artisan registration, login, profile
│   │   ├── product_routes.py  # Product and AI service endpoints
│   │   └── admin_routes.py    # Admin operations
│   └── uploads/
│       ├── products/          # Uploaded product images
│       └── certificates/      # Uploaded certificate files
├── frontend/
│   ├── index.html             # Main landing page
│   ├── artisan/               # Artisan pages
│   ├── shop/                  # Customer shopping pages
│   ├── admin/                 # Admin pages
│   ├── css/                   # Stylesheets
│   └── js/                    # Frontend JavaScript
├── database/
│   └── threads.db             # SQLite database
├── README.md
└── SETUP.md                   # Detailed setup guide
```

## 🚀 Getting Started

### Prerequisites
- Python 3.8 or later
- pip
- A modern web browser

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/threads-of-tradition.git
cd threads-of-tradition
```

Replace `YOUR-USERNAME` with your GitHub username and adjust the repository URL if your repository has a different name.

### 2. Install backend dependencies

```bash
cd backend
pip install -r requirements.txt
```

### 3. Start the Flask backend

Run this from the `backend` directory:

```bash
python app.py
```

The API runs at:

```text
http://localhost:5000
```

Health check:

```text
http://localhost:5000/api/health
```

### 4. Launch the frontend

Open `frontend/index.html` in your browser.

Alternatively, from the project root, start a simple local web server:

```bash
cd frontend
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

For additional setup notes and troubleshooting, see **[SETUP.md](SETUP.md)**.

## 🔌 API Overview

| Area | Method | Endpoint | Purpose |
|---|---|---|---|
| Health | GET | `/api/health` | Check backend status |
| Artisan | POST | `/api/artisan/register` | Register an artisan |
| Artisan | POST | `/api/artisan/login` | Authenticate an artisan |
| Artisan | GET | `/api/artisan/profile` | Retrieve artisan profile |
| Artisan | GET | `/api/artisan/products` | Retrieve artisan's products |
| Products | GET | `/api/products/` | List products |
| Products | GET | `/api/products/materials` | List available materials |
| Products | POST | `/api/products/generate-caption` | Generate a product caption |
| Products | POST | `/api/products/recommend-price` | Calculate a suggested price range |
| Products | POST | `/api/products/upload` | Upload a product |
| Admin | POST | `/api/admin/login` | Authenticate an administrator |
| Admin | GET | `/api/admin/artisans` | List artisans |
| Admin | POST | `/api/admin/artisans/:id/verify` | Update artisan verification |
| Admin | GET | `/api/admin/stats` | Retrieve dashboard statistics |

Protected endpoints may require an authentication token. Refer to the route implementation for request fields and authorization requirements.

## 🔄 How It Works

```mermaid
flowchart TD
    A[Artisan registers and logs in] --> B[Artisan enters product details]
    B --> C[Uploads product image]
    C --> D[Caption generation]
    C --> E[Price recommendation]
    D --> F[Product preview and submission]
    E --> F
    F --> G[(SQLite database)]
    G --> H[Customer shopping portal]
    I[Admin reviews artisan] --> G
```

1. An artisan creates an account and signs in.
2. The artisan enters product information and uploads an image.
3. The backend generates a caption and calculates a suggested price range.
4. The product details are saved to the database.
5. Customers can browse the listed products.
6. The administrator can review artisan verification status.

## 🧪 Demo Access

The application initializes demo accounts when the database is empty.

| Role | Email / Username | Password |
|---|---|---|
| Artisan | `lakshmi@demo.com` | `demo123` |
| Artisan | `ramesh@demo.com` | `demo123` |
| Artisan | `meena@demo.com` | `demo123` |
| Admin | `admin` | `admin123` |

These credentials are intended for local demonstration only. Change or remove demo credentials before any deployment.

## 🔐 Prototype Limitations

- Artisan verification and certificate identifiers are demonstration features; they do not establish legal or government-issued authenticity.
- Price ranges are indicative outputs from a simple rule-based calculation.
- Captions are generated from predefined text templates.
- The shopping portal is for product discovery; no payment gateway is included.
- The project is an academic prototype and has not been presented as production-hardened software.

## 🌱 Social Impact

Threads of Tradition explores how accessible digital tools can help:
- Improve the online visibility of traditional artisans.
- Tell the story behind handmade products.
- Help artisans communicate product details to customers.
- Encourage appreciation of Indian handloom and craft traditions.

## 🤝 Contributing

Contributions and suggestions are welcome. You can improve the interface, extend the API, enhance the recommendation logic, or add further artisan-support features.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Open a pull request describing the improvement.

## 📄 License

No license file is currently included in this repository. Add a `LICENSE` file if you intend to specify reuse and distribution terms.

---

<div align="center">

**Made with ❤️ to celebrate India's artisans and living craft traditions.**

</div>
