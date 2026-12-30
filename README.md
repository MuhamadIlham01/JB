# JB (Jual Beli) - PHP Web Application

A simple PHP-based web application for a buying and selling system with user management, admin management, purchases, and transactions.

## Description

This repository contains a PHP-based e-commerce/buying-and-selling web application using a MySQL database. The application has two main user roles: **Admin** and **User**, with features for managing products, purchases, and transactions.

> **Note:** Based on the file structure, this application was developed for a project/assignment (evident from the SQL file name `project_sokis (1).sql`).

## Features

### For Users
- Registration and Login
- Profile management (edit profile, change password)
- View product list
- Make purchases
- View transaction history

### For Admin
- Admin-specific login
- User management (view, detail, edit, delete)
- Purchase management
- Transaction management
- Data CRUD (create, edit, delete)
- Activity log
- Admin profile management

## File Structure

| File | Description |
|------|-------------|
| `config.php` | Database connection configuration |
| `index.php` | Main page |
| `login.php` / `register.php` / `logout.php` | User authentication |
| `header.php` / `footer.php` | User header & footer templates |
| `headeradmin.php` | Admin header template |
| `user.php` / `userall.php` / `userdetail.php` | User management |
| `userprofile.php` / `userpass.php` | User profile & password |
| `admin.php` / `admindetail.php` | Admin management |
| `adminprofile.php` / `adminpass.php` | Admin profile & password |
| `pembelian.php` / `pembeliancreate.php` | Purchase management |
| `adminpembelian.php` | Purchases (admin side) |
| `transaksi.php` / `admintransaksi.php` | Transaction management |
| `create.php` / `edit.php` / `delete.php` / `detailadmin.php` / `detailuser.php` | CRUD operations |
| `log.php` | Activity log |
| `img/` | Image directory |
| `template/` | Template directory |
| `project_sokis (1).sql` | Database dump file |

## Requirements

- PHP 7.x or 8.x
- MySQL / MariaDB
- Web server (Apache/Nginx) — XAMPP, WAMP, or Laragon recommended
- Modern browser

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/MuhamadIlham01/JB.git
   cd JB
   ```

2. **Set up the web server**
   - Copy the project folder to your web server directory (e.g., `htdocs` for XAMPP, `www` for Laragon).

3. **Import the database**
   - Create a new database in phpMyAdmin (e.g., `project_sokis`).
   - Import the `project_sokis (1).sql` file into that database.

4. **Configure the database connection**
   - Open `config.php` and adjust the database credentials:
   ```php
   $host = "localhost";
   $user = "root";
   $pass = "";
   $db   = "project_sokis";
   ```

5. **Run the application**
   - Open your browser and go to:
   ```
   http://localhost/JB/
   ```

## Database Schema

Database used: **`project_sokis`**

> The SQL file is available in the repo: `project_sokis (1).sql`

Tables used (based on the PHP files):
- **user** — User data
- **admin** — Admin data
- **produk** — Product/item data
- **pembelian** — Purchase data
- **transaksi** — Transaction data
- **log** — Activity log

*(Please check the SQL file for the complete table structure)*

## Default Accounts

> After importing the database, use the accounts available in the SQL file. If none exist, create an admin account manually via the database or adjust the code.

Example (adjust according to the database contents):
- **Admin**: username `admin` / password `admin`
- **User**: register via the `register.php` page

## Usage Guide

### User Flow
1. Register at `register.php`
2. Login at `login.php`
3. View products at `index.php`
4. Make a purchase at `pembelian.php` / `pembeliancreate.php`
5. Check transactions at `transaksi.php`

### Admin Flow
1. Login through the admin page
2. Manage users at `user.php`
3. Manage purchases at `adminpembelian.php`
4. Manage transactions at `admintransaksi.php`
5. View the log at `log.php`

## Important Notes

- This application is a **learning/assignment project** — not production-ready.
- It is recommended to add input validation, sanitization, and security measures (password hashing, CSRF protection, etc.) before using it in a real environment.
- The SQL file name `project_sokis (1).sql` suggests this is a project named "SOKIS" (possibly an abbreviation for Sistem Online Koperasi/Informasi Sekolah — adjust as needed).

## License

No license has been specified yet. Please add a license as needed (e.g., MIT License).

## Author

**Muhamad Ilham**
- GitHub: [@MuhamadIlham01](https://github.com/MuhamadIlham01)
