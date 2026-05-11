# Volatility-detection-
Auto volatility and regime detection 
by kamala fx 
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>VEGA — Volatility & Regime Engine</title>
<link href="https://fonts.googleapis.com/css2?family=Space+Mono:ital,wght@0,400;0,700;1,400&family=Syne:wght@400;700;800&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #050810;
  --panel: #0a0f1e;
  --panel2: #0d1426;
  --border: #1a2440;
  --accent: #00d4ff;
  --accent2: #ff6b35;
  --accent3: #39ff14;
  --accent4: #ffcc00;
  --muted: #3a4a6b;
  --text: #c8d8f0;
  --text2: #6a7a99;
  --bull: #39ff14;
  --bear: #ff3b5c;
  --neutral: #ffcc00;
  --font-mono: 'Space Mono', monospace;
  --font-display: 'Syne', sans-serif;
}
* { margin: 0; padding: 0; box-sizing: border-box; }
body {
  background: var(--bg);
  color: var(--text);
  font-family: var(--font-mono);
  font-size: 12px;
  min-height: 100vh;
  overflow-x: hidden;
}
body::before {
  content: '';
  position: fixed;
  inset: 0;
  background: repeating-linear-gradient(0deg, transparent, transparent 2px, rgba(0,212,255,0.012) 2px, rgba(0,212,255,0.012) 4px);
  pointer-events: none;
  z-index: 9999;
}

/* HEADER */
.header {
  background: linear-gradient(135deg, #050810 0%, #0a1628 100%);
  border-bottom: 1px solid var(--border);
  padding: 14px 16px;
  position: sticky;
  top: 0;
  z-index: 100;
}
.header-top { display: flex; align-items: center; justify-content: space-between; margin-bottom: 10px; }
.logo { font-family: var(--font-display); font-size: 22px; font-weight: 800; letter-spacing: -1px; color: #fff; }
.logo span { color: var(--accent); text-shadow: 0 0 20px var(--accent); }
.live-badge { display: flex; align-items: center; gap: 6px; font-size: 10px; color: var(--bull); font-family: var(--font-mono); letter-spacing: 2px; }
.live-dot { width: 7px; height: 7px; background: var(--bull); border-radius: 50%; box-shadow: 0 0 8px var(--bull); animation: pulse 1.2s infinite; }
@keyframes pulse { 0%,100%{opacity:1;transform:scale(1)} 50%{opacity:0.4;transform:scale(0.7)} }
.header-meta { display: flex; align-items: center; justify-content: space-between; font-size: 10px; color: var(--text2); flex-wrap: wrap; gap: 4px; }
.update-time { color: var(--accent); }
.api-status { font-size:9px; padding:2px 8px; border-radius:10px; border:1px solid; }
.api-status.ok { color:var(--bull); border-color:rgba(57,255,20,.3); background:rgba(57,255,20,.08); }
.api-status.err { color:var(--bear); border-color:rgba(255,59,92,.3); background:rgba(255,59,92,.08); }
.api-status.loading { color:var(--accent); border-color:rgba(0,212,255,.3); background:rgba(0,212,255,.08); }

/* MAIN */
.main { padding: 12px 14px; display: flex; flex-direction: column; gap: 14px; max-width: 700px; margin: 0 auto; }

/* REGIME BANNER */
.regime-banner { border-radius: 10px; padding: 14px 16px; border: 1px solid; position: relative; overflow: hidden; }
.regime-banner::before { content: ''; position: absolute; inset: 0; background: linear-gradient(135deg, var(--regime-color, var(--accent)) 0%, transparent 60%); opacity: 0.07; }
.regime-label { font-size: 10px; letter-spacing: 3px; text-transform: uppercase; color: var(--text2); margin-bottom: 6px; }
.regime-state { font-family: var(--font-display); font-size: 26px; font-weight: 800; letter-spacing: -1px; line-height: 1; margin-bottom: 4px; }
.regime-sub { font-size: 11px; color: var(--text2); line-height: 1.5; }
.regime-score-bar { margin-top: 10px; height: 4px; background: var(--border); border-radius: 2px; overflow: hidden; }
.regime-score-fill { height: 100%; border-radius: 2px; transition: width 1s ease; }

/* SECTION TITLE */
.section-title { font-family: var(--font-display); font-size: 11px; font-weight: 700; letter-spacing: 3px; text-transform: uppercase; color: var(--text2); margin-bottom: 8px; display: flex; align-items: center; gap: 8px; }
.section-title::after { content: ''; flex: 1; height: 1px; background: var(--border); }

/* ASSET CARD */
.asset-card { background: var(--panel); border: 1px solid var(--border); border-radius: 10px; overflow: hidden; }
.asset-header { display: flex; align-items: center; justify-content: space-between; padding: 12px 14px; border-bottom: 1px solid var(--border); background: var(--panel2); }
.asset-name-block { flex: 1; }
.asset-symbol { font-family: var(--font-display); font-size: 15px; font-weight: 800; letter-spacing: -0.5px; color: #fff; }
.asset-full { font-size: 10px; color: var(--text2); margin-top: 1px; }
.asset-price-block { text-align: right; }
.asset-price { font-size: 16px; font-weight: 700; color: #fff; line-height: 1; }
.asset-change { font-size: 11px; font-weight: 700; margin-top: 2px; }
.up { color: var(--bull); } .down { color: var(--bear); } .flat { color: var(--neutral); }

/* REGIME PILL */
.asset-regime-row { display: flex; align-items: center; gap: 8px; padding: 10px 14px; border-bottom: 1px solid var(--border); flex-wrap: wrap; }
.regime-pill { display: inline-flex; align-items: center; gap: 5px; padding: 4px 10px; border-radius: 20px; font-size: 10px; font-weight: 700; letter-spacing: 1px; text-transform: uppercase; }
.regime-pill.bull { background:rgba(57,255,20,.12); color:var(--bull); border:1px solid rgba(57,255,20,.3); }
.regime-pill.bear { background:rgba(255,59,92,.12); color:var(--bear); border:1px solid rgba(255,59,92,.3); }
.regime-pill.ranging { background:rgba(255,204,0,.12); color:var(--neutral); border:1px solid rgba(255,204,0,.3); }
.regime-pill.transitioning { background:rgba(0,212,255,.12); color:var(--accent); border:1px solid rgba(0,212,255,.3); }
.regime-pill.volatile { background:rgba(255,107,53,.12); color:var(--accent2); border:1px solid rgba(255,107,53,.3); }
.regime-confidence { margin-left: auto; font-size: 10px; color: var(--text2); }
.regime-confidence span { color: var(--accent); font-weight: 700; }

/* METRICS GRID */
.metrics-grid { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 1px; background: var(--border); }
.metric-cell { background: var(--panel); padding: 10px 12px; }
.metric-label { font-size: 9px; color: var(--text2); letter-spacing: 1px; text-transform: uppercase; margin-bottom: 4px; }
.metric-value { font-size: 14px; font-weight: 700; color: #fff; line-height: 1; }
.metric-sub { font-size: 9px; color: var(--text2); margin-top: 2px; }

/* VOL BAR */
.vol-section { padding: 12px 14px; border-bottom: 1px solid var(--border); }
.vol-bar-label { display: flex; justify-content: space-between; font-size: 10px; color: var(--text2); margin-bottom: 6px; }
.vol-bar-wrap { position: relative; height: 8px; background: var(--border); border-radius: 4px; overflow: hidden; margin-bottom: 4px; }
.vol-bar-fill { height: 100%; border-radius: 4px; transition: width 1.2s cubic-bezier(.4,0,.2,1); }
.vol-zones { display: flex; justify-content: space-between; font-size: 9px; color: var(--muted); }

/* SIGNAL MATRIX */
.signal-matrix { padding: 12px 14px; border-bottom: 1px solid var(--border); }
.signal-row { display: flex; align-items: center; justify-content: space-between; padding: 5px 0; border-bottom: 1px solid rgba(26,36,64,.5); }
.signal-row:last-child { border-bottom: none; }
.signal-name { font-size: 10px; color: var(--text2); width: 130px; flex-shrink: 0; }
.signal-bar-wrap { flex: 1; height: 5px; background: var(--border); border-radius: 3px; overflow: visible; margin: 0 10px; position: relative; }
.signal-bar-center { position: absolute; left: 50%; top: -2px; height: 9px; width: 1px; background: var(--muted); }
.signal-bar-fill { position: absolute; height: 5px; border-radius: 3px; transition: all 1s ease; }
.signal-val { font-size: 10px; font-weight: 700; width: 55px; text-align: right; }

/* FLOW */
.flow-section { padding: 12px 14px; border-bottom: 1px solid var(--border); }
.flow-row { display: flex; align-items: center; gap: 8px; margin-bottom: 5px; }
.flow-label { font-size: 10px; color: var(--text2); width: 60px; flex-shrink: 0; }
.flow-bar-bg { flex: 1; height: 12px; background: var(--border); border-radius: 3px; overflow: hidden; }
.flow-bar { height: 100%; border-radius: 3px; transition: width 1s ease; display: flex; align-items: center; padding-left: 5px; font-size: 9px; font-weight: 700; }
.flow-val { font-size: 10px; font-weight: 700; width: 45px; text-align: right; }
.flow-buy { background: linear-gradient(90deg, rgba(57,255,20,.8), rgba(57,255,20,.4)); color:var(--bull); }
.flow-sell { background: linear-gradient(90deg, rgba(255,59,92,.8), rgba(255,59,92,.4)); color:var(--bear); }

/* SPARKLINE */
.sparkline-wrap { padding: 0 14px 12px; }
.mini-chart-label { font-size: 9px; color: var(--text2); letter-spacing: 1px; margin-bottom: 6px; padding-top: 10px; }
canvas.mini-chart { width: 100%; height: 60px; border-radius: 4px; display: block; }

/* WARNINGS */
.early-warning { padding: 12px 14px; }
.warning-items { display: flex; flex-direction: column; gap: 6px; }
.warning-item { display: flex; align-items: flex-start; gap: 10px; padding: 8px 10px; border-radius: 6px; border: 1px solid; font-size: 10px; line-height: 1.5; }
.warning-icon { font-size: 14px; flex-shrink: 0; margin-top: 1px; }
.warning-text { color: var(--text); }
.warning-label { font-size: 9px; letter-spacing: 1px; text-transform: uppercase; font-weight: 700; margin-bottom: 2px; }
.w-critical { background:rgba(255,59,92,.08); border-color:rgba(255,59,92,.3); }
.w-warning { background:rgba(255,204,0,.08); border-color:rgba(255,204,0,.3); }
.w-info { background:rgba(0,212,255,.08); border-color:rgba(0,212,255,.3); }
.w-positive { background:rgba(57,255,20,.08); border-color:rgba(57,255,20,.3); }
.w-critical .warning-label { color:var(--bear); } .w-warning .warning-label { color:var(--neutral); }
.w-info .warning-label { color:var(--accent); } .w-positive .warning-label { color:var(--bull); }

/* HEATMAP */
.heatmap { display: grid; grid-template-columns: repeat(7, 1fr); gap: 3px; padding: 12px 14px; }
.heatmap-cell { aspect-ratio: 1; border-radius: 3px; display: flex; align-items: center; justify-content: center; font-size: 8px; font-weight: 700; cursor: default; transition: transform .15s; }
.heatmap-cell:hover { transform: scale(1.1); }

/* CORR MATRIX */
.corr-matrix { display: grid; gap: 2px; font-size: 9px; padding: 12px 14px; }
.corr-cell { padding: 5px 3px; text-align: center; border-radius: 3px; font-weight: 700; }
.corr-header { font-size: 8px; color: var(--text2); display: flex; align-items: center; justify-content: center; font-weight: 700; }

/* ATR TABLE */
.atr-table { width: 100%; border-collapse: collapse; font-size: 10px; }
.atr-table th { text-align: left; padding: 6px 8px; font-size: 9px; color: var(--text2); letter-spacing: 1px; text-transform: uppercase; border-bottom: 1px solid var(--border); }
.atr-table td { padding: 7px 8px; border-bottom: 1px solid rgba(26,36,64,.5); vertical-align: middle; }
.atr-table tr:last-child td { border-bottom: none; }

/* BREADTH */
.breadth-section { padding: 12px 14px; }
.breadth-donut-row { display: flex; align-items: center; gap: 16px; }
.breadth-legend { display: flex; flex-direction: column; gap: 6px; flex: 1; }
.legend-item { display: flex; align-items: center; gap: 6px; font-size: 10px; }
.legend-dot { width: 8px; height: 8px; border-radius: 50%; flex-shrink: 0; }
.legend-pct { margin-left: auto; font-weight: 700; }

/* TAB ROW */
.tab-row { display: flex; gap: 6px; overflow-x: auto; padding-bottom: 2px; scrollbar-width: none; }
.tab-row::-webkit-scrollbar { display: none; }
.tab-btn { flex-shrink: 0; padding: 5px 12px; border-radius: 20px; border: 1px solid var(--border); background: transparent; color: var(--text2); font-family: var(--font-mono); font-size: 10px; cursor: pointer; transition: all .2s; letter-spacing: .5px; }
.tab-btn.active { background: rgba(0,212,255,.12); border-color: var(--accent); color: var(--accent); }

/* REFRESH BTN */
.refresh-btn { background: transparent; border: 1px solid var(--border); color: var(--text2); padding: 5px 12px; border-radius: 20px; font-family: var(--font-mono); font-size: 10px; cursor: pointer; transition: all .2s; letter-spacing: 1px; }
.refresh-btn:hover { border-color: var(--accent); color: var(--accent); }
.refresh-btn:disabled { opacity: .4; cursor: not-allowed; }

/* LOADING */
.loading-overlay { position: fixed; inset: 0; background: var(--bg); z-index: 9998; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 16px; transition: opacity .5s, visibility .5s; }
.loading-overlay.hidden { opacity: 0; visibility: hidden; pointer-events: none; }
.spinner { width: 40px; height: 40px; border: 2px solid var(--border); border-top-color: var(--accent); border-radius: 50%; animation: spin .8s linear infinite; }
@keyframes spin { to { transform: rotate(360deg); } }
.loading-text { font-size: 11px; color: var(--text2); letter-spacing: 2px; }
.loading-sub { font-size: 10px; color: var(--muted); max-width: 260px; text-align: center; line-height: 1.5; }

/* TOAST */
.toast { position: fixed; bottom: 20px; left: 50%; transform: translateX(-50%) translateY(80px); background: var(--panel2); border: 1px solid var(--border); border-radius: 8px; padding: 10px 16px; font-size: 11px; color: var(--text); z-index: 10000; transition: transform .3s; white-space: nowrap; max-width: 90vw; overflow: hidden; text-overflow: ellipsis; }
.toast.show { transform: translateX(-50%) translateY(0); }

/* ERROR BOX */
.error-box { background: rgba(255,59,92,.08); border: 1px solid rgba(255,59,92,.3); border-radius: 8px; padding: 12px 14px; font-size: 10px; color: var(--bear); display: flex; flex-direction: column; gap: 6px; }

.footer { margin-top: 10px; padding: 16px; border-top: 1px solid var(--border); text-align: center; font-size: 10px; color: var(--text2); line-height: 1.8; }
.footer strong { color: var(--accent); }

@media (max-width: 360px) { .metrics-grid { grid-template-columns: 1fr 1fr; } }
</style>
</head>
<body>

<div class="loading-overlay" id="loadingOverlay">
  <div class="spinner"></div>
  <div class="loading-text">INITIALISING VEGA...</div>
  <div class="loading-sub" id="loadingStatus">Connecting to Binance Public API...</div>
</div>

<div class="toast" id="toast"></div>

<div class="header">
  <div class="header-top">
    <div class="logo">VE<span>G</span>A</div>
    <div style="display:flex;align-items:center;gap:10px;">
      <button class="refresh-btn" id="refreshBtn" onclick="fetchAllData()">↻ REFRESH</button>
      <div class="live-badge">
        <div class="live-dot"></div>
        LIVE
      </div>
    </div>
  </div>
  <div class="header-meta">
    <span>VOLATILITY &amp; REGIME ENGINE v2.1</span>
    <div style="display:flex;align-items:center;gap:8px;">
      <span class="api-status loading" id="apiStatus">CONNECTING</span>
      <span class="update-time" id="updateTime">--:--:--</span>
    </div>
  </div>
</div>

<div class="main">

  <!-- GLOBAL REGIME -->
  <div>
    <div class="section-title">Global Market Regime</div>
    <div class="regime-banner" id="globalRegimeBanner" style="--regime-color:#00d4ff;border-color:#1a2440;">
      <div class="regime-label">CURRENT REGIME</div>
      <div class="regime-state" id="globalRegimeState" style="color:var(--accent)">SCANNING...</div>
      <div class="regime-sub" id="globalRegimeSub">Connecting to Binance Public REST API...</div>
      <div class="regime-score-bar">
        <div class="regime-score-fill" id="globalScoreFill" style="width:0%;background:var(--accent);"></div>
      </div>
    </div>
  </div>

  <!-- ERROR / STATUS -->
  <div id="statusArea"></div>

  <!-- ASSET TABS -->
  <div>
    <div class="section-title">Asset Analysis</div>
    <div class="tab-row" id="assetTabs">
      <button class="tab-btn active" onclick="switchAsset('EURUSDT',this)">EUR/USD</button>
      <button class="tab-btn" onclick="switchAsset('XAUUSDT',this)">XAU/USD 🥇</button>
      <button class="tab-btn" onclick="switchAsset('BTCUSDT',this)">BTC</button>
      <button class="tab-btn" onclick="switchAsset('ETHUSDT',this)">ETH</button>
      <button class="tab-btn" onclick="switchAsset('SOLUSDT',this)">SOL</button>
      <button class="tab-btn" onclick="switchAsset('BNBUSDT',this)">BNB</button>
    </div>
  </div>

  <!-- ACTIVE ASSET CARD -->
  <div class="asset-card" id="activeAssetCard">
    <div class="asset-header">
      <div class="asset-name-block">
        <div class="asset-symbol" id="cardSymbol">—</div>
        <div class="asset-full" id="cardFull">Waiting for data...</div>
      </div>
      <div class="asset-price-block">
        <div class="asset-price" id="cardPrice">—</div>
        <div class="asset-change" id="cardChange">—</div>
      </div>
    </div>
    <div class="asset-regime-row">
      <div class="regime-pill ranging" id="cardRegimePill">LOADING</div>
      <div class="regime-confidence">CONFIDENCE <span id="cardConfidence">—</span></div>
    </div>
    <div class="metrics-grid">
      <div class="metric-cell"><div class="metric-label">ATR(14)</div><div class="metric-value" id="cardATR">—</div><div class="metric-sub" id="cardATRpct">% of price</div></div>
      <div class="metric-cell"><div class="metric-label">Vol Percentile</div><div class="metric-value" id="cardVolPct">—</div><div class="metric-sub" id="cardVolState">—</div></div>
      <div class="metric-cell"><div class="metric-label">24h Range</div><div class="metric-value" id="cardRange">—</div><div class="metric-sub" id="cardRangePct">—</div></div>
      <div class="metric-cell"><div class="metric-label">Realised Vol</div><div class="metric-value" id="cardRVol">—</div><div class="metric-sub">Annualised</div></div>
      <div class="metric-cell"><div class="metric-label">Vol of Vol</div><div class="metric-value" id="cardVoV">—</div><div class="metric-sub" id="cardVoVState">—</div></div>
      <div class="metric-cell"><div class="metric-label">Volume Ratio</div><div class="metric-value" id="cardVolRatio">—</div><div class="metric-sub">vs 20p avg</div></div>
    </div>
    <div class="vol-section">
      <div class="vol-bar-label"><span>VOLATILITY REGIME</span><span id="volRegimeLabel">—</span></div>
      <div class="vol-bar-wrap"><div class="vol-bar-fill" id="volBarFill" style="width:0%;"></div></div>
      <div class="vol-zones"><span>COMPRESSION</span><span>NORMAL</span><span>ELEVATED</span><span>EXPLOSIVE</span></div>
    </div>
    <div class="signal-matrix">
      <div class="section-title">Signal Matrix</div>
      <div id="signalRows"><div style="color:var(--text2);font-size:10px;padding:8px 0;">Loading signals...</div></div>
    </div>
    <div class="flow-section">
      <div class="section-title">Buy/Sell Pressure</div>
      <div class="flow-row">
        <span class="flow-label">BUYERS</span>
        <div class="flow-bar-bg"><div class="flow-bar flow-buy" id="flowBuy" style="width:50%"></div></div>
        <span class="flow-val up" id="flowBuyPct">50%</span>
      </div>
      <div class="flow-row">
        <span class="flow-label">SELLERS</span>
        <div class="flow-bar-bg"><div class="flow-bar flow-sell" id="flowSell" style="width:50%"></div></div>
        <span class="flow-val down" id="flowSellPct">50%</span>
      </div>
    </div>
    <div class="sparkline-wrap">
      <div class="mini-chart-label">PRICE + ATR BANDS (15m closes, last 60 candles)</div>
      <canvas class="mini-chart" id="sparklineCanvas"></canvas>
    </div>
    <div class="early-warning">
      <div class="section-title">Early Warning Signals</div>
      <div class="warning-items" id="warningItems"><div style="color:var(--text2);font-size:10px;">Loading...</div></div>
    </div>
  </div>

  <!-- ALL ASSETS -->
  <div>
    <div class="section-title">Multi-Asset Dashboard</div>
    <div id="allAssetsGrid" style="display:flex;flex-direction:column;gap:8px;"></div>
  </div>

  <!-- VOL HEATMAP -->
  <div class="asset-card">
    <div style="padding:12px 14px 8px;"><div class="section-title">Volatility Heatmap (7 Days)</div><div style="font-size:9px;color:var(--text2);margin-bottom:8px;">Each cell = daily realised vol. Darker = higher vol.</div></div>
    <div class="heatmap" id="volHeatmap"></div>
    <div style="padding:4px 14px 12px;display:flex;gap:12px;font-size:9px;color:var(--text2);"><span>▪ Low</span><span style="color:#ff9944;">▪ Med</span><span style="color:#ff3b5c;">▪ High</span></div>
  </div>

  <!-- CORR MATRIX -->
  <div class="asset-card">
    <div style="padding:12px 14px 8px;"><div class="section-title">Cross-Asset Correlation</div><div style="font-size:9px;color:var(--text2);margin-bottom:4px;">Pearson r — green = positive, red = negative</div></div>
    <div class="corr-matrix" id="corrMatrix"></div>
  </div>

  <!-- VOL TABLE -->
  <div class="asset-card">
    <div style="padding:12px 14px 4px;"><div class="section-title">Volatility Metrics Table</div></div>
    <div style="overflow-x:auto;padding:0 8px 12px;">
      <table class="atr-table">
        <thead><tr><th>Asset</th><th>ATR%</th><th>RVol</th><th>Vol%ile</th><th>Regime</th></tr></thead>
        <tbody id="volTableBody"></tbody>
      </table>
    </div>
  </div>

  <!-- BREADTH -->
  <div class="asset-card">
    <div style="padding:12px 14px 8px;"><div class="section-title">Market Breadth</div></div>
    <div class="breadth-section">
      <div class="breadth-donut-row">
        <canvas id="breadthDonut" width="100" height="100"></canvas>
        <div class="breadth-legend" id="breadthLegend"></div>
      </div>
    </div>
  </div>

  <!-- RISK GAUGE -->
  <div class="asset-card">
    <div style="padding:12px 14px 8px;"><div class="section-title">Global Risk Gauge</div></div>
    <div style="padding:8px 14px 16px;"><canvas id="riskGauge" style="width:100%;max-width:300px;display:block;margin:0 auto;"></canvas></div>
  </div>

  <!-- ALERTS -->
  <div class="asset-card">
    <div style="padding:12px 14px 8px;"><div class="section-title">System Alerts</div></div>
    <div id="alertsLog" style="padding:4px 14px 12px;display:flex;flex-direction:column;gap:5px;"></div>
  </div>

  <div class="footer">
    <strong>VEGA</strong> v2.1 — Volatility &amp; Regime Engine<br>
    Binance Public REST API · No authentication required · Refreshes every 30s<br>
    <span style="color:#ff6b35;">NOT FINANCIAL ADVICE — Research tool only</span>
  </div>
</div>

<script>
// ═══════════════════════════════════════════════════════════════
//  VEGA v2.1 — FIXED BINANCE API CONNECTION
//  Root cause of original failure:
//  1. The /ticker/24hr?symbols= endpoint expects a JSON array
//     encoded as a query param — some browsers reject the
//     encodeURIComponent approach. Fetching individually is safer.
//  2. Missing 'mode: cors' wasn't the issue — Binance IS cors-enabled
//     but the URL must be exactly right.
//  3. taker buy base asset volume is column index [9], but only
//     available if the kline endpoint returns extended data.
//  FIX: fetch each asset individually, use Promise.allSettled,
//       always use the correct Binance REST URL format.
// ═══════════════════════════════════════════════════════════════

const BINANCE_BASE = 'https://api.binance.com/api/v3';

const ASSETS = {
  EURUSDT: { name:'EUR/USD',  full:'Tokenised Euro / US Dollar',    decimals:5 },
  XAUUSDT: { name:'XAU/USD',  full:'Tokenised Gold / US Dollar',    decimals:2 },
  BTCUSDT: { name:'Bitcoin',  full:'Bitcoin / US Dollar',           decimals:2 },
  ETHUSDT: { name:'Ethereum', full:'Ethereum / US Dollar',          decimals:2 },
  SOLUSDT: { name:'Solana',   full:'Solana / US Dollar',            decimals:3 },
  BNBUSDT: { name:'BNB',      full:'BNB Chain / US Dollar',         decimals:2 },
};

const ASSET_KEYS = Object.keys(ASSETS);

let state = {
  candles: {},   // sym → kline array
  tickers: {},   // sym → 24hr ticker object
  activeAsset: 'EURUSDT',
  alerts: [],
  loading: false,
};

let autoRefreshTimer = null;

// ── UTILS ────────────────────────────────────────────────────────
const fmt  = (v,d=2) => (isNaN(v)||v===null) ? '—' : parseFloat(v).toFixed(d);
const fmtP = (v,d=4) => (isNaN(v)||v===null) ? '—' : parseFloat(v).toLocaleString(undefined,{minimumFractionDigits:d,maximumFractionDigits:d});
const clamp = (v,a,b) => Math.max(a,Math.min(b,v));
const mean  = arr => arr.length ? arr.reduce((a,b)=>a+b,0)/arr.length : 0;

function setApiStatus(status, text) {
  const el = document.getElementById('apiStatus');
  el.className = 'api-status ' + status;
  el.textContent = text;
}

// ── BINANCE FETCH — INDIVIDUAL (most reliable approach) ───────────
async function binanceFetch(path) {
  // Binance public API supports CORS natively — no proxy needed
  // Just make sure URL is correct and no extra headers are sent
  const url = BINANCE_BASE + path;
  const resp = await fetch(url, {
    method: 'GET',
    // Do NOT set custom headers — Binance CORS policy rejects them
    // Do NOT set mode:'cors' explicitly — default 'cors' is fine
  });
  if (!resp.ok) {
    throw new Error(`Binance API error ${resp.status}: ${resp.statusText}`);
  }
  return resp.json();
}

// ── FETCH SINGLE TICKER ───────────────────────────────────────────
async function fetchTicker(sym) {
  // Using individual ticker endpoint — most reliable
  return binanceFetch(`/ticker/24hr?symbol=${sym}`);
}

// ── FETCH KLINES ─────────────────────────────────────────────────
async function fetchKlines(sym, interval='15m', limit=200) {
  return binanceFetch(`/klines?symbol=${sym}&interval=${interval}&limit=${limit}`);
}

// ── MAIN DATA FETCH ───────────────────────────────────────────────
async function fetchAllData() {
  if (state.loading) return;
  state.loading = true;

  const btn = document.getElementById('refreshBtn');
  btn.disabled = true;
  btn.textContent = '⟳ LOADING';
  setApiStatus('loading', 'CONNECTING');
  document.getElementById('loadingStatus').textContent = 'Fetching from Binance Public API...';

  let successCount = 0;
  let errors = [];

  // Fetch each asset individually — allSettled so one failure doesn't kill all
  await Promise.allSettled(
    ASSET_KEYS.map(async sym => {
      try {
        const [klines, ticker] = await Promise.all([
          fetchKlines(sym, '15m', 200),
          fetchTicker(sym),
        ]);
        state.candles[sym] = klines;
        state.tickers[sym] = ticker;
        successCount++;
      } catch(e) {
        errors.push(`${sym}: ${e.message}`);
        console.warn(`Failed to fetch ${sym}:`, e);
      }
    })
  );

  // Update status
  const now = new Date();
  document.getElementById('updateTime').textContent = now.toTimeString().slice(0,8);

  const statusArea = document.getElementById('statusArea');
  if (successCount === 0) {
    setApiStatus('err', 'ERROR');
    statusArea.innerHTML = `<div class="error-box">
      <div style="font-weight:700;margin-bottom:4px;">⚠ Connection Failed</div>
      <div>Could not reach Binance API. Possible causes:</div>
      <div style="margin-top:6px;line-height:1.8;">
        • Your browser or network is blocking api.binance.com<br>
        • Binance may be restricted in your region<br>
        • Check internet connection
      </div>
      <div style="margin-top:6px;color:var(--text2);">${errors.slice(0,2).join(' | ')}</div>
    </div>`;
    addAlert('⚠ All API calls failed — check connection', 'critical');
  } else if (errors.length > 0) {
    setApiStatus('ok', `${successCount}/${ASSET_KEYS.length} OK`);
    statusArea.innerHTML = `<div style="font-size:10px;color:var(--neutral);padding:4px 0;">⚠ ${successCount}/${ASSET_KEYS.length} assets loaded. Failed: ${errors.map(e=>e.split(':')[0]).join(', ')}</div>`;
  } else {
    setApiStatus('ok', 'LIVE');
    statusArea.innerHTML = '';
  }

  if (successCount > 0) {
    renderGlobalRegime();
    renderActiveAsset();
    renderAllAssetsGrid();
    renderVolHeatmap();
    renderCorrMatrix();
    renderVolTable();
    renderBreadth();
    renderRiskGauge();
    showToast(`✓ ${successCount} assets updated — ${now.toTimeString().slice(0,8)}`);
  }

  hideLoading();
  btn.disabled = false;
  btn.textContent = '↻ REFRESH';
  state.loading = false;
}

function hideLoading() {
  document.getElementById('loadingOverlay').classList.add('hidden');
}

// ── MATH ENGINE ───────────────────────────────────────────────────
function computeATR(candles, period=14) {
  if (candles.length < period+1) return 0;
  const trs = [];
  for (let i=1; i<candles.length; i++) {
    const h=parseFloat(candles[i][2]), l=parseFloat(candles[i][3]), pc=parseFloat(candles[i-1][4]);
    trs.push(Math.max(h-l, Math.abs(h-pc), Math.abs(l-pc)));
  }
  // Wilder's smoothing
  let atr = mean(trs.slice(0, period));
  for (let i=period; i<trs.length; i++) atr = (atr*(period-1)+trs[i])/period;
  return atr;
}

function computeRVol(candles, period=20) {
  if (candles.length < period+1) return 0;
  const closes = candles.slice(-period-1).map(c=>parseFloat(c[4]));
  const rets = [];
  for (let i=1; i<closes.length; i++) {
    if (closes[i-1]>0) rets.push(Math.log(closes[i]/closes[i-1]));
  }
  if (!rets.length) return 0;
  const m = mean(rets);
  const variance = rets.reduce((s,v)=>s+(v-m)**2,0)/(rets.length-1);
  // 15m candles → annualise by sqrt(365*24*4)
  return Math.sqrt(variance * 365*24*4) * 100;
}

function computeVoV(candles, period=14, sub=7) {
  if (candles.length < period+sub) return 0;
  const vols = [];
  for (let i=sub; i<=period+sub && i<candles.length; i++) {
    vols.push(computeRVol(candles.slice(i-sub, i), sub));
  }
  if (vols.length < 2) return 0;
  const m = mean(vols);
  const variance = vols.reduce((s,v)=>s+(v-m)**2,0)/(vols.length-1);
  return Math.sqrt(variance);
}

function computeVolPercentile(candles, lookback=80) {
  if (candles.length < 20) return 50;
  const recent = computeRVol(candles.slice(-20), 20);
  const hist = [];
  const start = Math.min(lookback, candles.length-20);
  for (let i=20; i<=start; i++) hist.push(computeRVol(candles.slice(i-20,i), 20));
  if (!hist.length) return 50;
  hist.sort((a,b)=>a-b);
  return (hist.filter(v=>v<=recent).length/hist.length)*100;
}

function calcEMA(closes, period) {
  if (!closes.length) return 0;
  const k=2/(period+1);
  let e=closes[0];
  for (let i=1;i<closes.length;i++) e=closes[i]*k+e*(1-k);
  return e;
}

function calcRSI(closes, period=14) {
  if (closes.length < period+1) return 50;
  let g=0,l=0;
  const sl = closes.slice(-period-1);
  for (let i=1;i<sl.length;i++) {
    const d=sl[i]-sl[i-1];
    if(d>0) g+=d; else l-=d;
  }
  const avgG=g/period, avgL=l/period;
  return avgL===0 ? 100 : 100-100/(1+avgG/avgL);
}

function calcMACDHist(closes) {
  if (closes.length < 27) return 0;
  const e12=calcEMA(closes.slice(-26),12), e26=calcEMA(closes,26);
  const macd=e12-e26;
  return macd*0.1; // simplified signal approximation
}

function calcStoch(candles, period=14) {
  if (candles.length<period) return 50;
  const sl=candles.slice(-period);
  const h=Math.max(...sl.map(c=>parseFloat(c[2])));
  const l=Math.min(...sl.map(c=>parseFloat(c[3])));
  const c=parseFloat(candles.at(-1)[4]);
  return h===l?50:((c-l)/(h-l))*100;
}

function pearsonCorr(a,b) {
  const n=Math.min(a.length,b.length);
  if(n<2) return 0;
  const ma=mean(a.slice(-n)),mb=mean(b.slice(-n));
  let num=0,da=0,db=0;
  for(let i=0;i<n;i++){const aa=a[i]-ma,bb=b[i]-mb;num+=aa*bb;da+=aa*aa;db+=bb*bb;}
  const denom=Math.sqrt(da*db);
  return denom===0?0:num/denom;
}

// ── REGIME DETECTOR ───────────────────────────────────────────────
function detectRegime(candles, ticker) {
  if (!candles || candles.length < 30) return { regime:'NO DATA', confidence:0, signals:{}, atr:0, atrPct:0, rvol:0, vov:0, volPct:50, ema9:0, ema21:0, roc5:0, roc20:0, buyPressure:0.5 };

  const closes = candles.map(c=>parseFloat(c[4]));
  const n = closes.length;

  const ema9  = calcEMA(closes, 9);
  const ema21 = calcEMA(closes, 21);
  const ema50 = calcEMA(closes, 50);
  const last  = closes[n-1];

  const atr     = computeATR(candles, 14);
  const atrPct  = last>0 ? (atr/last)*100 : 0;
  const rvol    = computeRVol(candles, 20);
  const vov     = computeVoV(candles, 14, 7);
  const volPct  = computeVolPercentile(candles, 80);
  const roc5    = n>6  ? (last-closes[n-6]) /closes[n-6] *100 : 0;
  const roc20   = n>21 ? (last-closes[n-21])/closes[n-21]*100 : 0;

  // Volume ratio
  const vols    = candles.map(c=>parseFloat(c[5])||0);
  const avgVol  = mean(vols.slice(-21,-1));
  const lastVol = vols[n-1];
  const volumeRatio = avgVol>0 ? lastVol/avgVol : 1;

  // Taker buy pressure (col 9 = taker buy base asset volume)
  const takerBuy = parseFloat(candles[n-1][9]||0);
  const totalQty = parseFloat(candles[n-1][5]||1);
  const buyPressure = totalQty>0 ? clamp(takerBuy/totalQty, 0, 1) : 0.5;

  // Range vs ATR
  const hi20  = Math.max(...closes.slice(-20));
  const lo20  = Math.min(...closes.slice(-20));
  const rangeVsATR = (atr*20)>0 ? (hi20-lo20)/(atr*20) : 1;

  const signals = {
    trendUp: last>ema21,
    trendStrength: ema21>0 ? Math.abs((ema9-ema21)/ema21)*1000 : 0,
    volExpanding: volPct>65,
    volContracting: volPct<30,
    volPct, volumeRatio, volumeSurge: volumeRatio>2.0,
    momentumPos: roc5>0 && roc20>0,
    momentumNeg: roc5<0 && roc20<0,
    ranging: rangeVsATR<1.5,
    roc5, roc20, buyPressure,
  };

  let regime, confidence, color;

  if (rvol>80 && signals.volExpanding && signals.volumeSurge) {
    regime='EXPLOSIVE BREAKOUT'; color='#ff6b35'; confidence=clamp(72+vov*2,72,98);
  } else if (volPct>65 && signals.momentumPos && signals.trendUp) {
    regime='BULLISH TRENDING';   color='#39ff14'; confidence=clamp(58+signals.trendStrength*10,58,95);
  } else if (volPct>65 && signals.momentumNeg && !signals.trendUp) {
    regime='BEARISH TRENDING';   color='#ff3b5c'; confidence=clamp(58+signals.trendStrength*10,58,95);
  } else if (signals.volContracting && signals.ranging) {
    regime='VOL COMPRESSION';    color='#00d4ff'; confidence=clamp(62+(30-volPct),55,92);
  } else if (rvol>55 && !signals.ranging && Math.abs(roc5)<0.3) {
    regime='HIGH VOL CHOP';      color='#ffcc00'; confidence=clamp(50+vov,50,85);
  } else if (rangeVsATR>2.5) {
    regime='TRANSITIONING';      color='#00d4ff'; confidence=clamp(45+volPct*0.3,45,75);
  } else {
    regime='LOW VOL RANGE';      color='#ffcc00'; confidence=clamp(50+(50-volPct)*0.5,45,80);
  }

  return { regime, confidence:Math.round(confidence), color, signals, atr, atrPct, rvol, vov, volPct, ema9, ema21, ema50, roc5, roc20, buyPressure };
}

// ── GLOBAL REGIME ─────────────────────────────────────────────────
function renderGlobalRegime() {
  const loaded = ASSET_KEYS.filter(k=>state.candles[k]&&state.tickers[k]);
  if (!loaded.length) return;

  const regimes = loaded.map(k=>detectRegime(state.candles[k], state.tickers[k]));
  const avgVol    = mean(regimes.map(r=>r.rvol));
  const avgVolPct = mean(regimes.map(r=>r.volPct));

  let gRegime,gColor,gSub;
  if(avgVol>100)          { gRegime='EXTREME VOLATILITY';     gColor='#ff3b5c'; gSub='Multiple assets showing explosive realised vol. Elevated risk across the board.'; }
  else if(avgVol>60)      { gRegime='ELEVATED RISK';           gColor='#ff6b35'; gSub='Above-average realised volatility. Regime expansion in progress across markets.'; }
  else if(avgVolPct<25)   { gRegime='COMPRESSED — PRE-BREAKOUT'; gColor='#00d4ff'; gSub='Volatility compression across assets. Watch for breakout catalyst.'; }
  else if(avgVolPct>65)   { gRegime='TRENDING REGIME';         gColor='#39ff14'; gSub='Directional momentum present. Volatility supporting trend continuation.'; }
  else                    { gRegime='BALANCED / RANGING';      gColor='#ffcc00'; gSub='No dominant regime. Mixed signals. Standard risk management applies.'; }

  const banner=document.getElementById('globalRegimeBanner');
  banner.style.setProperty('--regime-color',gColor);
  banner.style.borderColor=gColor+'44';
  const gs=document.getElementById('globalRegimeState');
  gs.textContent=gRegime; gs.style.color=gColor;
  document.getElementById('globalRegimeSub').textContent=gSub;
  const fill=document.getElementById('globalScoreFill');
  fill.style.width=Math.min(avgVolPct,100)+'%';
  fill.style.background=gColor;
}

// ── ACTIVE ASSET ──────────────────────────────────────────────────
function renderActiveAsset() {
  const sym    = state.activeAsset;
  const candles= state.candles[sym];
  const ticker = state.tickers[sym];
  const asset  = ASSETS[sym];
  if(!candles||!ticker) { document.getElementById('cardSymbol').textContent=asset.name; document.getElementById('cardFull').textContent='No data — check connection'; return; }

  const r = detectRegime(candles, ticker);
  const price  = parseFloat(ticker.lastPrice);
  const change = parseFloat(ticker.priceChangePercent);
  const hi=parseFloat(ticker.highPrice), lo=parseFloat(ticker.lowPrice);

  // Header
  document.getElementById('cardSymbol').textContent = asset.name;
  document.getElementById('cardFull').textContent   = asset.full;
  document.getElementById('cardPrice').textContent  = '$'+fmtP(price, asset.decimals);
  const chEl=document.getElementById('cardChange');
  chEl.textContent=(change>=0?'+':'')+change.toFixed(2)+'%';
  chEl.className='asset-change '+(change>0?'up':change<0?'down':'flat');

  // Regime pill
  const pill=document.getElementById('cardRegimePill');
  const rl=r.regime.toLowerCase();
  let pc='ranging';
  if(rl.includes('bull')||rl.includes('explosive')) pc='bull';
  else if(rl.includes('bear')) pc='bear';
  else if(rl.includes('transit')) pc='transitioning';
  else if(rl.includes('chop')||rl.includes('extreme')||rl.includes('elevated')) pc='volatile';
  pill.className='regime-pill '+pc;
  pill.textContent=r.regime;
  document.getElementById('cardConfidence').textContent=r.confidence+'%';

  // Metrics
  document.getElementById('cardATR').textContent    = fmt(r.atr, asset.decimals>3?4:2);
  document.getElementById('cardATRpct').textContent = fmt(r.atrPct,3)+'% of price';
  document.getElementById('cardVolPct').textContent = fmt(r.volPct,0)+'%ile';
  document.getElementById('cardVolState').textContent = r.volPct>70?'HIGH':r.volPct<30?'LOW':'NORMAL';
  document.getElementById('cardRange').textContent  = fmt(hi-lo, asset.decimals>3?4:2);
  document.getElementById('cardRangePct').textContent = fmt(lo>0?(hi-lo)/lo*100:0,2)+'%';
  document.getElementById('cardRVol').textContent   = fmt(r.rvol,1)+'%';
  document.getElementById('cardVoV').textContent    = fmt(r.vov,2);
  document.getElementById('cardVoVState').textContent = r.vov>5?'UNSTABLE':r.vov<1?'STABLE':'MODERATE';
  document.getElementById('cardVolRatio').textContent = fmt(r.signals.volumeRatio,2)+'x';

  // Vol bar
  const vp=clamp(r.volPct,0,100);
  const bc=vp>80?'#ff3b5c':vp>60?'#ff6b35':vp>40?'#ffcc00':'#00d4ff';
  document.getElementById('volBarFill').style.width=vp+'%';
  document.getElementById('volBarFill').style.background=`linear-gradient(90deg,${bc}88,${bc})`;
  document.getElementById('volRegimeLabel').textContent=vp>80?'EXPLOSIVE':vp>60?'ELEVATED':vp>35?'NORMAL':'COMPRESSED';

  // Signal matrix
  renderSignalMatrix(r, candles);

  // Flow
  const bp=r.signals.buyPressure;
  document.getElementById('flowBuy').style.width=(bp*100)+'%';
  document.getElementById('flowSell').style.width=((1-bp)*100)+'%';
  document.getElementById('flowBuyPct').textContent=(bp*100).toFixed(1)+'%';
  document.getElementById('flowSellPct').textContent=((1-bp)*100).toFixed(1)+'%';

  drawSparkline(candles, r);
  renderWarnings(r, ticker, sym);
}

function renderSignalMatrix(r, candles) {
  const closes=candles.map(c=>parseFloat(c[4]));
  const rsi=calcRSI(closes,14);
  const macd=calcMACDHist(closes);
  const stoch=calcStoch(candles,14);

  const signals=[
    {name:'Trend (EMA 9/21)',   val:clamp((r.ema9-r.ema21)/(r.ema21||1)*5000,-100,100), label:r.ema9>r.ema21?'BULLISH':'BEARISH', color:r.ema9>r.ema21?'var(--bull)':'var(--bear)'},
    {name:'Momentum ROC(5)',    val:clamp(r.signals.roc5*20,-100,100), label:fmt(r.signals.roc5,2)+'%', color:r.signals.roc5>0?'var(--bull)':'var(--bear)'},
    {name:'Momentum ROC(20)',   val:clamp(r.signals.roc20*5,-100,100), label:fmt(r.signals.roc20,2)+'%', color:r.signals.roc20>0?'var(--bull)':'var(--bear)'},
    {name:'RSI(14)',            val:rsi-50, label:fmt(rsi,1), color:rsi>70?'var(--bear)':rsi<30?'var(--bull)':'var(--neutral)'},
    {name:'MACD Histogram',     val:clamp(macd*500,-100,100), label:macd>0?'POS':'NEG', color:macd>0?'var(--bull)':'var(--bear)'},
    {name:'Stochastic(14)',     val:stoch-50, label:fmt(stoch,1), color:stoch>80?'var(--bear)':stoch<20?'var(--bull)':'var(--neutral)'},
    {name:'Vol Percentile',     val:r.volPct-50, label:r.volPct.toFixed(0)+'%ile', color:r.volPct>70?'var(--bear)':'var(--accent)'},
    {name:'Volume Ratio',       val:clamp((r.signals.volumeRatio-1)*50,-100,100), label:fmt(r.signals.volumeRatio,2)+'x', color:r.signals.volumeRatio>2?'var(--accent2)':'var(--text2)'},
    {name:'Buy Pressure',       val:(r.signals.buyPressure-0.5)*200, label:(r.signals.buyPressure*100).toFixed(0)+'%', color:r.signals.buyPressure>0.6?'var(--bull)':r.signals.buyPressure<0.4?'var(--bear)':'var(--neutral)'},
  ];

  document.getElementById('signalRows').innerHTML = signals.map(s=>{
    const pct=50+s.val/2;
    const left=s.val<0?pct+'%':'50%';
    const width=Math.abs(s.val/2)+'%';
    return `<div class="signal-row">
      <span class="signal-name">${s.name}</span>
      <div class="signal-bar-wrap">
        <div class="signal-bar-center"></div>
        <div class="signal-bar-fill" style="left:${left};width:${width};background:${s.color};"></div>
      </div>
      <span class="signal-val" style="color:${s.color};">${s.label}</span>
    </div>`;
  }).join('');
}

// ── SPARKLINE ─────────────────────────────────────────────────────
function drawSparkline(candles, r) {
  const canvas=document.getElementById('sparklineCanvas');
  const ctx=canvas.getContext('2d');
  const dpr=window.devicePixelRatio||1;
  const W=canvas.offsetWidth||300;
  const H=80;
  canvas.width=W*dpr; canvas.height=H*dpr;
  canvas.style.width=W+'px'; canvas.style.height=H+'px';
  ctx.scale(dpr,dpr);
  ctx.clearRect(0,0,W,H);

  const slice=candles.slice(-60);
  const closes=slice.map(c=>parseFloat(c[4]));
  const n=closes.length;
  if(n<5) return;

  const mn=Math.min(...closes), mx=Math.max(...closes);
  const rng=mx-mn||1;
  const pad=6;
  const xOf=i=>pad+(i/(n-1))*(W-2*pad);
  const yOf=v=>H-pad-((v-mn)/rng)*(H-2*pad);

  const trendColor=r.regime.toLowerCase().includes('bear')?'#ff3b5c':r.regime.toLowerCase().includes('bull')||r.regime.toLowerCase().includes('explosive')?'#39ff14':'#00d4ff';

  // Area fill
  const grad=ctx.createLinearGradient(0,0,0,H);
  grad.addColorStop(0,trendColor+'55');
  grad.addColorStop(1,trendColor+'00');
  ctx.beginPath();
  ctx.moveTo(xOf(0),yOf(closes[0]));
  for(let i=1;i<n;i++) ctx.lineTo(xOf(i),yOf(closes[i]));
  ctx.lineTo(xOf(n-1),H); ctx.lineTo(xOf(0),H); ctx.closePath();
  ctx.fillStyle=grad; ctx.fill();

  // Price line
  ctx.beginPath();
  ctx.moveTo(xOf(0),yOf(closes[0]));
  for(let i=1;i<n;i++) ctx.lineTo(xOf(i),yOf(closes[i]));
  ctx.strokeStyle=trendColor; ctx.lineWidth=1.5; ctx.stroke();

  // ATR bands
  const lastC=closes[n-1];
  const uY=yOf(lastC+r.atr), lY=yOf(lastC-r.atr);
  if(uY>0&&lY<H) {
    ctx.setLineDash([3,5]); ctx.strokeStyle='rgba(255,255,255,0.2)'; ctx.lineWidth=1;
    ctx.beginPath(); ctx.moveTo(0,uY); ctx.lineTo(W,uY); ctx.stroke();
    ctx.beginPath(); ctx.moveTo(0,lY); ctx.lineTo(W,lY); ctx.stroke();
    ctx.setLineDash([]);
  }

  // Last dot
  ctx.beginPath(); ctx.arc(xOf(n-1),yOf(lastC),3.5,0,Math.PI*2);
  ctx.fillStyle=trendColor; ctx.shadowBlur=10; ctx.shadowColor=trendColor;
  ctx.fill(); ctx.shadowBlur=0;
}

// ── WARNINGS ─────────────────────────────────────────────────────
function renderWarnings(r, ticker, sym) {
  const asset=ASSETS[sym];
  const W=[];
  if(r.volPct>85) W.push({cls:'w-critical',icon:'🔴',label:'EXTREME VOLATILITY',text:`Vol at ${r.volPct.toFixed(0)}th percentile — historically high. Wider spreads and slippage expected.`});
  if(r.volPct<15) W.push({cls:'w-info',icon:'🔵',label:'VOL COMPRESSION',text:`Vol in bottom ${r.volPct.toFixed(0)}%ile — coiling. Direction uncertain. Wait for breakout confirmation.`});
  if(r.signals.volumeRatio>3) W.push({cls:'w-warning',icon:'🟡',label:'VOLUME SURGE',text:`Volume ${r.signals.volumeRatio.toFixed(1)}x above average. Possible institutional activity.`});
  if(r.vov>8) W.push({cls:'w-warning',icon:'⚠',label:'VOL-OF-VOL SPIKE',text:`Volatility of volatility: ${r.vov.toFixed(1)} — regime unstable. Do not size assuming current vol persists.`});
  if(r.regime==='EXPLOSIVE BREAKOUT') W.push({cls:'w-critical',icon:'💥',label:'BREAKOUT IN PROGRESS',text:'All conditions aligned: vol expansion + volume surge + momentum. High-velocity move underway.'});
  if(r.signals.buyPressure>0.72) W.push({cls:'w-positive',icon:'🟢',label:'STRONG BUY PRESSURE',text:`Taker buy ratio ${(r.signals.buyPressure*100).toFixed(0)}% — aggressive buyers dominant.`});
  if(r.signals.buyPressure<0.35) W.push({cls:'w-critical',icon:'🔴',label:'STRONG SELL PRESSURE',text:`Taker sell ratio ${((1-r.signals.buyPressure)*100).toFixed(0)}% — distribution pressure detected.`});
  if(!W.length) W.push({cls:'w-info',icon:'✅',label:'NO ALERTS',text:`No significant anomalies for ${asset.name}. Normal operating conditions.`});

  document.getElementById('warningItems').innerHTML=W.map(w=>
    `<div class="warning-item ${w.cls}">
      <span class="warning-icon">${w.icon}</span>
      <div><div class="warning-label">${w.label}</div><div class="warning-text">${w.text}</div></div>
    </div>`
  ).join('');

  W.filter(w=>w.cls==='w-critical').forEach(w=>addAlert(`[${asset.name}] ${w.label}`,'critical'));
}

// ── ALL ASSETS GRID ───────────────────────────────────────────────
function renderAllAssetsGrid() {
  const loaded=ASSET_KEYS.filter(k=>state.candles[k]&&state.tickers[k]);
  document.getElementById('allAssetsGrid').innerHTML=loaded.map(sym=>{
    const t=state.tickers[sym], c=state.candles[sym], a=ASSETS[sym];
    const r=detectRegime(c,t);
    const price=parseFloat(t.lastPrice), ch=parseFloat(t.priceChangePercent);
    const rl=r.regime.toLowerCase();
    let pc='ranging';
    if(rl.includes('bull')||rl.includes('explosive'))pc='bull';
    else if(rl.includes('bear'))pc='bear';
    else if(rl.includes('transit'))pc='transitioning';
    else if(rl.includes('chop')||rl.includes('elevated'))pc='volatile';
    const pStr=price>100?price.toLocaleString(undefined,{minimumFractionDigits:2,maximumFractionDigits:2}):fmtP(price,a.decimals);
    return `<div class="asset-card" style="cursor:pointer;" onclick="switchAsset('${sym}',null)">
      <div class="asset-header">
        <div class="asset-name-block"><div class="asset-symbol">${a.name}</div><div class="asset-full">${a.full}</div></div>
        <div class="asset-price-block">
          <div class="asset-price">$${pStr}</div>
          <div class="asset-change ${ch>0?'up':ch<0?'down':'flat'}">${ch>=0?'+':''}${ch.toFixed(2)}%</div>
        </div>
      </div>
      <div style="padding:8px 14px;display:flex;align-items:center;gap:8px;flex-wrap:wrap;">
        <div class="regime-pill ${pc}">${r.regime}</div>
        <span style="font-size:10px;color:var(--text2);">Vol <strong style="color:var(--accent)">${r.volPct.toFixed(0)}%ile</strong></span>
        <span style="font-size:10px;color:var(--text2);">ATR <strong style="color:#fff">${fmt(r.atrPct,3)}%</strong></span>
        <span style="font-size:10px;color:var(--text2);">RVol <strong style="color:#fff">${r.rvol.toFixed(1)}%</strong></span>
      </div>
    </div>`;
  }).join('');
}

// ── VOL HEATMAP ───────────────────────────────────────────────────
function renderVolHeatmap() {
  const container=document.getElementById('volHeatmap');
  const loaded=ASSET_KEYS.filter(k=>state.candles[k]);
  if(!loaded.length){container.innerHTML='<div style="color:var(--text2);font-size:10px;padding:12px;">No data</div>';return;}

  const cells=[];
  loaded.forEach(sym=>{
    const candles=state.candles[sym];
    for(let d=6;d>=0;d--){
      const sl=candles.slice(-(d+1)*96,d===0?undefined:-d*96);
      const v=sl.length>=5?computeRVol(sl,Math.min(sl.length-1,20)):0;
      cells.push({sym,d,v});
    }
  });

  const maxV=Math.max(...cells.map(c=>c.v),1);
  container.innerHTML='';
  container.style.gridTemplateColumns=`repeat(7,1fr)`;

  // Day headers
  ['D-6','D-5','D-4','D-3','D-2','D-1','TODAY'].forEach(d=>{
    const el=document.createElement('div');
    el.style.cssText='font-size:8px;color:var(--text2);text-align:center;';
    el.textContent=d; container.appendChild(el);
  });

  loaded.forEach(sym=>{
    cells.filter(c=>c.sym===sym).forEach(c=>{
      const ratio=c.v/maxV;
      const r2=Math.round(ratio*255),g2=Math.round((1-ratio)*120);
      const el=document.createElement('div');
      el.className='heatmap-cell';
      el.style.background=`rgb(${r2},${g2},40)`;
      el.style.opacity=0.4+ratio*0.6;
      el.title=`${ASSETS[sym].name}: ${c.v.toFixed(1)}%`;
      el.textContent=c.v>0?c.v.toFixed(0):'—';
      container.appendChild(el);
    });
  });
}

// ── CORRELATION MATRIX ────────────────────────────────────────────
function renderCorrMatrix() {
  const keys=ASSET_KEYS.filter(k=>state.candles[k]);
  const n=Math.min(keys.length,6);
  const useKeys=keys.slice(0,n);
  const shorts=useKeys.map(k=>ASSETS[k].name.slice(0,3));

  const returns=useKeys.map(k=>{
    const cl=state.candles[k].slice(-32).map(c=>parseFloat(c[4]));
    const r=[];
    for(let i=1;i<cl.length;i++) if(cl[i-1]>0) r.push(Math.log(cl[i]/cl[i-1]));
    return r;
  });

  const container=document.getElementById('corrMatrix');
  container.style.gridTemplateColumns=`repeat(${n+1},1fr)`;
  container.innerHTML='';

  container.appendChild(Object.assign(document.createElement('div'),{className:'corr-header',textContent:''}));
  shorts.forEach(s=>{const el=document.createElement('div');el.className='corr-header';el.textContent=s;container.appendChild(el);});

  useKeys.forEach((_,i)=>{
    const el=document.createElement('div');el.className='corr-header';el.textContent=shorts[i];container.appendChild(el);
    useKeys.forEach((_2,j)=>{
      const corr=i===j?1:pearsonCorr(returns[i],returns[j]);
      const intensity=Math.abs(corr);
      const r2=corr>0?Math.round(20+intensity*50):Math.round(20+intensity*200);
      const g2=corr>0?Math.round(20+intensity*180):Math.round(20+intensity*30);
      const cell=document.createElement('div');
      cell.className='corr-cell';
      cell.style.background=`rgba(${r2},${g2},20,${0.2+intensity*0.5})`;
      cell.style.color=corr>0.5?'var(--bull)':corr<-0.5?'var(--bear)':'var(--text)';
      cell.textContent=corr.toFixed(2);
      container.appendChild(cell);
    });
  });
}

// ── VOL TABLE ─────────────────────────────────────────────────────
function renderVolTable() {
  document.getElementById('volTableBody').innerHTML=
    ASSET_KEYS.filter(k=>state.candles[k]&&state.tickers[k]).map(sym=>{
      const r=detectRegime(state.candles[sym],state.tickers[sym]);
      const a=ASSETS[sym];
      const rl=r.regime.toLowerCase();
      const col=rl.includes('bull')?'var(--bull)':rl.includes('bear')||rl.includes('extreme')?'var(--bear)':rl.includes('explosive')?'var(--accent2)':rl.includes('compress')?'var(--accent)':'var(--neutral)';
      return `<tr>
        <td style="color:#fff;font-weight:700;">${a.name}</td>
        <td style="color:${r.atrPct>1?'var(--accent2)':'var(--text)'};">${fmt(r.atrPct,3)}%</td>
        <td style="color:${r.rvol>60?'var(--bear)':r.rvol>30?'var(--neutral)':'var(--bull)'};">${r.rvol.toFixed(1)}%</td>
        <td style="color:${r.volPct>70?'var(--bear)':r.volPct<30?'var(--accent)':'var(--text)'};">${r.volPct.toFixed(0)}th</td>
        <td style="color:${col};font-size:9px;">${r.regime}</td>
      </tr>`;
    }).join('');
}

// ── BREADTH DONUT ─────────────────────────────────────────────────
function renderBreadth() {
  const loaded=ASSET_KEYS.filter(k=>state.candles[k]&&state.tickers[k]);
  const regimes=loaded.map(k=>detectRegime(state.candles[k],state.tickers[k]));
  let bull=0,bear=0,ranging=0,trans=0;
  regimes.forEach(r=>{
    const rl=r.regime.toLowerCase();
    if(rl.includes('bull')||rl.includes('explosive'))bull++;
    else if(rl.includes('bear'))bear++;
    else if(rl.includes('transit')||rl.includes('chop'))trans++;
    else ranging++;
  });
  const total=regimes.length||1;

  const canvas=document.getElementById('breadthDonut');
  const ctx=canvas.getContext('2d');
  canvas.width=100; canvas.height=100;
  ctx.clearRect(0,0,100,100);

  const data=[
    {v:bull,color:'#39ff14',label:'Bullish'},
    {v:bear,color:'#ff3b5c',label:'Bearish'},
    {v:ranging,color:'#ffcc00',label:'Ranging'},
    {v:trans,color:'#00d4ff',label:'Transition'},
  ];

  let start=-Math.PI/2;
  data.forEach(d=>{
    if(!d.v)return;
    const angle=(d.v/total)*Math.PI*2;
    ctx.beginPath();ctx.moveTo(50,50);
    ctx.arc(50,50,45,start,start+angle);
    ctx.closePath();ctx.fillStyle=d.color;ctx.fill();
    start+=angle;
  });
  ctx.beginPath();ctx.arc(50,50,28,0,Math.PI*2);
  ctx.fillStyle='#0a0f1e';ctx.fill();
  ctx.fillStyle='#fff';ctx.font='bold 14px monospace';
  ctx.textAlign='center';ctx.textBaseline='middle';
  ctx.fillText(total,50,50);

  document.getElementById('breadthLegend').innerHTML=data.map(d=>
    `<div class="legend-item">
      <div class="legend-dot" style="background:${d.color};"></div>
      <span>${d.label}</span>
      <span class="legend-pct" style="color:${d.color};">${((d.v/total)*100).toFixed(0)}%</span>
    </div>`
  ).join('');
}

// ── RISK GAUGE ────────────────────────────────────────────────────
function renderRiskGauge() {
  const loaded=ASSET_KEYS.filter(k=>state.candles[k]);
  if(!loaded.length)return;
  const regimes=loaded.map(k=>detectRegime(state.candles[k],state.tickers[k]||{}));
  const avgVolPct=mean(regimes.map(r=>r.volPct));
  const avgRVol=mean(regimes.map(r=>r.rvol));
  const riskScore=clamp((avgVolPct*0.5+avgRVol*0.5),0,100);

  const canvas=document.getElementById('riskGauge');
  const ctx=canvas.getContext('2d');
  const dpr=window.devicePixelRatio||1;
  const W=(canvas.offsetWidth||280);
  const H=160;
  canvas.width=W*dpr; canvas.height=H*dpr;
  canvas.style.width=W+'px'; canvas.style.height=H+'px';
  ctx.scale(dpr,dpr);
  ctx.clearRect(0,0,W,H);

  const cx=W/2, cy=H-20, R=Math.min(cx-20,110);

  const zones=[
    {s:-Math.PI,e:-Math.PI*0.5,color:'#39ff14'},
    {s:-Math.PI*0.5,e:-Math.PI*0.1,color:'#ffcc00'},
    {s:-Math.PI*0.1,e:Math.PI*0.3,color:'#ff6b35'},
    {s:Math.PI*0.3,e:0,color:'#ff3b5c'},
  ];
  zones.forEach(z=>{
    if(z.e===0)return;
    ctx.beginPath();ctx.arc(cx,cy,R,z.s,z.e);
    ctx.strokeStyle=z.color;ctx.lineWidth=14;ctx.lineCap='round';ctx.stroke();
  });

  const angle=-Math.PI+(riskScore/100)*Math.PI;
  const nx=cx+Math.cos(angle)*(R-6), ny=cy+Math.sin(angle)*(R-6);
  ctx.beginPath();ctx.moveTo(cx,cy);ctx.lineTo(nx,ny);
  ctx.strokeStyle='#fff';ctx.lineWidth=2.5;ctx.lineCap='round';ctx.stroke();
  ctx.beginPath();ctx.arc(cx,cy,5,0,Math.PI*2);ctx.fillStyle='#fff';ctx.fill();

  const rl=riskScore>75?'EXTREME':riskScore>55?'HIGH':riskScore>35?'MEDIUM':'LOW';
  const rc=riskScore>75?'#ff3b5c':riskScore>55?'#ff6b35':riskScore>35?'#ffcc00':'#39ff14';
  ctx.fillStyle=rc;ctx.font=`bold ${W*0.06}px 'Syne',sans-serif`;
  ctx.textAlign='center';ctx.textBaseline='middle';
  ctx.fillText(rl+' RISK',cx,cy-R*0.45);
  ctx.fillStyle='#fff';ctx.font=`bold ${W*0.1}px 'Space Mono',monospace`;
  ctx.fillText(riskScore.toFixed(0),cx,cy-R*0.15);
}

// ── ALERTS ────────────────────────────────────────────────────────
function addAlert(msg,type='info'){
  const time=new Date().toTimeString().slice(0,8);
  state.alerts.unshift({msg,type,time});
  if(state.alerts.length>30)state.alerts.pop();
  renderAlerts();
  if(type==='critical')showToast(msg);
}

function renderAlerts(){
  const el=document.getElementById('alertsLog');
  if(!state.alerts.length){el.innerHTML='<div style="color:var(--text2);font-size:10px;padding:4px 0;">No alerts yet. Data will appear after first load.</div>';return;}
  el.innerHTML=state.alerts.slice(0,12).map(a=>{
    const col=a.type==='critical'?'var(--bear)':a.type==='warn'?'var(--neutral)':'var(--accent)';
    return `<div style="display:flex;gap:10px;align-items:flex-start;padding:5px 0;border-bottom:1px solid var(--border);">
      <span style="color:var(--text2);font-size:9px;flex-shrink:0;">${a.time}</span>
      <span style="font-size:10px;color:${col};">${a.msg}</span>
    </div>`;
  }).join('');
}

function showToast(msg){
  const t=document.getElementById('toast');
  t.textContent=msg;t.classList.add('show');
  setTimeout(()=>t.classList.remove('show'),4000);
}

// ── SWITCH ASSET ──────────────────────────────────────────────────
function switchAsset(sym, btnEl) {
  state.activeAsset=sym;
  document.querySelectorAll('.tab-btn').forEach((b,i)=>{
    b.classList.toggle('active', ASSET_KEYS[i]===sym);
  });
  renderActiveAsset();
}

// ── INIT ──────────────────────────────────────────────────────────
async function init() {
  renderAlerts();
  addAlert('VEGA initialising — connecting to Binance API...','info');
  await fetchAllData();
  // Auto-refresh every 30s
  if(autoRefreshTimer)clearInterval(autoRefreshTimer);
  autoRefreshTimer=setInterval(fetchAllData,30000);
  // Redraw gauge on resize
  window.addEventListener('resize',()=>{
    if(Object.keys(state.candles).length)renderRiskGauge();
  });
}

document.addEventListener('DOMContentLoaded',init);
</script>
</body>
</html>
