```php id="m4z7qp"
<?php include 'config.php'; ?>
<?php include 'header.php'; ?>

<?php
$cart    = isset($_SESSION['cart']) ? $_SESSION['cart'] : [];
$success = '';
$error   = '';

if (isset($_POST['clear_cart'])) {
    $_SESSION['cart'] = [];
    header("Location: products.php");
    exit;
}

if (isset($_POST['place_order']) && !empty($cart)) {
    $fulfilment = $_POST['fulfilment'] ?? 'collection';
    $address    = trim($_POST['address'] ?? '');

    if ($fulfilment === 'delivery' && $address === '') {
        $error = "Please enter a delivery address.";
    } else {
        $user_id = isset($_SESSION['user_id']) ? $_SESSION['user_id'] : null;
        $total   = 0;
        foreach ($cart as $item) {
            $total += $item['price'] * $item['qty'];
        }

        $stmt = $conn->prepare("INSERT INTO orders (user_id, total, fulfilment, address, status, created_at) VALUES (?, ?, ?, ?, 'pending', NOW())");
        $stmt->bind_param("idss", $user_id, $total, $fulfilment, $address);

        if ($stmt->execute()) {
            $order_id = $conn->insert_id;

            foreach ($cart as $product_id => $item) {
                $line = $conn->prepare("INSERT INTO order_items (order_id, product_id, name, price, quantity) VALUES (?, ?, ?, ?, ?)");
                $line->bind_param("iisdi", $order_id, $product_id, $item['name'], $item['price'], $item['qty']);
                $line->execute();
            }

            $_SESSION['cart'] = [];
            $cart    = [];
            $success = "Order placed! Your order number is #" . $order_id . ".";
        } else {
            $error = "Something went wrong. Please try again.";
        }
    }
}

$total = 0;
foreach ($cart as $item) {
    $total += $item['price'] * $item['qty'];
}
?>

<div class="container">
    <h2>Your Order</h2>

    <?php if ($success): ?>
        <div class="msg success"><?php echo $success; ?> <a href="dashboard.php">View order history</a></div>
    <?php endif; ?>
    <?php if ($error): ?>
        <div class="msg error"><?php echo $error; ?></div>
    <?php endif; ?>

    <?php if (empty($cart) && !$success): ?>
        <div class="box" style="text-align:center;">
            <p>Your basket is empty.</p>
            <a href="products.php" style="color:white; text-decoration:underline;">Browse Products</a>
        </div>

    <?php elseif (!empty($cart)): ?>

        <table class="checkout-table">
            <thead>
                <tr><th>Product</th><th>Qty</th><th>Unit Price</th><th>Subtotal</th></tr>
            </thead>
            <tbody>
                <?php foreach ($cart as $item): ?>
                <tr>
                    <td><?php echo htmlspecialchars($item['name']); ?></td>
                    <td><?php echo $item['qty']; ?></td>
                    <td>£<?php echo number_format($item['price'], 2); ?></td>
                    <td>£<?php echo number_format($item['price'] * $item['qty'], 2); ?></td>
                </tr>
                <?php endforeach; ?>
            </tbody>
            <tfoot>
                <tr class="total-row">
                    <td colspan="3"><strong>Total</strong></td>
                    <td><strong>£<?php echo number_format($total, 2); ?></strong></td>
                </tr>
            </tfoot>
        </table>

        <form method="POST" style="margin-top:20px;">
            <div class="box checkout-options">
                <h3 style="margin-top:0;">Collection or Delivery?</h3>

                <label class="radio-label">
                    <input type="radio" name="fulfilment" value="collection"
                        <?php echo (!isset($_POST['fulfilment']) || $_POST['fulfilment'] === 'collection') ? 'checked' : ''; ?>
                        onchange="document.getElementById('address-box').style.display='none'">
                    Collection — pick up from Greenfield Hub
                </label>

                <label class="radio-label">
                    <input type="radio" name="fulfilment" value="delivery"
                        <?php echo (isset($_POST['fulfilment']) && $_POST['fulfilment'] === 'delivery') ? 'checked' : ''; ?>
                        onchange="document.getElementById('address-box').style.display='block'">
                    Delivery — delivered to your address
                </label>

                <div id="address-box" style="display:<?php echo (isset($_POST['fulfilment']) && $_POST['fulfilment'] === 'delivery') ? 'block' : 'none'; ?>; margin-top:12px;">
                    <label style="font-size:14px; display:block; margin-bottom:4px;">Delivery address</label>
                    <textarea name="address" rows="3" style="width:100%; padding:8px; border-radius:4px; border:none; font-size:14px; box-sizing:border-box;"><?php echo htmlspecialchars($_POST['address'] ?? ''); ?></textarea>
                </div>
            </div>

            <div style="display:flex; gap:10px; margin-top:15px;">
                <button type="submit" name="place_order" value="1" class="btn-green">Place Order</button>
                <button type="submit" name="clear_cart"  value="1" class="btn-red">Clear Basket</button>
            </div>
        </form>

    <?php endif; ?>
</div>

<?php include 'footer.php'; ?>
```
