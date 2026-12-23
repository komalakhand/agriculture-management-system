# 🌾 Agriculture Management System

A web-based application developed using **PHP and MySQL** to simplify agricultural business operations through a centralized management platform.

The system provides an organized interface to manage farmer records, company information, agricultural products, loans, and orders with database integration.

## 🌐 Live Demo

🚀 **[Visit Agriculture Management System](https://agriculturems.infy.click/login.php)**

## 🔐 Demo Login Credentials

Use the following credentials to explore the live application:

- **Username:** demo_user
- **Password:** Your-Demo-Password

**Note:** These credentials are provided only for project demonstration.

## 📌 About the Project

The Agriculture Management System is designed to digitize and organize essential agricultural business activities.

It provides a centralized platform where administrators can manage agricultural information, maintain records, and perform database operations through an interactive web interface.

The project demonstrates practical implementation of PHP, MySQL, database connectivity, and CRUD operations.

## ✨ Features

- **User Authentication:** Login and logout functionality.
- **Dashboard:** Centralized navigation to application modules.
- **Farmer Management:** Add, view, update, and delete farmer records.
- **Company Management:** Maintain company information.
- **Product Management:** Manage agricultural products and categories.
- **Loan Management:** Record loan details, dates, and amounts.
- **Order Management:** Maintain product orders and farmer details.
- **Loan Activity Logging:** Automatically record loan insertion activity in the loan log table using PHP.
- **Database Management:** Store, retrieve, and update application data using MySQL.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| PHP | Backend Development |
| MySQL | Database Management |
| HTML5 | Frontend Structure |
| CSS3 | Styling |
| JavaScript | Client-side Functionality |
| XAMPP | Local Development Environment |
| phpMyAdmin | Database Administration |
| InfinityFree | Live Deployment |

## 📸 Project Screenshots

### 1. Application Interface

![Application Screenshot](Screenshot%20%28221%29.png)

### 2. Management Dashboard

![Management Interface](Screenshot%20%28222%29.png)

### 3. Farmer / Company Management

![Farmer and Company Management](Screenshot%20%28223%29.png)

### 4. Product / Loan Management

![Product and Loan Management](Screenshot%20%28225%29.png)

### 5. Application Module

![Application Module](Screenshot%20%28229%29.png)

## 📂 Project Structure

```text
Agriculture-Management-System/
│
├── add_farmer.php
├── add_company.php
├── add_product.php
├── add_loan.php
├── add_order.php
│
├── admin.php
├── dashboard.php
├── login.php
├── logout.php
│
├── update.php
├── delete.php
├── view.php
│
├── procedure.php
├── trigger.php
├── db_connect.php
├── login.css
│
├── agriculture_management_system (1).sql
│
├── Screenshot (221).png
├── Screenshot (222).png
├── Screenshot (223).png
├── Screenshot (225).png
├── Screenshot (229).png
│
└── README.md
```

## ⚙️ How to Run the Project Locally

**Step 1:** Install XAMPP on your computer.

**Step 2:** Clone the repository.

```bash
git clone https://github.com/komalakhand/agriculture-management-system.git
```

**Step 3:** Copy the project folder into the XAMPP `htdocs` directory. Rename it to `AMS` if needed.

**Step 4:** Start Apache and MySQL from the XAMPP Control Panel.

**Step 5:** Open phpMyAdmin and create a database named:

```text
agriculture_management_system
```

**Step 6:** Import the provided SQL file into the database.

**Step 7:** Configure the database credentials in `db_connect.php` according to your local MySQL setup.

**Step 8:** Open the application in your browser:

```text
http://localhost/AMS/
```

## 🗄️ Database

The application uses MySQL for structured data storage and management.

**Main Database Tables:**

- `users`
- `farmer`
- `company`
- `product`
- `loan`
- `loan_log`
- `orders`

The database also includes a `farmer_view` view for retrieving organized farmer information.

## 🎯 Project Objectives

- Develop a centralized agricultural management platform.
- Simplify farmer and company record management.
- Organize product, loan, and order information.
- Implement database-driven CRUD operations.
- Apply PHP and MySQL concepts in a real-world application.

## 🔮 Future Enhancements

- Advanced analytics and visual reports.
- Farmer-wise loan and order summaries.
- Improved search and filtering functionality.
- Role-based access management.
- Automated report generation.

## 👩‍💻 Author

**Komal Akhand**

B.Tech – Computer Science and Engineering (Data Science)

- **GitHub:** [komalakhand](https://github.com/komalakhand)
- **LinkedIn:** [Komal Akhand](https://www.linkedin.com/in/komal-akhand-78305329a/)

---

⭐ If you find this project useful, consider giving the repository a star!

**Developed with ❤️ using PHP and MySQL.**
