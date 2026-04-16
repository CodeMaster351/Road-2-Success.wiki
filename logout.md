### Adding a Logout Link to the Navbar

You already have a `logout.php` file — it just needs a visible link. The best place is in your navigation bar inside `header.php`.

If it’s not already there, add the logout link inside your `nav-links` section.

```php id="r7x2qn"
<div class="nav-links">
    <a href="index.php">Home</a>
    <a href="products.php">Products</a>
    <a href="checkout.php">Order</a>

    <?php if (isset($_SESSION['user_id'])): ?>
        <a href="dashboard.php">Dashboard</a>
        <a href="logout.php">Log out (<?php echo htmlspecialchars($_SESSION['first_name']); ?>)</a>
    <?php else: ?>
        <a href="register.php">Sign up</a>
        <a href="login.php">Log in</a>
    <?php endif; ?>
</div>
```

### Explanation

* When a user **is logged in**, they see:

  * Dashboard
  * Log out (with their name)
* When a user **is not logged in**, they see:

  * Sign up
  * Log in

This allows the navigation to update dynamically based on the user’s session without needing separate pages.
