<?php
// expense_tracker.php
// Simple Expense Tracker (flat-file JSON). Add, list, delete, and summarize expenses.

declare(strict_types=1);
session_start();

$DB = __DIR__ . '/expenses.json';
if (!file_exists($DB)) file_put_contents($DB, json_encode([]));

function load_data(string $path): array {
    $json = file_get_contents($path);
    $data = json_decode($json, true);
    return is_array($data) ? $data : [];
}

function save_data(string $path, array $data): void {
    $fp = fopen($path, 'c+');
    if (!$fp) return;
    flock($fp, LOCK_EX);
    ftruncate($fp, 0);
    fwrite($fp, json_encode($data, JSON_PRETTY_PRINT));
    fflush($fp);
    flock($fp, LOCK_UN);
    fclose($fp);
}

function sanitize(string $s): string {
    return htmlspecialchars(trim($s), ENT_QUOTES, 'UTF-8');
}

$expenses = load_data($DB);

// Add expense
if ($_SERVER['REQUEST_METHOD'] === 'POST' && isset($_POST['action']) && $_POST['action']==='add') {
    $title = sanitize($_POST['title'] ?? '');
    $amount = (float) ($_POST['amount'] ?? 0);
    $category = sanitize($_POST['category'] ?? 'General');
    $date = sanitize($_POST['date'] ?? date('Y-m-d'));

    if ($title !== '' && $amount > 0) {
        $expenses[] = [
            'id' => bin2hex(random_bytes(6)),
            'title' => $title,
            'amount' => round($amount, 2),
            'category' => $category ?: 'General',
            'date' => preg_match('/^\d{4}-\d{2}-\d{2}$/', $date) ? $date : date('Y-m-d'),
            'created_at' => date('c')
        ];
        save_data($DB, $expenses);
        $_SESSION['msg'] = 'Expense added.';
        header('Location: '.$_SERVER['PHP_SELF']);
        exit;
    } else {
        $_SESSION['msg'] = 'Please provide a title and a positive amount.';
    }
}

// Delete expense
if (isset($_GET['delete'])) {
    $id = sanitize($_GET['delete']);
    $before = count($expenses);
    $expenses = array_values(array_filter($expenses, fn($e) => $e['id'] !== $id));
    if (count($expenses) !== $before) {
        save_data($DB, $expenses);
        $_SESSION['msg'] = 'Expense removed.';
    }
    header('Location: '.$_SERVER['PHP_SELF']);
    exit;
}

// Export CSV
if (isset($_GET['export']) && $_GET['export']==='csv') {
    header('Content-Type: text/csv');
    header('Content-Disposition: attachment; filename="expenses.csv"');
    $out = fopen('php://output', 'w');
    fputcsv($out, ['id','title','amount','category','date','created_at']);
    foreach ($expenses as $e) {
        fputcsv($out, [$e['id'],$e['title'],$e['amount'],$e['category'],$e['date'],$e['created_at']]);
    }
    fclose($out);
    exit;
}

// Summaries
function summarize_by_category(array $rows): array {
    $sum = [];
    foreach ($rows as $r) $sum[$r['category']] = ($sum[$r['category']] ?? 0) + (float)$r['amount'];
    arsort($sum);
    return $sum;
}
function summarize_by_month(array $rows): array {
    $sum = [];
    foreach ($rows as $r) {
        $m = substr($r['date'],0,7); // YYYY-MM
        $sum[$m] = ($sum[$m] ?? 0) + (float)$r['amount'];
    }
    krsort($sum);
    return $sum;
}

// Filters
$filterMonth = sanitize($_GET['month'] ?? '');
$filterCat = sanitize($_GET['cat'] ?? '');
$filtered = array_values(array_filter($expenses, function($e) use($filterMonth,$filterCat){
    $ok = true;
    if ($filterMonth !== '') $ok = $ok && (substr($e['date'],0,7) === $filterMonth);
    if ($filterCat !== '') $ok = $ok && ($e['category'] === $filterCat);
    return $ok;
}));

$total = array_reduce($filtered, fn($c,$e)=>$c + (float)$e['amount'], 0.0);
$cats = summarize_by_category($filtered);
$months = summarize_by_month($expenses); // all-time overview
$allCats = array_keys(summarize_by_category($expenses));
$allMonths = array_keys(summarize_by_month($expenses));
?>
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>PHP Expense Tracker</title>
<meta name="viewport" content="width=device-width,initial-scale=1">
<style>
    :root { --bg:#0f172a; --card:#111827; --muted:#94a3b8; --text:#e5e7eb; --accent:#22c55e; --danger:#ef4444; }
    *{box-sizing:border-box}
    body{margin:0;background:linear-gradient(135deg,#0b1022,#111827);color:var(--text);font-family:system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif}
    .wrap{max-width:950px;margin:40px auto;padding:0 16px}
    .grid{display:grid;gap:16px}
    @media(min-width:900px){.grid{grid-template-columns:1.1fr .9fr}}
    .card{background:rgba(255,255,255,0.04);border:1px solid rgba(255,255,255,0.06);border-radius:14px;padding:16px;backdrop-filter: blur(6px)}
    h1{margin:0 0 8px;font-size:26px}
    h2{margin:0 0 12px;font-size:18px;color:#cbd5e1}
    .row{display:flex;gap:8px;flex-wrap:wrap}
    input,select,button{background:#0b1220;border:1px solid #243244;color:var(--text);padding:10px;border-radius:10px}
    input[type="date"]{padding:9px 10px}
    button{cursor:pointer}
    .btn{background:#1f2937}
    .btn-primary{background:var(--accent);border-color:#16a34a;color:#041007}
    .btn-danger{background:var(--danger);border-color:#b91c1c}
    table{width:100%;border-collapse:collapse}
    th,td{padding:10px;border-bottom:1px solid rgba(255,255,255,0.06)}
    th{color:#cbd5e1;text-align:left}
    .muted{color:var(--muted)}
    .right{text-align:right}
    .tag{background:#0b1220;border:1px solid #243244;border-radius:999px;padding:4px 10px;font-size:12px}
    .topbar{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap;margin-bottom:12px}
    .msg{padding:8px 12px;border:1px solid #254d2f;background:#0d1f14;border-radius:10px;color:#8ef5b4}
    a{color:#93c5fd;text-decoration:none}
    a:hover{text-decoration:underline}
</style>
</head>
<body>
<div class="wrap">
    <div class="topbar">
        <h1>💸 Expense Tracker</h1>
        <div class="row">
            <a class="tag" href="?">Reset filters</a>
            <a class="tag" href="?export=csv">Export CSV</a>
        </div>
    </div>

    <?php if (!empty($_SESSION['msg'])): ?>
        <div class="msg"><?= $_SESSION['msg']; unset($_SESSION['msg']); ?></div>
    <?php endif; ?>

    <div class="grid">
        <!-- LEFT: Add + List -->
        <div class="card">
            <h2>Add Expense</h2>
            <form method="post" class="row" action="">
                <input type="hidden" name="action" value="add">
                <input type="text" name="title" placeholder="Title (e.g., Groceries)" required>
                <input type="number" step="0.01" name="amount" placeholder="Amount (€)" required>
                <input type="date" name="date" value="<?= date('Y-m-d') ?>">
                <input type="text" name="category" placeholder="Category (e.g., Food)">
                <button class="btn-primary" type="submit">Add</button>
            </form>

            <h2 style="margin-top:18px;">Expenses <?= $filterMonth || $filterCat ? '(Filtered)' : '' ?></h2>
            <div class="row" style="margin-bottom:8px;">
                <form method="get" class="row" action="">
                    <select name="month">
                        <option value="">All months</option>
                        <?php foreach ($allMonths as $m): ?>
                            <option value="<?= $m ?>" <?= $filterMonth===$m?'selected':''; ?>><?= $m ?></option>
                        <?php endforeach; ?>
                    </select>
                    <select name="cat">
                        <option value="">All categories</option>
                        <?php foreach ($allCats as $c): ?>
                            <option value="<?= $c ?>" <?= $filterCat===$c?'selected':''; ?>><?= $c ?></option>
                        <?php endforeach; ?>
                    </select>
                    <button class="btn" type="submit">Apply</button>
                </form>
                <div class="tag">Total: €<?= number_format($total, 2) ?></div>
            </div>

            <table>
                <thead>
                    <tr><th>Title</th><th>Category</th><th>Date</th><th class="right">Amount (€)</th><th></th></tr>
                </thead>
                <tbody>
                <?php if (!$filtered): ?>
                    <tr><td colspan="5" class="muted">No expenses yet.</td></tr>
                <?php else: ?>
                    <?php foreach (array_reverse($filtered) as $e): ?>
                        <tr>
                            <td><?= $e['title'] ?></td>
                            <td class="muted"><?= $e['category'] ?></td>
                            <td class="muted"><?= $e['date'] ?></td>
                            <td class="right">€<?= number_format((float)$e['amount'], 2) ?></td>
                            <td class="right"><a class="btn-danger" style="padding:6px 10px;border-radius:8px" href="?delete=<?= $e['id'] ?>" onclick="return confirm('Delete this expense?')">Delete</a></td>
                        </tr>
                    <?php endforeach; ?>
                <?php endif; ?>
                </tbody>
            </table>
        </div>

        <!-- RIGHT: Summaries -->
        <div class="card">
            <h2>Summary (Current Filter)</h2>
            <?php if ($cats): ?>
                <?php foreach ($cats as $cat => $sum): ?>
                    <div class="row" style="justify-content:space-between;margin:6px 0;">
                        <div><?= $cat ?></div>
                        <div>€<?= number_format($sum, 2) ?></div>
                    </div>
                <?php endforeach; ?>
            <?php else: ?>
                <div class="muted">No data to summarize.</div>
            <?php endif; ?>

            <h2 style="margin-top:18px;">All-Time by Month</h2>
            <?php if ($months): ?>
                <?php foreach ($months as $m => $sum): ?>
                    <div class="row" style="justify-content:space-between;margin:6px 0;">
                        <div><?= $m ?></div>
                        <div>€<?= number_format($sum, 2) ?></div>
                    </div>
                <?php endforeach; ?>
            <?php else: ?>
                <div class="muted">No data yet.</div>
            <?php endif; ?>
        </div>
    </div>

    <p class="muted" style="margin-top:12px">Data is stored locally in <code>expenses.json</code> (flat file).</p>
</div>
</body>
</html>
