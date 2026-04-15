### Fix: Header Redirect Issue

The fix is simple — move the `header.php` include so it comes **after** your PHP logic.

```php id="x8q2nv"
<?php include 'config.php'; ?>

<?php
// your login logic + header("Location: dashboard.php")
?>

<?php include 'header.php'; ?>  // ← moved here

// rest of your HTML form below
```

### Explanation

* `config.php` can stay at the top because it only starts the session and does not output any HTML.
* `header.php` must come **after** your PHP logic because it outputs HTML immediately.
* If HTML is sent before `header("Location: ...")`, the redirect will fail.

This change ensures the redirect works correctly.
