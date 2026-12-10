# WAFFIR — Student Budget Management

Web Application for Financial Independence & Responsibility.

**Academic Web & Database Project | ENSA Tangier | 2026**

## 📌 Overview

WAFFIR is a personal budget management web application designed for students and young adults in Morocco.

The platform provides a French-language interface for managing personal finances, tracking expenses and income, and developing better budgeting habits using the Moroccan Dirham (MAD).

## ✨ Features

- User registration and authentication
- Personal financial dashboard
- Monthly budget management
- Expense and income tracking
- Budget allocation by category
- Financial statistics and insights
- Budget assistant interface
- Community and financial advice sharing
- User profiles, badges and notifications

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| PHP | Backend development |
| MySQL | Relational database |
| PDO | Database connectivity |
| HTML5 | Web page structure |
| CSS3 | Responsive interface |
| JavaScript | Client-side interactivity |
| XAMPP | Local development environment |
| phpMyAdmin | Database administration |
| UML | System modeling |
| Merise | Database modeling |

## 🏗️ Application Architecture

The application is organized into three main layers:

- **Presentation Layer:** Responsive web interface.
- **Application Layer:** PHP business logic, authentication and session management.
- **Data Layer:** MySQL relational database accessed through PDO.

## 🗄️ Database Design

The complete database model includes:

- 10 relational tables
- 12 foreign key relationships
- Primary and foreign key constraints
- Unique constraints and data validation
- Database indexes
- Conceptual Data Model (MCD)
- Logical Data Model (MLD)
- UML use case and class diagrams

The repository contains two database versions:

- `sql/waffir.sql`: Simplified database for application testing.
- `BD + UML/SQL FINAL.sql`: Complete relational database design.

## 📂 Project Structure

```text
WAFFIR/
├── actions/       # Backend operations
├── BD + UML/      # Database design and UML documentation
├── css/           # Stylesheets
├── images/        # Visual assets
├── includes/      # Database connection and authentication
├── pages/         # Application pages
├── sql/           # Application database script
├── index.html     # Landing page
└── README.md      # Project documentation
```

## 👨‍💻 My Role & Contributions

**Abdelbarie Tijani — Backend Development & Database Integration**

My technical contributions included:

- Developing backend functionality using PHP.
- Implementing and managing the MySQL database using SQL.
- Connecting the PHP backend to the database using PDO.
- Writing SQL queries for data retrieval and manipulation.
- Integrating backend functionality with the frontend.
- Managing data persistence for user budgets and transactions.
- Testing and validating database operations using phpMyAdmin.
- Troubleshooting backend and database integration issues.

## 🚀 Installation & Setup

### Prerequisites

- PHP 8+
- MySQL
- XAMPP
- Git

### 1. Clone the repository

```bash
git clone https://github.com/tijabdel/WAFFIR.git
```

### 2. Configure the local server

Place the WAFFIR folder inside the XAMPP htdocs directory.

Start Apache and MySQL from the XAMPP Control Panel.

### 3. Configure the database

- Open phpMyAdmin.
- Import `sql/waffir.sql`.
- Configure your local database connection in `includes/db.php`.

### 4. Launch the application

Open the following address in your browser:

http://localhost/WAFFIR/

## 🔐 Security Mechanisms

- Password hashing
- PDO prepared statements
- PHP session-based authentication
- Server-side input validation
- Authentication checks for protected pages

## 👥 Project Team

- Mohamed Zakaria Maalim
- Abdelbarie Tijani
- Mouad Bounoiar

The project was developed collaboratively, with responsibilities distributed across frontend development, backend integration, and database design.

## 📸 Screenshots


### Application Homepage

<img width="1917" height="867" alt="Capture d&#39;écran 2026-12-10 130944" src="https://github.com/user-attachments/assets/176c4d35-0492-4f5a-ae3a-89ee254ad4fd" />


### Financial Dashboard

<img width="847" height="752" alt="Capture d&#39;écran 2026-12-10 131001" src="https://github.com/user-attachments/assets/44f45ada-8ab8-4f30-b31f-d9bd696478df" />

### MySQL Database Structure

<img width="1544" height="588" alt="WhatsApp Image 2026-12-10 at 13 08 16" src="https://github.com/user-attachments/assets/954eb9df-4d3c-42dd-b965-cc8dce0ec4b2" />

The relational database design includes 10 tables supporting user management, budgets, transactions, categories and community features.

## 📚 Documentation

The project includes:

- Technical project report
- UML use case diagram
- UML class diagram
- Conceptual Data Model (MCD)
- Logical Data Model (MLD)
- SQL database implementation

## 🔮 Future Improvements

- Advanced financial recommendations
- Intelligent notifications
- Financial statistics export
- Mobile application

---

Developed collaboratively as an academic engineering project at ENSA Tangier.
