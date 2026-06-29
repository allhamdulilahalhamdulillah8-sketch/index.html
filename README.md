<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SafeZone — Pantau Cuaca & Bencana</title>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0b0f1a;
    --surface: #121828;
    --surface2: #1a2235;
    --border: #1e2d45;
    --accent: #00c9a7;
    --accent-dim: rgba(0,201,167,0.12);
    --warn: #f59e0b;
    --warn-dim: rgba(245,158,11,0.12);
    --danger: #ef4444;
    --danger-dim: rgba(239,68,68,0.12);
    --safe: #22c55e;
    --safe-dim: rgba(34,197,94,0.12);
    --text: #e2e8f0;
    --text-muted: #64748b;
    --text-dim: #94a3b8;
    --mono: 'JetBrains Mono', monospace;
    --sans: 'Space Grotesk', sans-serif;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: var(--sans);
    min-height: 100vh;
    font-size: 15px;
    line-height: 1.6;
  }

  /* HEADER */
  header {
    padding: 24px 40px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-bottom: 1px solid var(--border);
    background: var(--surface);
    position: sticky;
    top: 0;
    z-index: 100;
  }
  .logo { display: flex; align-items: center; gap: 12px; }
  .logo-icon {
    width: 36px; height: 36px;
    background: var(--accent);
    border-radius: 8px;
    display: grid;
    place-items: center;
    font-size: 18px;
    flex-shrink: 0;
  }
  .logo-text { font-size: 20px; font-weight: 700; letter-spacing: -0.5px; color: #fff; }
  .logo-text span { color: var(--accent); }
  .status-pill {
    display: flex; align-items: center; gap: 8px;
    background: var(--safe-dim);
    border: 1px solid rgba(34,197,94,0.3);
    color: var(--safe);
    padding: 6px 14px; border-radius: 999px;
    font-size: 12px; font-weight: 600;
    font-family: var(--mono); text-transform: uppercase; letter-spacing: 0.05em;
  }
  .pulse {
    width: 7px; height: 7px; background: var(--safe); border-radius: 50%;
    animation: pulse 2s ease-in-out infinite;
  }
  @keyframes pulse {
    0%, 100% { opacity: 1; transform: scale(1); }
    50% { opacity: 0.4; transform: scale(0.8); }
  }

  /* TABS */
  .tabs-bar {
    display: flex; gap: 4px;
    padding: 20px 40px 0;
    border-bottom: 1px solid var(--border);
    background: var(--surface);
  }
  .tab-btn {
    padding: 10px 22px 14px;
    background: none; border: none; cursor: pointer;
    font-family: var(--sans); font-size: 14px; font-weight: 600;
    color: var(--text-muted);
    border-bottom: 2px solid transparent;
    transition: all 0.2s;
    display: flex; align-items: center; gap: 8px;
    position: relative; top: 1px;
  }
  .tab-btn:hover { color: var(--text-dim); }
  .tab-btn.active { color: var(--accent); border-bottom-color: var(--accent); }

  /* MAIN */
  main { padding: 40px; max-width: 1100px; }
  .tab-panel { display: none; }
  .tab-panel.active { display: block; }

  .eyebrow {
    font-family: var(--mono); font-size: 11px; font-weight: 600;
    text-transform: uppercase; letter-spacing: 0.12em;
    color: var(--text-muted); margin-bottom: 6px;
  }
  h2 { font-size: 26px; font-weight: 700; letter-spacing: -0.5px; color: #fff; margin-bottom: 6px; }
  .sub { color: var(--text-dim); font-size: 14px; margin-bottom: 32px; }

  /* INPUT */
  .input-row { display: flex; gap: 12px; margin-bottom: 32px; flex-wrap: wrap; }
  .input-wrap { flex: 1; min-width: 220px; }
  input[type="text"], textarea {
    width: 100%; background: var(--surface2);
    border: 1px solid var(--border); border-radius: 10px;
    padding: 12px 16px; font-family: var(--sans); font-size: 15px;
    color: var(--text); outline: none; transition: border-color 0.2s;
  }
  textarea { resize: vertical; min-height: 90px; }
  input[type="text"]::placeholder, textarea::placeholder { color: var(--text-muted); }
  input[type="text"]:focus, textarea:focus { border-color: var(--accent); }

  .btn {
    background: var(--accent); color: #0b1a16; border: none; border-radius: 10px;
    padding: 12px 24px; font-family: var(--sans); font-size: 14px; font-weight: 700;
    cursor: pointer; letter-spacing: 0.02em; transition: opacity 0.15s, transform 0.1s;
    white-space: nowrap;
  }
  .btn:hover { opacity: 0.9; transform: translateY(-1px); }
  .btn:active { transform: translateY(0); }
  .btn:disabled { opacity: 0.5; cursor: not-allowed; transform: none; }

  /* CARDS */
  .cards-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; margin-bottom: 24px; }
  @media (max-width: 700px) { .cards-grid { grid-template-columns: 1fr; } }

  .card {
    background: var(--surface2); border: 1px solid var(--border);
    border-radius: 14px; padding: 24px; position: relative; overflow: hidden;
  }
  .card::before { content: ''; position: absolute; top: 0; left: 0; right: 0; height: 3px; }
  .card.accent::before { background: var(--accent); }
  .card.warn::before   { background: var(--warn); }
  .card.danger::before { background: var(--danger); }
  .card.safe::before   { background: var(--safe); }

  .card-label {
    font-family: var(--mono); font-size: 11px; text-transform: uppercase;
    letter-spacing: 0.1em; color: var(--text-muted); margin-bottom: 12px;
  }
  .card-value { font-size: 36px; font-weight: 700; letter-spacing: -1px; color: #fff; line-height: 1.1; }
  .card-value.accent { color: var(--accent); }
  .card-value.warn   { color: var(--warn); }
  .card-value.danger { color: var(--danger); }
  .card-value.safe   { color: var(--safe); }
  .card-sub { font-size: 13px; color: var(--text-muted); margin-top: 6px; }

  /* ALERT */
  .alert {
    border-radius: 12px; padding: 18px 22px; margin-bottom: 16px;
    display: flex; gap: 14px; align-items: flex-start; border: 1px solid;
  }
  .alert.danger { background: var(--danger-dim); border-color: rgba(239,68,68,0.3); }
  .alert.warn   { background: var(--warn-dim);   border-color: rgba(245,158,11,0.3); }
  .alert.safe   { background: var(--safe-dim);   border-color: rgba(34,197,94,0.3); }
  .alert.info   { background: var(--accent-dim); border-color: rgba(0,201,167,0.3); }
  .alert-icon { font-size: 20px; flex-shrink: 0; margin-top: 1px; }
  .alert-title { font-weight: 700; font-size: 14px; margin-bottom: 4px; font-family: var(--mono); letter-spacing: 0.03em; }
  .alert.danger .alert-title { color: var(--danger); }
  .alert.warn   .alert-title { color: var(--warn); }
  .alert.safe   .alert-title { color: var(--safe); }
  .alert.info   .alert-title { color: var(--accent); }
  .alert-body { font-size: 14px; color: var(--text-dim); line-height: 1.7; }

  /* DETAIL BLOCK */
  .detail-block {
    background: var(--surface2); border: 1px solid var(--border);
    border-radius: 14px; padding: 24px; margin-top: 16px;
  }
  .detail-row {
    display: flex; justify-content: space-between;
    padding: 10px 0; border-bottom: 1px solid var(--border); font-size: 14px;
  }
  .detail-row:last-child { border-bottom: none; }
  .detail-key { color: var(--text-muted); font-family: var(--mono); font-size: 12px; letter-spacing: 0.05em; }
  .detail-val { color: var(--text); font-weight: 600; }

  /* PLACEHOLDER */
  .placeholder { text-align: center; padding: 60px 24px; color: var(--text-muted); }
  .placeholder-icon { font-size: 48px; margin-bottom: 16px; }
  .placeholder p { font-size: 14px; }

  /* CAPTION */
  .caption {
    font-size: 12px; color: var(--text-muted); font-family: var(--mono);
    margin-top: 12px; display: flex; align-items: center; gap: 8px;
  }
  .caption::before { content: '//'; color: var(--border); }

  /* LOADING */
  .loading {
    display: inline-block; width: 14px; height: 14px;
    border: 2px solid var(--border); border-top-color: var(--accent);
    border-radius: 50%; animation: spin 0.6s linear infinite;
    vertical-align: middle; margin-right: 8px;
  }
  @keyframes spin { to { transform: rotate(360deg); } }

  /* DEMO NOTE */
  .demo-note {
    background: rgba(245,158,11,0.08); border: 1px solid rgba(245,158,11,0.2);
    border-radius: 10px; padding: 12px 16px; font-size: 12px; color: var(--warn);
    font-family: var(--mono); margin-bottom: 24px; display: flex; gap: 10px; align-items: flex-start;
  }

  /* FORECAST GRID */
  .forecast-grid { display: grid; grid-template-columns: repeat(5, 1fr); gap: 12px; margin-bottom: 24px; }
  @media (max-width: 700px) { .forecast-grid { grid-template-columns: repeat(2, 1fr); } }
  .forecast-card {
    background: var(--surface2); border: 1px solid var(--border);
    border-radius: 12px; padding: 18px 14px; text-align: center;
    transition: border-color 0.2s;
  }
  .forecast-card:hover { border-color: var(--accent); }
  .forecast-day { font-family: var(--mono); font-size: 11px; color: var(--text-muted); text-transform: uppercase; letter-spacing: 0.1em; margin-bottom: 10px; }
  .forecast-icon { font-size: 28px; margin-bottom: 8px; }
  .forecast-temp { font-size: 22px; font-weight: 700; color: #fff; }
  .forecast-range { font-size: 11px; color: var(--text-muted); margin-top: 4px; font-family: var(--mono); }
  .forecast-desc { font-size: 12px; color: var(--text-dim); margin-top: 6px; }

  /* AI CHAT */
  .ai-chat-wrap { display: flex; flex-direction: column; gap: 16px; }
  .ai-input-area { display: flex; flex-direction: column; gap: 10px; }
  .ai-response {
    background: var(--surface2); border: 1px solid var(--border);
    border-radius: 14px; padding: 24px; margin-top: 4px;
    min-height: 120px;
  }
  .ai-response-header {
    display: flex; align-items: center; gap: 10px;
    margin-bottom: 16px; padding-bottom: 14px;
    border-bottom: 1px solid var(--border);
  }
  .ai-badge {
    background: var(--accent-dim); border: 1px solid rgba(0,201,167,0.3);
    color: var(--accent); padding: 3px 10px; border-radius: 999px;
    font-size: 11px; font-weight: 700; font-family: var(--mono);
    text-transform: uppercase; letter-spacing: 0.08em;
  }
  .ai-response-body { font-size: 14px; color: var(--text-dim); line-height: 1.85; white-space: pre-wrap; }
  .ai-response-body strong { color: var(--text); }
  .suggestion-chips { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 8px; }
  .chip {
    background: var(--surface2); border: 1px solid var(--border);
    color: var(--text-dim); padding: 6px 14px; border-radius: 999px;
    font-size: 13px; cursor: pointer; transition: all 0.15s;
  }
  .chip:hover { border-color: var(--accent); color: var(--accent); }
</style>
</head>
<body>

<header>
  <div class="logo">
    <div class="logo-icon">⛈️</div>
    <div class="logo-text">Safe<span>Zone</span></div>
  </div>
  <div class="status-pill">
    <div class="pulse"></div>
    Sistem Aktif
  </div>
</header>

<div class="tabs-bar">
  <button class="tab-btn active" onclick="switchTab('cuaca', this)">⛅ Cuaca & Suhu</button>
  <button class="tab-btn" onclick="switchTab('prakiraan', this)">📅 Perkiraan Cuaca</button>
  <button class="tab-btn" onclick="switchTab('ai', this)">🤖 Tanya AI</button>
</div>

<main>

  <!-- TAB 1: CUACA -->
  <div id="tab-cuaca" class="tab-panel active">
    <div class="eyebrow">Pantauan Real-Time</div>
    <h2>Cuaca & Kondisi Udara</h2>
    <p class="sub">Masukkan nama kota untuk melihat kondisi cuaca saat ini.</p>
    <div class="demo-note">⚠ &nbsp;Data cuaca adalah simulasi prototipe. Pasang OpenWeather API Key di kode untuk data asli.</div>
    <div class="input-row">
      <div class="input-wrap">
        <input type="text" id="input-kota" placeholder="Nama kota, mis. Jakarta, Surabaya..." value="Jakarta">
      </div>
      <button class="btn" id="btn-cuaca" onclick="cekCuaca()">Cek Cuaca</button>
    </div>
    <div id="hasil-cuaca">
      <div class="placeholder">
        <div class="placeholder-icon">🌤️</div>
        <p>Masukkan nama kota dan tekan <strong>Cek Cuaca</strong>.</p>
      </div>
    </div>
  </div>

  <!-- TAB 2: PERKIRAAN CUACA -->
  <div id="tab-prakiraan" class="tab-panel">
    <div class="eyebrow">Ramalan 5 Hari</div>
    <h2>Perkiraan Cuaca</h2>
    <p class="sub">Lihat prakiraan cuaca untuk 5 hari ke depan di kota pilihan Anda.</p>
    <div class="input-row">
      <div class="input-wrap">
        <input type="text" id="input-kota-prakiraan" placeholder="Nama kota, mis. Jakarta, Bandung..." value="Jakarta">
      </div>
      <button class="btn" id="btn-prakiraan" onclick="cekPrakiraan()">Lihat Prakiraan</button>
    </div>
    <div id="hasil-prakiraan">
      <div class="placeholder">
        <div class="placeholder-icon">📅</div>
        <p>Masukkan nama kota untuk melihat prakiraan 5 hari ke depan.</p>
      </div>
    </div>
  </div>

  <!-- TAB 3: TANYA AI -->
  <div id="tab-ai" class="tab-panel">
    <div class="eyebrow">Asisten Cerdas</div>
    <h2>Tanya AI SafeZone</h2>
    <p class="sub">Tanyakan apa saja seputar cuaca, bencana alam, atau keselamatan. AI akan menjawab berdasarkan pengetahuannya.</p>

    <div class="ai-chat-wrap">
      <div>
        <p style="font-size:13px;color:var(--text-muted);margin-bottom:10px;font-family:var(--mono);">PERTANYAAN CEPAT:</p>
        <div class="suggestion-chips">
          <div class="chip" onclick="setPrompt(this)">Apa yang harus dilakukan saat gempa?</div>
          <div class="chip" onclick="setPrompt(this)">Cara membuat tas siaga bencana</div>
          <div class="chip" onclick="setPrompt(this)">Bedanya waspada, siaga, dan awas banjir?</div>
          <div class="chip" onclick="setPrompt(this)">Tanda-tanda akan ada tsunami</div>
        </div>
      </div>

      <div class="ai-input-area">
        <textarea id="ai-input" placeholder="Contoh: Apa yang harus saya siapkan sebelum musim hujan?"></textarea>
        <button class="btn" id="btn-ai" onclick="tanyaAI()" style="align-self:flex-start">Kirim ke AI</button>
      </div>

      <div id="hasil-ai">
        <div class="placeholder">
          <div class="placeholder-icon">🤖</div>
          <p>Ajukan pertanyaan seputar cuaca atau kebencanaan kepada AI.</p>
        </div>
      </div>
    </div>
  </div>

</main>

<script>
  // ==========================================
  // TAB SWITCHING
  // ==========================================
  function switchTab(id, btn) {
    document.querySelectorAll('.tab-panel').forEach(p => p.classList.remove('active'));
    document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
    document.getElementById('tab-' + id).classList.add('active');
    btn.classList.add('active');
  }

  // ==========================================
  // TAB 1: CUACA (MOCK DATA)
  // ==========================================
  const MOCK_CUACA = {
    "jakarta":    { temp: 32, cuaca: "Berawan", kelembapan: 76, angin: "18 km/h", tekanan: "1009 hPa", visibilitas: "8 km" },
    "surabaya":   { temp: 34, cuaca: "Cerah Berawan", kelembapan: 70, angin: "22 km/h", tekanan: "1012 hPa", visibilitas: "10 km" },
    "bandung":    { temp: 24, cuaca: "Hujan Ringan", kelembapan: 88, angin: "10 km/h", tekanan: "1015 hPa", visibilitas: "5 km" },
    "yogyakarta": { temp: 30, cuaca: "Cerah", kelembapan: 68, angin: "14 km/h", tekanan: "1011 hPa", visibilitas: "12 km" },
    "medan":      { temp: 29, cuaca: "Hujan Sedang", kelembapan: 85, angin: "12 km/h", tekanan: "1008 hPa", visibilitas: "6 km" },
    "makassar":   { temp: 31, cuaca: "Cerah Sebagian", kelembapan: 72, angin: "16 km/h", tekanan: "1013 hPa", visibilitas: "9 km" },
  };

  function cekCuaca() {
    const kota = document.getElementById('input-kota').value.trim();
    if (!kota) return;
    const btn = document.getElementById('btn-cuaca');
    const el = document.getElementById('hasil-cuaca');
    btn.disabled = true;
    btn.innerHTML = '<span class="loading"></span>Memuat...';

    setTimeout(() => {
      btn.disabled = false;
      btn.innerHTML = 'Cek Cuaca';
      const key = kota.toLowerCase().replace(/\s+/g, '');
      const data = MOCK_CUACA[key] || { temp: 28.5, cuaca: "Hujan Ringan", kelembapan: 80, angin: "15 km/h", tekanan: "1010 hPa", visibilitas: "7 km" };
      const tempColor = data.temp >= 35 ? 'danger' : data.temp >= 30 ? 'warn' : 'accent';
      const cuacaColor = data.cuaca.toLowerCase().includes('hujan') ? 'warn' : 'safe';

      el.innerHTML = `
        <div class="cards-grid">
          <div class="card ${tempColor}">
            <div class="card-label">Suhu Udara</div>
            <div class="card-value ${tempColor}">${data.temp}°C</div>
            <div class="card-sub">${data.temp >= 35 ? 'Sangat panas' : data.temp >= 30 ? 'Panas' : 'Sejuk'}</div>
          </div>
          <div class="card ${cuacaColor}">
            <div class="card-label">Kondisi Cuaca</div>
            <div class="card-value" style="font-size:24px;padding-top:6px;color:#fff">${data.cuaca}</div>
            <div class="card-sub">Kondisi umum hari ini</div>
          </div>
          <div class="card accent">
            <div class="card-label">Kelembapan</div>
            <div class="card-value accent">${data.kelembapan}%</div>
            <div class="card-sub">${data.kelembapan > 80 ? 'Sangat lembap' : 'Normal'}</div>
          </div>
        </div>
        <div class="detail-block">
          <div class="detail-row"><span class="detail-key">KOTA</span><span class="detail-val">${kota.charAt(0).toUpperCase()+kota.slice(1)}</span></div>
          <div class="detail-row"><span class="detail-key">KECEPATAN ANGIN</span><span class="detail-val">${data.angin}</span></div>
          <div class="detail-row"><span class="detail-key">TEKANAN UDARA</span><span class="detail-val">${data.tekanan}</span></div>
          <div class="detail-row"><span class="detail-key">VISIBILITAS</span><span class="detail-val">${data.visibilitas}</span></div>
        </div>
        <div class="caption">Data simulasi prototipe. Integrasikan OpenWeather API untuk data real-time.</div>
      `;
    }, 800);
  }

  // ==========================================
  // TAB 2: PERKIRAAN CUACA (5 HARI)
  // ==========================================
  const FORECAST_DB = {
    icons: {
      "Cerah": "☀️",
      "Cerah Berawan": "⛅",
      "Berawan": "☁️",
      "Hujan Ringan": "🌦️",
      "Hujan Sedang": "🌧️",
      "Hujan Lebat": "⛈️",
      "Berkabut": "🌫️",
    },
    kota: {
      "jakarta":    [ [31,24,"Cerah Berawan"], [33,25,"Cerah"], [29,23,"Hujan Ringan"], [28,22,"Hujan Sedang"], [30,24,"Berawan"] ],
      "surabaya":   [ [34,26,"Cerah"], [35,27,"Cerah"], [33,25,"Cerah Berawan"], [30,24,"Hujan Ringan"], [32,25,"Berawan"] ],
      "bandung":    [ [25,18,"Berawan"], [26,19,"Cerah Berawan"], [23,17,"Hujan Ringan"], [22,16,"Hujan Sedang"], [24,18,"Cerah Berawan"] ],
      "yogyakarta": [ [31,22,"Cerah"], [32,23,"Cerah"], [30,21,"Cerah Berawan"], [28,20,"Hujan Ringan"], [29,21,"Berawan"] ],
      "medan":      [ [30,24,"Hujan Ringan"], [29,23,"Hujan Sedang"], [31,24,"Berawan"], [32,25,"Cerah Berawan"], [30,24,"Hujan Ringan"] ],
      "makassar":   [ [32,25,"Cerah"], [31,24,"Cerah Berawan"], [30,23,"Berawan"], [29,22,"Hujan Ringan"], [31,24,"Cerah"] ],
    }
  };

  function getDayNames() {
    const days = ["Minggu","Senin","Selasa","Rabu","Kamis","Jumat","Sabtu"];
    const today = new Date();
    return Array.from({length:5}, (_,i) => {
      const d = new Date(today);
      d.setDate(today.getDate() + i);
      return i === 0 ? "Hari Ini" : days[d.getDay()];
    });
  }

  function cekPrakiraan() {
    const kota = document.getElementById('input-kota-prakiraan').value.trim();
    if (!kota) return;
    const btn = document.getElementById('btn-prakiraan');
    const el = document.getElementById('hasil-prakiraan');
    btn.disabled = true;
    btn.innerHTML = '<span class="loading"></span>Memuat...';

    setTimeout(() => {
      btn.disabled = false;
      btn.innerHTML = 'Lihat Prakiraan';

      const key = kota.toLowerCase().replace(/\s+/g, '');
      const forecast = FORECAST_DB.kota[key] || [
        [28,22,"Hujan Ringan"],[30,23,"Berawan"],[29,22,"Hujan Sedang"],[31,24,"Cerah Berawan"],[30,23,"Hujan Ringan"]
      ];
      const dayNames = getDayNames();

      // summary
      const hasHujanLebat = forecast.some(f => f[2].includes('Lebat'));
      const hasHujan = forecast.some(f => f[2].includes('Hujan'));
      const alertClass = hasHujanLebat ? 'danger' : hasHujan ? 'warn' : 'info';
      const alertIcon = hasHujanLebat ? '⛈️' : hasHujan ? '🌧️' : '☀️';
      const alertMsg = hasHujanLebat
        ? 'Terdapat potensi hujan lebat dalam 5 hari ke depan. Waspada banjir dan angin kencang.'
        : hasHujan
        ? 'Beberapa hari ke depan diperkirakan hujan. Siapkan payung dan pantau kondisi sekitar.'
        : 'Cuaca cenderung cerah dalam 5 hari ke depan. Tetap jaga hidrasi dan gunakan pelindung matahari.';

      const cards = forecast.map((f, i) => {
        const icon = FORECAST_DB.icons[f[2]] || '🌤️';
        const tempColor = f[0] >= 35 ? 'var(--danger)' : f[0] >= 30 ? 'var(--warn)' : 'var(--accent)';
        return `
          <div class="forecast-card">
            <div class="forecast-day">${dayNames[i]}</div>
            <div class="forecast-icon">${icon}</div>
            <div class="forecast-temp" style="color:${tempColor}">${f[0]}°</div>
            <div class="forecast-range">${f[1]}° — ${f[0]}°</div>
            <div class="forecast-desc">${f[2]}</div>
          </div>
        `;
      }).join('');

      el.innerHTML = `
        <div class="alert ${alertClass}">
          <div class="alert-icon">${alertIcon}</div>
          <div>
            <div class="alert-title">RINGKASAN PRAKIRAAN — ${kota.toUpperCase()}</div>
            <div class="alert-body">${alertMsg}</div>
          </div>
        </div>
        <div class="forecast-grid">${cards}</div>
        <div class="detail-block">
          <div class="detail-row"><span class="detail-key">KOTA</span><span class="detail-val">${kota.charAt(0).toUpperCase()+kota.slice(1)}</span></div>
          <div class="detail-row"><span class="detail-key">PERIODE PRAKIRAAN</span><span class="detail-val">5 hari ke depan</span></div>
          <div class="detail-row"><span class="detail-key">SUMBER DATA</span><span class="detail-val">Simulasi Prototipe SafeZone</span></div>
        </div>
        <div class="caption">Data simulasi. Integrasikan OpenWeather Forecast API untuk prakiraan asli.</div>
      `;
    }, 900);
  }

  // ==========================================
  // TAB 3: TANYA AI (CLAUDE API)
  // ==========================================
  function setPrompt(el) {
    document.getElementById('ai-input').value = el.textContent;
    document.getElementById('ai-input').focus();
  }

  async function tanyaAI() {
    const input = document.getElementById('ai-input').value.trim();
    const el = document.getElementById('hasil-ai');
    const btn = document.getElementById('btn-ai');

    if (!input) {
      el.innerHTML = `<div class="alert warn"><div class="alert-icon">⚠️</div><div><div class="alert-title">PERTANYAAN KOSONG</div><div class="alert-body">Tulis pertanyaan terlebih dahulu sebelum mengirim.</div></div></div>`;
      return;
    }

    btn.disabled = true;
    btn.innerHTML = '<span class="loading"></span>AI sedang berpikir...';
    el.innerHTML = `<div class="placeholder"><div class="placeholder-icon"><span class="loading"></span></div><p>Menghubungi AI SafeZone...</p></div>`;

    try {
      const GEMINI_API_KEY = "AQ.Ab8RN6Ie4xK3Udula3AhnBn3pjokIWFewkHFQ8yN-5XQuPaY_A"; // Ganti dengan API Key Gemini Anda
      const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key=${GEMINI_API_KEY}`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          system_instruction: {
            parts: [{ text: "Kamu adalah asisten AI SafeZone, spesialis cuaca dan kebencanaan Indonesia. Jawab pertanyaan pengguna seputar cuaca, gempa, banjir, tsunami, gunung berapi, mitigasi bencana, dan keselamatan dengan bahasa Indonesia yang jelas, informatif, dan mudah dipahami masyarakat umum. Jika ada peringatan penting, sampaikan dengan tegas. Selalu sarankan untuk mengikuti informasi resmi dari BMKG dan BNPB untuk kejadian aktual." }]
          },
          contents: [{ parts: [{ text: input }] }]
        })
      });

      const data = await response.json();
      if (data.error) throw new Error(data.error.message);
      const text = data.candidates?.[0]?.content?.parts?.map(p => p.text || '').join('') || 'Tidak ada respons dari AI.';

      el.innerHTML = `
        <div class="ai-response">
          <div class="ai-response-header">
            <span class="ai-badge">✨ AI SafeZone</span>
            <span style="font-size:12px;color:var(--text-muted);font-family:var(--mono)">Dijawab oleh Gemini AI</span>
          </div>
          <div class="ai-response-body">${escapeHtml(text)}</div>
        </div>
        <div class="caption">Jawaban AI bersifat informatif umum. Untuk kejadian aktual, selalu rujuk ke bmkg.go.id & bnpb.go.id</div>
      `;
    } catch (e) {
      el.innerHTML = `
        <div class="alert danger">
          <div class="alert-icon">⚠️</div>
          <div>
            <div class="alert-title">GAGAL TERHUBUNG KE AI</div>
            <div class="alert-body">Terjadi kesalahan saat menghubungi AI. Periksa koneksi internet Anda atau coba beberapa saat lagi.</div>
          </div>
        </div>
      `;
    } finally {
      btn.disabled = false;
      btn.innerHTML = 'Kirim ke AI';
    }
  }

  function escapeHtml(text) {
    return text
      .replace(/&/g, '&amp;')
      .replace(/</g, '&lt;')
      .replace(/>/g, '&gt;')
      .replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>');
  }

  // Enter key support
  document.getElementById('input-kota').addEventListener('keydown', e => { if (e.key === 'Enter') cekCuaca(); });
  document.getElementById('input-kota-prakiraan').addEventListener('keydown', e => { if (e.key === 'Enter') cekPrakiraan(); });
  document.getElementById('ai-input').addEventListener('keydown', e => { if (e.key === 'Enter' && e.ctrlKey) tanyaAI(); });
</script>
</body>
</html>
