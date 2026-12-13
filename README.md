<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<title>Radyo Akın | Müzik & Topluluk Portalı</title>
<style>
  :root { --bg: #08090C; --card: #11131A; --border: rgba(245,158,11,0.2); --gold: #F59E0B; --text: #F8FAFC; --muted: #94A3B8; }
  * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', sans-serif; }
  body { background: var(--bg); color: var(--text); display: flex; min-height: 100vh; }
  .sidebar { width: 240px; background: #0C0E14; border-right: 1px solid var(--border); padding: 24px 16px; display: flex; flex-direction: column; gap: 8px; }
  .logo { font-size: 20px; font-weight: 800; color: var(--gold); margin-bottom: 24px; padding-left: 10px; letter-spacing: 1px; }
  .nav-item { padding: 12px 14px; border-radius: 10px; color: var(--muted); cursor: pointer; font-weight: 600; transition: 0.2s; }
  .nav-item:hover, .nav-item.active { background: rgba(245,158,11,0.15); color: var(--gold); }
  .main { flex: 1; padding: 28px; display: flex; flex-direction: column; gap: 24px; }
  .topbar { display: flex; justify-content: space-between; align-items: center; background: var(--card); padding: 14px 22px; border-radius: 14px; border: 1px solid var(--border); }
  .badge { background: rgba(245,158,11,0.15); border: 1px solid var(--gold); color: var(--gold); padding: 6px 14px; border-radius: 20px; font-weight: 700; }
  .hero { background: linear-gradient(135deg, #161923 0%, #1F180D 100%); border: 1px solid var(--border); border-radius: 18px; padding: 32px; display: flex; justify-content: space-between; align-items: center; }
  .hero h1 { font-size: 28px; margin-bottom: 8px; }
  .hero h1 span { color: var(--gold); }
  .hero p { color: var(--muted); max-width: 500px; margin-bottom: 18px; }
  .btn { background: var(--gold); color: #08090C; border: none; padding: 10px 20px; border-radius: 10px; font-weight: 700; cursor: pointer; transition: 0.2s; }
  .btn:hover { opacity: 0.9; transform: translateY(-1px); }
  .btn-outline { background: transparent; border: 1px solid var(--gold); color: var(--gold); margin-left: 8px; }
  .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 18px; }
  .card { background: var(--card); border: 1px solid var(--border); border-radius: 16px; padding: 22px; display: flex; flex-direction: column; justify-content: space-between; gap: 14px; }
  .card h3 { color: var(--gold); font-size: 18px; }
  .card p { color: var(--muted); font-size: 14px; }
  input { background: #08090C; border: 1px solid #334155; color: #FFF; padding: 10px; border-radius: 8px; width: 100%; }
  .toast { position: fixed; bottom: 20px; right: 20px; background: var(--gold); color: #08090C; padding: 12px 20px; border-radius: 10px; font-weight: 700; display: none; }
</style>
</head>
<body>

<div class="sidebar">
  <div class="logo">PROD. RADYO AKIN</div>
  <div class="nav-item active" onclick="showTab('home', this)">Ana Sayfa</div>
  <div class="nav-item" onclick="showTab('market', this)">Puan Marketi</div>
  <div class="nav-item" onclick="showTab('leaders', this)">Liderlik Tablosu</div>
  <div class="nav-item" onclick="window.open('https://youtube.com', '_blank')">YouTube Kanalı</div>
</div>

<div class="main">
  <div class="topbar">
    <div>Rütbe: <strong style="color:var(--gold)" id="rank">Yeni Dinleyici</strong></div>
    <div class="badge">Akın Puan: <span id="points">100</span> AP</div>
  </div>

  <div id="tab-home">
    <div class="hero">
      <div>
        <h1>Ritmi Hisset, <span>Puanları Topla!</span></h1>
        <p>Radyo Akın canlı yayınlarını dinle, videolara gizlenmiş şifreleri gir ve biriktirdiğin Akın Puanlarla özel ayrıcalıkların kilidini aç.</p>
        <button class="btn" onclick="showTab('market')">Puan Marketi</button>
        <button class="btn btn-outline" onclick="listenBonus()">Canlı Yayın Dinle (+25 AP)</button>
      </div>
    </div>

    <div class="grid" style="margin-top:20px;">
      <div class="card">
        <h3>Yayın Kodu Gir</h3>
        <p>Videolarda veya canlı yayında paylaşılan gizli kodu girerek ekstra puan kazan. (Deneme: AKIN17 veya DARBUKA)</p>
        <input type="text" id="promoInput" placeholder="Kodu buraya yazın...">
        <button class="btn" onclick="redeemCode()">Kodu Onayla</button>
      </div>

      <div class="card">
        <h3>Günlük Ritim Çarkı</h3>
        <p>Günde bir kez çarkı çevir ve 50 ile 250 arası rastgele Akın Puan kazan.</p>
        <button class="btn" id="spinBtn" onclick="spinWheel()">Çarkı Çevir</button>
      </div>

      <div class="card">
        <h3>Günlük Giriş Ödülü</h3>
        <p>Her gün portalı ziyaret ederek günlük 100 Akın Puan bonusunu hesabına ekle.</p>
        <button class="btn" id="dailyBtn" onclick="claimDaily()">Talep Et (+100 AP)</button>
      </div>
    </div>
  </div>

  <div id="tab-market" style="display:none;">
    <h2 style="margin-bottom:16px; color:var(--gold);">Müzik & Topluluk Puan Marketi</h2>
    <div class="grid">
      <div class="card">
        <h3>Canlı Yayında İstek Parça</h3>
        <p>Kesintisiz radyo yayınında sıradaki parçayı sen belirle.</p>
        <button class="btn" onclick="buyItem(200, 'İstek Parça Hakkı')">200 AP ile Al</button>
      </div>
      <div class="card">
        <h3>VIP Dinleyici Rozeti</h3>
        <p>Profilinde altın VIP çerçevesi ve özel rütbe görünümü açılır.</p>
        <button class="btn" onclick="buyItem(500, 'VIP Dinleyici Rozeti')">500 AP ile Al</button>
      </div>
      <div class="card">
        <h3>Özel Stüdyo Duvar Kağıdı</h3>
        <p>4K çözünürlüklü özel Radyo Akın masaüstü görsel paketi.</p>
        <button class="btn" onclick="buyItem(150, '4K Stüdyo Duvar Kağıdı')">150 AP ile Al</button>
      </div>
    </div>
  </div>

  <div id="tab-leaders" style="display:none;">
    <h2 style="margin-bottom:16px; color:var(--gold);">En Sıkı Dinleyiciler</h2>
    <div class="card">
      <p>1. DarbukaUstasi — <strong>2.450 AP</strong></p>
      <p>2. MezdekeRuhu — <strong>1.890 AP</strong></p>
      <p>3. Senin Hesabın — <strong id="myLeaderPts">100 AP</strong></p>
    </div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
let pts = Number(localStorage.getItem('akin_pts') || 100);
const usedCodes = JSON.parse(localStorage.getItem('akin_codes') || '[]');
updateUI();

function updateUI() {
  document.getElementById('points').innerText = pts;
  document.getElementById('myLeaderPts').innerText = pts + ' AP';
  document.getElementById('rank').innerText = pts >= 500 ? 'Radyo Akın VIP' : (pts >= 250 ? 'Sıkı Takipçi' : 'Yeni Dinleyici');
  localStorage.setItem('akin_pts', pts);
}

function notify(msg) {
  const t = document.getElementById('toast');
  t.innerText = msg; t.style.display = 'block';
  setTimeout(() => t.style.display = 'none', 3000);
}

function showTab(name, el) {
  ['home', 'market', 'leaders'].forEach(t => document.getElementById('tab-' + t).style.display = t === name ? 'block' : 'none');
  if (el) {
    document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
    el.classList.add('active');
  }
}

function redeemCode() {
  const code = document.getElementById('promoInput').value.trim().toUpperCase();
  const valid = { 'AKIN17': 150, 'DARBUKA': 200, 'RADYOAKIN': 100 };
  if (!valid[code]) return notify('Geçersiz veya süresi dolmuş kod!');
  if (usedCodes.includes(code)) return notify('Bu kodu zaten kullandınız!');
  usedCodes.push(code);
  localStorage.setItem('akin_codes', JSON.stringify(usedCodes));
  pts += valid[code]; updateUI();
  notify(`Tebrikler! +${valid[code]} Akın Puan eklendi.`);
}

function spinWheel() {
  const prizes =;
  const win = prizes[Math.floor(Math.random() * prizes.length)];
  pts += win; updateUI();
  document.getElementById('spinBtn').disabled = true;
  document.getElementById('spinBtn').innerText = 'Bugün Çevrildi';
  notify(`Çarktan +${win} Akın Puan kazandınız!`);
}

function claimDaily() {
  pts += 100; updateUI();
  document.getElementById('dailyBtn').disabled = true;
  document.getElementById('dailyBtn').innerText = 'Talep Edildi';
  notify('Günlük +100 Akın Puan hesabınıza eklendi!');
}

function listenBonus() {
  pts += 25; updateUI();
  notify('Canlı yayın dinleme bonusu: +25 AP!');
}

function buyItem(cost, name) {
  if (pts < cost) return notify('Yetersiz Akın Puan!');
  pts -= cost; updateUI();
  notify(`${name} başarıyla alındı!`);
}
</script>
</body>
</html>

