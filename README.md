<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Trip Route Tracker</title>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.css">
<style>
  html, body, #map { height: 100%; margin: 0; font-family: Arial, Helvetica, sans-serif; }
  #panel {
    position: absolute; top: 10px; left: 10px; z-index: 1000;
    background: #fff; padding: 10px 12px; border-radius: 8px; max-width: 250px;
    box-shadow: 0 2px 8px rgba(0,0,0,.3); font-size: 14px;
  }
  #panel b { font-size: 15px; }
  #status { margin: 6px 0; color: #333; }
  button {
    margin: 4px 6px 0 0; padding: 7px 12px; border: 0; border-radius: 5px;
    background: #1a73e8; color: #fff; font-size: 14px; cursor: pointer;
  }
  button#resetBtn { background: #6b6b6b; }
  button:disabled { background: #bbb; cursor: default; }
  .pin {
    background: #1a73e8; color: #fff; border: 2px solid #fff; border-radius: 50%;
    width: 24px; height: 24px; line-height: 24px; text-align: center;
    font-weight: bold; font-size: 13px; box-shadow: 0 1px 4px rgba(0,0,0,.4);
  }
</style>
</head>
<body>

<div id="panel">
  <div><b id="trip">Trip</b></div>
  <div id="status">Loading route…</div>
  <button id="startBtn" disabled>Start trip</button>
  <button id="resetBtn" disabled>Reset</button>
</div>

<div id="map"></div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.js"></script>
<script>
/* ------------------------------------------------------------------
   CONFIG
   Paste your OpenRouteService API key below (see the step-by-step guide).
------------------------------------------------------------------- */
const ORS_KEY   = '';
const SPEED_KMH = 40;   // simulated truck speed while running

/* ------------------------------------------------------------------
   URL PARAMETERS (sent from AppSheet)
   o    = loading point   "lat,lng"
   d    = delivery point  "lat,lng"
   v    = current vehicle "lat,lng"   (optional; pin starts here)
   trip = trip id shown in the panel  (optional)
------------------------------------------------------------------- */
const params = new URLSearchParams(location.search);
const $ = id => document.getElementById(id);

let map, routeLine, truck, bounds;
let path = [], cum = [], total = 0;
let dist = 0, seg = 0, running = false, lastT = 0;

/* ---------- helpers ---------- */
function haversine(a, b) {                 // metres between two {lat,lng}
  const R = 6371000, toR = Math.PI / 180;
  const dLat = (b.lat - a.lat) * toR, dLng = (b.lng - a.lng) * toR;
  const x = Math.sin(dLat / 2) ** 2 +
            Math.cos(a.lat * toR) * Math.cos(b.lat * toR) * Math.sin(dLng / 2) ** 2;
  return 2 * R * Math.asin(Math.sqrt(x));
}

function parseLatLng(s) {
  if (!s) return null;
  const [lat, lng] = s.split(',').map(v => Number(v.trim()));
  return (isFinite(lat) && isFinite(lng)) ? { lat, lng } : null;
}

function updateStatus() {
  const left = Math.max(0, total - dist) / 1000;
  $('status').textContent = left > 0
    ? `${left.toFixed(2)} km left · ${(total / 1000).toFixed(1)} km total`
    : 'Arrived at delivery point';
}

/* ---------- map + route ---------- */
function initMap() {
  map = L.map('map').setView([10.5, 123], 12);
  L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
    maxZoom: 19, attribution: '&copy; OpenStreetMap contributors'
  }).addTo(map);
  $('trip').textContent = params.get('trip') ? 'Trip ' + params.get('trip') : 'Trip';
  loadRoute();
}

async function loadRoute() {
  try {
    const o = parseLatLng(params.get('o'));
    const d = parseLatLng(params.get('d'));
    if (!o || !d) throw new Error('Loading or delivery coordinates are missing in the link');
    if (!ORS_KEY || ORS_KEY.startsWith('YOUR_')) throw new Error('OpenRouteService key is not set in the file');

    // OpenRouteService takes [lng, lat] pairs
    const res = await fetch('https://api.openrouteservice.org/v2/directions/driving-car/geojson', {
      method: 'POST',
      headers: {
        'Authorization': ORS_KEY,
        'Content-Type': 'application/json; charset=utf-8',
        'Accept': 'application/json, application/geo+json'
      },
      body: JSON.stringify({ coordinates: [[o.lng, o.lat], [d.lng, d.lat]] })
    });
    if (!res.ok) {
      const t = await res.text();
      throw new Error('Routing failed (' + res.status + '): ' + t.slice(0, 150));
    }
    const data = await res.json();

    // Full road geometry as [lng, lat] -> convert to {lat, lng}
    const coords = data.features[0].geometry.coordinates;
    path = coords.map(c => ({ lat: c[1], lng: c[0] }))
                 .filter((p, i, arr) => i === 0 || haversine(p, arr[i - 1]) > 0);
    if (path.length < 2) throw new Error('Origin and destination are the same');

    // cumulative distance along the route (metres)
    cum = [0];
    for (let i = 1; i < path.length; i++) cum[i] = cum[i - 1] + haversine(path[i - 1], path[i]);
    total = cum[cum.length - 1];

    bounds = L.latLngBounds(path);
    map.fitBounds(bounds, { padding: [30, 30] });

    routeLine = L.polyline(path, { color: '#1a73e8', weight: 6, opacity: 0.85 }).addTo(map);
    L.marker(path[0], {
      icon: L.divIcon({ className: '', html: '<div class="pin">L</div>', iconSize: [24, 24] }),
      title: 'Loading point'
    }).addTo(map);
    L.marker(path[path.length - 1], {
      icon: L.divIcon({ className: '', html: '<div class="pin">D</div>', iconSize: [24, 24] }),
      title: 'Delivery point'
    }).addTo(map);
    truck = L.circleMarker(path[0], {
      radius: 10, color: '#fff', weight: 3, fillColor: '#e53935', fillOpacity: 1
    }).addTo(map);

    // Optional: start the pin at the vehicle's last known GPS position
    const v = parseLatLng(params.get('v'));
    if (v) window.setVehiclePosition(v.lat, v.lng);
    else render();

    $('startBtn').disabled = false;
    $('resetBtn').disabled = false;
    updateStatus();
  } catch (e) {
    $('status').textContent = 'Error: ' + e.message;
  }
}

/* ---------- drawing the current state ---------- */
function render() {
  while (seg < path.length - 2 && cum[seg + 1] <= dist) seg++;   // advance to current segment

  const a = path[seg], b = path[seg + 1];
  const segLen = cum[seg + 1] - cum[seg];
  const f = segLen > 0 ? (dist - cum[seg]) / segLen : 0;
  const pos = { lat: a.lat + (b.lat - a.lat) * f, lng: a.lng + (b.lng - a.lng) * f };

  truck.setLatLng(pos);
  if (!map.getBounds().contains(pos)) map.panTo(pos);

  // The route line now starts at the truck, so the part already driven disappears
  routeLine.setLatLngs([pos, ...path.slice(seg + 1)]);
  updateStatus();
}

/* ---------- animation ---------- */
function tick(t) {
  if (!running) return;
  dist = Math.min(total, dist + ((t - lastT) / 1000) * (SPEED_KMH * 1000 / 3600));
  lastT = t;
  render();
  if (dist >= total) { finish(); return; }
  requestAnimationFrame(tick);
}

function finish() {
  running = false;
  routeLine.setLatLngs([]);                        // line fully gone
  truck.setLatLng(path[path.length - 1]);
  $('startBtn').textContent = 'Replay';
  updateStatus();
}

function start() {
  if (dist >= total) reset();
  running = true;
  lastT = performance.now();
  $('startBtn').textContent = 'Pause';
  requestAnimationFrame(tick);
}

function pause() {
  running = false;
  $('startBtn').textContent = 'Resume';
}

function reset() {
  running = false;
  dist = 0; seg = 0;
  $('startBtn').textContent = 'Start trip';
  routeLine.setLatLngs(path);
  truck.setLatLng(path[0]);
  map.fitBounds(bounds, { padding: [30, 30] });
  updateStatus();
}

$('startBtn').onclick = () => running ? pause() : start();
$('resetBtn').onclick = reset;

/* ---------- live GPS hook ----------
   Call from outside with the latest GPS fix, e.g. window.setVehiclePosition(10.3157, 123.8854).
   The pin snaps to the nearest point on the route and the line trims from there. */
window.setVehiclePosition = (lat, lng) => {
  if (path.length < 2) return;
  let best = 0, bestD = Infinity;
  for (let i = 0; i < path.length; i++) {
    const d = haversine({ lat, lng }, path[i]);
    if (d < bestD) { bestD = d; best = i; }
  }
  seg  = Math.min(best, path.length - 2);
  dist = cum[best];
  render();
};

initMap();
</script>
</body>
</html>
