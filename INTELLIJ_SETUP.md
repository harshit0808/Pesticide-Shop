# Pesticide Shop — IntelliJ IDEA Setup Guide

## Prerequisites
- IntelliJ IDEA (Community or Ultimate)
- JDK 11 or higher
- MySQL 8.x running locally

## Open in IntelliJ
1. **File → Open** → select the `Pastisides_shop` folder
2. IntelliJ will auto-detect the `.iml` file — click **OK** when asked to trust the project
3. Go to **File → Project Structure → SDKs** → add your JDK if not already set

## Database Setup
Run the following SQL in MySQL Workbench or any MySQL client:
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
```

## MySQL Credentials (hardcoded in source)
- Host: `localhost:3306`
- DB: `shop`
- User: `root`
- Password: `harshit@123`

To change password → search `harshit@123` in all `.java` files and replace with your MySQL root password.

## Run the App
- Main class: `load1` (the splash/loading screen)
- Right-click `load1.java` → **Run**

## What Was Fixed
- ✅ IntelliJ `.iml` + `.idea/` project files added
- ✅ MySQL JAR path fixed (was pointing to developer's machine `Downloads`)
- ✅ JARs moved to `lib/` folder (standard structure)
- ✅ All hardcoded image paths (`C:\Users\patodi saree\...`) converted to relative paths
- ✅ `signup.java` extra closing brace syntax error fixed
- ✅ `.form` files: absolute image paths fixed
- ✅ Images copied to `src/images/` for classpath access
