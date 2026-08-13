# Multi-Vendor E-Commerce Platform

A scalable **AI-powered multi-vendor e-commerce platform** combining a Laravel marketplace API, React storefront, vendor analytics dashboard, and an AI shopping assistant.

The platform is designed around a multi-vendor architecture where customers, vendors, and administrators interact with the marketplace through a centralized API, while vendors receive isolated analytics and AI-powered insights for their own stores.

## 🚀 Overview

The system consists of four main components:

* **Marketplace API** — Laravel-based backend responsible for authentication, authorization, marketplace operations, and data ownership.
* **React Storefront** — Customer, vendor, and admin-facing web application.
* **Vendor Analytics Dashboard** — Streamlit application providing analytics, forecasting, customer segmentation, recommendations, and behavioral insights.
* **AI Shopping Assistant** — FastAPI service providing conversational product search, comparisons, recommendations, and customer-support assistance.

The analytics layer can operate in two modes:

* **Live Mode** — Retrieves vendor-scoped data from the Marketplace API.
* **Demo Mode** — Uses the included e-commerce datasets for demonstrations and development without requiring the API.

---

## 🏗️ Architecture

```text
                    ┌──────────────────────┐
                    │    React Storefront  │
                    │      React + Vite    │
                    └──────────┬───────────┘
                               │
                         REST / HTTP
                               │
                               ▼
                    ┌──────────────────────┐
                    │   Marketplace API    │
                    │   Laravel 12         │
                    │   Sanctum / RBAC     │
                    └───────┬───────┬──────┘
                            │       │
                 Vendor Data│       │Catalog / Auth
                            │       │
                            ▼       ▼
                ┌────────────────┐  ┌──────────────────┐
                │ Vendor         │  │ AI Shopping      │
                │ Analytics      │  │ Assistant        │
                │ Streamlit      │  │ FastAPI          │
                └───────┬────────┘  └──────────────────┘
                        │
                        ▼
              ┌──────────────────────┐
              │ Machine Learning     │
              │                      │
              │ Prophet              │
              │ KMeans               │
              │ Collaborative        │
              │ Filtering            │
              └──────────────────────┘
```

### Core Architecture Principle

The Marketplace API is the **source of truth for authorization and tenant isolation**.

Clients never provide a vendor ID to determine which analytics data they can access. Instead, the API resolves the vendor from the authenticated Sanctum token and returns only the data belonging to that vendor.

This prevents clients from manipulating tenant identifiers to access another vendor's data.

---

# ✨ Features

## 🛒 Multi-Vendor Marketplace

The platform supports multiple vendors operating within the same marketplace.

Core marketplace capabilities include:

* Authentication and authorization
* Role-based access control
* Vendor stores
* Product catalog
* Orders and order items
* Shopping cart
* Checkout
* Payments
* Vendor-specific data access
* Vendor analytics
* Customer activity tracking

---

## 📊 Vendor Analytics Dashboard

Vendors receive a dedicated analytics dashboard containing:

### Overview

* Revenue
* Orders
* Customers
* Average Order Value
* Cancellation and return rates
* Monthly revenue trends
* Revenue by category
* Order status distribution
* Top-selling products

### Product Analytics

* Product catalog exploration
* Category and brand filtering
* Price distribution
* Rating distribution
* Price vs. rating analysis
* Top-rated products
* Brand performance

### Peer Analysis

Compare multiple:

* Products
* Brands
* Categories

The dashboard provides metric comparisons, revenue growth, trend visualization, normalized comparisons, and detailed metric tables.

### Customer Behavior

Analyze the customer journey through:

```text
Product View
     ↓
Add to Cart
     ↓
Purchase
```

The dashboard provides:

* Funnel conversion rates
* Event trends
* Product-level conversion analysis
* High-interest / low-conversion products

---

# 🤖 Machine Learning

The platform integrates multiple machine-learning capabilities.

## Sales Forecasting

Uses **Prophet** to forecast monthly revenue.

Features include:

* 1–12 month forecasting horizon
* Actual vs. forecast visualization
* Confidence intervals
* Trend analysis
* Downloadable forecast data

In demo mode, a pre-trained model is provided.

For live vendors, forecasting models are fitted using the vendor's own sales history.

---

## Customer Segmentation

Uses **KMeans clustering** to identify customer segments.

Default segmentation uses:

* Total spending
* Order count

Additional features can be explored:

* Average Order Value
* Recency

The dashboard provides:

* Elbow analysis
* Adjustable number of clusters
* Cluster visualization
* Segment profiles
* Customer-level lookup

Segments are presented using business-friendly labels such as:

* Champions
* Loyal Customers
* Potential Customers
* At-Risk Customers

---

## Product Recommendations

The recommendation engine uses **item-based collaborative filtering** based on customer co-purchase behavior.

The recommendation pipeline includes:

1. Building product interaction data
2. Calculating product similarity
3. Identifying related products
4. Re-ranking recommendations using category and brand relevance
5. Returning the most relevant products

Sparse matrices are used to reduce memory consumption when working with large user-product datasets.

---

# 💬 AI Shopping Assistant

The platform includes an AI-powered shopping assistant exposed through a FastAPI service.

The assistant can:

* Search products
* Compare products
* Recommend products
* Answer questions about orders
* Answer shipping questions
* Answer return and refund questions
* Answer payment-related questions
* Search the customer-support FAQ

Example queries:

```text
Find laptops under $1000.

Compare iPhone 15 and Samsung Galaxy S23.

What is your return policy?

How can I track my order?

Show me the best products in electronics.
```

The assistant uses tool-based retrieval so responses can be grounded in marketplace and FAQ data instead of relying entirely on generated knowledge.

---

# 🔐 Multi-Tenant Security

Vendor analytics are strictly isolated.

The dashboard does not accept a vendor ID from the client to determine which data should be displayed.

Instead:

```text
Vendor
   ↓
Authentication
   ↓
Sanctum Token
   ↓
Marketplace API
   ↓
Resolve Vendor Server-Side
   ↓
Return Vendor-Scoped Dataset
```

### Vendor Share Revenue

Marketplace orders can contain products from multiple vendors.

Therefore, vendor revenue is calculated from the vendor's own order items rather than using the total marketplace basket value.

This prevents vendors from seeing revenue belonging to other sellers.

### Tenant-Aware Caching

Analytics caches and machine-learning models are keyed by vendor identity to prevent one vendor's cached data or model from being served to another vendor.

---

# 🔑 Vendor Dashboard Authentication

The analytics dashboard can be embedded into the React storefront.

The integration uses a short-lived, single-use handoff code instead of exposing the vendor's bearer token in the URL.

```text
React Storefront
      │
      │ authenticated request
      ▼
POST /api/auth/handoff
      │
      │ short-lived code
      ▼
Streamlit Dashboard
      │
      │ redeem code
      ▼
Marketplace API
      │
      ▼
Vendor Session
```

Security measures include:

* Single-use authentication codes
* Short expiration time
* SHA-256 hashed code storage
* Transactional redemption
* Row locking to prevent race-condition reuse
* Rate limiting
* Generic failure responses

---

# 🧠 Data Sources

The analytics system supports two interchangeable data sources.

### Live Mode

```text
Marketplace API
      ↓
Vendor Analytics API
      ↓
Python API Client
      ↓
Analytics Services
      ↓
Dashboard
```

### Demo Mode

```text
CSV Dataset
      ↓
Data Loader
      ↓
Analytics Services
      ↓
Dashboard
```

Both sources expose the same table structure, allowing the analytics services and dashboard views to work without changing their business logic.

The dataset contains:

* Users
* Products
* Orders
* Order Items
* Reviews
* Events

---

# 📁 Project Structure

```text
ecommerce/
│
├── ai/
│   ├── agent.py
│   ├── chatbot.py
│   ├── llm.py
│   ├── prompts.py
│   └── tools.py
│
├── api/
│   └── chat_api.py
│
├── dashboard/
│   ├── app.py
│   ├── auth.py
│   ├── data.py
│   ├── utils.py
│   └── views/
│       ├── overview.py
│       ├── products.py
│       ├── peer_analysis.py
│       ├── forecast.py
│       ├── segmentation.py
│       ├── recommendations.py
│       ├── customer_behavior.py
│       └── ai_chat.py
│
├── services/
│   ├── forecast_service.py
│   ├── segmentation_service.py
│   ├── recommendation_service.py
│   └── peer_analysis_service.py
│
├── src/
│   ├── loader.py
│   └── api_client.py
│
├── models/
│   └── sales_forecast_model.pkl
│
├── ecommerce_dataset/
│   ├── users.csv
│   ├── products.csv
│   ├── orders.csv
│   ├── order_items.csv
│   ├── reviews.csv
│   └── events.csv
│
├── FAQ_dataset/
│
├── notebooks/
│   ├── EDA.ipynb
│   ├── Data_Understanding.ipynb
│   ├── Predictive_Models.ipynb.ipynb
│   ├── customer_segmentation.ipynb
│   ├── Product_Recommendation.ipynb
│   └── AI_Search.ipynb
│
├── ARCHITECTURE.md
├── requirements.txt
└── README.md
```

---

# 🛠️ Technology Stack

### Backend

* Laravel 12
* PHP
* Laravel Sanctum
* REST APIs

### Frontend

* React 18
* Vite
* TanStack Query
* Tailwind CSS

### Analytics & AI

* Python
* Streamlit
* FastAPI
* Pandas
* NumPy
* Scikit-learn
* Prophet
* SciPy
* Plotly
* OpenAI-compatible LLM integration

### Machine Learning

* KMeans
* Collaborative Filtering
* Cosine Similarity
* Prophet Time-Series Forecasting

### Database & Data

* MySQL
* CSV datasets
* SQL-based vendor analytics API

---

# ⚙️ Installation

## Requirements

* Python 3.10+
* PHP 8.2+
* Composer
* Node.js and npm
* MySQL
* Git

## Analytics Dashboard

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the dashboard:

```bash
streamlit run dashboard/app.py
```

The dashboard will be available at:

```text
http://localhost:8501
```

---

# 💬 Run the AI Assistant API

Start the FastAPI service:

```bash
uvicorn api.chat_api:app --reload --port 8090
```

The API exposes:

```text
POST /chat
GET  /health
```

The assistant requires the appropriate LLM API key configured through environment variables.

---

# 🔧 Environment Variables

Create a `.env` file and configure the required values.

Example:

```env
MARKETPLACE_API_URL=http://127.0.0.1:8001/api
GROK_API_KEY=your_api_key_here
CHAT_CORS_ORIGINS=http://localhost:5174
```

**Never commit `.env` files or API keys to GitHub.**

---

# 📈 Analytics Models

### Forecasting

The demo forecasting model was trained using historical monthly revenue data.

The model focuses on trend-based forecasting because the available historical period does not provide enough data to reliably establish yearly seasonality.

### Segmentation

The default KMeans configuration uses:

```text
Features:
- Total Spent
- Order Count

k = 4
```

The dashboard allows users to experiment with additional features and different cluster counts.

### Recommendations

Recommendations are generated using product co-purchase patterns and subsequently re-ranked using category and brand relevance.

---

# 🧪 Testing

The Marketplace API contains automated tests covering critical areas such as:

* Vendor analytics
* Tenant isolation
* Vendor revenue calculations
* Derived product ratings
* Date filtering
* Authorization
* Authentication handoff
* Single-use authentication codes
* Code expiration
* Code hashing
* Race-condition protection

The analytics layer also includes notebooks used during exploratory data analysis, model development, and recommendation development.

---

# 🔒 Security Considerations

The system follows several security principles:

* Server-side vendor authorization
* Sanctum authentication
* Role-based access control
* Tenant-isolated analytics
* Short-lived authentication handoff codes
* Hashed authentication codes
* Transactional token redemption
* Rate limiting
* Restricted CORS origins
* Environment-based secret management

For production deployment, the Streamlit embedding configuration should be hardened and the applications should preferably be served through a common origin/reverse proxy.

---

# 🐛 Engineering Improvements

The project also includes fixes and optimizations discovered during development:

* Corrected dataset path resolution
* Updated Prophet frequency handling for modern pandas
* Prevented negative forecast values
* Replaced a large dense recommendation matrix with a sparse representation
* Reworked dashboard page rendering and routing
* Added tenant-aware Streamlit caching
* Added safe empty-state handling for vendors without data
* Prevented cross-vendor model/cache leakage

---

# 🎯 Project Highlights

This project demonstrates practical experience with:

* Full-stack web application architecture
* Multi-vendor marketplace systems
* Multi-tenant data isolation
* REST API integration
* Role-based authorization
* React frontend development
* Laravel backend development
* Python data engineering
* Machine learning
* Time-series forecasting
* Recommendation systems
* Customer segmentation
* LLM-powered assistants
* FastAPI services
* Secure service-to-service integration
* Analytics dashboards
* Production-oriented security considerations

---

## 👨‍💻 Author

**Ahmed Mahmoud**

Software Engineer

* GitHub: [Ahmed-Mahmoudd](https://github.com/Ahmed-Mahmoudd)
* LinkedIn: [ahmed-mahmoud11](https://www.linkedin.com/in/ahmed-mahmoud11/)
