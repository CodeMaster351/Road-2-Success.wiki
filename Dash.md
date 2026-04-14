```php id="z7k2qm"
<?php include 'config.php'; ?>

<?php
if (!isset($_SESSION['user_id'])) {
    header("Location: login.php");
    exit;
}

$user_id = $_SESSION['user_id'];

$u = $conn->prepare("SELECT first_name, last_name, email, role FROM users WHERE id = ?");
$u->bind_param("i", $user_id);
$u->execute();
$u->bind_result($first_name, $last_name, $email, $role);
$u->fetch();
$u->close();

$is_admin = ($role === 'admin');
$msg = '';

// Update account
if (isset($_POST['update_account'])) {
    $new_first = trim($_POST['first_name']);
    $new_last  = trim($_POST['last_name']);
    $new_email = trim($_POST['email']);
    $new_pass  = $_POST['new_password'];

    if ($new_pass !== '') {
        $hashed = password_hash($new_pass, PASSWORD_DEFAULT);
        $stmt = $conn->prepare("UPDATE users SET first_name=?, last_name=?, email=?, password=? WHERE id=?");
        $stmt->bind_param("ssssi", $new_first, $new_last, $new_email, $hashed, $user_id);
    } else {
        $stmt = $conn->prepare("UPDATE users SET first_name=?, last_name=?, email=? WHERE id=?");
        $stmt->bind_param("sssi", $new_first, $new_last, $new_email, $user_id);
    }

    if ($stmt->execute()) {
        $_SESSION['first_name'] = $new_first;
        $first_name = $new_first;
        $last_name  = $new_last;
        $email      = $new_email;
        $msg = '<p class="msg success">Account updated successfully.</p>';
    } else {
        $msg = '<p class="msg error">Could not update account. Please try again.</p>';
    }
}

// Update stock (admin only)
if ($is_admin && isset($_POST['update_stock'])) {
    $product_id = (int) $_POST['product_id'];
    $new_stock  = (int) $_POST['stock'];
    $stmt = $conn->prepare("UPDATE products SET stock=? WHERE id=?");
    $stmt->bind_param("ii", $new_stock, $product_id);
    $stmt->execute();
    $msg = '<p class="msg success">Stock updated.</p>';
}
?>

<?php include 'header.php'; ?>

<div class="container">
    <h2>Dashboard</h2>
    <p style="color:#555; margin-bottom:25px;">Welcome back, <?php echo htmlspecialchars($first_name); ?>!</p>

    <?php echo $msg; ?>

    <?php if ($is_admin): ?>

        <?php
        $inStock   = 0; $outStock = 0; $weekSales = 0; $toDeliver = 0;
        $r = $conn->query("SELECT COUNT(*) AS c FROM products WHERE stock > 0");  if ($r) $inStock   = $r->fetch_assoc()['c'];
        $r = $conn->query("SELECT COUNT(*) AS c FROM products WHERE stock = 0");  if ($r) $outStock  = $r->fetch_assoc()['c'];
        $r = $conn->query("SELECT COALESCE(SUM(total),0) AS t FROM orders WHERE created_at >= DATE_SUB(NOW(), INTERVAL 7 DAY)"); if ($r) $weekSales = $r->fetch_assoc()['t'];
        $r = $conn->query("SELECT COUNT(*) AS c FROM orders WHERE status='pending'"); if ($r) $toDeliver = $r->fetch_assoc()['c'];
        ?>

        <div class="grid" style="margin-bottom:20px;">
            <div class="box stat-card"><div class="stat-label">Items in stock</div><div class="stat-value"><?php echo $inStock; ?></div></div>
            <div class="box stat-card"><div class="stat-label">Out of stock</div><div class="stat-value"><?php echo $outStock; ?></div></div>
            <div class="box stat-card"><div class="stat-label">Sales this week</div><div class="stat-value">£<?php echo number_format($weekSales, 2); ?></div></div>
            <div class="box stat-card"><div class="stat-label">Orders to deliver</div><div class="stat-value"><?php echo $toDeliver; ?></div></div>
        </div>

        <!-- Stock management -->
        <div class="dash-section">
            <h3>Manage Stock Levels</h3>
            <?php $products = $conn->query("SELECT id, name, price, stock FROM products ORDER BY name ASC"); ?>
            <?php if ($products && $products->num_rows > 0): ?>
            <table class="dash-table">
                <thead>
                    <tr><th>Product</th><th>Price</th><th>Stock Level</th><th>Update</th></tr>
                </thead>
                <tbody>
                <?php while ($p = $products->fetch_assoc()): ?>
                    <tr>
                        <td><?php echo htmlspecialchars($p['name']); ?></td>
                        <td>£<?php echo number_format($p['price'], 2); ?></td>
                        <td>
                            <?php if ($p['stock'] <= 0): ?>
                                <span class="badge-red">Out of stock</span>
                            <?php elseif ($p['stock'] <= 5): ?>
                                <span class="badge-amber"><?php echo $p['stock']; ?> left</span>
                            <?php else: ?>
                                <span class="badge-green"><?php echo $p['stock']; ?></span>
                            <?php endif; ?>
                        </td>
                        <td>
                            <form method="POST" style="display:flex; gap:8px; align-items:center;">
                                <input type="hidden" name="product_id" value="<?php echo $p['id']; ?>">
                                <input type="number" name="stock" value="<?php echo $p['stock']; ?>" min="0" style="width:70px; padding:5px; border-radius:4px; border:1px solid #ccc;">
                                <button type="submit" name="update_stock" class="btn-small-green">Save</button>
                            </form>
                        </td>
                    </tr>
                <?php endwhile; ?>
                </tbody>
            </table>
            <?php else: ?><p>No products found.</p><?php endif; ?>
        </div>

        <!-- All orders -->
        <div class="dash-section">
            <h3>All Orders</h3>
            <?php
            $orders = $conn->query("SELECT o.id, o.total, o.fulfilment, o.address, o.status, o.created_at, u.first_name, u.last_name FROM orders o LEFT JOIN users u ON o.user_id = u.id ORDER BY o.created_at DESC");
            ?>
            <?php if ($orders && $orders->num_rows > 0): ?>
            <table class="dash-table">
                <thead>
                    <tr><th>Order #</th><th>Customer</th><th>Total</th><th>Fulfilment</th><th>Status</th><th>Date</th></tr>
                </thead>
                <tbody>
                <?php while ($o = $orders->fetch_assoc()): ?>
                    <tr>
                        <td>#<?php echo $o['id']; ?></td>
                        <td><?php echo htmlspecialchars($o['first_name'] . ' ' . $o['last_name']); ?></td>
                        <td>£<?php echo number_format($o['total'], 2); ?></td>
                        <td><?php echo ucfirst($o['fulfilment']); ?><?php if ($o['fulfilment'] === 'delivery' && $o['address']): ?><br><small style="color:#888;"><?php echo htmlspecialchars($o['address']); ?></small><?php endif; ?></td>
                        <td><span class="badge-amber"><?php echo ucfirst($o['status']); ?></span></td>
                        <td><?php echo date('d M Y', strtotime($o['created_at'])); ?></td>
                    </tr>
                <?php endwhile; ?>
                </tbody>
            </table>
            <?php else: ?><p>No orders yet.</p><?php endif; ?>
        </div>

    <?php else: ?>

        <!-- Customer order history -->
        <div class="dash-section">
            <h3>My Order History</h3>
            <?php
            $orders = $conn->prepare("SELECT id, total, fulfilment, status, created_at FROM orders WHERE user_id = ? ORDER BY created_at DESC");
            $orders->bind_param("i", $user_id);
            $orders->execute();
            $result = $orders->get_result();
            ?>
            <?php if ($result->num_rows > 0): ?>
            <table class="dash-table">
                <thead>
                    <tr><th>Order #</th><th>Total</th><th>Fulfilment</th><th>Status</th><th>Date</th></tr>
                </thead>
                <tbody>
                <?php while ($o = $result->fetch_assoc()): ?>
                    <tr>
                        <td>#<?php echo $o['id']; ?></td>
                        <td>£<?php echo number_format($o['total'], 2); ?></td>
                        <td><?php echo ucfirst($o['fulfilment']); ?></td>
                        <td><span class="badge-amber"><?php echo ucfirst($o['status']); ?></span></td>
                        <td><?php echo date('d M Y', strtotime($o['created_at'])); ?></td>
                    </tr>
                <?php endwhile; ?>
                </tbody>
            </table>
            <?php else: ?>
                <p>You haven't placed any orders yet. <a href="products.php">Browse products</a></p>
            <?php endif; ?>
        </div>

    <?php endif; ?>

    <!-- Account settings — all users -->
    <div class="dash-section">
        <h3>My Account</h3>
        <form method="POST" style="max-width:400px;">
            <label>First name</label>
            <input type="text"     name="first_name"    value="<?php echo htmlspecialchars($first_name); ?>" required>
            <label>Last name</label>
            <input type="text"     name="last_name"     value="<?php echo htmlspecialchars($last_name); ?>"  required>
            <label>Email</label>
            <input type="email"    name="email"         value="<?php echo htmlspecialchars($email); ?>"      required>
            <label>New password <span style="font-size:12px; color:#888;">(leave blank to keep current)</span></label>
            <input type="password" name="new_password"  placeholder="New password">
            <button type="submit" name="update_account" class="btn-green" style="margin-top:12px;">Save Changes</button>
        </form>
    </div>

</div>

<?php include 'footer.php'; ?>
```
