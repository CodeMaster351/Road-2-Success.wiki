```php id="p8xq1n"
<?php
session_start();

$conn = new mysqli("localhost", "root", "", "glh");

if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}
?>
```
