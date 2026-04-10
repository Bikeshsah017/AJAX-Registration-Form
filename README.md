# AJAX Registration Form

A modern, fast, and secure registration system built with PHP, MySQL, and AJAX. This project allows users to register an account without the page reloading, featuring a premium glassmorphism dark-theme design.

## ✨ Features
- **No Page Reload:** AJAX handles form submission silently in the background.
- **Client & Server Validation:** Ensures all data is formatted properly.
- **Duplicate Prevention:** Checks the database before inserting to ensure no duplicate emails exist.
- **Secure Passwords:** Uses bcrypt hashing (`password_hash`) to safely store passwords.
- **Modern UI:** Premium design with interactive micro-animations (like "shake" effect on errors and CSS loading spinners).
- **Responsive:** Works seamlessly on Desktop, Tablets, and Mobile phones.

## 🛠 Tech Stack
- **Frontend:** HTML5, CSS3, JavaScript (Fetch API)
- **Backend:** PHP 8.x
- **Database:** MySQL
- **Server:** XAMPP (Apache)

## 🚀 How to Start the Project

### Prerequisites
Make sure you have [XAMPP](https://www.apachefriends.org/index.html) (or WAMP/MAMP) installed on your system.

### Step 1: Start Required Servers
1. Open the **XAMPP Control Panel**.
2. Click **Start** next to **Apache**.
3. Click **Start** next to **MySQL**.

### Step 2: Create the Database
1. Open your web browser and navigate to exactly: `http://localhost/phpmyadmin/`
2. Click on the **SQL** tab at the top.
3. Open the `setup.sql` file from this project folder, copy all the contents inside it.
4. Paste the SQL code into phpMyAdmin's text box and press the **Go** button on the bottom right.
5. (This will automatically create a database named `ajax_registration` and a table named `users`).

### Step 3: Deploy the Project
1. Copy the entire `AJAX Registration` folder.
2. Navigate to your XAMPP installation directory, specifically the `htdocs` folder (Usually: `C:\xampp\htdocs\`).
3. Paste the project folder inside `htdocs`. It should look like this: `C:\xampp\htdocs\AJAX Registration\`.

### Step 4: Run the Application
1. Open a new tab in your web browser.
2. Type the following address to load the project: `http://localhost/AJAX%20Registration/index.php`
3. Fill out the form as a test, and watch it register quickly!

## 📂 Project Structure
```text
AJAX Registration/
├── index.php          ← HTML Form & Interface
├── register.php       ← PHP Backend handling form processing
├── db.php             ← Database Connection settings
├── script.js          ← JavaScript handling the AJAX request
├── style.css          ← Custom styling and animations
├── setup.sql          ← SQL query file to generate the required database tables
└── README.md          ← Documentation
```
