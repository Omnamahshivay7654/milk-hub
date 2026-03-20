# milk-hub
website that sells milk only

!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>MilkHaus Admin</title>
  <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --bg:       #0D0F14;
      --surface:  #161923;
      --card:     #1C2130;
      --border:   #252D3D;
      --muted:    #3A4459;
      --text:     #E8EDF5;
      --sub:      #7A8499;
      --accent:   #F5A623;
      --accent2:  #3B82F6;
      --success:  #10B981;
      --warning:  #F59E0B;
      --danger:   #EF4444;
      --sidebar-w: 240px;
    }

    body {
      background: var(--bg);
      font-family: 'Space Grotesk', sans-serif;
      color: var(--text);
      min-height: 100vh;
    }

    /* ── LOGIN SCREEN ── */
    #login-screen {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: var(--bg);
      position: relative;
      overflow: hidden;
    }

    #login-screen::before {
      content: '';
      position: absolute;
      top: -300px; left: 50%;
      transform: translateX(-50%);
      width: 800px; height: 800px;
      background: radial-gradient(circle, rgba(245,166,35,0.06) 0%, transparent 60%);
      pointer-events: none;
    }

    .login-box {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 48px 44px;
      width: 100%;
      max-width: 400px;
      animation: up 0.5s cubic-bezier(0.22,1,0.36,1) both;
    }

    @keyframes up {
      from { opacity:0; transform: translateY(24px); }
      to   { opacity:1; transform: translateY(0); }
    }

    .login-logo {
      text-align: center;
      margin-bottom: 36px;
    }

    .login-logo .icon {
      font-size: 36px;
      display: block;
      margin-bottom: 12px;
    }

    .login-logo h1 {
      font-size: 22px;
      font-weight: 700;
      letter-spacing: -0.5px;
    }

    .login-logo p {
      font-size: 12px;
      color: var(--sub);
      margin-top: 4px;
      font-family: 'JetBrains Mono', monospace;
      letter-spacing: 1px;
      text-transform: uppercase;
    }

    .lf {
      margin-bottom: 18px;
    }

    .lf label {
      display: block;
      font-size: 11px;
      font-weight: 600;
      color: var(--sub);
      text-transform: uppercase;
      letter-spacing: 1px;
      margin-bottom: 8px;
    }

    .lf input {
      width: 100%;
      padding: 12px 14px;
      background: var(--card);
      border: 1.5px solid var(--border);
      border-radius: 10px;
      font-family: 'Space Grotesk', sans-serif;
      font-size: 15px;
      color: var(--text);
      outline: none;
      transition: border-color 0.2s, box-shadow 0.2s;
    }

    .lf input:focus {
      border-color: var(--accent);
      box-shadow: 0 0 0 3px rgba(245,166,35,0.10);
    }

    .login-btn {
      width: 100%;
      padding: 13px;
      background: var(--accent);
      color: #0D0F14;
      border: none;
      border-radius: 10px;
      font-family: 'Space Grotesk', sans-serif;
      font-size: 15px;
      font-weight: 700;
      cursor: pointer;
      margin-top: 8px;
      transition: opacity 0.2s, transform 0.15s;
      letter-spacing: 0.3px;
    }

    .login-btn:hover { opacity: 0.88; transform: translateY(-1px); }

    .login-hint {
      margin-top: 20px;
      background: rgba(59,130,246,0.08);
      border: 1px solid rgba(59,130,246,0.2);
      border-radius: 8px;
      padding: 12px 14px;
      font-size: 12px;
      color: var(--sub);
      line-height: 1.6;
    }

    .login-hint strong { color: var(--accent2); }

    .login-err {
      font-size: 12px;
      color: var(--danger);
      margin-top: 6px;
      display: none;
    }

    .back-link {
      text-align: center;
      margin-top: 20px;
      font-size: 13px;
      color: var(--sub);
    }

    .back-link a { color: var(--accent); text-decoration: none; }

    /* ── APP SHELL ── */
    #app { display: none; }

    .shell {
      display: flex;
      min-height: 100vh;
    }

    /* ── SIDEBAR ── */
    .sidebar {
      width: var(--sidebar-w);
      background: var(--surface);
      border-right: 1px solid var(--border);
      display: flex;
      flex-direction: column;
      position: fixed;
      top: 0; left: 0; bottom: 0;
      z-index: 50;
    }

    .sidebar-head {
      padding: 24px 20px;
      border-bottom: 1px solid var(--border);
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .sidebar-head .emoji { font-size: 22px; }

    .sidebar-brand {
      font-size: 16px;
      font-weight: 700;
      letter-spacing: -0.3px;
    }

    .sidebar-tag {
      font-size: 9px;
      font-family: 'JetBrains Mono', monospace;
      background: var(--accent);
      color: var(--bg);
      padding: 2px 7px;
      border-radius: 4px;
      font-weight: 600;
      letter-spacing: 1px;
    }

    .sidebar-nav {
      flex: 1;
      padding: 16px 12px;
      display: flex;
      flex-direction: column;
      gap: 2px;
    }

    .nav-item {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 10px 12px;
      border-radius: 8px;
      cursor: pointer;
      font-size: 14px;
      font-weight: 500;
      color: var(--sub);
      transition: all 0.15s;
      border: 1px solid transparent;
    }

    .nav-item:hover { background: var(--card); color: var(--text); }

    .nav-item.active {
      background: rgba(245,166,35,0.10);
      color: var(--accent);
      border-color: rgba(245,166,35,0.2);
    }

    .nav-icon { font-size: 16px; width: 20px; text-align: center; }

    .nav-badge {
      margin-left: auto;
      background: var(--danger);
      color: white;
      font-size: 10px;
      font-weight: 700;
      padding: 1px 6px;
      border-radius: 50px;
    }

    .sidebar-foot {
      padding: 16px 12px;
      border-top: 1px solid var(--border);
    }

    .admin-info {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 10px 12px;
      border-radius: 8px;
      background: var(--card);
    }

    .admin-avatar {
      width: 32px; height: 32px;
      background: var(--accent);
      border-radius: 50%;
      display: flex; align-items: center; justify-content: center;
      font-size: 14px;
      font-weight: 700;
      color: var(--bg);
    }

    .admin-name { font-size: 13px; font-weight: 600; }
    .admin-role { font-size: 11px; color: var(--sub); }

    .signout-btn {
      width: 100%;
      margin-top: 10px;
      padding: 9px;
      background: none;
      border: 1px solid var(--border);
      border-radius: 8px;
      color: var(--sub);
      font-family: 'Space Grotesk', sans-serif;
      font-size: 13px;
      cursor: pointer;
      transition: all 0.2s;
    }

    .signout-btn:hover { border-color: var(--danger); color: var(--danger); }

    /* ── MAIN ── */
    .main {
      margin-left: var(--sidebar-w);
      flex: 1;
      display: flex;
      flex-direction: column;
    }

    .topbar {
      padding: 0 32px;
      height: 64px;
      border-bottom: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: var(--surface);
      position: sticky; top: 0; z-index: 40;
    }

    .page-title {
      font-size: 18px;
      font-weight: 700;
      letter-spacing: -0.3px;
    }

    .topbar-right {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .store-link {
      font-size: 13px;
      color: var(--accent);
      text-decoration: none;
      display: flex;
      align-items: center;
      gap: 6px;
      padding: 7px 14px;
      border: 1px solid rgba(245,166,35,0.3);
      border-radius: 8px;
      transition: all 0.2s;
    }

    .store-link:hover { background: rgba(245,166,35,0.08); }

    .content {
      padding: 32px;
      flex: 1;
    }

    /* ── VIEWS ── */
    .view { display: none; animation: up 0.3s ease both; }
    .view.active { display: block; }

    /* ── STAT CARDS ── */
    .stats-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
      gap: 16px;
      margin-bottom: 32px;
    }

    .stat-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 22px 20px;
      position: relative;
      overflow: hidden;
      transition: transform 0.2s;
    }

    .stat-card:hover { transform: translateY(-2px); }

    .stat-card::after {
      content: '';
      position: absolute;
      top: 0; left: 0; right: 0;
      height: 2px;
      background: var(--stat-color, var(--accent));
    }

    .stat-icon {
      font-size: 24px;
      margin-bottom: 14px;
    }

    .stat-value {
      font-size: 28px;
      font-weight: 700;
      font-family: 'JetBrains Mono', monospace;
      letter-spacing: -1px;
      color: var(--text);
    }

    .stat-label {
      font-size: 12px;
      color: var(--sub);
      margin-top: 4px;
      text-transform: uppercase;
      letter-spacing: 0.8px;
      font-weight: 500;
    }

    .stat-change {
      font-size: 12px;
      margin-top: 8px;
      display: flex;
      align-items: center;
      gap: 4px;
    }

    .stat-change.up { color: var(--success); }
    .stat-change.neutral { color: var(--sub); }

    /* ── TABLE ── */
    .table-wrap {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      overflow: hidden;
    }

    .table-head {
      padding: 18px 22px;
      border-bottom: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
    }

    .table-head h3 {
      font-size: 15px;
      font-weight: 600;
    }

    .search-box {
      padding: 8px 14px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 8px;
      font-family: 'Space Grotesk', sans-serif;
      font-size: 13px;
      color: var(--text);
      outline: none;
      width: 220px;
      transition: border-color 0.2s;
    }

    .search-box:focus { border-color: var(--accent); }
    .search-box::placeholder { color: var(--muted); }

    .filter-sel {
      padding: 8px 12px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 8px;
      font-family: 'Space Grotesk', sans-serif;
      font-size: 13px;
      color: var(--text);
      outline: none;
      cursor: pointer;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 14px;
    }

    thead th {
      padding: 12px 16px;
      text-align: left;
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.8px;
      color: var(--sub);
      font-weight: 600;
      background: var(--surface);
      border-bottom: 1px solid var(--border);
    }

    tbody td {
      padding: 14px 16px;
      border-bottom: 1px solid rgba(37,45,61,0.6);
      vertical-align: middle;
    }

    tbody tr:last-child td { border-bottom: none; }
    tbody tr:hover { background: rgba(255,255,255,0.02); }

    .badge {
      display: inline-flex;
      align-items: center;
      padding: 3px 10px;
      border-radius: 50px;
      font-size: 11px;
      font-weight: 600;
      letter-spacing: 0.4px;
    }

    .badge-pending   { background: rgba(245,158,11,0.15);  color: var(--warning); }
    .badge-confirmed { background: rgba(16,185,129,0.15);  color: var(--success); }
    .badge-delivered { background: rgba(59,130,246,0.15);  color: var(--accent2); }
    .badge-cancelled { background: rgba(239,68,68,0.15);   color: var(--danger); }

    .action-btn {
      padding: 5px 12px;
      border-radius: 6px;
      font-family: 'Space Grotesk', sans-serif;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
      border: 1px solid transparent;
      transition: all 0.15s;
    }

    .btn-confirm  { background: rgba(16,185,129,0.12); color: var(--success); border-color: rgba(16,185,129,0.25); }
    .btn-deliver  { background: rgba(59,130,246,0.12); color: var(--accent2); border-color: rgba(59,130,246,0.25); }
    .btn-cancel   { background: rgba(239,68,68,0.12);  color: var(--danger);  border-color: rgba(239,68,68,0.25); }
    .btn-delete   { background: rgba(239,68,68,0.12);  color: var(--danger);  border-color: rgba(239,68,68,0.25); }

    .action-btn:hover { filter: brightness(1.2); }

    /* ── PRODUCT MGMT ── */
    .prod-grid-admin {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
      gap: 16px;
      margin-top: 20px;
    }

    .prod-admin-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 22px 20px;
      display: flex;
      flex-direction: column;
      gap: 10px;
      transition: transform 0.2s;
    }

    .prod-admin-card:hover { transform: translateY(-2px); }

    .prod-admin-top {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .prod-emoji-big { font-size: 36px; }

    .prod-admin-name { font-size: 15px; font-weight: 600; }
    .prod-admin-desc { font-size: 12px; color: var(--sub); line-height: 1.5; }

    .prod-admin-footer {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-top: 4px;
    }

    .prod-price-edit {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .price-input {
      width: 90px;
      padding: 6px 10px;
      background: var(--surface);
      border: 1.5px solid var(--border);
      border-radius: 8px;
      font-family: 'JetBrains Mono', monospace;
      font-size: 15px;
      font-weight: 600;
      color: var(--accent);
      outline: none;
      transition: border-color 0.2s;
    }

    .price-input:focus { border-color: var(--accent); }

    .save-price-btn {
      padding: 6px 12px;
      background: rgba(245,166,35,0.12);
      border: 1px solid rgba(245,166,35,0.25);
      border-radius: 6px;
      color: var(--accent);
      font-family: 'Space Grotesk', sans-serif;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.15s;
    }

    .save-price-btn:hover { background: rgba(245,166,35,0.22); }

    .toggle-btn {
      padding: 6px 12px;
      border-radius: 6px;
      font-family: 'Space Grotesk', sans-serif;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
      border: 1px solid transparent;
      transition: all 0.15s;
    }

    .toggle-active   { background: rgba(16,185,129,0.12); color: var(--success); border-color: rgba(16,185,129,0.25); }
    .toggle-inactive { background: rgba(239,68,68,0.12);  color: var(--danger);  border-color: rgba(239,68,68,0.25); }

    /* ── EMPTY STATE ── */
    .empty-state {
      text-align: center;
      padding: 60px;
      color: var(--sub);
    }

    .empty-state .big { font-size: 48px; margin-bottom: 12px; }

    /* ── TOAST ── */
    .toast {
      position: fixed;
      bottom: 28px; right: 28px;
      background: var(--card);
      border: 1px solid var(--border);
      color: var(--text);
      padding: 14px 22px;
      border-radius: 12px;
      font-size: 14px;
      opacity: 0;
      transform: translateY(16px);
      transition: all 0.3s cubic-bezier(0.22,1,0.36,1);
      z-index: 999;
      display: flex;
      align-items: center;
      gap: 10px;
      box-shadow: 0 8px 32px rgba(0,0,0,0.4);
      pointer-events: none;
    }

    .toast.show { opacity: 1; transform: translateY(0); }
    .toast.success { border-color: rgba(16,185,129,0.4); }
    .toast.error   { border-color: rgba(239,68,68,0.4); }

    /* ── MODAL ── */
    .modal-overlay {
      position: fixed; inset: 0;
      background: rgba(13,15,20,0.8);
      z-index: 200;
      display: flex; align-items: center; justify-content: center;
      opacity: 0; pointer-events: none;
      transition: opacity 0.2s;
    }

    .modal-overlay.open { opacity: 1; pointer-events: all; }

    .modal {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 32px;
      width: 100%;
      max-width: 480px;
      transform: scale(0.95);
      transition: transform 0.2s;
    }

    .modal-overlay.open .modal { transform: scale(1); }

    .modal h3 {
      font-size: 18px;
      font-weight: 700;
      margin-bottom: 20px;
    }

    .modal-field { margin-bottom: 16px; }

    .modal-field label {
      display: block;
      font-size: 11px;
      font-weight: 600;
      color: var(--sub);
      text-transform: uppercase;
      letter-spacing: 0.8px;
      margin-bottom: 7px;
    }

    .modal-field input, .modal-field select {
      width: 100%;
      padding: 11px 13px;
      background: var(--surface);
      border: 1.5px solid var(--border);
      border-radius: 9px;
      font-family: 'Space Grotesk', sans-serif;
      font-size: 14px;
      color: var(--text);
      outline: none;
      transition: border-color 0.2s;
    }

    .modal-field input:focus, .modal-field select:focus { border-color: var(--accent); }

    .modal-actions {
      display: flex;
      gap: 10px;
      margin-top: 24px;
      justify-content: flex-end;
    }

    .modal-cancel {
      padding: 10px 20px;
      background: none;
      border: 1px solid var(--border);
      border-radius: 8px;
      color: var(--sub);
      font-family: 'Space Grotesk', sans-serif;
      font-size: 14px;
      cursor: pointer;
    }

    .modal-save {
      padding: 10px 20px;
      background: var(--accent);
      border: none;
      border-radius: 8px;
      color: var(--bg);
      font-family: 'Space Grotesk', sans-serif;
      font-size: 14px;
      font-weight: 700;
      cursor: pointer;
    }

    /* ── RESPONSIVE ── */
    @media (max-width: 768px) {
      .sidebar { display: none; }
      .main { margin-left: 0; }
      .content { padding: 20px; }
    }
  </style>
</head>
<body>

<!-- ══ LOGIN SCREEN ══ -->
<div id="login-screen">
  <div class="login-box">
    <div class="login-logo">
      <span class="icon">⚙️</span>
      <h1>MilkHaus Admin</h1>
      <p>Control Panel</p>
    </div>

    <div class="lf">
      <label>Admin Username</label>
      <input type="text" id="a-user" placeholder="admin" onkeydown="if(event.key==='Enter')adminLogin()"/>
    </div>
    <div class="lf">
      <label>Password</label>
      <input type="password" id="a-pass" placeholder="••••••••" onkeydown="if(event.key==='Enter')adminLogin()"/>
      <div class="login-err" id="a-err">Invalid credentials. Try again.</div>
    </div>

    <button class="login-btn" onclick="adminLogin()">Access Admin Panel →</button>

    <div class="login-hint">
      <strong>Default credentials</strong><br/>
      Username: <strong>admin</strong> &nbsp;|&nbsp; Password: <strong>admin123</strong>
    </div>

    <div class="back-link">
      <a href="index.html">← Back to Store</a>
    </div>
  </div>
</div>

<!-- ══ APP SHELL ══ -->
<div id="app">
  <div class="shell">

    <!-- SIDEBAR -->
    <aside class="sidebar">
      <div class="sidebar-head">
        <span class="emoji">🥛</span>
        <div>
          <div class="sidebar-brand">MilkHaus</div>
        </div>
        <span class="sidebar-tag">ADMIN</span>
      </div>

      <nav class="sidebar-nav">
        <div class="nav-item active" onclick="switchView('dashboard', this)">
          <span class="nav-icon">📊</span> Dashboard
        </div>
        <div class="nav-item" onclick="switchView('orders', this)">
          <span class="nav-icon">📦</span> Orders
          <span class="nav-badge" id="pending-badge">0</span>
        </div>
        <div class="nav-item" onclick="switchView('users', this)">
          <span class="nav-icon">👥</span> Customers
        </div>
        <div class="nav-item" onclick="switchView('products', this)">
          <span class="nav-icon">🧴</span> Products
        </div>
      </nav>

      <div class="sidebar-foot">
        <div class="admin-info">
          <div class="admin-avatar">A</div>
          <div>
            <div class="admin-name">Administrator</div>
            <div class="admin-role">Super Admin</div>
          </div>
        </div>
        <button class="signout-btn" onclick="adminLogout()">Sign Out</button>
      </div>
    </aside>

    <!-- MAIN -->
    <div class="main">
      <div class="topbar">
        <div class="page-title" id="page-title">Dashboard</div>
        <div class="topbar-right">
          <a class="store-link" href="index.html" target="_blank">🥛 View Store ↗</a>
        </div>
      </div>

      <div class="content">

        <!-- DASHBOARD VIEW -->
        <div class="view active" id="view-dashboard">
          <div class="stats-grid" id="stats-grid"></div>

          <div class="table-wrap">
            <div class="table-head">
              <h3>Recent Orders</h3>
            </div>
            <div id="recent-orders-table"></div>
          </div>
        </div>

        <!-- ORDERS VIEW -->
        <div class="view" id="view-orders">
          <div class="table-wrap">
            <div class="table-head">
              <h3>All Orders</h3>
              <div style="display:flex;gap:10px;flex-wrap:wrap;">
                <input class="search-box" id="order-search" placeholder="Search order ID or customer…" oninput="renderOrdersView()"/>
                <select class="filter-sel" id="order-filter" onchange="renderOrdersView()">
                  <option value="all">All Statuses</option>
                  <option value="pending">Pending</option>
                  <option value="confirmed">Confirmed</option>
                  <option value="delivered">Delivered</option>
                  <option value="cancelled">Cancelled</option>
                </select>
              </div>
            </div>
            <div id="all-orders-table"></div>
          </div>
        </div>

        <!-- USERS VIEW -->
        <div class="view" id="view-users">
          <div class="table-wrap">
            <div class="table-head">
              <h3>Registered Customers</h3>
              <input class="search-box" id="user-search" placeholder="Search by name or email…" oninput="renderUsersView()"/>
            </div>
            <div id="users-table"></div>
          </div>
        </div>

        <!-- PRODUCTS VIEW -->
        <div class="view" id="view-products">
          <div class="table-wrap" style="padding:22px;">
            <div style="display:flex;align-items:center;justify-content:space-between;">
              <h3 style="font-size:15px;font-weight:600;">Product Catalogue</h3>
              <div style="font-size:13px;color:var(--sub);">Edit prices &amp; toggle availability</div>
            </div>
            <div class="prod-grid-admin" id="products-admin-grid"></div>
          </div>
        </div>

      </div><!-- /content -->
    </div><!-- /main -->
  </div><!-- /shell -->
</div><!-- /app -->

<!-- ORDER DETAIL MODAL -->
<div class="modal-overlay" id="modal-overlay">
  <div class="modal">
    <h3>📦 Order Details</h3>
    <div id="modal-body"></div>
    <div class="modal-actions">
      <button class="modal-cancel" onclick="closeModal()">Close</button>
    </div>
  </div>
</div>

<!-- TOAST -->
<div class="toast" id="toast"></div>

<script>
  // ══════════════════════════
  //  DATA
  // ══════════════════════════
  const ADMIN_CREDS = { username: 'admin', password: 'admin123' };

  const PRODUCTS = [
    { id: 'p1', emoji: '🥛', name: 'Full Cream Milk',    desc: 'Rich, creamy whole milk.',              unit: 'per litre' },
    { id: 'p2', emoji: '🍼', name: 'Toned Milk',         desc: 'Light and healthy, reduced fat.',       unit: 'per litre' },
    { id: 'p3', emoji: '🧴', name: 'Double Toned Milk',  desc: 'Very low fat milk.',                    unit: 'per litre' },
    { id: 'p4', emoji: '🧀', name: 'Paneer (250g)',       desc: 'Freshly made cottage cheese.',         unit: 'per pack'  },
    { id: 'p5', emoji: '🧈', name: 'Fresh Butter (100g)','desc': 'Churned from cream, unsalted.',       unit: 'per block' },
    { id: 'p6', emoji: '🍶', name: 'Flavoured Milk',     desc: 'Chocolate, strawberry & mango.',        unit: 'per 200ml' },
  ];

  // Load/save product config (prices + active status)
  function getProdConfig() {
    const defaults = { p1:62, p2:52, p3:46, p4:90, p5:75, p6:35 };
    const saved = JSON.parse(localStorage.getItem('mh_prod_config') || '{}');
    const cfg = {};
    PRODUCTS.forEach(p => {
      cfg[p.id] = {
        price:  saved[p.id]?.price  ?? defaults[p.id],
        active: saved[p.id]?.active ?? true
      };
    });
    return cfg;
  }

  function saveProdConfig(cfg) {
    localStorage.setItem('mh_prod_config', JSON.stringify(cfg));
  }

  function getOrders() { return JSON.parse(localStorage.getItem('mh_orders') || '[]'); }
  function saveOrders(orders) { localStorage.setItem('mh_orders', JSON.stringify(orders)); }
  function getUsers()  { return JSON.parse(localStorage.getItem('mh_users')  || '[]'); }

  // ══════════════════════════
  //  AUTH
  // ══════════════════════════
  function adminLogin() {
    const u = document.getElementById('a-user').value.trim();
    const p = document.getElementById('a-pass').value;
    const err = document.getElementById('a-err');

    if (u === ADMIN_CREDS.username && p === ADMIN_CREDS.password) {
      err.style.display = 'none';
      localStorage.setItem('mh_admin_session', '1');
      document.getElementById('login-screen').style.display = 'none';
      document.getElementById('app').style.display = 'block';
      initApp();
    } else {
      err.style.display = 'block';
    }
  }

  function adminLogout() {
    localStorage.removeItem('mh_admin_session');
    document.getElementById('app').style.display = 'none';
    document.getElementById('login-screen').style.display = 'flex';
    document.getElementById('a-pass').value = '';
  }

  // Auto-login if session exists
  window.addEventListener('DOMContentLoaded', () => {
    if (localStorage.getItem('mh_admin_session')) {
      document.getElementById('login-screen').style.display = 'none';
      document.getElementById('app').style.display = 'block';
      initApp();
    }
  });

  // ══════════════════════════
  //  APP INIT
  // ══════════════════════════
  function initApp() {
    updatePendingBadge();
    renderDashboard();
  }

  function switchView(name, el) {
    document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
    document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
    document.getElementById('view-' + name).classList.add('active');
    el.classList.add('active');
    document.getElementById('page-title').textContent = {
      dashboard: 'Dashboard',
      orders:    'Orders',
      users:     'Customers',
      products:  'Products'
    }[name];

    if (name === 'orders')   renderOrdersView();
    if (name === 'users')    renderUsersView();
    if (name === 'products') renderProductsView();
  }

  function updatePendingBadge() {
    const count = getOrders().filter(o => o.status === 'pending').length;
    const badge = document.getElementById('pending-badge');
    badge.textContent = count;
    badge.style.display = count > 0 ? 'inline-block' : 'none';
  }

  // ══════════════════════════
  //  DASHBOARD
  // ══════════════════════════
  function renderDashboard() {
    const orders = getOrders();
    const users  = getUsers();
    const revenue = orders.filter(o => o.status !== 'cancelled').reduce((a,b) => a + b.total, 0);
    const pending = orders.filter(o => o.status === 'pending').length;

    const stats = [
      { icon:'💰', label:'Total Revenue',    value:'₹' + revenue.toLocaleString('en-IN'), color: 'var(--accent)',  change:'All time' },
      { icon:'📦', label:'Total Orders',     value: orders.length,                         color: 'var(--accent2)', change: orders.length + ' orders placed' },
      { icon:'⏳', label:'Pending Orders',   value: pending,                               color: 'var(--warning)', change: pending > 0 ? 'Needs attention' : 'All clear' },
      { icon:'👥', label:'Customers',        value: users.length,                          color: 'var(--success)', change: users.length + ' registered' },
    ];

    document.getElementById('stats-grid').innerHTML = stats.map(s => `
      <div class="stat-card" style="--stat-color:${s.color}">
        <div class="stat-icon">${s.icon}</div>
        <div class="stat-value">${s.value}</div>
        <div class="stat-label">${s.label}</div>
        <div class="stat-change neutral">${s.change}</div>
      </div>
    `).join('');

    // Recent 5 orders
    const recent = orders.slice(0, 5);
    if (recent.length === 0) {
      document.getElementById('recent-orders-table').innerHTML = `<div class="empty-state"><div class="big">📭</div><p>No orders yet.</p></div>`;
      return;
    }

    document.getElementById('recent-orders-table').innerHTML = `
      <table>
        <thead><tr>
          <th>Order ID</th><th>Customer</th><th>Items</th><th>Total</th><th>Status</th><th>Date</th>
        </tr></thead>
        <tbody>
          ${recent.map(o => `
            <tr>
              <td><span style="font-family:'JetBrains Mono',monospace;font-size:12px;color:var(--sub)">${o.id}</span></td>
              <td>${o.userEmail}</td>
              <td style="font-size:13px;color:var(--sub)">${o.items.map(i => i.emoji + ' ' + i.name).join(', ')}</td>
              <td><strong>₹${o.total}</strong></td>
              <td><span class="badge badge-${o.status}">${cap(o.status)}</span></td>
              <td style="font-size:12px;color:var(--sub)">${o.placedAt}</td>
            </tr>
          `).join('')}
        </tbody>
      </table>`;
  }

  // ══════════════════════════
  //  ORDERS
  // ══════════════════════════
  function renderOrdersView() {
    const search = (document.getElementById('order-search')?.value || '').toLowerCase();
    const filter = document.getElementById('order-filter')?.value || 'all';
    let orders = getOrders();

    if (filter !== 'all') orders = orders.filter(o => o.status === filter);
    if (search) orders = orders.filter(o =>
      o.id.toLowerCase().includes(search) ||
      o.userEmail.toLowerCase().includes(search)
    );

    if (orders.length === 0) {
      document.getElementById('all-orders-table').innerHTML = `<div class="empty-state"><div class="big">📭</div><p>No orders found.</p></div>`;
      return;
    }

    document.getElementById('all-orders-table').innerHTML = `
      <table>
        <thead><tr>
          <th>Order ID</th><th>Customer</th><th>Total</th><th>Payment</th><th>Status</th><th>Date</th><th>Actions</th>
        </tr></thead>
        <tbody>
          ${orders.map(o => `
            <tr>
              <td>
                <span style="font-family:'JetBrains Mono',monospace;font-size:12px;color:var(--sub);cursor:pointer;text-decoration:underline dotted;" onclick="viewOrder('${o.id}')">${o.id}</span>
              </td>
              <td style="font-size:13px;">${o.userEmail}</td>
              <td><strong>₹${o.total}</strong></td>
              <td style="font-size:12px;text-transform:uppercase;color:var(--sub)">${o.payment}</td>
              <td><span class="badge badge-${o.status}">${cap(o.status)}</span></td>
              <td style="font-size:12px;color:var(--sub);white-space:nowrap;">${o.placedAt}</td>
              <td>
                <div style="display:flex;gap:6px;flex-wrap:wrap;">
                  ${o.status === 'pending'   ? `<button class="action-btn btn-confirm" onclick="updateOrderStatus('${o.id}','confirmed')">Confirm</button>` : ''}
                  ${o.status === 'confirmed' ? `<button class="action-btn btn-deliver" onclick="updateOrderStatus('${o.id}','delivered')">Deliver</button>` : ''}
                  ${o.status !== 'cancelled' && o.status !== 'delivered' ? `<button class="action-btn btn-cancel" onclick="updateOrderStatus('${o.id}','cancelled')">Cancel</button>` : ''}
                  ${o.status === 'delivered' || o.status === 'cancelled' ? `<button class="action-btn btn-delete" onclick="deleteOrder('${o.id}')">Delete</button>` : ''}
                </div>
              </td>
            </tr>
          `).join('')}
        </tbody>
      </table>`;
  }

  function updateOrderStatus(id, status) {
    const orders = getOrders();
    const i = orders.findIndex(o => o.id === id);
    if (i > -1) {
      orders[i].status = status;
      saveOrders(orders);
      renderOrdersView();
      renderDashboard();
      updatePendingBadge();
      showToast(`Order ${id} → ${cap(status)}`, 'success');
    }
  }

  function deleteOrder(id) {
    if (!confirm('Delete this order permanently?')) return;
    saveOrders(getOrders().filter(o => o.id !== id));
    renderOrdersView();
    renderDashboard();
    updatePendingBadge();
    showToast('Order deleted.', '');
  }

  function viewOrder(id) {
    const o = getOrders().find(x => x.id === id);
    if (!o) return;
    document.getElementById('modal-body').innerHTML = `
      <div style="display:grid;gap:14px;">
        <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;font-size:14px;">
          <div><div style="font-size:11px;color:var(--sub);text-transform:uppercase;letter-spacing:.8px;margin-bottom:4px;">Order ID</div><div style="font-family:'JetBrains Mono',monospace;">${o.id}</div></div>
          <div><div style="font-size:11px;color:var(--sub);text-transform:uppercase;letter-spacing:.8px;margin-bottom:4px;">Status</div><span class="badge badge-${o.status}">${cap(o.status)}</span></div>
          <div><div style="font-size:11px;color:var(--sub);text-transform:uppercase;letter-spacing:.8px;margin-bottom:4px;">Customer</div><div>${o.userEmail}</div></div>
          <div><div style="font-size:11px;color:var(--sub);text-transform:uppercase;letter-spacing:.8px;margin-bottom:4px;">Payment</div><div style="text-transform:uppercase;">${o.payment}</div></div>
          <div style="grid-column:1/-1"><div style="font-size:11px;color:var(--sub);text-transform:uppercase;letter-spacing:.8px;margin-bottom:4px;">Address</div><div>${o.address}</div></div>
          ${o.note ? `<div style="grid-column:1/-1"><div style="font-size:11px;color:var(--sub);text-transform:uppercase;letter-spacing:.8px;margin-bottom:4px;">Note</div><div style="font-size:13px;color:var(--sub)">${o.note}</div></div>` : ''}
        </div>
        <div style="border-top:1px solid var(--border);padding-top:14px;">
          <div style="font-size:11px;color:var(--sub);text-transform:uppercase;letter-spacing:.8px;margin-bottom:10px;">Items</div>
          ${o.items.map(i => `
            <div style="display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid rgba(37,45,61,0.5);font-size:14px;">
              <span>${i.emoji} ${i.name} <span style="color:var(--sub)">×${i.qty}</span></span>
              <strong>₹${i.subtotal}</strong>
            </div>
          `).join('')}
          <div style="display:flex;justify-content:space-between;padding-top:12px;font-size:16px;font-weight:700;">
            <span>Total</span><span style="color:var(--accent)">₹${o.total}</span>
          </div>
        </div>
      </div>`;
    document.getElementById('modal-overlay').classList.add('open');
  }

  function closeModal() {
    document.getElementById('modal-overlay').classList.remove('open');
  }

  // ══════════════════════════
  //  USERS
  // ══════════════════════════
  function renderUsersView() {
    const search = (document.getElementById('user-search')?.value || '').toLowerCase();
    let users = getUsers();
    if (search) users = users.filter(u =>
      (u.fname + ' ' + u.lname).toLowerCase().includes(search) ||
      u.email.toLowerCase().includes(search)
    );

    if (users.length === 0) {
      document.getElementById('users-table').innerHTML = `<div class="empty-state"><div class="big">👥</div><p>No customers yet.</p></div>`;
      return;
    }

    const orders = getOrders();

    document.getElementById('users-table').innerHTML = `
      <table>
        <thead><tr>
          <th>Name</th><th>Email</th><th>Phone</th><th>Address</th><th>Orders</th><th>Spent</th><th>Joined</th>
        </tr></thead>
        <tbody>
          ${users.map(u => {
            const userOrders = orders.filter(o => o.userEmail === u.email);
            const spent = userOrders.filter(o => o.status !== 'cancelled').reduce((a,b) => a + b.total, 0);
            return `<tr>
              <td><strong>${u.fname} ${u.lname}</strong></td>
              <td style="font-size:13px;color:var(--sub)">${u.email}</td>
              <td style="font-size:13px;">${u.phone || '—'}</td>
              <td style="font-size:12px;color:var(--sub);max-width:160px;">${u.address || '—'}</td>
              <td><span style="font-family:'JetBrains Mono',monospace;">${userOrders.length}</span></td>
              <td><strong style="color:var(--accent)">₹${spent}</strong></td>
              <td style="font-size:12px;color:var(--sub);">${u.createdAt ? new Date(u.createdAt).toLocaleDateString('en-IN') : '—'}</td>
            </tr>`;
          }).join('')}
        </tbody>
      </table>`;
  }

  // ══════════════════════════
  //  PRODUCTS
  // ══════════════════════════
  function renderProductsView() {
    const cfg = getProdConfig();
    document.getElementById('products-admin-grid').innerHTML = PRODUCTS.map(p => `
      <div class="prod-admin-card" id="pc-${p.id}" style="opacity:${cfg[p.id].active ? 1 : 0.5}">
        <div class="prod-admin-top">
          <span class="prod-emoji-big">${p.emoji}</span>
          <div>
            <div class="prod-admin-name">${p.name}</div>
            <div style="font-size:11px;color:var(--sub);margin-top:2px;text-transform:uppercase;letter-spacing:.6px;">${p.unit}</div>
          </div>
        </div>
        <div class="prod-admin-desc">${p.desc}</div>
        <div class="prod-admin-footer">
          <div class="prod-price-edit">
            <span style="font-size:13px;color:var(--sub)">₹</span>
            <input class="price-input" type="number" id="price-${p.id}" value="${cfg[p.id].price}" min="1"/>
            <button class="save-price-btn" onclick="savePrice('${p.id}')">Save</button>
          </div>
          <button class="toggle-btn ${cfg[p.id].active ? 'toggle-active' : 'toggle-inactive'}"
            id="toggle-${p.id}" onclick="toggleProduct('${p.id}')">
            ${cfg[p.id].active ? '● Active' : '○ Hidden'}
          </button>
        </div>
      </div>
    `).join('');
  }

  function savePrice(id) {
    const val = parseFloat(document.getElementById('price-' + id).value);
    if (isNaN(val) || val < 1) { showToast('Enter a valid price', 'error'); return; }
    const cfg = getProdConfig();
    cfg[id].price = val;
    saveProdConfig(cfg);
    showToast('Price updated ✓', 'success');
  }

  function toggleProduct(id) {
    const cfg = getProdConfig();
    cfg[id].active = !cfg[id].active;
    saveProdConfig(cfg);
    renderProductsView();
    showToast(`${PRODUCTS.find(p=>p.id===id).name} is now ${cfg[id].active ? 'active' : 'hidden'}`, '');
  }

  // ══════════════════════════
  //  UTILS
  // ══════════════════════════
  function cap(s) { return s.charAt(0).toUpperCase() + s.slice(1); }

  function showToast(msg, type = '') {
    const t = document.getElementById('toast');
    t.innerHTML = (type === 'success' ? '✓ ' : type === 'error' ? '✕ ' : '') + msg;
    t.className = 'toast show ' + type;
    setTimeout(() => t.className = 'toast', 3000);
  }
</script>
</body>
</html>
