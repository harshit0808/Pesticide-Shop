# 🌱 Pesticide Shop Management System

A Java Swing desktop application for managing a pesticide/seeds shop. Built with Java, MySQL, and NetBeans AbsoluteLayout.

## 📸 Screenshots

> Login Page | Home Dashboard | Billing System

## 🚀 Features

- 🔐 **User Authentication** — Login, Sign Up, Forgot Password
- 📦 **Product Management** — Add, Update, Search products
- 🧾 **Billing System** — Generate bills, print receipts
- 👨‍🌾 **Farmer Records** — Track farmers with balance/payment history
- 📊 **Reports** — View balanced and zero-amount farmers

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| Java (Swing) | Frontend UI |
| MySQL 8.x | Database |
| JDBC | Database connectivity |
| NetBeans AbsoluteLayout | UI Layout |
| IntelliJ IDEA | IDE |

## ⚙️ Setup Instructions

### Prerequisites
- JDK 11 or higher
- MySQL 8.x
- IntelliJ IDEA (Community or Ultimate)

### 1. Clone the repository
```bash
git clone https://github.com/harshit0808/Pesticide-Shop.git
cd Pesticide-Shop
```

### 2. Database Setup
Open MySQL Workbench and run:

```sql
CREATE DATABASE shop;
USE shop;

CREATE TABLE login (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    pass VARCHAR(100),
    Emaill VARCHAR(100),
    Mobile_no VARCHAR(15),
    fav_gam VARCHAR(100)
);

CREATE TABLE Product (
    id INT AUTO_INCREMENT PRIMARY KEY,
    product_name VARCHAR(100),
    price VARCHAR(50),
    weight VARCHAR(50),
    quantity VARCHAR(50),
    category VARCHAR(50)
);

CREATE TABLE former (
    id INT AUTO_INCREMENT PRIMARY KEY,
    former_name VARCHAR(100),
    Mobile_no VARCHAR(15),
    Village_name VARCHAR(100),
    total_amount VARCHAR(50),
    balance_amount VARCHAR(50),
    given_amount VARCHAR(50),
    purchase_date VARCHAR(50)
);
```

### 3. Configure MySQL Password
Search `harshit@123` in all `.java` files and replace with your MySQL root password.

### 4. Open in IntelliJ IDEA
- **File → Open** → select `Pastisides_shop` folder
- **File → Project Structure → Modules → Dependencies** → Add:
  - `lib/AbsoluteLayout.jar`
  - `lib/mysql-connector-j-8.0.33.jar`
- Set Main class to `load1`
- Run ▶

## 📁 Project Structure

```
Pastisides_shop/
├── src/
│   ├── images/          # All UI images
│   ├── load1.java       # Splash screen (Main entry point)
│   ├── load2.java       # Loading screen
│   ├── login_page.java  # Login
│   ├── signup.java      # Register
│   ├── forward.java     # Forgot password
│   ├── Home_page.java   # Dashboard
│   ├── products.java    # Product list
│   ├── Add.java         # Add product
│   ├── update.java      # Update product
│   ├── Bill.java        # Generate bill
│   ├── FinalBill.java   # Print bill
│   ├── Farmer1.java     # Balanced farmers
│   └── farmer.java      # Zero-amount farmers
├── lib/
│   ├── AbsoluteLayout.jar
│   └── mysql-connector-j-8.0.33.jar
└── README.md
```

## 👨‍💻 Developer

**Harshit Kushwah**  
Java Full Stack Developer  
📧 Harshitkushwah10579@gmail.com  
🔗 [GitHub](https://github.com/harshit0808)
