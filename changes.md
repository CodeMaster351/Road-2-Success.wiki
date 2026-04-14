```css
/* ===========================
   CHECKOUT TABLE
=========================== */
.checkout-table {
    width: 100%;
    border-collapse: collapse;
    background: white;
    border-radius: 6px;
    overflow: hidden;
}

.checkout-table th {
    background-color: green;
    color: white;
    padding: 10px 14px;
    text-align: left;
}

.checkout-table td {
    padding: 10px 14px;
    border-bottom: 1px solid #eee;
    background: white;
    color: #222;
}

.checkout-table tfoot .total-row td {
    background-color: #e8f5e9;
    font-weight: bold;
    color: #1b5e20;
}

/* ===========================
   CHECKOUT OPTIONS
=========================== */
.checkout-options {
    text-align: left;
    background-color: #2d5fff;
}

.radio-label {
    display: block;
    margin: 8px 0;
    font-size: 15px;
    cursor: pointer;
}

.radio-label input[type="radio"] {
    width: auto;
    margin-right: 8px;
}

/* ===========================
   BUTTONS
=========================== */
.btn-green {
    background-color: green;
    color: white;
    border: none;
    padding: 10px 22px;
    border-radius: 4px;
    cursor: pointer;
    font-size: 14px;
}

.btn-green:hover { background-color: #005500; }

.btn-red {
    background-color: #c62828;
    color: white;
    border: none;
    padding: 10px 22px;
    border-radius: 4px;
    cursor: pointer;
    font-size: 14px;
}

.btn-red:hover { background-color: #8d1a1a; }

.btn-small-green {
    background-color: green;
    color: white;
    border: none;
    padding: 5px 12px;
    border-radius: 4px;
    cursor: pointer;
    font-size: 13px;
}

.btn-small-green:hover { background-color: #005500; }

/* ===========================
   DASHBOARD SECTIONS
=========================== */
.dash-section {
    background: white;
    border: 1px solid #ddd;
    border-radius: 6px;
    padding: 20px;
    margin-bottom: 20px;
    color: #222;
}

.dash-section h3 {
    margin-top: 0;
    color: green;
}

.dash-section label {
    display: block;
    font-size: 14px;
    margin-bottom: 3px;
    color: #444;
    margin-top: 10px;
}

.dash-section input[type="text"],
.dash-section input[type="email"],
.dash-section input[type="password"] {
    width: 100%;
    padding: 8px;
    border-radius: 4px;
    border: 1px solid #ccc;
    font-size: 14px;
    color: #222;
    box-sizing: border-box;
}

/* ===========================
   STAT CARDS
=========================== */
.stat-card {
    background-color: #2d5fff;
}

.stat-label {
    font-size: 13px;
    opacity: 0.85;
    margin-bottom: 8px;
}

.stat-value {
    font-size: 28px;
    font-weight: bold;
}

/* ===========================
   DASHBOARD TABLE
=========================== */
.dash-table {
    width: 100%;
    border-collapse: collapse;
    font-size: 14px;
}

.dash-table th {
    text-align: left;
    padding: 8px 10px;
    background-color: #e8f5e9;
    color: #1b5e20;
    border-bottom: 2px solid #c8e6c9;
}

.dash-table td {
    padding: 8px 10px;
    border-bottom: 1px solid #eee;
}

/* ===========================
   BADGES
=========================== */
.badge-green {
    background-color: #c8e6c9;
    color: #1b5e20;
    padding: 3px 10px;
    border-radius: 12px;
    font-size: 13px;
}

.badge-amber {
    background-color: #fff3e0;
    color: #e65100;
    padding: 3px 10px;
    border-radius: 12px;
    font-size: 13px;
}

.badge-red {
    background-color: #ffcdd2;
    color: #b71c1c;
    padding: 3px 10px;
    border-radius: 12px;
    font-size: 13px;
}

/* ===========================
   FORMS
=========================== */
.form-box {
    width: 340px;
    margin: 40px auto;
    background: #2d5fff;
    padding: 30px;
    color: white;
    border-radius: 8px;
}

.form-box h2 {
    margin-top: 0;
    margin-bottom: 20px;
}

input[type="text"],
input[type="email"],
input[type="password"] {
    width: 100%;
    padding: 10px;
    margin: 6px 0 12px;
    border: none;
    border-radius: 4px;
    font-size: 14px;
    box-sizing: border-box;
}

button[type="submit"] {
    width: 100%;
    padding: 11px;
    background: green;
    color: white;
    border: none;
    border-radius: 4px;
    font-size: 15px;
    cursor: pointer;
    margin-top: 5px;
}

button[type="submit"]:hover {
    background: #005500;
}

.form-link {
    text-align: center;
    margin-top: 15px;
    font-size: 13px;
}

.form-link a {
    color: #a5d6a7;
}

/* ===========================
   MESSAGES
=========================== */
.msg {
    padding: 10px 14px;
    border-radius: 4px;
    margin-bottom: 15px;
    font-size: 14px;
}

.msg.success {
    background-color: #c8e6c9;
    color: #1b5e20;
}

.msg.error {
    background-color: #ffcdd2;
    color: #b71c1c;
}

.msg.success a, .msg.error a {
    font-weight: bold;
}

/* ===========================
   FOOTER
=========================== */
.footer {
    background: green;
    color: white;
    text-align: center;
    padding: 10px;
    margin-top: 20px;
}

.footer p {
    margin: 5px 0;
}
```
