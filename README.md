<div align="center">

# 🏥 Medical Agency Management System

### Full-Stack Web Application for Medical Agency Operations

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> A comprehensive full-stack web application that automates medical agency operations — from inventory tracking to sales management — eliminating manual record-keeping.

[🚀 Live Demo](#) &nbsp;·&nbsp; [🐛 Report Bug](https://github.com/Adityapatel-dot/medical-agency/issues) &nbsp;·&nbsp; [💡 Request Feature](https://github.com/Adityapatel-dot/medical-agency/issues)

</div>

---

## 📌 About The Project

The **Online Medical Agency Management System** is a full-stack web application built to digitize and automate the day-to-day operations of a medical agency. It replaces error-prone manual record-keeping with a structured, role-based digital workflow handling 100+ daily transactions across 6 core business modules.

### 🎯 Problem It Solves
Medical agencies rely on manual registers and spreadsheets — causing data duplication, slow reporting, and error-prone inventory tracking. This system centralizes all operations into one efficient platform.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 📦 **Inventory Management** | Track medicines, quantities, expiry dates, and reorder levels |
| 💰 **Sales Management** | Record sales, generate bills, and view daily/monthly summaries |
| 🛒 **Purchase Management** | Log supplier purchases and update stock automatically |
| 👥 **Staff Management** | Add/manage staff, assign roles, and track activities |
| 🧑‍🤝‍🧑 **Customer Management** | Maintain customer records and purchase history |
| 📊 **Reports & Analytics** | Generate business reports for sales, stock, and purchases |
| 🔐 **Role-Based Login** | Admin, Staff, and Customer access levels |
| 🔍 **Search & Filter** | Fast product/customer search across all modules |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | HTML5, CSS3, JavaScript (ES6) |
| **UI Components** | Bootstrap 5 |
| **Backend** | PHP 8.x |
| **Database** | MySQL 8.0 |
| **Architecture** | Three-Tier (Presentation → Business Logic → Data) |
| **Server** | Apache (XAMPP / WAMP) |

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────┐
│         PRESENTATION LAYER               │
│   HTML5 + CSS3 + JavaScript + Bootstrap  │
│   (Forms · Tables · Dashboard · Reports) │
└─────────────────┬───────────────────────┘
                  │ HTTP Requests
┌─────────────────▼───────────────────────┐
│         BUSINESS LOGIC LAYER            │
│              PHP 8.x                    │
│  (Auth · Validation · CRUD · Reports)   │
└─────────────────┬───────────────────────┘
                  │ SQL Queries
┌─────────────────▼───────────────────────┐
│            DATA LAYER                   │
│            MySQL 8.0                    │
│  (10+ Relational Tables · 500+ Records) │
└─────────────────────────────────────────┘
```

---

## 🗄️ Database Schema

```
┌──────────┐    ┌──────────┐    ┌──────────────┐
│  users   │    │ products │    │   customers  │
│──────────│    │──────────│    │──────────────│
│ id       │    │ id       │    │ id           │
│ name     │    │ name     │    │ name         │
│ email    │    │ category │    │ phone        │
│ role     │    │ price    │    │ address      │
│ password │    │ quantity │    │ created_at   │
└──────────┘    │ expiry   │    └──────┬───────┘
                └────┬─────┘           │
                     │                 │
┌────────────┐  ┌────▼─────────────────▼──┐
│  staff     │  │        sales             │
│────────────│  │──────────────────────────│
│ id         │  │ id · customer_id          │
│ name       │  │ product_id · quantity     │
│ role       │  │ total · date · staff_id   │
│ salary     │  └──────────────────────────┘
│ joined_at  │
└────────────┘
```

---

## 📂 Project Structure

```
medical-agency/
├── index.php                  # Entry point / login page
├── dashboard.php              # Admin dashboard
├── config/
│   └── db.php                 # Database connection
├── modules/
│   ├── inventory/             # Stock management
│   │   ├── add_product.php
│   │   ├── view_products.php
│   │   └── update_stock.php
│   ├── sales/                 # Sales management
│   │   ├── new_sale.php
│   │   ├── view_sales.php
│   │   └── generate_bill.php
│   ├── purchases/             # Purchase management
│   ├── staff/                 # Staff management
│   ├── customers/             # Customer management
│   └── reports/               # Report generation
├── assets/
│   ├── css/                   # Stylesheets
│   ├── js/                    # JavaScript files
│   └── images/
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- [XAMPP](https://www.apachefriends.org/) or [WAMP](https://www.wampserver.com/) (Apache + PHP + MySQL)
- Web browser

### Installation

#### 1. Clone the Repository
```bash
git clone https://github.com/Adityapatel-dot/medical-agency.git
```

#### 2. Move to Web Server Directory
```bash
# For XAMPP:
cp -r medical-agency/ C:/xampp/htdocs/

# For WAMP:
cp -r medical-agency/ C:/wamp64/www/
```

#### 3. Set Up the Database
1. Open **phpMyAdmin** → `http://localhost/phpmyadmin`
2. Create a new database: `medical_agency_db`
3. Import the SQL file:
   - Go to **Import** tab
   - Upload `database/medical_agency_db.sql`

#### 4. Configure Database Connection
Edit `config/db.php`:
```php
<?php
$host     = "localhost";
$dbname   = "medical_agency_db";
$username = "root";        // your MySQL username
$password = "";            // your MySQL password

$conn = new PDO("mysql:host=$host;dbname=$dbname", $username, $password);
?>
```

#### 5. Launch the Application
Open your browser and navigate to:
```
http://localhost/medical-agency/
```

### Default Login Credentials

| Role | Username | Password |
|---|---|---|
| Admin | `admin@medical.com` | `admin123` |
| Staff | `staff@medical.com` | `staff123` |

---

## 📊 System Capabilities

| Metric | Value |
|---|---|
| Daily Transactions Supported | 100+ |
| Database Tables | 10+ |
| Product Records | 500+ |
| Page Load Improvement | ~30% vs single-tier |
| User Roles | 3 (Admin, Staff, Customer) |
| Business Modules | 6 |

---

## 👨‍💻 Author

**Aditya Patel**
- 🔗 LinkedIn: [linkedin.com/in/aditya-patel-74253928b](https://linkedin.com/in/aditya-patel-74253928b)
- 💻 GitHub: [@Adityapatel-dot](https://github.com/Adityapatel-dot)
- 📧 Email: aditya.patel7858@gmail.com

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

<div align="center">
⭐ If you found this project helpful, please consider giving it a star!
</div>
