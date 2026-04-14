```php id="v3n8qs"
<?php include 'config.php'; ?>
<?php include 'header.php'; ?>

<?php
if ($_SERVER["REQUEST_METHOD"] == "POST" && isset($_POST['product_id'])) {
    $id = (int) $_POST['product_id'];

    $stmt = $conn->prepare("SELECT id, name, price FROM products WHERE id = ?");
    $stmt->bind_param("i", $id);
    $stmt->execute();
    $result  = $stmt->get_result();
    $product = $result->fetch_assoc();

    if ($product) {
        if (!isset($_SESSION['cart'])) {
            $_SESSION['cart'] = [];
        }
        if (isset($_SESSION['cart'][$id])) {
            $_SESSION['cart'][$id]['qty']++;
        } else {
            $_SESSION['cart'][$id] = [
                'name'  => $product['name'],
                'price' => $product['price'],
                'qty'   => 1
            ];
        }
    }
    header("Location: products.php");
    exit;
}

$cartCount = 0;
if (isset($_SESSION['cart'])) {
    foreach ($_SESSION['cart'] as $item) {
        $cartCount += $item['qty'];
    }
}
?>

<div class="container">
    <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:15px;">
        <h2>Products</h2>
        <?php if ($cartCount > 0): ?>
            <a href="checkout.php" class="basket-btn">Basket (<?php echo $cartCount; ?> items) &rarr;</a>
        <?php endif; ?>
    </div>

    <div class="grid">
        <?php
        $result = $conn->query("SELECT * FROM products ORDER BY name ASC");
        if ($result && $result->num_rows > 0):
            while ($row = $result->fetch_assoc()):
        ?>
            <div class="box product-card">
                <h3><?php echo htmlspecialchars($row['name']); ?></h3>
                <p class="price">£<?php echo number_format($row['price'], 2); ?></p>
                <?php if ($row['stock'] <= 0): ?>
                    <p class="out-of-stock">Out of stock</p>
                <?php else: ?>
                    <form method="POST">
                        <input type="hidden" name="product_id" value="<?php echo $row['id']; ?>">
                        <button type="submit">Add to basket</button>
                    </form>
                <?php endif; ?>
            </div>
        <?php
            endwhile;
        else:
        ?>
            <p>No products available at the moment.</p>
        <?php endif; ?>
    </div>
</div>

<?php include 'footer.php'; ?>
```
