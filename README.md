# Where-is-my-Bus-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Where Is My Bus</title>
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;600;700&family=IBM+Plex+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet"/>
<style>
  :root {
    --bg: #0a0e1a;
    --panel: #111827;
    --card: #1a2235;
    --border: #1e2d45;
    --accent: #f5a623;
    --accent2: #00c9a7;
    --accent3: #e74c3c;
    --text: #e8edf5;
    --muted: #6b7a99;
    --mono: 'IBM Plex Mono', monospace;
    --sans: 'IBM Plex Sans', sans-serif;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: var(--sans);
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* SCANLINE OVERLAY */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background: repeating-linear-gradient(0deg, transparent, transparent 2px, rgba(0,0,0,0.03) 2px, rgba(0,0,0,0.03) 4px);
    pointer-events: none;
    z-index: 9999;
  }

  /* ─── HEADER ─── */
  header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 18px 32px;
    border-bottom: 1px solid var(--border);
    background: var(--panel);
    position: sticky;
    top: 0;
    z-index: 100;
  }

  .logo {
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .logo-icon {
    width: 38px;
    height: 38px;
    background: var(--accent);
    border-radius: 6px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 20px;
  }

  .logo-text {
    font-family: var(--mono);
    font-weight: 700;
    font-size: 18px;
    letter-spacing: -0.5px;
  }

  .logo-text span { color: var(--accent); }

  .nav-tabs {
    display: flex;
    gap: 4px;
  }

  .nav-tab {
    padding: 7px 18px;
    border-radius: 4px;
    border: none;
    background: transparent;
    color: var(--muted);
    font-family: var(--mono);
    font-size: 13px;
    cursor: pointer;
    transition: all .2s;
    letter-spacing: 0.5px;
  }

  .nav-tab:hover { color: var(--text); background: var(--border); }
  .nav-tab.active { background: var(--accent); color: #000; font-weight: 600; }

  .live-badge {
    display: flex;
    align-items: center;
    gap: 7px;
    font-family: var(--mono);
    font-size: 12px;
    color: var(--accent2);
  }

  .live-dot {
    width: 8px; height: 8px;
    background: var(--accent2);
    border-radius: 50%;
    animation: pulse 1.4s infinite;
  }

  @keyframes pulse {
    0%,100% { opacity: 1; transform: scale(1); }
    50% { opacity: 0.4; transform: scale(0.7); }
  }

  /* ─── PAGES ─── */
  .page { display: none; }
  .page.active { display: block; }

  /* ─── SEARCH PAGE ─── */
  .search-hero {
    padding: 60px 32px 40px;
    text-align: center;
    max-width: 700px;
    margin: 0 auto;
  }

  .hero-label {
    font-family: var(--mono);
    font-size: 11px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--muted);
    margin-bottom: 16px;
  }

  .hero-title {
    font-size: clamp(32px, 6vw, 56px);
    font-weight: 700;
    line-height: 1.1;
    margin-bottom: 12px;
  }

  .hero-title .hl { color: var(--accent); }

  .hero-sub {
    color: var(--muted);
    font-size: 15px;
    margin-bottom: 40px;
  }

  .search-box {
    display: flex;
    gap: 0;
    background: var(--card);
    border: 1.5px solid var(--border);
    border-radius: 8px;
    overflow: hidden;
    transition: border-color .2s;
  }

  .search-box:focus-within { border-color: var(--accent); }

  .search-box input {
    flex: 1;
    padding: 16px 20px;
    background: transparent;
    border: none;
    outline: none;
    color: var(--text);
    font-family: var(--mono);
    font-size: 16px;
    letter-spacing: 1px;
  }

  .search-box input::placeholder { color: var(--muted); }

  .search-btn {
    padding: 0 28px;
    background: var(--accent);
    border: none;
    color: #000;
    font-family: var(--mono);
    font-weight: 700;
    font-size: 14px;
    cursor: pointer;
    letter-spacing: 0.5px;
    transition: background .2s;
  }

  .search-btn:hover { background: #e09510; }

  .quick-routes {
    display: flex;
    gap: 10px;
    justify-content: center;
    flex-wrap: wrap;
    margin-top: 20px;
  }

  .quick-chip {
    padding: 6px 14px;
    border: 1px solid var(--border);
    border-radius: 20px;
    font-family: var(--mono);
    font-size: 12px;
    color: var(--muted);
    cursor: pointer;
    transition: all .2s;
  }

  .quick-chip:hover { border-color: var(--accent); color: var(--accent); }

  /* RESULTS */
  .results-grid {
    max-width: 1000px;
    margin: 0 auto;
    padding: 0 32px 60px;
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 16px;
  }

  .bus-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 20px;
    cursor: pointer;
    transition: all .25s;
    position: relative;
    overflow: hidden;
  }

  .bus-card::before {
    content: '';
    position: absolute;
    left: 0; top: 0; bottom: 0;
    width: 4px;
    border-radius: 10px 0 0 10px;
  }

  .bus-card.on-time::before { background: var(--accent2); }
  .bus-card.delayed::before { background: var(--accent3); }
  .bus-card.arriving::before { background: var(--accent); }

  .bus-card:hover {
    border-color: var(--accent);
    transform: translateY(-2px);
    box-shadow: 0 8px 30px rgba(245,166,35,0.1);
  }

  .card-top {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 14px;
  }

  .bus-number {
    font-family: var(--mono);
    font-size: 28px;
    font-weight: 700;
    color: var(--accent);
    line-height: 1;
  }

  .bus-status {
    font-family: var(--mono);
    font-size: 10px;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    padding: 4px 10px;
    border-radius: 20px;
  }

  .status-ontime { background: rgba(0,201,167,0.15); color: var(--accent2); border: 1px solid rgba(0,201,167,0.3); }
  .status-delayed { background: rgba(231,76,60,0.15); color: var(--accent3); border: 1px solid rgba(231,76,60,0.3); }
  .status-arriving { background: rgba(245,166,35,0.15); color: var(--accent); border: 1px solid rgba(245,166,35,0.3); }

  .route-name {
    font-size: 14px;
    color: var(--muted);
    margin-bottom: 6px;
  }

  .next-stop {
    font-size: 15px;
    font-weight: 500;
    margin-bottom: 16px;
  }

  .card-bottom {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding-top: 14px;
    border-top: 1px solid var(--border);
  }

  .eta-block { }
  .eta-label { font-family: var(--mono); font-size: 10px; color: var(--muted); letter-spacing: 1px; }
  .eta-value { font-family: var(--mono); font-size: 22px; font-weight: 700; color: var(--text); }
  .eta-unit { font-family: var(--mono); font-size: 12px; color: var(--muted); }

  .occupancy {
    display: flex;
    flex-direction: column;
    align-items: flex-end;
    gap: 4px;
  }

  .occ-label { font-family: var(--mono); font-size: 10px; color: var(--muted); letter-spacing: 1px; }
  .occ-bar { display: flex; gap: 3px; }
  .occ-seg {
    width: 10px; height: 14px;
    border-radius: 2px;
    background: var(--border);
  }
  .occ-seg.filled { background: var(--accent); }
  .occ-seg.full { background: var(--accent3); }

  /* ─── TRACKING PAGE ─── */
  #page-track {
    display: none;
    padding: 24px 32px;
    max-width: 1200px;
    margin: 0 auto;
  }

  #page-track.active { display: grid; grid-template-columns: 380px 1fr; gap: 24px; }

  .track-sidebar {}

  .back-btn {
    display: flex;
    align-items: center;
    gap: 8px;
    font-family: var(--mono);
    font-size: 13px;
    color: var(--muted);
    background: none;
    border: none;
    cursor: pointer;
    margin-bottom: 20px;
    transition: color .2s;
    padding: 0;
  }

  .back-btn:hover { color: var(--accent); }

  .track-header {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 20px;
    margin-bottom: 16px;
  }

  .track-bus-num {
    font-family: var(--mono);
    font-size: 48px;
    font-weight: 700;
    color: var(--accent);
    line-height: 1;
    margin-bottom: 4px;
  }

  .track-route { font-size: 14px; color: var(--muted); margin-bottom: 16px; }

  .stats-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
    margin-top: 14px;
  }

  .stat-box {
    background: var(--bg);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 12px;
  }

  .stat-label { font-family: var(--mono); font-size: 10px; color: var(--muted); letter-spacing: 1px; margin-bottom: 4px; }
  .stat-val { font-family: var(--mono); font-size: 20px; font-weight: 600; }

  /* STOP LIST */
  .stops-panel {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 20px;
  }

  .panel-title {
    font-family: var(--mono);
    font-size: 11px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--muted);
    margin-bottom: 16px;
  }

  .stop-list { display: flex; flex-direction: column; gap: 0; }

  .stop-item {
    display: flex;
    align-items: flex-start;
    gap: 14px;
    padding: 12px 0;
    border-bottom: 1px solid var(--border);
    position: relative;
  }

  .stop-item:last-child { border-bottom: none; }

  .stop-dot-wrap {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0;
    flex-shrink: 0;
    padding-top: 4px;
  }

  .stop-dot {
    width: 14px; height: 14px;
    border-radius: 50%;
    border: 2px solid var(--border);
    background: var(--bg);
    flex-shrink: 0;
    transition: all .3s;
  }

  .stop-dot.past { background: var(--muted); border-color: var(--muted); }
  .stop-dot.current { background: var(--accent); border-color: var(--accent); box-shadow: 0 0 10px rgba(245,166,35,0.5); }
  .stop-dot.next { border-color: var(--accent2); }

  .stop-line {
    width: 2px;
    height: 28px;
    background: var(--border);
    margin-top: 2px;
  }

  .stop-line.done { background: var(--muted); }

  .stop-info { flex: 1; }

  .stop-name {
    font-size: 14px;
    font-weight: 500;
    margin-bottom: 2px;
  }

  .stop-name.past { color: var(--muted); }
  .stop-name.current { color: var(--accent); }

  .stop-time {
    font-family: var(--mono);
    font-size: 12px;
    color: var(--muted);
  }

  /* MAP PANEL */
  .map-panel {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 10px;
    overflow: hidden;
    position: relative;
    min-height: 500px;
    display: flex;
    flex-direction: column;
  }

  .map-toolbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 16px 20px;
    border-bottom: 1px solid var(--border);
    flex-shrink: 0;
  }

  .map-title {
    font-family: var(--mono);
    font-size: 11px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--muted);
  }

  .map-coords {
    font-family: var(--mono);
    font-size: 12px;
    color: var(--accent2);
  }

  canvas#busMap {
    flex: 1;
    display: block;
    width: 100%;
  }

  /* ─── ROUTES PAGE ─── */
  #page-routes {
    max-width: 1000px;
    margin: 0 auto;
    padding: 40px 32px;
  }

  .page-heading {
    font-family: var(--mono);
    font-size: 11px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--muted);
    margin-bottom: 8px;
  }

  .page-title {
    font-size: 32px;
    font-weight: 700;
    margin-bottom: 32px;
  }

  .routes-table {
    width: 100%;
    border-collapse: collapse;
  }

  .routes-table th {
    text-align: left;
    padding: 10px 16px;
    font-family: var(--mono);
    font-size: 10px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--muted);
    border-bottom: 1px solid var(--border);
  }

  .routes-table td {
    padding: 14px 16px;
    border-bottom: 1px solid var(--border);
    font-size: 14px;
  }

  .routes-table tr:hover td { background: var(--card); cursor: pointer; }

  .route-num-cell {
    font-family: var(--mono);
    font-size: 18px;
    font-weight: 700;
    color: var(--accent);
  }

  .freq-badge {
    display: inline-block;
    padding: 3px 8px;
    border-radius: 4px;
    font-family: var(--mono);
    font-size: 11px;
    background: rgba(245,166,35,0.1);
    color: var(--accent);
    border: 1px solid rgba(245,166,35,0.2);
  }

  /* ─── ALERTS PAGE ─── */
  #page-alerts {
    max-width: 800px;
    margin: 0 auto;
    padding: 40px 32px;
  }

  .alert-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 20px;
    margin-bottom: 12px;
    display: flex;
    gap: 16px;
    align-items: flex-start;
    animation: slideIn .4s ease;
  }

  @keyframes slideIn {
    from { opacity: 0; transform: translateX(-10px); }
    to { opacity: 1; transform: translateX(0); }
  }

  .alert-icon {
    font-size: 22px;
    flex-shrink: 0;
    margin-top: 2px;
  }

  .alert-body { flex: 1; }
  .alert-title { font-weight: 600; margin-bottom: 4px; }
  .alert-desc { font-size: 14px; color: var(--muted); line-height: 1.5; }
  .alert-time { font-family: var(--mono); font-size: 11px; color: var(--muted); margin-top: 8px; }

  .alert-card.warning { border-left: 3px solid var(--accent3); }
  .alert-card.info { border-left: 3px solid var(--accent2); }
  .alert-card.notice { border-left: 3px solid var(--accent); }

  /* ─── TICKER ─── */
  .ticker-wrap {
    background: var(--accent);
    color: #000;
    font-family: var(--mono);
    font-size: 12px;
    font-weight: 600;
    padding: 8px 0;
    overflow: hidden;
    white-space: nowrap;
    letter-spacing: 0.5px;
  }

  .ticker-inner {
    display: inline-block;
    animation: ticker 30s linear infinite;
  }

  @keyframes ticker {
    from { transform: translateX(100vw); }
    to { transform: translateX(-100%); }
  }

  /* ─── MISC ─── */
  .section-divider {
    text-align: center;
    font-family: var(--mono);
    font-size: 11px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--muted);
    padding: 12px 0;
    margin: 0 auto 24px;
    max-width: 800px;
  }

  .empty-state {
    text-align: center;
    padding: 60px 20px;
    color: var(--muted);
  }

  .empty-state .empty-icon { font-size: 48px; margin-bottom: 16px; }
  .empty-state p { font-family: var(--mono); font-size: 14px; }

  @media (max-width: 768px) {
    #page-track.active { grid-template-columns: 1fr; }
    header { padding: 14px 16px; }
    .nav-tabs .nav-tab { padding: 6px 12px; font-size: 11px; }
    .logo-text { font-size: 15px; }
    .results-grid { padding: 0 16px 40px; }
    .search-hero { padding: 40px 16px 30px; }
    #page-routes, #page-alerts { padding: 30px 16px; }
    #page-track { padding: 16px; }
  }
</style>
</head>
<body>

<!-- TICKER -->
<div class="ticker-wrap">
  <span class="ticker-inner">
    🚌 BUS-42 — Delayed 5 min on Ring Road due to traffic signal work &nbsp;|&nbsp;
    ✅ BUS-17 — All stops running on time &nbsp;|&nbsp;
    ⚠️ BUS-08 — Route diversion at City Center Square, use alternate stop &nbsp;|&nbsp;
    🚌 BUS-33 — New express service starting 08:00 daily from Central Terminal &nbsp;|&nbsp;
    📍 GPS tracking live for all 24 routes &nbsp;|&nbsp;
    ℹ️ Peak hours: increased frequency 8–10 AM and 5–8 PM
  </span>
</div>

<!-- HEADER -->
<header>
  <div class="logo">
    <div class="logo-icon">🚌</div>
    <div class="logo-text">WHERE IS<span> MY BUS</span></div>
  </div>
  <nav class="nav-tabs">
    <button class="nav-tab active" onclick="showPage('search')">Search</button>
    <button class="nav-tab" onclick="showPage('routes')">Routes</button>
    <button class="nav-tab" onclick="showPage('alerts')">Alerts</button>
  </nav>
  <div class="live-badge">
    <div class="live-dot"></div>
    LIVE TRACKING
  </div>
</header>

<!-- SEARCH PAGE -->
<div id="page-search" class="page active">
  <div class="search-hero">
    <div class="hero-label">Real-time Public Transit</div>
    <h1 class="hero-title">Know before<br>you <span class="hl">wait.</span></h1>
    <p class="hero-sub">Live GPS tracking for every bus in the city. See arrival times, next stops, and seat availability.</p>
    <div class="search-box">
      <input type="text" id="searchInput" placeholder="Enter bus number or stop name..." maxlength="30" oninput="filterBuses()"/>
      <button class="search-btn" onclick="filterBuses()">SEARCH</button>
    </div>
    <div class="quick-routes">
      <span class="quick-chip" onclick="quickSearch('BUS-17')">BUS-17</span>
      <span class="quick-chip" onclick="quickSearch('BUS-42')">BUS-42</span>
      <span class="quick-chip" onclick="quickSearch('BUS-08')">BUS-08</span>
      <span class="quick-chip" onclick="quickSearch('BUS-33')">BUS-33</span>
      <span class="quick-chip" onclick="quickSearch('Central Terminal')">Central Terminal</span>
    </div>
  </div>

  <div class="section-divider" id="resultsLabel">— ALL ACTIVE BUSES —</div>

  <div class="results-grid" id="resultsGrid"></div>
</div>

<!-- TRACKING PAGE -->
<div id="page-track" class="page">
  <div class="track-sidebar">
    <button class="back-btn" onclick="showPage('search')">← Back to search</button>
    <div class="track-header">
      <div class="track-bus-num" id="track-num">BUS-17</div>
      <div class="track-route" id="track-route">Central Terminal → Airport Road</div>
      <div id="track-status-badge"></div>
      <div class="stats-row">
        <div class="stat-box">
          <div class="stat-label">ETA NEXT STOP</div>
          <div class="stat-val" id="track-eta" style="color:var(--accent)">—</div>
        </div>
        <div class="stat-box">
          <div class="stat-label">SPEED</div>
          <div class="stat-val" id="track-speed" style="color:var(--accent2)">—</div>
        </div>
        <div class="stat-box">
          <div class="stat-label">PASSENGERS</div>
          <div class="stat-val" id="track-occ">—</div>
        </div>
        <div class="stat-box">
          <div class="stat-label">LAST UPDATE</div>
          <div class="stat-val" id="track-update" style="font-size:14px; color:var(--muted)">—</div>
        </div>
      </div>
    </div>

    <div class="stops-panel">
      <div class="panel-title">Route Progress</div>
      <div class="stop-list" id="stopList"></div>
    </div>
  </div>

  <div class="map-panel">
    <div class="map-toolbar">
      <div class="map-title">Live Map</div>
      <div class="map-coords" id="mapCoords">Lat: 23.2599 · Lng: 77.4126</div>
    </div>
    <canvas id="busMap"></canvas>
  </div>
</div>

<!-- ROUTES PAGE -->
<div id="page-routes" class="page">
  <div class="page-heading">City Transit Network</div>
  <h2 class="page-title">All Routes</h2>
  <table class="routes-table">
    <thead>
      <tr>
        <th>BUS NO.</th>
        <th>FROM</th>
        <th>TO</th>
        <th>STOPS</th>
        <th>FREQUENCY</th>
        <th>HOURS</th>
      </tr>
    </thead>
    <tbody id="routesBody"></tbody>
  </table>
</div>

<!-- ALERTS PAGE -->
<div id="page-alerts" class="page">
  <div class="page-heading">Service Updates</div>
  <h2 class="page-title">Live Alerts</h2>
  <div id="alertsContainer"></div>
</div>

<script>
/* ───────────────────────────────────────
   DATA
─────────────────────────────────────── */
const BUSES = [
  { id:'BUS-17', route:'Central Terminal → Airport Road', stops:['Central Terminal','Civil Lines','High Court','Collectorate','Raisen Road','Airport Road'], status:'on-time', etaMin:3,  speed:38, occ:6,  passengers:42 },
  { id:'BUS-42', route:'Railway Station → Bhopal Lake',   stops:['Railway Station','MP Nagar','Arera Colony','Shahpura','New Market','Bhopal Lake'],         status:'delayed', etaMin:9, speed:22, occ:8,  passengers:67 },
  { id:'BUS-08', route:'ISBT → Govindpura',               st