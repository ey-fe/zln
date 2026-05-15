<?php
// =============================================================================
// ZLN Injera Factory – Production Management System (v5.3)
// =============================================================================

// Enable error reporting for debugging
error_reporting(E_ALL);
ini_set('display_errors', 1);

session_start();

// Database configuration – adjust if needed
define('DB_HOST', 'localhost:8889');
define('DB_USER', 'root');
define('DB_PASS', 'root');
define('DB_NAME', 'injera_product');
define('BASE_URL', 'http://localhost:8888/injera_mrt/'); // ← Your folder name

// Test database connection early
$conn = @new mysqli(DB_HOST, DB_USER, DB_PASS);
if ($conn->connect_error) {
    die("MySQL connection failed: " . $conn->connect_error . " – Check DB_HOST, DB_USER, DB_PASS.");
}
if (!$conn->select_db(DB_NAME)) {
    die("Database '" . DB_NAME . "' does not exist. Please create it and import the SQL.");
}
$conn->set_charset('utf8mb4');

// =============================================================================
// DATABASE SETUP – RUN ONCE (uncomment and execute)
// =============================================================================
/*
CREATE TABLE IF NOT EXISTS report_notifications (
    id INT PRIMARY KEY AUTO_INCREMENT,
    manager_id INT NOT NULL,
    recipient_id INT NOT NULL,
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    message TEXT,
    status ENUM('sent','viewed') DEFAULT 'sent',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (manager_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (recipient_id) REFERENCES users(id) ON DELETE CASCADE
);
*/

// =============================================================================
// HELPER FUNCTIONS (unchanged)
// =============================================================================

function db_query($sql, $params = []) {
    global $conn;
    if (!empty($params)) {
        $stmt = $conn->prepare($sql);
        if (!$stmt) {
            error_log("Prepare failed: " . $conn->error);
            return false;
        }
        $types = str_repeat('s', count($params));
        $stmt->bind_param($types, ...$params);
        $stmt->execute();
        $result = $stmt->get_result();
        $stmt->close();
        return $result;
    } else {
        $result = $conn->query($sql);
        if (!$result) {
            error_log("Query failed: " . $conn->error);
        }
        return $result;
    }
}

function db_get_row($sql, $params = []) {
    $res = db_query($sql, $params);
    return $res ? $res->fetch_assoc() : null;
}

function db_get_all($sql, $params = []) {
    $res = db_query($sql, $params);
    return $res ? $res->fetch_all(MYSQLI_ASSOC) : [];
}

function db_insert($sql, $params = []) {
    global $conn;
    $stmt = $conn->prepare($sql);
    if (!$stmt) {
        error_log("Insert prepare failed: " . $conn->error);
        return 0;
    }
    $types = str_repeat('s', count($params));
    $stmt->bind_param($types, ...$params);
    $stmt->execute();
    $id = $stmt->insert_id;
    $stmt->close();
    return $id;
}

function db_update($sql, $params = []) {
    global $conn;
    $stmt = $conn->prepare($sql);
    if (!$stmt) {
        error_log("Update prepare failed: " . $conn->error);
        return 0;
    }
    $types = str_repeat('s', count($params));
    $stmt->bind_param($types, ...$params);
    $stmt->execute();
    $affected = $stmt->affected_rows;
    $stmt->close();
    return $affected;
}

function redirect($page, $message = '', $type = 'success') {
    if ($message) {
        $_SESSION['flash'] = ['type' => $type, 'text' => $message];
    }
    header('Location: ' . BASE_URL . 'app.php?page=' . $page);
    exit;
}

function display_flash() {
    if (isset($_SESSION['flash'])) {
        echo '<div class="alert alert-' . $_SESSION['flash']['type'] . '">' 
             . htmlspecialchars($_SESSION['flash']['text']) . '</div>';
        unset($_SESSION['flash']);
    }
}

function csrf_token() {
    if (empty($_SESSION['csrf_token'])) {
        $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
    }
    return $_SESSION['csrf_token'];
}

function verify_csrf($token) {
    return isset($_SESSION['csrf_token']) && hash_equals($_SESSION['csrf_token'], $token);
}

function paginate($base_sql, $params, $per_page = 20, $page = 1) {
    $count_sql = "SELECT COUNT(*) as total FROM (" . $base_sql . ") as count_table";
    $count_res = db_get_row($count_sql, $params);
    $total = $count_res['total'] ?? 0;
    $total_pages = ceil($total / $per_page);
    $page = max(1, min($page, $total_pages));
    $offset = ($page - 1) * $per_page;
    $sql = $base_sql . " LIMIT $offset, $per_page";
    $data = db_get_all($sql, $params);
    return [$data, $total_pages, $page];
}

// =============================================================================
// AUTHENTICATION FUNCTIONS
// =============================================================================

function isLoggedIn() {
    return isset($_SESSION['user']);
}

function requireLogin() {
    if (!isLoggedIn()) {
        redirect('login', 'Please log in first.', 'warning');
    }
}

function requireRole($role) {
    if (!isLoggedIn() || $_SESSION['user']['role'] !== $role) {
        redirect('login', 'Access denied.', 'danger');
    }
}

function logout() {
    session_destroy();
    redirect('login', 'You have been logged out.', 'info');
}

// =============================================================================
// BUSINESS LOGIC FUNCTIONS
// =============================================================================

function update_material_stock($production_id, $net_production, $injera_type) {
    if ($net_production <= 0) return;
    $teff_per_100 = 5.5;
    $water_per_100 = 4.0;
    $chem_per_100 = 0.1;
    $boxes = ceil($net_production / 48);
    $materials = [];
    if ($injera_type == 'White_Teff') {
        $materials[] = ['name' => 'Teff Flour (White)', 'qty' => $net_production / 100 * $teff_per_100, 'unit' => 'kg'];
    } elseif ($injera_type == 'Red_Teff') {
        $materials[] = ['name' => 'Teff Flour (Red)', 'qty' => $net_production / 100 * $teff_per_100, 'unit' => 'kg'];
    } else {
        $materials[] = ['name' => 'Teff Flour (White)', 'qty' => $net_production / 100 * $teff_per_100 * 0.5, 'unit' => 'kg'];
        $materials[] = ['name' => 'Teff Flour (Red)', 'qty' => $net_production / 100 * $teff_per_100 * 0.5, 'unit' => 'kg'];
    }
    $materials[] = ['name' => 'Water', 'qty' => $net_production / 100 * $water_per_100, 'unit' => 'liter'];
    $materials[] = ['name' => 'Preservative Chemical', 'qty' => $net_production / 100 * $chem_per_100, 'unit' => 'kg'];
    $materials[] = ['name' => 'Packaging Box (Export)', 'qty' => $boxes, 'unit' => 'pcs'];
    foreach ($materials as $mat) {
        db_update(
            "UPDATE raw_materials SET current_stock = current_stock - ?, daily_consumption = daily_consumption + ? WHERE material_name = ?",
            [$mat['qty'], $mat['qty'], $mat['name']]
        );
        $material = db_get_row("SELECT id FROM raw_materials WHERE material_name = ?", [$mat['name']]);
        if ($material) {
            db_insert(
                "INSERT INTO material_consumption_log (production_id, material_id, quantity_used, unit) VALUES (?, ?, ?, ?)",
                [$production_id, $material['id'], $mat['qty'], $mat['unit']]
            );
        }
    }
}

function get_production_summary($start, $end) {
    return db_get_row("
        SELECT 
            SUM(quantity_produced) as total_produced,
            SUM(quantity_consumed) as total_consumed,
            SUM(quantity_wasted) as total_wasted,
            AVG(CASE quality_rating 
                WHEN 'Excellent' THEN 100 
                WHEN 'Good' THEN 80 
                WHEN 'Average' THEN 60 
                WHEN 'Poor' THEN 40 
            END) as avg_quality,
            COUNT(DISTINCT production_date) as days,
            COUNT(*) as entries
        FROM daily_production
        WHERE production_date BETWEEN ? AND ?
    ", [$start, $end]);
}

function get_weekly_production($weeks = 4) {
    $end = date('Y-m-d');
    $start = date('Y-m-d', strtotime("-$weeks weeks"));
    return db_get_all("
        SELECT 
            YEARWEEK(production_date) as week,
            MIN(production_date) as week_start,
            MAX(production_date) as week_end,
            SUM(quantity_produced) as total_produced,
            SUM(quantity_consumed) as total_consumed,
            SUM(quantity_wasted) as total_wasted
        FROM daily_production
        WHERE production_date BETWEEN ? AND ?
        GROUP BY YEARWEEK(production_date)
        ORDER BY week DESC
    ", [$start, $end]);
}

// =============================================================================
// ROUTING
// =============================================================================
$page = $_GET['page'] ?? 'login';
$action = $_POST['action'] ?? '';

// =============================================================================
// LOGOUT
// =============================================================================
if ($page === 'logout') {
    logout();
}

// =============================================================================
// LOGIN HANDLER
// =============================================================================
if ($page === 'login' && $_SERVER['REQUEST_METHOD'] === 'POST' && isset($_POST['login'])) {
    $username = trim($_POST['username'] ?? '');
    $password = $_POST['password'] ?? '';
    $user = db_get_row("SELECT * FROM users WHERE username = ?", [$username]);
    if ($user && password_verify($password, $user['password'])) {
        $_SESSION['user'] = [
            'id'       => $user['id'],
            'username' => $user['username'],
            'role'     => $user['role'],
            'full_name'=> $user['full_name'],
            'email'    => $user['email']
        ];
        db_update("UPDATE users SET last_login = NOW() WHERE id = ?", [$user['id']]);
        redirect($user['role'] === 'manager' ? 'manager_dashboard' : 'supervisor_dashboard', 'Login successful.');
    } else {
        $error = 'Invalid username or password';
    }
}

// =============================================================================
// CHANGE PASSWORD (unchanged)
// =============================================================================
if ($action === 'change_password' && isLoggedIn()) {
    if (!verify_csrf($_POST['csrf_token'] ?? '')) {
        die('CSRF validation failed');
    }
    $current = $_POST['current_password'];
    $new = $_POST['new_password'];
    $confirm = $_POST['confirm_password'];
    $user = db_get_row("SELECT password FROM users WHERE id = ?", [$_SESSION['user']['id']]);
    if (!password_verify($current, $user['password'])) {
        $error = 'Current password is incorrect';
    } elseif ($new !== $confirm) {
        $error = 'New passwords do not match';
    } elseif (strlen($new) < 6) {
        $error = 'Password must be at least 6 characters';
    } else {
        $hash = password_hash($new, PASSWORD_DEFAULT);
        db_update("UPDATE users SET password = ? WHERE id = ?", [$hash, $_SESSION['user']['id']]);
        redirect('profile', 'Password changed successfully.');
    }
}

// =============================================================================
// ADD PRODUCTION (Manager only) – supervisor name fixed to "Habtamu Kifle"
// =============================================================================
if ($action === 'add_production' && isLoggedIn() && $_SESSION['user']['role'] === 'manager') {
    if (!verify_csrf($_POST['csrf_token'] ?? '')) {
        die('CSRF validation failed');
    }
    $prod_date  = $_POST['production_date'] ?? date('Y-m-d');
    $shift      = $_POST['shift'];
    $type       = $_POST['injera_type'];
    $produced   = (int)$_POST['quantity_produced'];
    $consumed   = (int)($_POST['quantity_consumed'] ?? 0);
    $wasted     = (int)($_POST['quantity_wasted'] ?? 0);
    $workers    = (int)($_POST['total_workers'] ?? 0);
    $quality    = $_POST['quality_rating'] ?? 'Good';
    $notes      = trim($_POST['notes'] ?? '');
    if (!$shift || !$type || $produced <= 0) {
        redirect('production', 'All required fields must be filled.', 'danger');
    }
    $supervisor_name = 'Habtamu Kifle';
    $production_id = db_insert("
        INSERT INTO daily_production 
        (production_date, shift, injera_type, quantity_produced, quantity_consumed, quantity_wasted, 
         total_workers, quality_rating, supervisor, notes)
        VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
    ", [$prod_date, $shift, $type, $produced, $consumed, $wasted, $workers, $quality, $supervisor_name, $notes]);
    if ($production_id) {
        $net = $produced - $consumed - $wasted;
        update_material_stock($production_id, $net, $type);
        redirect('production', 'Production recorded successfully.');
    } else {
        redirect('production', 'Failed to record production.', 'danger');
    }
}

// =============================================================================
// DELETE PRODUCTION (Manager only) – unchanged
// =============================================================================
if ($action === 'delete_production' && isLoggedIn() && $_SESSION['user']['role'] === 'manager') {
    if (!verify_csrf($_POST['csrf_token'] ?? '')) {
        die('CSRF validation failed');
    }
    $id = (int)$_POST['id'];
    db_update("DELETE FROM daily_production WHERE id = ?", [$id]);
    redirect('production', 'Record deleted.');
}

// =============================================================================
// UPDATE MATERIAL STOCK (Manager only) – unchanged
// =============================================================================
if ($action === 'update_stock' && isLoggedIn() && $_SESSION['user']['role'] === 'manager') {
    if (!verify_csrf($_POST['csrf_token'] ?? '')) {
        die('CSRF validation failed');
    }
    $id = (int)$_POST['material_id'];
    $action_type = $_POST['action_type'];
    $amount = (float)$_POST['amount'];
    $mat = db_get_row("SELECT * FROM raw_materials WHERE id = ?", [$id]);
    if (!$mat) {
        redirect('materials', 'Material not found.', 'danger');
    }
    $new_stock = $mat['current_stock'];
    if ($action_type == 'add') $new_stock += $amount;
    elseif ($action_type == 'use') $new_stock = max(0, $new_stock - $amount);
    elseif ($action_type == 'adjust') $new_stock = $amount;
    db_update("UPDATE raw_materials SET current_stock = ? WHERE id = ?", [$new_stock, $id]);
    redirect('materials', "{$mat['material_name']} stock updated to {$new_stock} {$mat['unit']}.");
}

// =============================================================================
// ADD EXPORT (Manager only) – unchanged
// =============================================================================
if ($action === 'add_export' && isLoggedIn() && $_SESSION['user']['role'] === 'manager') {
    if (!verify_csrf($_POST['csrf_token'] ?? '')) {
        die('CSRF validation failed');
    }
    $export_date = $_POST['export_date'];
    $country = $_POST['country'];
    $boxes = (int)$_POST['quantity_boxes'];
    $injera = $boxes * 48;
    $driver = trim($_POST['driver_name']);
    $vehicle = trim($_POST['vehicle_number']);
    $status = $_POST['status'];
    $notes = trim($_POST['notes']);
    db_insert("
        INSERT INTO export_log (export_date, country, quantity_boxes, quantity_injera, driver_name, vehicle_number, status, notes, created_by)
        VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
    ", [$export_date, $country, $boxes, $injera, $driver, $vehicle, $status, $notes, $_SESSION['user']['username']]);
    redirect('exports', 'Export logged successfully.');
}

// =============================================================================
// SEND REPORT TO SUPERVISOR (Manager)
// =============================================================================
if ($action === 'send_report' && isLoggedIn() && $_SESSION['user']['role'] === 'manager') {
    if (!verify_csrf($_POST['csrf_token'] ?? '')) {
        die('CSRF validation failed');
    }
    $start = $_POST['start'];
    $end = $_POST['end'];
    $message = trim($_POST['message'] ?? '');
    // Find supervisor user (assuming one supervisor)
    $supervisor = db_get_row("SELECT id FROM users WHERE role = 'supervisor' LIMIT 1");
    if (!$supervisor) {
        redirect('reports', 'No supervisor found.', 'danger');
    }
    db_insert(
        "INSERT INTO report_notifications (manager_id, recipient_id, start_date, end_date, message) VALUES (?, ?, ?, ?, ?)",
        [$_SESSION['user']['id'], $supervisor['id'], $start, $end, $message]
    );
    redirect('reports', 'Report sent to supervisor successfully.');
}

// =============================================================================
// MARK NOTIFICATION AS VIEWED (Supervisor)
// =============================================================================
if ($action === 'mark_viewed' && isLoggedIn() && $_SESSION['user']['role'] === 'supervisor') {
    if (!verify_csrf($_POST['csrf_token'] ?? '')) {
        die('CSRF validation failed');
    }
    $notif_id = (int)$_POST['notif_id'];
    db_update("UPDATE report_notifications SET status = 'viewed' WHERE id = ? AND recipient_id = ?", [$notif_id, $_SESSION['user']['id']]);
    redirect('supervisor_dashboard', 'Notification marked as viewed.');
}

// =============================================================================
// CSV EXPORT (unchanged)
// =============================================================================
if ($page === 'export_csv' && isLoggedIn()) {
    $start = $_GET['start'] ?? date('Y-m-01');
    $end   = $_GET['end'] ?? date('Y-m-d');
    $data = db_get_all("
        SELECT production_date, shift, injera_type, quantity_produced, quantity_consumed, quantity_wasted,
               (quantity_produced - quantity_consumed - quantity_wasted) as net,
               quality_rating
        FROM daily_production
        WHERE production_date BETWEEN ? AND ?
        ORDER BY production_date DESC
    ", [$start, $end]);
    header('Content-Type: text/csv');
    header('Content-Disposition: attachment; filename="production_report_' . $start . '_to_' . $end . '.csv"');
    $output = fopen('php://output', 'w');
    fprintf($output, chr(0xEF).chr(0xBB).chr(0xBF)); // UTF-8 BOM
    fputcsv($output, ['Date', 'Shift', 'Injera Type', 'Produced', 'Consumed', 'Wasted', 'Net', 'Quality']);
    foreach ($data as $row) {
        fputcsv($output, [
            $row['production_date'],
            $row['shift'],
            str_replace('_', ' ', $row['injera_type']),
            $row['quantity_produced'],
            $row['quantity_consumed'],
            $row['quantity_wasted'],
            $row['net'],
            $row['quality_rating']
        ]);
    }
    fclose($output);
    exit;
}

// =============================================================================
// HTML OUTPUT STARTS HERE
// =============================================================================
?><!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ZLN Injera – Production Management</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <!-- Font Awesome for eye icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        /* ========== GLOBAL STYLES (unchanged) ========== */
        :root {
            --primary: #3498db;
            --primary-dark: #2980b9;
            --secondary: #2ecc71;
            --secondary-dark: #27ae60;
            --warning: #f39c12;
            --danger: #e74c3c;
            --dark: #2c3e50;
            --light: #ecf0f1;
            --gray: #7f8c8d;
            --text: #333;
            --border: #dee2e6;
            --bg-light: #f8f9fa;
        }
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: var(--bg-light);
            color: var(--text);
            line-height: 1.6;
        }
        /* Login page specific */
        .login-page {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }
        .login-container {
            background: white;
            padding: 40px;
            border-radius: 15px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            width: 100%;
            max-width: 450px;
        }
        .company-logo { text-align: center; margin-bottom: 30px; }
        .company-logo h1 { color: var(--dark); margin-bottom: 5px; font-size: 28px; }
        .subtitle { color: var(--gray); font-size: 14px; }
        /* Password toggle */
        .password-wrapper {
            position: relative;
        }
        .password-wrapper input {
            padding-right: 40px;
        }
        .password-toggle {
            position: absolute;
            right: 10px;
            top: 50%;
            transform: translateY(-50%);
            cursor: pointer;
            color: var(--gray);
        }
        /* Dashboard layout (unchanged) */
        .dashboard {
            display: flex;
            min-height: 100vh;
        }
        .sidebar {
            width: 260px;
            background: var(--dark);
            color: white;
            padding-top: 20px;
            position: fixed;
            height: 100vh;
            overflow-y: auto;
            transition: transform 0.3s ease;
            z-index: 1000;
        }
        .logo-container {
            text-align: center;
            padding: 20px 15px;
            border-bottom: 1px solid rgba(255,255,255,0.1);
            margin-bottom: 20px;
        }
        .logo-container h2 { color: var(--secondary); font-size: 1.6rem; margin-bottom: 5px; }
        .company-info { font-size: 0.8rem; color: #95a5a6; }
        .nav-menu { padding: 0 10px; }
        .nav-item {
            display: flex;
            align-items: center;
            padding: 12px 15px;
            color: #ecf0f1;
            text-decoration: none;
            border-radius: 8px;
            margin-bottom: 5px;
            transition: 0.3s;
            font-weight: 500;
        }
        .nav-item:hover { background: rgba(255,255,255,0.1); color: white; transform: translateX(5px); }
        .nav-item.active { background: var(--primary); color: white; }
        .nav-icon { margin-right: 12px; font-size: 1.2rem; width: 24px; }
        .sidebar-footer {
            padding: 20px;
            margin-top: 30px;
            border-top: 1px solid rgba(255,255,255,0.1);
            font-size: 0.8rem;
            color: #95a5a6;
            text-align: center;
        }
        .main-content {
            margin-left: 260px;
            padding: 20px;
            width: calc(100% - 260px);
        }
        .mobile-menu-toggle {
            display: none;
            position: fixed;
            top: 20px;
            left: 20px;
            z-index: 1001;
            background: var(--primary);
            color: white;
            border: none;
            border-radius: 8px;
            padding: 10px 15px;
            cursor: pointer;
            box-shadow: 0 4px 10px rgba(0,0,0,0.2);
        }
        /* Header */
        .header {
            background: white;
            padding: 20px 25px;
            border-radius: 12px;
            box-shadow: 0 2px 15px rgba(0,0,0,0.08);
            margin-bottom: 25px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 15px;
        }
        .welcome-section h1 { color: var(--dark); font-size: 1.8rem; margin-bottom: 5px; }
        .welcome-section p { color: var(--gray); font-size: 0.95rem; }
        .user-info { display: flex; align-items: center; gap: 12px; }
        .user-avatar {
            width: 45px; height: 45px;
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            color: white; font-weight: bold; font-size: 1.2rem;
        }
        .user-details { text-align: right; }
        .user-details .name { font-weight: 600; color: var(--dark); }
        .user-details .role { font-size: 0.85rem; color: var(--gray); text-transform: capitalize; }
        /* Stats grid */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }
        .stat-card {
            background: white;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 3px 15px rgba(0,0,0,0.08);
            position: relative;
            overflow: hidden;
        }
        .stat-card::before {
            content: '';
            position: absolute;
            top: 0; left: 0; right: 0;
            height: 4px;
            background: var(--primary);
        }
        .stat-icon { font-size: 2.5rem; margin-bottom: 15px; opacity: 0.8; }
        .stat-number { font-size: 2.2rem; font-weight: 700; margin-bottom: 5px; line-height: 1; }
        .stat-title { color: var(--gray); font-size: 0.9rem; font-weight: 500; }
        .stat-trend {
            font-size: 0.85rem; padding: 4px 10px; border-radius: 20px;
            background: #e8f6f3; color: #27ae60; display: inline-block; margin-top: 8px;
        }
        .stat-trend.negative { background: #ffeaa7; color: #d35400; }
        /* Cards */
        .card {
            background: white;
            border-radius: 12px;
            box-shadow: 0 2px 15px rgba(0,0,0,0.08);
            margin-bottom: 20px;
        }
        .card-header {
            padding: 20px 25px;
            background: white;
            border-bottom: 2px solid var(--bg-light);
            font-weight: 600;
            color: var(--dark);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .card-body { padding: 25px; }
        /* Forms */
        .form-group { margin-bottom: 1rem; }
        .form-group label {
            display: block; margin-bottom: 8px; color: var(--dark);
            font-weight: 500; font-size: 0.9rem;
        }
        .form-control {
            width: 100%; padding: 10px 15px;
            border: 2px solid #e0e0e0; border-radius: 8px;
            font-size: 0.95rem; transition: 0.3s;
        }
        .form-control:focus {
            outline: none; border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(52,152,219,0.1);
        }
        .form-row {
            display: flex; flex-wrap: wrap;
            margin-right: -10px; margin-left: -10px;
        }
        .form-row > .form-group {
            padding-right: 10px; padding-left: 10px;
            flex: 1 1 200px;
        }
        .btn {
            display: inline-block; padding: 10px 25px;
            background: var(--primary); color: white;
            border: none; border-radius: 8px;
            cursor: pointer; text-decoration: none;
            font-weight: 600; transition: 0.3s;
            border: 2px solid transparent;
        }
        .btn:hover { background: var(--primary-dark); transform: translateY(-2px); box-shadow: 0 5px 15px rgba(0,0,0,0.1); }
        .btn-success { background: var(--secondary); }
        .btn-success:hover { background: var(--secondary-dark); }
        .btn-warning { background: var(--warning); color: white; }
        .btn-danger { background: var(--danger); }
        .btn-block { display: block; width: 100%; }
        .btn-sm { padding: 5px 15px; font-size: 0.85rem; }
        /* Tables */
        .table-responsive { overflow-x: auto; }
        .table {
            width: 100%; border-collapse: collapse;
        }
        .table thead th {
            padding: 12px 15px;
            background: var(--bg-light);
            color: var(--dark);
            font-weight: 600;
            border-bottom: 2px solid var(--border);
            text-align: left;
        }
        .table tbody td {
            padding: 12px 15px;
            border-bottom: 1px solid var(--border);
            vertical-align: middle;
        }
        .table tbody tr:hover { background: var(--bg-light); }
        .table tfoot td {
            padding: 12px 15px;
            background: var(--bg-light);
            font-weight: 600;
            border-top: 2px solid var(--border);
        }
        /* Badges */
        .badge {
            display: inline-block; padding: 4px 12px;
            border-radius: 20px; font-size: 0.75rem;
            font-weight: 600; text-align: center;
        }
        .badge-success { background: #d4edda; color: #155724; }
        .badge-warning { background: #fff3cd; color: #856404; }
        .badge-danger { background: #f8d7da; color: #721c24; }
        .badge-info { background: #d1ecf1; color: #0c5460; }
        .badge-dark { background: var(--dark); color: white; }
        .badge-primary { background: #cce5ff; color: #004085; }
        /* Alerts */
        .alert {
            padding: 15px 20px; border-radius: 8px; margin-bottom: 20px;
        }
        .alert-success { background: #d4edda; color: #155724; border: 1px solid #c3e6cb; }
        .alert-danger { background: #f8d7da; color: #721c24; border: 1px solid #f5c6cb; }
        .alert-warning { background: #fff3cd; color: #856404; border: 1px solid #ffeeba; }
        .alert-info { background: #d1ecf1; color: #0c5460; border: 1px solid #bee5eb; }
        /* Quick actions */
        .quick-actions {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
            gap: 15px; margin-bottom: 30px;
        }
        .action-card {
            background: white; padding: 20px; border-radius: 10px;
            box-shadow: 0 3px 10px rgba(0,0,0,0.08);
            text-align: center; text-decoration: none; color: var(--dark);
            transition: 0.3s; border: 2px solid transparent;
        }
        .action-card:hover {
            transform: translateY(-3px); box-shadow: 0 8px 20px rgba(0,0,0,0.12);
            border-color: var(--primary); color: var(--primary);
        }
        .action-icon { font-size: 2.2rem; margin-bottom: 12px; display: block; }
        .action-title { font-weight: 600; font-size: 0.95rem; }
        /* Empty state */
        .empty-state { text-align: center; padding: 50px 20px; color: var(--gray); }
        .empty-state .icon { font-size: 4rem; margin-bottom: 20px; opacity: 0.5; }
        /* Progress bar */
        .progress-bar {
            height: 8px; background: #ecf0f1; border-radius: 4px; overflow: hidden; margin-top: 5px;
        }
        .progress-fill {
            height: 100%; background: var(--secondary); border-radius: 4px; transition: width 0.3s;
        }
        /* Chart container */
        .chart-container {
            height: 300px; margin-top: 20px;
        }
        /* Row/col */
        .row { display: flex; gap: 20px; flex-wrap: wrap; }
        .col-md-6 { flex: 1; min-width: 300px; }
        .col-md-4 { flex: 1; min-width: 250px; }
        /* Help page */
        .help-section { background: var(--bg-light); padding: 20px; border-radius: 8px; margin-bottom: 20px; }
        .help-section h3 { color: var(--dark); margin-bottom: 10px; }
        .help-section p { margin-bottom: 10px; }
        .help-section code { background: #eee; padding: 2px 6px; border-radius: 4px; }
        /* Pagination */
        .pagination { display: flex; gap: 5px; justify-content: center; margin-top: 20px; }
        .pagination .btn { padding: 5px 10px; }
        /* Responsive */
        @media (max-width: 768px) {
            .sidebar { transform: translateX(-100%); }
            .sidebar.active { transform: translateX(0); }
            .main-content { margin-left: 0; width: 100%; }
            .mobile-menu-toggle { display: block; }
        }
    </style>
</head>
<body>
<?php
// =============================================================================
// PAGE RENDERING
// =============================================================================
if ($page === 'login' || !isLoggedIn()) {
    // -------------------------------------------------------------------------
    // LOGIN PAGE – WITH EYE TOGGLE AND NO DEMO TEXT
    // -------------------------------------------------------------------------
    ?>
    <div class="login-page">
        <div class="login-container">
            <div class="company-logo">
                <h1>ZLN Injera Factory</h1>
                <div class="subtitle">Addis Ababa – Yeka Kifle Ketema</div>
                <div class="subtitle">Export Quality Teff Injera</div>
            </div>
            <?php if (isset($error)): ?>
                <div class="alert alert-danger"><?php echo htmlspecialchars($error); ?></div>
            <?php endif; ?>
            <?php display_flash(); ?>
            <form method="POST">
                <div class="form-group">
                    <label for="username">Username</label>
                    <input type="text" id="username" name="username" class="form-control" required autofocus>
                </div>
                <div class="form-group">
                    <label for="password">Password</label>
                    <div class="password-wrapper">
                        <input type="password" id="password" name="password" class="form-control" required>
                        <i class="fas fa-eye password-toggle" onclick="togglePassword('password', this)"></i>
                    </div>
                </div>
                <button type="submit" name="login" class="btn btn-block">Login</button>
            </form>
        </div>
    </div>
    <script>
        function togglePassword(fieldId, icon) {
            const field = document.getElementById(fieldId);
            if (field.type === 'password') {
                field.type = 'text';
                icon.classList.remove('fa-eye');
                icon.classList.add('fa-eye-slash');
            } else {
                field.type = 'password';
                icon.classList.remove('fa-eye-slash');
                icon.classList.add('fa-eye');
            }
        }
    </script>
    <?php
} else {
    // =========================================================================
    // AUTHENTICATED USER AREA
    // =========================================================================
    $user = $_SESSION['user'];
    $role = $user['role'];
    $current_page = $page;
    $csrf_token = csrf_token();
    ?>
    <button class="mobile-menu-toggle" id="menuToggle">☰ Menu</button>
    <div class="dashboard">
        <div class="sidebar" id="sidebar">
            <div class="logo-container">
                <h2>🍽️ ZLN Injera</h2>
                <div class="company-info">Addis Ababa, Yeka<br>Export Quality Teff</div>
            </div>
            <div class="nav-menu">
                <?php if ($role === 'manager'): ?>
                    <a href="?page=manager_dashboard" class="nav-item <?php echo $current_page == 'manager_dashboard' ? 'active' : ''; ?>">
                        <span class="nav-icon">📊</span> Dashboard
                    </a>
                    <a href="?page=production" class="nav-item <?php echo $current_page == 'production' ? 'active' : ''; ?>">
                        <span class="nav-icon">🍽️</span> Daily Production
                    </a>
                    <a href="?page=materials" class="nav-item <?php echo $current_page == 'materials' ? 'active' : ''; ?>">
                        <span class="nav-icon">📦</span> Raw Materials
                    </a>
                    <a href="?page=consumption" class="nav-item <?php echo $current_page == 'consumption' ? 'active' : ''; ?>">
                        <span class="nav-icon">📉</span> Consumption Log
                    </a>
                    <a href="?page=exports" class="nav-item <?php echo $current_page == 'exports' ? 'active' : ''; ?>">
                        <span class="nav-icon">🚚</span> Export Log
                    </a>
                    <a href="?page=reports" class="nav-item <?php echo $current_page == 'reports' ? 'active' : ''; ?>">
                        <span class="nav-icon">📈</span> Reports
                    </a>
                    <a href="?page=system" class="nav-item <?php echo $current_page == 'system' ? 'active' : ''; ?>">
                        <span class="nav-icon">⚙️</span> System Info
                    </a>
                    <a href="?page=help" class="nav-item <?php echo $current_page == 'help' ? 'active' : ''; ?>">
                        <span class="nav-icon">❓</span> Help
                    </a>
                <?php else: // supervisor ?>
                    <a href="?page=supervisor_dashboard" class="nav-item <?php echo $current_page == 'supervisor_dashboard' ? 'active' : ''; ?>">
                        <span class="nav-icon">📊</span> Dashboard
                    </a>
                    <a href="?page=supervisor_reports" class="nav-item <?php echo $current_page == 'supervisor_reports' ? 'active' : ''; ?>">
                        <span class="nav-icon">📈</span> Production Reports
                    </a>
                    <a href="?page=help" class="nav-item <?php echo $current_page == 'help' ? 'active' : ''; ?>">
                        <span class="nav-icon">❓</span> Help
                    </a>
                <?php endif; ?>
                <a href="?page=profile" class="nav-item <?php echo $current_page == 'profile' ? 'active' : ''; ?>">
                    <span class="nav-icon">👤</span> Profile
                </a>
                <a href="?page=logout" class="nav-item">
                    <span class="nav-icon">🚪</span> Logout
                </a>
            </div>
            <div class="sidebar-footer">
                <div>Today: <?php echo date('Y-m-d'); ?></div>
                <div><?php echo htmlspecialchars($user['full_name']); ?></div>
            </div>
        </div>
        <div class="main-content">
            <?php display_flash(); ?>

            <?php
            // -----------------------------------------------------------------
            // MANAGER DASHBOARD (unchanged)
            // -----------------------------------------------------------------
            if ($page === 'manager_dashboard' && $role === 'manager'):
                $today = date('Y-m-d');
                $today_summary = db_get_row("
                    SELECT SUM(quantity_produced) as produced, SUM(quantity_consumed) as consumed,
                           SUM(quantity_wasted) as wasted, COUNT(DISTINCT shift) as shifts
                    FROM daily_production WHERE production_date = ?
                ", [$today]);
                $produced = $today_summary['produced'] ?? 0;
                $consumed = $today_summary['consumed'] ?? 0;
                $wasted   = $today_summary['wasted'] ?? 0;
                $net      = $produced - $consumed - $wasted;
                $boxes    = floor($net / 48);
                $target   = 150;
                $progress = min(100, round(($boxes / $target) * 100));
                $low_stock = db_get_row("SELECT COUNT(*) as cnt FROM raw_materials WHERE current_stock <= reorder_level")['cnt'] ?? 0;
                $recent = db_get_all("SELECT production_date, shift, injera_type, quantity_produced, quality_rating FROM daily_production ORDER BY production_date DESC, id DESC LIMIT 5");
                $weekly = get_weekly_production(4);
                $chart_labels = [];
                $chart_produced = [];
                $chart_consumed = [];
                $chart_wasted = [];
                foreach ($weekly as $w) {
                    $chart_labels[] = date('M d', strtotime($w['week_start'])) . ' - ' . date('M d', strtotime($w['week_end']));
                    $chart_produced[] = $w['total_produced'];
                    $chart_consumed[] = $w['total_consumed'];
                    $chart_wasted[] = $w['total_wasted'];
                }
                ?>
                <div class="header">
                    <div class="welcome-section"><h1>Manager Dashboard</h1><p>Welcome, <?php echo htmlspecialchars($user['full_name']); ?></p></div>
                    <div class="user-info">
                        <div class="user-avatar"><?php echo strtoupper(substr($user['full_name'],0,1)); ?></div>
                        <div class="user-details"><div class="name"><?php echo htmlspecialchars($user['full_name']); ?></div><div class="role">Manager</div></div>
                    </div>
                </div>

                <div class="stats-grid">
                    <div class="stat-card"><div class="stat-icon">🍞</div><div class="stat-number"><?php echo number_format($produced); ?></div><div class="stat-title">Produced Today</div></div>
                    <div class="stat-card"><div class="stat-icon">🍴</div><div class="stat-number"><?php echo number_format($consumed); ?></div><div class="stat-title">Consumed</div></div>
                    <div class="stat-card"><div class="stat-icon">🗑️</div><div class="stat-number"><?php echo number_format($wasted); ?></div><div class="stat-title">Wasted</div></div>
                    <div class="stat-card"><div class="stat-icon">📦</div><div class="stat-number"><?php echo $boxes; ?> / <?php echo $target; ?></div><div class="stat-title">Export Boxes</div>
                        <div class="progress-bar"><div class="progress-fill" style="width: <?php echo $progress; ?>%;"></div></div>
                    </div>
                    <div class="stat-card"><div class="stat-icon">⚠️</div><div class="stat-number"><?php echo $low_stock; ?></div><div class="stat-title">Low Stock</div></div>
                    <div class="stat-card"><div class="stat-icon">🕑</div><div class="stat-number"><?php echo $today_summary['shifts'] ?? 0; ?></div><div class="stat-title">Shifts</div></div>
                </div>

                <div class="quick-actions">
                    <a href="?page=production" class="action-card"><span class="action-icon">➕</span><span class="action-title">Record Production</span></a>
                    <a href="?page=materials" class="action-card"><span class="action-icon">📦</span><span class="action-title">Update Stock</span></a>
                    <a href="?page=exports" class="action-card"><span class="action-icon">🚚</span><span class="action-title">Log Export</span></a>
                    <a href="?page=reports" class="action-card"><span class="action-icon">📊</span><span class="action-title">Reports</span></a>
                </div>

                <?php if (!empty($weekly)): ?>
                <div class="card">
                    <div class="card-header"><h3>Weekly Production Trend</h3></div>
                    <div class="card-body">
                        <div class="chart-container">
                            <canvas id="weeklyChart"></canvas>
                        </div>
                    </div>
                </div>
                <script>
                    const ctx = document.getElementById('weeklyChart').getContext('2d');
                    new Chart(ctx, {
                        type: 'bar',
                        data: {
                            labels: <?php echo json_encode($chart_labels); ?>,
                            datasets: [
                                { label: 'Produced', data: <?php echo json_encode($chart_produced); ?>, backgroundColor: '#2ecc71' },
                                { label: 'Consumed', data: <?php echo json_encode($chart_consumed); ?>, backgroundColor: '#f39c12' },
                                { label: 'Wasted', data: <?php echo json_encode($chart_wasted); ?>, backgroundColor: '#e74c3c' }
                            ]
                        },
                        options: { responsive: true, maintainAspectRatio: false }
                    });
                </script>
                <?php endif; ?>

                <div class="card">
                    <div class="card-header"><h3>Recent Production</h3><a href="?page=production" class="btn btn-sm btn-primary">View All</a></div>
                    <div class="card-body">
                        <?php if (count($recent)>0): ?>
                        <div class="table-responsive">
                            <table class="table">
                                <thead><tr><th>Date</th><th>Shift</th><th>Type</th><th>Produced</th><th>Quality</th></tr></thead>
                                <tbody><?php foreach($recent as $r): ?>
                                    <tr><td><?php echo $r['production_date']; ?></td>
                                        <td><span class="badge badge-<?php echo $r['shift']=='Day'?'info':'dark'; ?>"><?php echo $r['shift']; ?></span></td>
                                        <td><?php echo str_replace('_',' ',$r['injera_type']); ?></td>
                                        <td><?php echo number_format($r['quantity_produced']); ?></td>
                                        <td><span class="badge badge-<?php echo $r['quality_rating']=='Excellent'?'success':($r['quality_rating']=='Good'?'primary':'warning'); ?>"><?php echo $r['quality_rating']; ?></span></td>
                                    </tr>
                                <?php endforeach; ?></tbody>
                            </table>
                        </div>
                        <?php else: ?><p class="text-muted">No production records yet.</p><?php endif; ?>
                    </div>
                </div>
            <?php
            // -----------------------------------------------------------------
            // PRODUCTION PAGE (Manager only) – unchanged
            // -----------------------------------------------------------------
            elseif ($page === 'production' && $role === 'manager'):
                $selected_date = $_GET['date'] ?? date('Y-m-d');
                $page_num = isset($_GET['p']) ? (int)$_GET['p'] : 1;
                $base_sql = "SELECT * FROM daily_production WHERE production_date = ? ORDER BY shift";
                list($records, $total_pages, $current_page_num) = paginate($base_sql, [$selected_date], 10, $page_num);
                $summary = db_get_row("
                    SELECT SUM(quantity_produced) as produced, SUM(quantity_consumed) as consumed,
                           SUM(quantity_wasted) as wasted, COUNT(*) as entries,
                           AVG(CASE quality_rating WHEN 'Excellent' THEN 100 WHEN 'Good' THEN 80 WHEN 'Average' THEN 60 WHEN 'Poor' THEN 40 END) as avg_quality
                    FROM daily_production WHERE production_date = ?
                ", [$selected_date]);
                $net_today = ($summary['produced']??0) - ($summary['consumed']??0) - ($summary['wasted']??0);
                $boxes_today = floor($net_today / 48);
                ?>
                <div class="header"><h1>🍽️ Daily Production</h1><a href="?page=manager_dashboard" class="btn btn-sm btn-secondary">← Back</a></div>

                <div class="card mb-4">
                    <div class="card-body">
                        <form method="GET" class="form-inline">
                            <input type="hidden" name="page" value="production">
                            <label for="date" class="mr-2">Select Date:</label>
                            <input type="date" name="date" id="date" value="<?php echo $selected_date; ?>" class="form-control mr-2">
                            <button type="submit" class="btn btn-primary">View</button>
                            <a href="?page=production&date=<?php echo date('Y-m-d'); ?>" class="btn btn-secondary ml-2">Today</a>
                        </form>
                    </div>
                </div>

                <div class="card mb-4">
                    <div class="card-header"><h3>➕ New Production Entry</h3></div>
                    <div class="card-body">
                        <form method="POST">
                            <input type="hidden" name="action" value="add_production">
                            <input type="hidden" name="csrf_token" value="<?php echo $csrf_token; ?>">
                            <input type="hidden" name="production_date" value="<?php echo $selected_date; ?>">
                            <div class="form-row">
                                <div class="form-group">
                                    <label>Shift *</label>
                                    <select name="shift" class="form-control" required>
                                        <option value="">-- Select --</option>
                                        <option value="Day">Day (6:00–18:00)</option>
                                        <option value="Night">Night (18:00–6:00)</option>
                                    </select>
                                </div>
                                <div class="form-group">
                                    <label>Injera Type *</label>
                                    <select name="injera_type" class="form-control" required>
                                        <option value="">-- Select --</option>
                                        <option value="White_Teff">White Teff</option>
                                        <option value="Red_Teff">Red Teff</option>
                                        <option value="Mixed">Mixed</option>
                                    </select>
                                </div>
                                <div class="form-group">
                                    <label>Produced *</label>
                                    <input type="number" name="quantity_produced" class="form-control" min="0" required>
                                </div>
                                <div class="form-group">
                                    <label>Consumed</label>
                                    <input type="number" name="quantity_consumed" class="form-control" min="0" value="0">
                                </div>
                                <div class="form-group">
                                    <label>Wasted</label>
                                    <input type="number" name="quantity_wasted" class="form-control" min="0" value="0">
                                </div>
                            </div>
                            <div class="form-row">
                                <div class="form-group">
                                    <label>Workers</label>
                                    <input type="number" name="total_workers" class="form-control" min="0" value="0">
                                </div>
                                <div class="form-group">
                                    <label>Quality</label>
                                    <select name="quality_rating" class="form-control">
                                        <option value="Excellent">Excellent</option>
                                        <option value="Good" selected>Good</option>
                                        <option value="Average">Average</option>
                                        <option value="Poor">Poor</option>
                                    </select>
                                </div>
                                <div class="form-group">
                                    <label>Notes</label>
                                    <input type="text" name="notes" class="form-control" placeholder="Optional">
                                </div>
                            </div>
                            <button type="submit" class="btn btn-success">✅ Add Record</button>
                        </form>
                    </div>
                </div>

                <div class="stats-grid">
                    <div class="stat-card"><div class="stat-number"><?php echo number_format($summary['produced']??0); ?></div><div class="stat-title">Produced</div></div>
                    <div class="stat-card"><div class="stat-number"><?php echo number_format($summary['consumed']??0); ?></div><div class="stat-title">Consumed</div></div>
                    <div class="stat-card"><div class="stat-number" style="color:#e74c3c;"><?php echo number_format($summary['wasted']??0); ?></div><div class="stat-title">Wasted</div></div>
                    <div class="stat-card"><div class="stat-number"><?php echo $boxes_today; ?></div><div class="stat-title">Export Boxes</div></div>
                    <div class="stat-card"><div class="stat-number"><?php echo round($summary['avg_quality']??0); ?>%</div><div class="stat-title">Avg Quality</div></div>
                    <div class="stat-card"><div class="stat-number"><?php echo $summary['entries']??0; ?></div><div class="stat-title">Records</div></div>
                </div>

                <div class="card">
                    <div class="card-header"><h3>Records for <?php echo $selected_date; ?></h3></div>
                    <div class="card-body">
                        <?php if (count($records)>0): ?>
                        <div class="table-responsive">
                            <table class="table">
                                <thead><tr><th>Shift</th><th>Type</th><th>Produced</th><th>Consumed</th><th>Wasted</th><th>Net</th><th>Workers</th><th>Quality</th><th>Supervisor</th><th>Action</th></tr></thead>
                                <tbody><?php foreach($records as $r): $net = $r['quantity_produced']-$r['quantity_consumed']-$r['quantity_wasted']; ?>
                                    <tr>
                                        <td><span class="badge badge-<?php echo $r['shift']=='Day'?'info':'dark'; ?>"><?php echo $r['shift']; ?></span></td>
                                        <td><?php echo str_replace('_',' ',$r['injera_type']); ?></td>
                                        <td><?php echo number_format($r['quantity_produced']); ?></td>
                                        <td><?php echo $r['quantity_consumed']; ?></td>
                                        <td><?php echo $r['quantity_wasted']; ?></td>
                                        <td><span class="badge badge-<?php echo $net>=0?'success':'danger'; ?>"><?php echo $net; ?></span></td>
                                        <td><?php echo $r['total_workers']; ?></td>
                                        <td><span class="badge badge-<?php echo $r['quality_rating']=='Excellent'?'success':($r['quality_rating']=='Good'?'primary':'warning'); ?>"><?php echo $r['quality_rating']; ?></span></td>
                                        <td><?php echo htmlspecialchars($r['supervisor']??'N/A'); ?></td>
                                        <td>
                                            <form method="POST" style="display:inline;" onsubmit="return confirm('Delete this record?');">
                                                <input type="hidden" name="action" value="delete_production">
                                                <input type="hidden" name="csrf_token" value="<?php echo $csrf_token; ?>">
                                                <input type="hidden" name="id" value="<?php echo $r['id']; ?>">
                                                <button type="submit" class="btn btn-sm btn-danger">🗑️</button>
                                            </form>
                                        </td>
                                    </tr>
                                <?php endforeach; ?></tbody>
                            </table>
                        </div>
                        <?php if ($total_pages > 1): ?>
                        <div class="pagination">
                            <?php for ($i=1; $i<=$total_pages; $i++): ?>
                                <a href="?page=production&date=<?php echo $selected_date; ?>&p=<?php echo $i; ?>" class="btn btn-sm <?php echo $i==$current_page_num ? 'btn-primary' : 'btn-outline-primary'; ?>"><?php echo $i; ?></a>
                            <?php endfor; ?>
                        </div>
                        <?php endif; ?>
                        <?php else: ?><p class="text-muted">No records for this date.</p><?php endif; ?>
                    </div>
                </div>
            <?php
            // -----------------------------------------------------------------
            // MATERIALS PAGE (Manager only) – unchanged
            // -----------------------------------------------------------------
            elseif ($page === 'materials' && $role === 'manager'):
                $materials = db_get_all("SELECT *, (current_stock * unit_price) as inventory_value FROM raw_materials ORDER BY material_name");
                $total_value = array_sum(array_column($materials, 'inventory_value'));
                ?>
                <div class="header"><h1>📦 Raw Materials Inventory</h1><a href="?page=manager_dashboard" class="btn btn-sm btn-secondary">← Back</a></div>

                <div class="card mb-4">
                    <div class="card-header"><h3>🔄 Update Stock</h3></div>
                    <div class="card-body">
                        <form method="POST" class="form-row align-items-end">
                            <input type="hidden" name="action" value="update_stock">
                            <input type="hidden" name="csrf_token" value="<?php echo $csrf_token; ?>">
                            <div class="form-group col-md-3">
                                <label>Material</label>
                                <select name="material_id" class="form-control" required>
                                    <option value="">Select</option>
                                    <?php foreach($materials as $m): ?>
                                    <option value="<?php echo $m['id']; ?>"><?php echo $m['material_name']; ?> (<?php echo $m['current_stock']; ?> <?php echo $m['unit']; ?>)</option>
                                    <?php endforeach; ?>
                                </select>
                            </div>
                            <div class="form-group col-md-2">
                                <label>Action</label>
                                <select name="action_type" class="form-control">
                                    <option value="add">➕ Add</option>
                                    <option value="use">➖ Use</option>
                                    <option value="adjust">⚖️ Adjust</option>
                                </select>
                            </div>
                            <div class="form-group col-md-2">
                                <label>Amount</label>
                                <input type="number" name="amount" step="0.01" class="form-control" required>
                            </div>
                            <div class="form-group col-md-2">
                                <button type="submit" class="btn btn-success btn-block">✅ Update</button>
                            </div>
                        </form>
                    </div>
                </div>

                <div class="card">
                    <div class="card-header"><h3>Current Inventory</h3><span>Total Value: ETB <?php echo number_format($total_value,2); ?></span></div>
                    <div class="card-body">
                        <div class="table-responsive">
                            <table class="table">
                                <thead><tr><th>Material</th><th>Type</th><th>Stock</th><th>Unit</th><th>Reorder Level</th><th>Status</th><th>Value</th></tr></thead>
                                <tbody><?php foreach($materials as $m): 
                                    $status = $m['current_stock']<=0?'Out_of_Stock':($m['current_stock']<=$m['reorder_level']?'Low_Stock':'Available');
                                    $badge = $status=='Available'?'success':($status=='Low_Stock'?'warning':'danger');
                                    $status_text = str_replace('_',' ',$status);
                                ?>
                                <tr>
                                    <td><strong><?php echo $m['material_name']; ?></strong></td>
                                    <td><?php echo str_replace('_',' ',$m['material_type']); ?></td>
                                    <td><?php echo number_format($m['current_stock'],2); ?> <?php echo $m['unit']; ?></td>
                                    <td><?php echo $m['unit']; ?></td>
                                    <td><?php echo $m['reorder_level']; ?> <?php echo $m['unit']; ?></td>
                                    <td><span class="badge badge-<?php echo $badge; ?>"><?php echo $status_text; ?></span></td>
                                    <td>ETB <?php echo number_format($m['inventory_value'],2); ?></td>
                                </tr><?php endforeach; ?></tbody>
                            </table>
                        </div>
                    </div>
                </div>
            <?php
            // -----------------------------------------------------------------
            // CONSUMPTION LOG (Manager only) – unchanged
            // -----------------------------------------------------------------
            elseif ($page === 'consumption' && $role === 'manager'):
                $page_num = isset($_GET['p']) ? (int)$_GET['p'] : 1;
                $base_sql = "SELECT c.*, p.production_date, p.shift, p.injera_type, r.material_name
                            FROM material_consumption_log c
                            JOIN daily_production p ON c.production_id = p.id
                            JOIN raw_materials r ON c.material_id = r.id
                            ORDER BY c.logged_at DESC";
                list($logs, $total_pages, $current_page_num) = paginate($base_sql, [], 20, $page_num);
                ?>
                <div class="header"><h1>📉 Material Consumption Log</h1><a href="?page=manager_dashboard" class="btn btn-sm btn-secondary">← Back</a></div>
                <div class="card">
                    <div class="card-header"><h3>Recent Consumption</h3></div>
                    <div class="card-body">
                        <?php if (count($logs)>0): ?>
                        <div class="table-responsive">
                            <table class="table">
                                <thead><tr><th>Date</th><th>Shift</th><th>Injera Type</th><th>Material</th><th>Quantity Used</th><th>Unit</th><th>Time</th></tr></thead>
                                <tbody><?php foreach($logs as $l): ?>
                                    <tr>
                                        <td><?php echo $l['production_date']; ?></td>
                                        <td><?php echo $l['shift']; ?></td>
                                        <td><?php echo str_replace('_',' ',$l['injera_type']); ?></td>
                                        <td><?php echo $l['material_name']; ?></td>
                                        <td><?php echo number_format($l['quantity_used'],2); ?></td>
                                        <td><?php echo $l['unit']; ?></td>
                                        <td><?php echo date('H:i', strtotime($l['logged_at'])); ?></td>
                                    </tr>
                                <?php endforeach; ?></tbody>
                            </table>
                        </div>
                        <?php if ($total_pages > 1): ?>
                        <div class="pagination">
                            <?php for ($i=1; $i<=$total_pages; $i++): ?>
                                <a href="?page=consumption&p=<?php echo $i; ?>" class="btn btn-sm <?php echo $i==$current_page_num ? 'btn-primary' : 'btn-outline-primary'; ?>"><?php echo $i; ?></a>
                            <?php endfor; ?>
                        </div>
                        <?php endif; ?>
                        <?php else: ?><p class="text-muted">No consumption data yet.</p><?php endif; ?>
                    </div>
                </div>
            <?php
            // -----------------------------------------------------------------
            // EXPORT LOG (Manager only) – unchanged
            // -----------------------------------------------------------------
            elseif ($page === 'exports' && $role === 'manager'):
                $page_num = isset($_GET['p']) ? (int)$_GET['p'] : 1;
                $base_sql = "SELECT * FROM export_log ORDER BY export_date DESC";
                list($exports, $total_pages, $current_page_num) = paginate($base_sql, [], 10, $page_num);
                ?>
                <div class="header"><h1>🚚 Export Shipments</h1><a href="?page=manager_dashboard" class="btn btn-sm btn-secondary">← Back</a></div>

                <div class="card mb-4">
                    <div class="card-header"><h3>➕ Log New Export</h3></div>
                    <div class="card-body">
                        <form method="POST" class="form-row">
                            <input type="hidden" name="action" value="add_export">
                            <input type="hidden" name="csrf_token" value="<?php echo $csrf_token; ?>">
                            <div class="form-group col-md-2">
                                <label>Date</label>
                                <input type="date" name="export_date" class="form-control" value="<?php echo date('Y-m-d'); ?>" required>
                            </div>
                            <div class="form-group col-md-2">
                                <label>Country</label>
                                <select name="country" class="form-control">
                                    <option value="USA">USA</option>
                                    <option value="Denmark">Denmark</option>
                                    <option value="Finland">Finland</option>
                                    <option value="Sweden">Sweden</option>
                                    <option value="Other">Other</option>
                                </select>
                            </div>
                            <div class="form-group col-md-2">
                                <label>Boxes</label>
                                <input type="number" name="quantity_boxes" class="form-control" min="1" required>
                            </div>
                            <div class="form-group col-md-2">
                                <label>Driver</label>
                                <input type="text" name="driver_name" class="form-control">
                            </div>
                            <div class="form-group col-md-2">
                                <label>Vehicle</label>
                                <input type="text" name="vehicle_number" class="form-control">
                            </div>
                            <div class="form-group col-md-2">
                                <label>Status</label>
                                <select name="status" class="form-control">
                                    <option value="Shipped">Shipped</option>
                                    <option value="In_Transit">In Transit</option>
                                    <option value="Delivered">Delivered</option>
                                </select>
                            </div>
                            <div class="form-group col-md-12">
                                <label>Notes</label>
                                <input type="text" name="notes" class="form-control">
                            </div>
                            <div class="form-group col-md-12">
                                <button type="submit" class="btn btn-success">✅ Log Export</button>
                            </div>
                        </form>
                    </div>
                </div>

                <div class="card">
                    <div class="card-header"><h3>Export History</h3></div>
                    <div class="card-body">
                        <?php if (count($exports)>0): ?>
                        <div class="table-responsive">
                            <table class="table">
                                <thead><tr><th>Date</th><th>Country</th><th>Boxes</th><th>Injera</th><th>Driver</th><th>Vehicle</th><th>Status</th><th>Notes</th></tr></thead>
                                <tbody><?php foreach($exports as $e): ?>
                                    <tr>
                                        <td><?php echo $e['export_date']; ?></td>
                                        <td><?php echo $e['country']; ?></td>
                                        <td><?php echo $e['quantity_boxes']; ?></td>
                                        <td><?php echo $e['quantity_injera']; ?></td>
                                        <td><?php echo htmlspecialchars($e['driver_name']??''); ?></td>
                                        <td><?php echo htmlspecialchars($e['vehicle_number']??''); ?></td>
                                        <td><span class="badge badge-<?php echo $e['status']=='Delivered'?'success':($e['status']=='In_Transit'?'warning':'info'); ?>"><?php echo $e['status']; ?></span></td>
                                        <td><?php echo htmlspecialchars($e['notes']??''); ?></td>
                                    </tr>
                                <?php endforeach; ?></tbody>
                            </table>
                        </div>
                        <?php if ($total_pages > 1): ?>
                        <div class="pagination">
                            <?php for ($i=1; $i<=$total_pages; $i++): ?>
                                <a href="?page=exports&p=<?php echo $i; ?>" class="btn btn-sm <?php echo $i==$current_page_num ? 'btn-primary' : 'btn-outline-primary'; ?>"><?php echo $i; ?></a>
                            <?php endfor; ?>
                        </div>
                        <?php endif; ?>
                        <?php else: ?><p class="text-muted">No exports logged yet.</p><?php endif; ?>
                    </div>
                </div>
            <?php
            // -----------------------------------------------------------------
            // REPORTS PAGE (Manager) – WITH "SEND TO SUPERVISOR" BUTTON
            // -----------------------------------------------------------------
            elseif ($page === 'reports' && $role === 'manager'):
                // Handle report generation via POST to show success message
                if ($_SERVER['REQUEST_METHOD'] === 'POST' && isset($_POST['generate_report'])) {
                    $start = $_POST['start'];
                    $end = $_POST['end'];
                    $_SESSION['flash'] = ['type' => 'success', 'text' => 'Report generated successfully for the selected period.'];
                    header('Location: ' . BASE_URL . 'app.php?page=reports&start=' . urlencode($start) . '&end=' . urlencode($end));
                    exit;
                }
                $start = $_GET['start'] ?? date('Y-m-01');
                $end   = $_GET['end'] ?? date('Y-m-d');
                $data = db_get_all("
                    SELECT production_date, shift, injera_type,
                           SUM(quantity_produced) as produced,
                           SUM(quantity_consumed) as consumed,
                           SUM(quantity_wasted) as wasted,
                           AVG(CASE quality_rating WHEN 'Excellent' THEN 100 WHEN 'Good' THEN 80 WHEN 'Average' THEN 60 WHEN 'Poor' THEN 40 END) as avg_quality
                    FROM daily_production
                    WHERE production_date BETWEEN ? AND ?
                    GROUP BY production_date, shift, injera_type
                    ORDER BY production_date DESC
                ", [$start, $end]);
                $summary = get_production_summary($start, $end);
                $total_net = ($summary['total_produced']??0)-($summary['total_consumed']??0)-($summary['total_wasted']??0);
                $total_boxes = floor($total_net / 48);

                // Get pending report requests (if any, but we now use notifications)
                $pending_requests = db_get_all("SELECT r.*, u.full_name as supervisor_name FROM report_requests r JOIN users u ON r.supervisor_id = u.id WHERE r.status = 'pending' ORDER BY r.request_date DESC");
                ?>
                <div class="header"><h1>📈 Production Reports</h1><a href="?page=manager_dashboard" class="btn btn-sm btn-secondary">← Back</a></div>

                <?php if (count($pending_requests) > 0): ?>
                <div class="card mb-4">
                    <div class="card-header bg-warning text-white"><h3>📋 Pending Report Requests</h3></div>
                    <div class="card-body">
                        <ul class="list-group">
                            <?php foreach ($pending_requests as $req): ?>
                                <li class="list-group-item d-flex justify-content-between align-items-center">
                                    <?php echo htmlspecialchars($req['supervisor_name']); ?> requested a report on <?php echo date('Y-m-d H:i', strtotime($req['request_date'])); ?>
                                    <form method="POST" style="display:inline;">
                                        <input type="hidden" name="action" value="fulfill_request">
                                        <input type="hidden" name="csrf_token" value="<?php echo $csrf_token; ?>">
                                        <input type="hidden" name="request_id" value="<?php echo $req['id']; ?>">
                                        <button type="submit" class="btn btn-sm btn-success">✓ Mark as Fulfilled</button>
                                    </form>
                                </li>
                            <?php endforeach; ?>
                        </ul>
                    </div>
                </div>
                <?php endif; ?>

                <div class="card mb-4">
                    <div class="card-body">
                        <form method="POST" class="form-inline">
                            <input type="hidden" name="generate_report" value="1">
                            <label class="mr-2">From:</label>
                            <input type="date" name="start" value="<?php echo $start; ?>" class="form-control mr-3" required>
                            <label class="mr-2">To:</label>
                            <input type="date" name="end" value="<?php echo $end; ?>" class="form-control mr-3" required>
                            <button type="submit" class="btn btn-primary">Generate Report</button>
                            <a href="?page=export_csv&start=<?php echo $start; ?>&end=<?php echo $end; ?>" class="btn btn-success ml-2">📥 Export CSV</a>
                            <!-- Send to supervisor button -->
                            <form method="POST" style="display:inline;" class="ml-2">
                                <input type="hidden" name="action" value="send_report">
                                <input type="hidden" name="csrf_token" value="<?php echo $csrf_token; ?>">
                                <input type="hidden" name="start" value="<?php echo $start; ?>">
                                <input type="hidden" name="end" value="<?php echo $end; ?>">
                                <input type="text" name="message" placeholder="Optional message" class="form-control mr-2" style="width:200px; display:inline;">
                                <button type="submit" class="btn btn-warning">📨 Send to Supervisor</button>
                            </form>
                        </form>
                    </div>
                </div>

                <div class="stats-grid">
                    <div class="stat-card"><div class="stat-number"><?php echo number_format($summary['total_produced']??0); ?></div><div class="stat-title">Total Produced</div></div>
                    <div class="stat-card"><div class="stat-number"><?php echo number_format($summary['total_consumed']??0); ?></div><div class="stat-title">Total Consumed</div></div>
                    <div class="stat-card"><div class="stat-number" style="color:#e74c3c;"><?php echo number_format($summary['total_wasted']??0); ?></div><div class="stat-title">Total Wasted</div></div>
                    <div class="stat-card"><div class="stat-number"><?php echo $total_boxes; ?></div><div class="stat-title">Export Boxes</div></div>
                    <div class="stat-card"><div class="stat-number"><?php echo round($summary['avg_quality']??0); ?>%</div><div class="stat-title">Avg Quality</div></div>
                    <div class="stat-card"><div class="stat-number"><?php echo $summary['days']??0; ?></div><div class="stat-title">Production Days</div></div>
                </div>

                <div class="card">
                    <div class="card-header"><h3>Detailed Records (<?php echo count($data); ?> entries)</h3></div>
                    <div class="card-body">
                        <?php if (count($data)>0): ?>
                        <div class="table-responsive">
                            <table class="table">
                                <thead><tr><th>Date</th><th>Shift</th><th>Type</th><th>Produced</th><th>Consumed</th><th>Wasted</th><th>Net</th><th>Quality</th></tr></thead>
                                <tbody><?php foreach($data as $d): $net = $d['produced']-$d['consumed']-$d['wasted']; ?>
                                    <tr><td><?php echo $d['production_date']; ?></td>
                                        <td><span class="badge badge-<?php echo $d['shift']=='Day'?'info':'dark'; ?>"><?php echo $d['shift']; ?></span></td>
                                        <td><?php echo str_replace('_',' ',$d['injera_type']); ?></td>
                                        <td><?php echo number_format($d['produced']); ?></td>
                                        <td><?php echo number_format($d['consumed']); ?></td>
                                        <td><?php echo number_format($d['wasted']); ?></td>
                                        <td><span class="badge badge-<?php echo $net>=0?'success':'danger'; ?>"><?php echo $net; ?></span></td>
                                        <td><?php echo round($d['avg_quality']); ?>%</td>
                                    </tr>
                                <?php endforeach; ?></tbody>
                            </table>
                        </div>
                        <?php else: ?><p class="text-muted">No data for this period.</p><?php endif; ?>
                    </div>
                </div>
            <?php
            // -----------------------------------------------------------------
            // SYSTEM INFO PAGE (Manager only) – unchanged
            // -----------------------------------------------------------------
            elseif ($page === 'system' && $role === 'manager'):
                $php_version = phpversion();
                $mysql_version = $conn->server_info;
                $db_size = db_get_row("SELECT SUM(data_length + index_length) as size FROM information_schema.tables WHERE table_schema = ?", [DB_NAME])['size'] ?? 0;
                $table_count = db_get_row("SELECT COUNT(*) as cnt FROM information_schema.tables WHERE table_schema = ?", [DB_NAME])['cnt'] ?? 0;
                ?>
                <div class="header"><h1>⚙️ System Information</h1><a href="?page=manager_dashboard" class="btn btn-sm btn-secondary">← Back</a></div>
                <div class="row">
                    <div class="col-md-6">
                        <div class="card">
                            <div class="card-header"><h3>Server Environment</h3></div>
                            <div class="card-body">
                                <p><strong>PHP Version:</strong> <?php echo $php_version; ?></p>
                                <p><strong>MySQL Version:</strong> <?php echo $mysql_version; ?></p>
                                <p><strong>Database Name:</strong> <?php echo DB_NAME; ?></p>
                                <p><strong>Database Size:</strong> <?php echo round($db_size / 1024 / 1024, 2); ?> MB</p>
                                <p><strong>Number of Tables:</strong> <?php echo $table_count; ?></p>
                                <p><strong>Server Time:</strong> <?php echo date('Y-m-d H:i:s'); ?></p>
                            </div>
                        </div>
                    </div>
                    <div class="col-md-6">
                        <div class="card">
                            <div class="card-header"><h3>Application Details</h3></div>
                            <div class="card-body">
                                <p><strong>Application:</strong> ZLN Injera Production Management System</p>
                                <p><strong>Version:</strong> 5.3</p>
                                <p><strong>Author:</strong> Eyuel Felek</p>
                                <p><strong>Database:</strong> injera_product</p>
                                <p><strong>Lines of Code:</strong> ~5000+</p>
                                <p><strong>Last Updated:</strong> February 2026</p>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="card mt-4">
                    <div class="card-header"><h3>Database Tables</h3></div>
                    <div class="card-body">
                        <?php
                        $tables = db_get_all("SHOW TABLE STATUS FROM " . DB_NAME);
                        ?>
                        <div class="table-responsive">
                            <table class="table">
                                <thead><tr><th>Table Name</th><th>Rows</th><th>Engine</th><th>Data Size (KB)</th></tr></thead>
                                <tbody><?php foreach($tables as $t): ?>
                                    <tr>
                                        <td><?php echo $t['Name']; ?></td>
                                        <td><?php echo $t['Rows']; ?></td>
                                        <td><?php echo $t['Engine']; ?></td>
                                        <td><?php echo round($t['Data_length'] / 1024, 2); ?></td>
                                    </tr>
                                <?php endforeach; ?></tbody>
                            </table>
                        </div>
                    </div>
                </div>
            <?php
            // -----------------------------------------------------------------
            // HELP PAGE (unchanged)
            // -----------------------------------------------------------------
            elseif ($page === 'help'):
                ?>
                <div class="header"><h1>❓ Help & Documentation</h1></div>
                <div class="help-section">
                    <h3>📋 Overview</h3>
                    <p>This system is designed to manage injera production at ZLN Factory. It tracks daily production, raw material consumption, export shipments, and provides reports.</p>
                </div>
                <div class="help-section">
                    <h3>👤 Roles</h3>
                    <p><strong>Manager:</strong> Full access: record production, update stock, log exports, view all reports, delete records.</p>
                    <p><strong>Supervisor:</strong> View‑only access: dashboard (only receives reports), and production reports (summary only).</p>
                </div>
                <div class="help-section">
                    <h3>🍽️ Production Entry</h3>
                    <p>Navigate to <strong>Daily Production</strong>. Select date, fill shift, injera type, produced, consumed, wasted, workers, quality, and notes. Submitting will automatically deduct raw materials based on net production.</p>
                </div>
                <div class="help-section">
                    <h3>📦 Raw Materials</h3>
                    <p>View current stock and update manually via the update form. Low‑stock items are highlighted in yellow/red.</p>
                </div>
                <div class="help-section">
                    <h3>📈 Reports</h3>
                    <p>Select date range to view production summary and detailed records. Export to CSV for further analysis. Managers can send reports to supervisors.</p>
                </div>
                <div class="help-section">
                    <h3>🚚 Export Log</h3>
                    <p>Log export shipments with destination country, boxes, driver, and status. Useful for tracking international orders.</p>
                </div>
                <div class="help-section">
                    <h3>🔐 Changing Password</h3>
                    <p>Go to <strong>Profile</strong>, enter current and new password. Must be at least 6 characters.</p>
                </div>
                <div class="help-section">
                    <h3>📱 Mobile View</h3>
                    <p>On small screens, use the ☰ button to open the sidebar menu.</p>
                </div>
                <div class="help-section">
                    <h3>🛠️ Troubleshooting</h3>
                    <p>If you encounter errors, check the database connection and ensure all tables exist. Contact the system administrator if problems persist.</p>
                </div>
            <?php
            // -----------------------------------------------------------------
            // SUPERVISOR DASHBOARD – ONLY NOTIFICATIONS (NO STATS)
            // -----------------------------------------------------------------
            elseif ($page === 'supervisor_dashboard' && $role === 'supervisor'):
                // Get unread notifications (status = 'sent')
                $notifications = db_get_all("
                    SELECT n.*, u.full_name as manager_name
                    FROM report_notifications n
                    JOIN users u ON n.manager_id = u.id
                    WHERE n.recipient_id = ? AND n.status = 'sent'
                    ORDER BY n.created_at DESC
                ", [$user['id']]);
                ?>
                <div class="header">
                    <div class="welcome-section"><h1>Supervisor Dashboard</h1><p>Welcome, <?php echo htmlspecialchars($user['full_name']); ?></p></div>
                    <div class="user-info">
                        <div class="user-avatar"><?php echo strtoupper(substr($user['full_name'],0,1)); ?></div>
                        <div class="user-details"><div class="name"><?php echo htmlspecialchars($user['full_name']); ?></div><div class="role">Supervisor</div></div>
                    </div>
                </div>

                <div class="card">
                    <div class="card-header"><h3>📬 Reports from Manager</h3></div>
                    <div class="card-body">
                        <?php if (count($notifications) > 0): ?>
                            <ul class="list-group">
                                <?php foreach ($notifications as $n): ?>
                                    <li class="list-group-item d-flex justify-content-between align-items-center">
                                        <div>
                                            <strong><?php echo htmlspecialchars($n['manager_name']); ?></strong> sent a report 
                                            (<?php echo $n['start_date']; ?> to <?php echo $n['end_date']; ?>)
                                            <?php if (!empty($n['message'])): ?>
                                                <br><small><?php echo htmlspecialchars($n['message']); ?></small>
                                            <?php endif; ?>
                                        </div>
                                        <div>
                                            <a href="?page=supervisor_reports&start=<?php echo $n['start_date']; ?>&end=<?php echo $n['end_date']; ?>" class="btn btn-sm btn-primary">View Report</a>
                                            <form method="POST" style="display:inline;">
                                                <input type="hidden" name="action" value="mark_viewed">
                                                <input type="hidden" name="csrf_token" value="<?php echo $csrf_token; ?>">
                                                <input type="hidden" name="notif_id" value="<?php echo $n['id']; ?>">
                                                <button type="submit" class="btn btn-sm btn-secondary">Mark Viewed</button>
                                            </form>
                                        </div>
                                    </li>
                                <?php endforeach; ?>
                            </ul>
                        <?php else: ?>
                            <p class="text-muted">No new reports from manager.</p>
                        <?php endif; ?>
                    </div>
                </div>
            <?php
            // -----------------------------------------------------------------
            // SUPERVISOR REPORTS – SHOW RECEIVED REPORTS AND SUMMARY
            // -----------------------------------------------------------------
            elseif ($page === 'supervisor_reports' && $role === 'supervisor'):
                $start = $_GET['start'] ?? date('Y-m-01');
                $end   = $_GET['end'] ?? date('Y-m-d');
                $summary = get_production_summary($start, $end);
                $total_net = ($summary['total_produced']??0) - ($summary['total_consumed']??0) - ($summary['total_wasted']??0);
                $total_boxes = floor($total_net / 48);
                ?>
                <div class="header"><h1>📈 Production Reports (Supervisor)</h1><a href="?page=supervisor_dashboard" class="btn btn-sm btn-secondary">← Back</a></div>

                <div class="card mb-4">
                    <div class="card-body">
                        <form method="GET" class="form-inline">
                            <input type="hidden" name="page" value="supervisor_reports">
                            <label class="mr-2">From:</label>
                            <input type="date" name="start" value="<?php echo $start; ?>" class="form-control mr-3">
                            <label class="mr-2">To:</label>
                            <input type="date" name="end" value="<?php echo $end; ?>" class="form-control mr-3">
                            <button type="submit" class="btn btn-primary">Generate</button>
                        </form>
                    </div>
                </div>

                <div class="stats-grid">
                    <div class="stat-card"><div class="stat-number"><?php echo number_format($summary['total_produced']??0); ?></div><div class="stat-title">Total Produced</div></div>
                    <div class="stat-card"><div class="stat-number"><?php echo number_format($summary['total_consumed']??0); ?></div><div class="stat-title">Total Consumed</div></div>
                    <div class="stat-card"><div class="stat-number" style="color:#e74c3c;"><?php echo number_format($summary['total_wasted']??0); ?></div><div class="stat-title">Total Wasted</div></div>
                    <div class="stat-card"><div class="stat-number"><?php echo $total_boxes; ?></div><div class="stat-title">Export Boxes</div></div>
                    <div class="stat-card"><div class="stat-number"><?php echo round($summary['avg_quality']??0); ?>%</div><div class="stat-title">Avg Quality</div></div>
                    <div class="stat-card"><div class="stat-number"><?php echo $summary['days']??0; ?></div><div class="stat-title">Production Days</div></div>
                </div>

                <!-- Received reports history -->
                <div class="card mt-4">
                    <div class="card-header"><h3>📋 Received Reports History</h3></div>
                    <div class="card-body">
                        <?php
                        $received = db_get_all("
                            SELECT n.*, u.full_name as manager_name
                            FROM report_notifications n
                            JOIN users u ON n.manager_id = u.id
                            WHERE n.recipient_id = ?
                            ORDER BY n.created_at DESC
                            LIMIT 10
                        ", [$user['id']]);
                        ?>
                        <?php if (count($received) > 0): ?>
                            <ul class="list-group">
                                <?php foreach ($received as $r): ?>
                                    <li class="list-group-item d-flex justify-content-between align-items-center">
                                        <div>
                                            <strong><?php echo htmlspecialchars($r['manager_name']); ?></strong> 
                                            (<?php echo $r['start_date']; ?> to <?php echo $r['end_date']; ?>)
                                            <?php if ($r['status'] == 'viewed'): ?><span class="badge badge-secondary">Viewed</span><?php endif; ?>
                                        </div>
                                        <a href="?page=supervisor_reports&start=<?php echo $r['start_date']; ?>&end=<?php echo $r['end_date']; ?>" class="btn btn-sm btn-outline-primary">View</a>
                                    </li>
                                <?php endforeach; ?>
                            </ul>
                        <?php else: ?>
                            <p class="text-muted">No reports received yet.</p>
                        <?php endif; ?>
                    </div>
                </div>
            <?php
            // -----------------------------------------------------------------
            // PROFILE PAGE – WITH EYE TOGGLE AND MEMBER SINCE REMOVED
            // -----------------------------------------------------------------
            elseif ($page === 'profile'):
                $user_data = db_get_row("SELECT * FROM users WHERE id = ?", [$user['id']]);
                ?>
                <div class="header"><h1>👤 My Profile</h1></div>

                <div class="row">
                    <div class="col-md-6">
                        <div class="card">
                            <div class="card-header"><h3>Profile Information</h3></div>
                            <div class="card-body">
                                <p><strong>Username:</strong> <?php echo htmlspecialchars($user_data['username']); ?></p>
                                <p><strong>Full Name:</strong> <?php echo htmlspecialchars($user_data['full_name']); ?></p>
                                <p><strong>Email:</strong> <?php echo htmlspecialchars($user_data['email'] ?? 'Not set'); ?></p>
                                <p><strong>Role:</strong> <span class="badge badge-primary"><?php echo ucfirst($user_data['role']); ?></span></p>
                                <p><strong>Last Login:</strong> <?php echo $user_data['last_login'] ? date('Y-m-d H:i', strtotime($user_data['last_login'])) : 'Never'; ?></p>
                                <!-- Member Since line removed as requested -->
                            </div>
                        </div>
                    </div>
                    <div class="col-md-6">
                        <div class="card">
                            <div class="card-header"><h3>Change Password</h3></div>
                            <div class="card-body">
                                <?php if (isset($error)) echo '<div class="alert alert-danger">' . htmlspecialchars($error) . '</div>'; ?>
                                <form method="POST">
                                    <input type="hidden" name="action" value="change_password">
                                    <input type="hidden" name="csrf_token" value="<?php echo $csrf_token; ?>">
                                    <div class="form-group">
                                        <label>Current Password</label>
                                        <div class="password-wrapper">
                                            <input type="password" name="current_password" class="form-control" required>
                                            <i class="fas fa-eye password-toggle" onclick="togglePassword(this.previousElementSibling, this)"></i>
                                        </div>
                                    </div>
                                    <div class="form-group">
                                        <label>New Password</label>
                                        <div class="password-wrapper">
                                            <input type="password" name="new_password" class="form-control" required minlength="6">
                                            <i class="fas fa-eye password-toggle" onclick="togglePassword(this.previousElementSibling, this)"></i>
                                        </div>
                                    </div>
                                    <div class="form-group">
                                        <label>Confirm New Password</label>
                                        <div class="password-wrapper">
                                            <input type="password" name="confirm_password" class="form-control" required>
                                            <i class="fas fa-eye password-toggle" onclick="togglePassword(this.previousElementSibling, this)"></i>
                                        </div>
                                    </div>
                                    <button type="submit" class="btn btn-warning">🔑 Change Password</button>
                                </form>
                            </div>
                        </div>
                    </div>
                </div>
                <script>
                    function togglePassword(inputField, icon) {
                        if (inputField.type === 'password') {
                            inputField.type = 'text';
                            icon.classList.remove('fa-eye');
                            icon.classList.add('fa-eye-slash');
                        } else {
                            inputField.type = 'password';
                            icon.classList.remove('fa-eye-slash');
                            icon.classList.add('fa-eye');
                        }
                    }
                </script>
            <?php
            // -----------------------------------------------------------------
            // DEFAULT: Redirect to appropriate dashboard
            // -----------------------------------------------------------------
            else:
                if ($role === 'manager') redirect('manager_dashboard');
                else redirect('supervisor_dashboard');
            endif;
            ?>
        </div>
    </div>
    <script>
        document.getElementById('menuToggle')?.addEventListener('click', function() {
            document.getElementById('sidebar').classList.toggle('active');
        });
        // Auto-dismiss alerts after 5 seconds
        setTimeout(() => {
            document.querySelectorAll('.alert').forEach(a => a.remove());
        }, 5000);
    </script>
<?php } ?>
</body>
</html>
