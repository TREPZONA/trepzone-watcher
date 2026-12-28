# trepzone-watcher
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TZ // WATCHER</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 18px;
  background: #070a08;
  color: #b6ffc9;
  font-family: monospace;
}

.container {
  max-width: 850px;
  margin: auto;
}

header {
  border-bottom: 1px solid #244c34;
  padding-bottom: 18px;
  margin-bottom: 20px;
}

.logo {
  font-size: 25px;
  font-weight: bold;
  letter-spacing: 3px;
  color: #65ff91;
}

.subtitle {
  color: #567461;
  font-size: 10px;
  margin-top: 8px;
}

.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 14px;
}

.panel {
  background: #0c110e;
  border: 1px solid #24452f;
  padding: 17px;
  box-shadow: 0 0 15px #00ff8808;
}

.panel-title {
  color: #638a70;
  font-size: 11px;
  letter-spacing: 2px;
  margin-bottom: 18px;
}

.user {
  display: flex;
  align-items: center;
  gap: 12px;
}

.avatar {
  width: 43px;
  height: 43px;
  border: 1px solid #39784c;
  display: grid;
  place-items: center;
  font-size: 20px;
}

.name {
  font-size: 16px;
  color: #d7ffe0;
}

.status {
  margin-top: 8px;
  font-size: 13px;
  color: #ff6868;
}

.online {
  color: #5cff91;
}

.clock {
  margin-top: 22px;
  color: #789a81;
  font-size: 12px;
}

.log {
  height: 240px;
  overflow-y: auto;
  font-size: 11px;
  line-height: 1.8;
}

.log-entry {
  border-bottom: 1px solid #17231b;
  padding: 5px 0;
  overflow-wrap: anywhere;
}

.time {
  color: #597663;
}

.green {
  color: #5cff91;
}

.red {
  color: #ff6868;
}

.stats {
  display: flex;
  justify-content: space-between;
  gap: 10px;
}

.stat-value {
  color: #6aff96;
  font-size: 22px;
  margin-top: 8px;
}

.stat-label {
  color: #57715e;
  font-size: 10px;
}

button {
  background: #102017;
  color: #75ff9c;
  border: 1px solid #39784c;
  padding: 12px;
  font-family: monospace;
  margin: 5px 5px 5px 0;
}

button:active {
  background: #214b30;
}

.warning {
  color: #9c8151;
  font-size: 10px;
  line-height: 1.7;
  margin-top: 15px;
}

footer {
  margin-top: 25px;
  font-size: 10px;
  color: #42584a;
  line-height: 1.8;
}

@media (min-width: 600px) {
  .grid {
    grid-template-columns: 1fr 1fr;
  }
}
</style>
</head>

<body>
<div class="container">

<header>
  <div class="logo">TZ // WATCHER</div>
  <div class="subtitle">
    TREPZONE SYSTEM — ACTIVITY MONITOR v1.0
  </div>
</header>

<div class="grid">

  <section class="panel">
    <div class="panel-title">01 / USER STATUS</div>

    <div class="user">
      <div class="avatar">?</div>
      <div>
        <div class="name">DANYA</div>
        <div id="status" class="status">
          ● OFFLINE
        </div>
      </div>
    </div>

    <div class="clock" id="clock">
      SYSTEM TIME: --:--:--
    </div>

    <div class="warning">
      STATUS SOURCE: DEMO<br>
      TELEGRAM: NOT CONNECTED
    </div>
  </section>

  <section class="panel">
    <div class="panel-title">02 / STATISTICS</div>

    <div class="stats">
      <div>
        <div class="stat-label">EVENTS</div>
        <div class="stat-value" id="events">00</div>
      </div>

      <div>
        <div class="stat-label">ONLINE</div>
        <div class="stat-value" id="onlineCount">00</div>
      </div>

      <div>
        <div class="stat-label">OFFLINE</div>
        <div class="stat-value" id="offlineCount">00</div>
      </div>
    </div>
  </section>

  <section class="panel" style="grid-column: 1 / -1">
    <div class="panel-title">03 / ACTIVITY LOG</div>
    <div class="log" id="log">
      <div class="log-entry">
        [SYSTEM] INITIALIZED
      </div>
      <div class="log-entry">
        [SYSTEM] WAITING FOR EVENTS...
      </div>
    </div>
  </section>

  <section class="panel" style="grid-column: 1 / -1">
    <div class="panel-title">04 / TEST CONTROLS</div>

    <button onclick="changeStatus(true)">
      USER ONLINE
    </button>

    <button onclick="changeStatus(false)">
      USER OFFLINE
    </button>

    <button onclick="clearLog()">
      CLEAR LOG
    </button>

    <div class="warning">
      DEMONSTRATION MODE — BUTTONS GENERATE TEST EVENTS.
      NO REAL TELEGRAM DATA IS COLLECTED.
    </div>
  </section>

</div>

<footer>
  TREPZONE // WATCHER<br>
  SYSTEM STATUS: RUNNING<br>
  BUILD: 001 / 2026
</footer>

</div>

<script>
let currentStatus = false;
let events = 0;
let onlineCount = 0;
let offlineCount = 0;

function updateClock() {
  const now = new Date();

  document.getElementById("clock").textContent =
    "SYSTEM TIME: " +
    now.toLocaleTimeString("ru-RU");
}

setInterval(updateClock, 1000);
updateClock();

function changeStatus(online) {

  if (currentStatus === online) return;

  currentStatus = online;
  events++;

  if (online) {
    onlineCount++;
  } else {
    offlineCount++;
  }

  const time = new Date().toLocaleTimeString("ru-RU");

  const status = document.getElementById("status");

  status.textContent = online
    ? "● ONLINE"
    : "● OFFLINE";

  status.className = online
    ? "status online"
    : "status";

  const log = document.getElementById("log");

  const entry = document.createElement("div");
  entry.className = "log-entry";

  const timestamp = document.createElement("span");
  timestamp.className = "time";
  timestamp.textContent = "[" + time + "] ";

  const message = document.createElement("span");
  message.className = online ? "green" : "red";
  message.textContent = online
    ? "USER IS ONLINE"
    : "USER WENT OFFLINE";

  entry.append(timestamp, message);
  log.prepend(entry);

  document.getElementById("events").textContent =
    String(events).padStart(2, "0");

  document.getElementById("onlineCount").textContent =
    String(onlineCount).padStart(2, "0");

  document.getElementById("offlineCount").textContent =
    String(offlineCount).padStart(2, "0");
}

function clearLog() {
  document.getElementById("log").innerHTML =
    '<div class="log-entry">[SYSTEM] LOG CLEARED</div>';
}
</script>

</body>
</html>
