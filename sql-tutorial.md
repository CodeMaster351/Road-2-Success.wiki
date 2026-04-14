```sql id="q9x2lm"
-- ================================================
--  Greenfield Local Hub — Database Setup
--  Database: glh
-- ================================================

CREATE DATABASE IF NOT EXISTS glh;
USE glh;

-- ------------------------------------------------
--  Users
-- ------------------------------------------------
CREATE TABLE users (
    id         INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name  VARCHAR(50),
    email      VARCHAR(100) UNIQUE,
    password   VARCHAR(255),
    role       ENUM('customer', 'admin') DEFAULT 'customer'
);

-- ------------------------------------------------
--  Products
-- ------------------------------------------------
CREATE TABLE products (
    id    INT AUTO_INCREMENT PRIMARY KEY,
    name  VARCHAR(100),
    price DECIMAL(5,2),
    stock INT DEFAULT 0
);

-- ------------------------------------------------
--  Orders
-- ------------------------------------------------
CREATE TABLE orders (
    id         INT AUTO_INCREMENT PRIMARY KEY,
    user_id    INT,
    total      DECIMAL(8,2),
    fulfilment ENUM('collection', 'delivery') DEFAULT 'collection',
    address    TEXT,
    status     VARCHAR(50) DEFAULT 'pending',
    created_at DATETIME DEFAULT NOW(),
    FOREIGN KEY (user_id) REFERENCES users(id)
);

-- ------------------------------------------------
--  Order Items
-- ------------------------------------------------
CREATE TABLE order_items (
    id         INT AUTO_INCREMENT PRIMARY KEY,
    order_id   INT,
    product_id INT,
    name       VARCHAR(100),
    price      DECIMAL(5,2),
    quantity   INT,
    FOREIGN KEY (order_id)   REFERENCES orders(id),
    FOREIGN KEY (product_id) REFERENCES products(id)
);

-- ------------------------------------------------
--  Sample Products (optional — delete if not needed)
-- ------------------------------------------------
INSERT INTO products (name, price, stock) VALUES
('Apples',           1.50, 20),
('Honey',            4.00, 10),
('Free Range Eggs',  2.80, 15),
('Sourdough Loaf',   3.50,  8);

-- ------------------------------------------------
--  Sample Admin User
--  Email:    admin@greenfield.com
--  Password: admin123
--  (password_hash of 'admin123' using PASSWORD_DEFAULT)
-- ------------------------------------------------
INSERT INTO users (first_name, last_name, email, password, role) VALUES
('Admin', 'User', 'admin@greenfield.com',
 '$2y$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', 'admin');
```
