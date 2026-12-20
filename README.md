To develop a smart waste management system using virtual sensor to simulate a waste level percentages and also develop a shortest  route plan using dijiktras algorithm to pick up a wastes using the high level percentages on the map. 




// ---------------- CONFIG ----------------
const API = {
  bins: "http://localhost:3000/api/bins",
  schedules: "http://localhost:3000/api/schedules",
  settings: "http://localhost:3000/api/settings",
};

const MAX_CAPACITY_KG = 25; // keep consistent with backend
let map, markers = {}, chart;
let currentSettings = { criticalFillPercent: 80, refreshSeconds: 30 };
let refreshTimer;

// ---------------- HELPERS ----------------
function $(sel) { return document.querySelector(sel); }
function $all(sel) { return Array.from(document.querySelectorAll(sel)); }

function getPercent(bin) {
  return Math.min(100, Math.round((bin.weight / MAX_CAPACITY_KG) * 100));
}
function getColor(p) { return p >= 80 ? "red" : p >= 50 ? "orange" : "green"; }

async function safeFetch(url) {
  try {
    const res = await fetch(url);
    if (!res.ok) throw new Error(`Network error: ${res.status}`);
    return await res.json();
  } catch (err) {
    console.error("Fetch failed:", url, err);
    if (url.includes("/bins") || url.includes("/schedules")) return [];
    return {};
  }
}

// ---------------- SECTION HANDLER ----------------
function showSection(id, el) {
  $all("section").forEach(s => s.classList.remove("active"));
  document.getElementById(id).classList.add("active");
  $all(".sidebar button").forEach(b => b.classList.remove("active"));
  el.classList.add("active");

  if (id === "map") refreshMap();
  if (id === "route") planRoute();
  if (id === "analytics") loadAnalytics();
  if (id === "schedule") loadSchedules();
}

// ---------------- DASHBOARD KPIs ----------------
async function loadKpis() {
  const bins = await safeFetch(API.bins);
  if (!bins.length) return;

  const total = bins.length;
  const avg = Math.round(bins.reduce((s, b) => s + getPercent(b), 0) / Math.max(1, total));
  const critical = bins.filter(b => getPercent(b) >= currentSettings.criticalFillPercent).length;

  const schedules = await safeFetch(API.schedules);
  const next = schedules.find(s => s.status !== "completed");

  $("#kpiTotal").innerText = total;
  $("#kpiAvg").innerText = avg + "%";
  $("#kpiCritical").innerText = critical;
  $("#kpiNext").innerText = next ? `${next.binId} • ${next.date} ${next.window}` : "—";
}

// ---------------- MAP ----------------
function initMap() {
  if (map) return;
  map = L.map("mapEl").setView([11.03, 78.03], 14);
  L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png").addTo(map);
}

async function refreshMap() {
  initMap();

  // force resize in case section was hidden
  setTimeout(() => { map.invalidateSize(); }, 200);

  const bins = await fetch(API.bins).then(r => r.json());
  bins.forEach(bin => {
    const p = getPercent(bin), color = getColor(p);
    if (markers[bin.id]) {
      markers[bin.id].setLatLng([bin.lat, bin.lng]);
      markers[bin.id].setStyle({ color, fillColor: color });
      markers[bin.id].bindPopup(
        `<b>${bin.id}</b><br>Weight: ${bin.weight} kg<br>Fill: ${p}%`
      );
    } else {
      const m = L.circleMarker([bin.lat, bin.lng], {
        radius: 10, color, fillColor: color, fillOpacity: 0.9
      }).addTo(map);
      m.bindPopup(
        `<b>${bin.id}</b><br>Weight: ${bin.weight} kg<br>Fill: ${p}%`
      );
      markers[bin.id] = m;
    }
  });
}

// ---------------- ROUTE PLANNING ----------------
async function planRoute() {
  const bins = await safeFetch(API.bins);
  if (!bins.length) return;

  const threshold = Number(document.getElementById("routeThreshold").value || 80);
  const selected = bins.filter(b => getPercent(b) >= threshold);
  const depot = { id: "DEPOT", lat: 11.0305, lng: 78.0305 };

  let current = depot;
  const unvisited = [...selected];
  const order = ["DEPOT"];
  let totalDist = 0;
  const d = (a, b) => Math.hypot(a.lat - b.lat, a.lng - b.lng);

  while (unvisited.length) {
    unvisited.sort((a, b) => d(current, a) - d(current, b));
    const next = unvisited.shift();
    totalDist += d(current, next);
    order.push(next.id);
    current = next;
  }

  totalDist += d(current, depot);
  order.push("DEPOT");

  document.getElementById("routeOutput").textContent =
    `Planned Route (≥${threshold}%):\n` +
    order.join(" → ") +
    `\nTotal Distance (approx): ${totalDist.toFixed(3)} units`;
}

// ---------------- SCHEDULES ----------------
async function loadSchedules() {
  const tbody = document.querySelector("#scheduleTable tbody");
  tbody.innerHTML = "";
  const rows = await safeFetch(API.schedules);
  if (!rows.length) return;

  rows.forEach(r => {
    const tr = document.createElement("tr");
    tr.innerHTML = `
      <td>${r.id}</td>
      <td>${r.binId}</td>
      <td>${r.date}</td>
      <td>${r.window}</td>
      <td>${r.status}</td>
      <td>${
        r.status !== "completed"
          ? `<button data-id="${r.id}" class="complete">Complete</button>`
          : "—"
      }</td>
    `;
    tbody.appendChild(tr);
  });

  tbody.querySelectorAll("button.complete").forEach(btn =>
    btn.addEventListener("click", async (e) => {
      const id = e.target.getAttribute("data-id");
      await fetch(`${API.schedules}/${id}/complete`, { method: "POST" });
      loadSchedules();
      loadKpis();
      refreshMap();
    })
  );
}

// ---------------- ANALYTICS ----------------
async function loadAnalytics() {
  const bins = await safeFetch(API.bins);
  if (!bins.length) return;

  const labels = bins.map(b => b.id);
  const data = bins.map(b => getPercent(b));
  const ctx = document.getElementById("binChart");
  if (chart) chart.destroy();
  chart = new Chart(ctx, {
    type: "bar",
    data: { labels, datasets: [{ label: "Bin Fill Level (%)", data, backgroundColor: "#2b7cff" }] },
    options: { scales: { y: { beginAtZero: true, max: 100 } } }
  });
}

// ---------------- SETTINGS ----------------
async function initSettings() {
  const s = await safeFetch(API.settings);
  if (!s) return;
  currentSettings = s;
  const form = document.getElementById("settingsForm");

  form.criticalFillPercent.value = s.criticalFillPercent;
  form.refreshSeconds.value = s.refreshSeconds;
  form.theme.value = s.theme || "light";

  document.documentElement.setAttribute("data-theme", s.theme || "light");

  form.addEventListener("submit", async (e) => {
    e.preventDefault();
    const payload = {
      criticalFillPercent: Number(form.criticalFillPercent.value),
      refreshSeconds: Number(form.refreshSeconds.value),
      theme: form.theme.value,
    };
    const updated = await fetch(API.settings, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(payload)
    }).then(r => r.json());

    currentSettings = updated;
    document.documentElement.setAttribute("data-theme", updated.theme);
    loadKpis();
    startAutoRefresh(); // restart with new refresh interval
  });
}

// ---------------- AUTO REFRESH ----------------
function startAutoRefresh() {
  if (refreshTimer) clearInterval(refreshTimer);
  refreshTimer = setInterval(async () => {
    await loadKpis();
    await refreshMap();
    if ($("#analytics").classList.contains("active")) loadAnalytics();
  }, currentSettings.refreshSeconds * 1000);
}

// ---------------- INIT ----------------
window.addEventListener("DOMContentLoaded", async () => {
  await initSettings();
  await loadKpis();
  refreshMap();
  loadSchedules();
  // Don't load analytics here → only load when analytics tab is active
  document.getElementById("btnPlan").addEventListener("click", planRoute);
  startAutoRefresh();
});
<!DOCTYPE html>
 <html lang="en">
 <head>
 <meta charset="UTF-8" />
 <meta name="viewport" content="width=device-width, initial-scale=1" />
 <title>SmartWaste Dashboard</title>
 <link rel="stylesheet" href="styles.css" />
 <!-- Leaflet -->
 <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
 <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
 <!-- Chart.js -->
 <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
 </head>
 <body>
 <aside class="sidebar">
 <div class="brand">SmartWaste</div>
 <nav>
 <button class="active" onclick="showSection('dashboard', 
this)">Dashboard</button>
 <button onclick="showSection('map', this)">Live Map</button>
 <button onclick="showSection('route', this)">Route Planning</button>
 <button onclick="showSection('schedule', this)">Schedules</button>
 <button onclick="showSection('analytics', this)">Analytics</button>
 <button onclick="showSection('settings', this)">Settings</button>
 </nav>
 <div class="user">
 <div class="name">Shambavi </div>
<div class="role">Operations Manager</div>
<div class="name">Sharifa</div>
<div class="role">Design Manager</div>
 </div>
 </aside>
 <main class="main">
 <!-- Dashboard -->
 <section id="dashboard" class="active">
 <h1>Dashboard</h1>
 <p>Welcome to SmartWaste. Monitor bin status, plan routes, and manage 
schedules.</p>
 <div class="kpis">
 <div class="card"><div class="label">Total Bins</div><div id="kpiTotal"
 class="value">0</div></div>
 <div class="card"><div class="label">Avg Fill</div><div id="kpiAvg"
 class="value">0%</div></div>
 <div class="card"><div class="label">Critical Bins</div><div
 id="kpiCritical" class="value">0</div></div>
 <div class="card"><div class="label">Next Pickup</div><div id="kpiNext"
 class="value">-</div></div>
 </div>
 </section>
 <!-- Map -->
 <section id="map">
 <h2>Live Bin Map</h2>
 <div id="mapEl"></div>
 </section>
 <!-- Route Planning -->
<section id="route">
  <h2>Route Planning</h2>
  <div class="controls">
    <label>
      Threshold (%) 
      <input type="number" id="routeThreshold" min="0" max="100" value="80" />
    </label>
    <button id="btnPlan">Plan Route</button>
  </div>
  <pre id="routeOutput" class="mono"></pre>
</section>

 <!-- Schedules -->
 <section id="schedule">
 <h2>Schedules</h2>
 <table id="scheduleTable">
 <thead><tr><th>ID</th><th>Bin</th><th>Date</th><th>Window</th><th>Status</th><th>Action</th></tr></thead>
 <tbody></tbody>
 </table>
 </section>
<!-- Analytics -->
 <section id="analytics">
 <h2>Analytics</h2>
 <canvas id="binChart"></canvas>
 </section>
 <!-- Settings -->
 <section id="settings">
 <h2>Settings</h2>
 <form id="settingsForm">
 <div class="grid">
 <label>Critical Fill (%)
 <input type="number" name="criticalFillPercent" min="0" max="100" />
 </label>
 <label>Refresh (seconds)
 <input type="number" name="refreshSeconds" min="5" />
 </label>
 <label>Theme
 <select name="theme">
 <option value="light">Light</option>
 <option value="dark">Dark</option>
 </select>
 </label>
 </div>
 <button type="submit">Save Settings</button>
 </form>
 </section>
 </main>
 <script src="app.js" defers></script>
 </body>
 </html>
 :root {
  --bg: #f7f9fc;
  --surface: #ffffff;
  --text: #0f172a;
  --muted: #64748b;
  --brand: #2b7cff;
  --border: #e2e8f0;
}

[data-theme="dark"] {
  --bg: #0b1220;
  --surface: #0f172a;
  --text: #e5e7eb;
  --muted: #94a3b8;
  --brand: #60a5fa;
  --border: #1f2937;
}

* { box-sizing: border-box; }

body {
  margin: 0;
  font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Arial;
  background: var(--bg);
  color: var(--text);
  display: flex;
  min-height: 100vh;
}

.sidebar {
  width: 240px;
  background: var(--surface);
  border-right: 1px solid var(--border);
  padding: 16px;
  display:flex;
  flex-direction:column;
}

.brand {
  font-weight: 800;
  color: var(--brand);
  font-size: 20px;
  margin-bottom: 12px;
}

.sidebar nav {
  display:flex;
  flex-direction:column;
  gap:8px;
}

.sidebar button {
  text-align:left;
  border:1px solid var(--border);
  background: transparent;
  padding:10px 12px;
  border-radius:12px;
  cursor:pointer;
  color: var(--text); 
}

.sidebar button.active,
.sidebar button:hover {
  background: rgba(43,124,255,0.08);
  border-color: rgba(43,124,255,0.25);
  color: var(--brand);
}

.user {
  margin-top:auto;
  font-size:12px;
  color: var(--muted);
}

.user .name {
  font-weight:600;
  color: var(--text);
}

.main {
  flex: 1;
  padding: 20px;
  overflow: auto;
}

section { display:none; }
section.active { display:block; }

.kpis {
  display:grid;
  grid-template-columns: repeat(4, minmax(160px, 1fr));
  gap: 12px;
}

.card {
  background: var(--surface);
  border:1px solid var(--border);
  border-radius:16px;
  padding:16px;
}

.card .label {
  color: var(--muted);
  font-size: 12px;
}

.card .value {
  font-size: 24px;
  font-weight: 800;
  margin-top: 6px;
}

#mapEl {
  width:100%;
  height:100vh;
  border-radius:16px;
  border:1px solid var(--border);
}

.controls {
  display:flex;
  gap:12px;
  align-items:center;
  margin-bottom:8px;
}

.mono {
  background: var(--surface);
  border:1px solid var(--border);
  border-radius:12px;
  padding:12px;
  white-space:pre-wrap;
}

#scheduleTable {
  width:100%;
  border-collapse: collapse;
  background: var(--surface);
  border-radius:12px;
  overflow:hidden;
  border:1px solid var(--border);
}

#scheduleTable th,
#scheduleTable td {
  padding:10px;
  border-bottom:1px solid var(--border);
  text-align:left;
}

#scheduleTable tbody tr:hover {
  background: rgba(43,124,255,0.06);
}

#settings .grid {
  display:grid;
  grid-template-columns: repeat(3, minmax(220px, 1fr));
  gap:12px;
}

#settings input,
#settings select {
  width:100%;
  padding:10px;
  border-radius:10px;
  border:1px solid var(--border);
  background: var(--surface); 
  color: var(--text);
}

#settings button {
  margin-top: 10px;
  padding:10px 14px;
  border-radius:10px;
  border:1px solid var(--border);
  background: var(--brand);
  color:white;
  cursor:pointer;
}
