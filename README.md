# japan-trip-2026
日本冬季之旅 2026-27 行程網頁
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="robots" content="noindex, nofollow">
<title>日本冬季之旅 2026–27</title>
<meta name="claude:search" content="14 天日本冬季自助旅行的行程網頁，路線涵蓋東京、那須、會津、裏磐梯、日光與鎌倉。可以逐日切換時間軸、一鍵複製 mapcode、勾選待辦和行李清單，也有年末年始休館提醒。風格是粉彩配粗黑框的手繪插畫感。">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Huninn&display=swap" rel="stylesheet">
<style>
  /* VOICE 輕鬆可愛的家族旅行手帳 / IDEA 粗框貼紙手帳 / PICTURE 富士山＋鳥居插畫 / COLOUR 粉珊瑚、奶油黃、天空藍、抹茶綠 / TYPE Huninn 圓體 */
  :root {
    color-scheme: light;
    --bg: #FFFCF6;
    --ink: #3E3A39;
    --coral: #F2A497;
    --yellow: #F6D27A;
    --blue: #A8D3E6;
    --green: #B9DAA5;
    --purple: #D9B8E8;
    --radius: 18px;
    --border: 3px solid #3E3A39;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; min-width: 0; }
  html { scroll-padding-top: 72px; scroll-behavior: smooth; }
  body { font-family: 'Huninn', 'Noto Sans TC', 'PingFang TC', sans-serif; background: var(--bg); color: var(--ink); min-height: 100vh; overflow-x: clip; }
  button { font-family: inherit; color: inherit; }
  :focus-visible { outline: 3px solid #2f7fbf; outline-offset: 2px; }
  @media (prefers-reduced-motion: reduce) { *, *::before, *::after { animation: none !important; transition: none !important; } html { scroll-behavior: auto; } }

  nav { position: fixed; top: 0; left: 0; right: 0; z-index: 100; background: var(--bg); border-bottom: var(--border); display: flex; align-items: center; justify-content: space-between; gap: 10px; padding: 10px 20px; }
  .nav-logo { font-size: 1.1rem; font-weight: 700; display: flex; align-items: center; gap: 6px; white-space: nowrap; }
  .nav-links { display: flex; gap: 4px; overflow-x: auto; scrollbar-width: none; }
  .nav-links::-webkit-scrollbar { display: none; }
  .nav-links a { flex: none; text-decoration: none; color: var(--ink); font-size: 0.78rem; padding: 5px 10px; border-radius: 999px; border: 2px solid var(--ink); transition: background 0.2s; white-space: nowrap; }
  .nav-links a:hover { background: var(--yellow); }
  @media (max-width: 600px) { nav { padding: 8px 12px; } .nav-logo span { display: none; } }

  section { max-width: 780px; margin: 0 auto; padding: 32px 16px; }
  .section-title { font-size: 1.3rem; font-weight: 700; margin-bottom: 20px; display: flex; align-items: center; gap: 8px; }
  .section-title::after { content: ''; flex: 1; height: 3px; background: var(--ink); border-radius: 2px; margin-left: 8px; }
  .muted { color: #6b6463; }
  .small { font-size: 0.8rem; }

  @media (prefers-reduced-motion: no-preference) {
    .float-anim { animation: floatBob 4s ease-in-out infinite; }
    .float-anim-slow { animation: floatBob 6s ease-in-out infinite; }
    .float-anim-med { animation: floatBob 5s ease-in-out 0.5s infinite; }
    @keyframes floatBob { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-10px); } }
  }
</style>
</head>
<body>

<nav>
  <div class="nav-logo">
    <svg width="28" height="28" viewBox="0 0 28 28" aria-hidden="true"><circle cx="14" cy="14" r="13" fill="#F6D27A" stroke="#3E3A39" stroke-width="2.5"/><text x="14" y="19" text-anchor="middle" font-size="13">🌸</text></svg>
    <span>日本冬之旅</span>
  </div>
  <div class="nav-links">
    <a href="#hero">首頁</a>
    <a href="#flights">航班</a>
    <a href="#alerts">注意</a>
    <a href="#itinerary">行程</a>
    <a href="#hotels">住宿</a>
    <a href="#mapcode">Mapcode</a>
    <a href="#checklist">待辦</a>
    <a href="#luggage">行李</a>
    <a href="#tips">出發前</a>
  </div>
</nav>

<!-- ===== HERO ===== -->
<style>
  #hero { padding-top: 90px; text-align: center; }
  .hero-svg-wrap { width: 100%; max-width: 420px; margin: 0 auto 20px; }
  .hero-svg-wrap svg { width: 100%; height: auto; display: block; }
  .hero-title { font-size: clamp(1.6rem, 6vw, 2rem); font-weight: 700; line-height: 1.3; margin-bottom: 8px; }
  .hero-sub { font-size: 1rem; color: #777; margin-bottom: 8px; }
  .hero-route { font-size: 0.85rem; margin-bottom: 22px; }
  .countdown-box { display: inline-flex; flex-direction: column; align-items: center; background: var(--coral); border: var(--border); border-radius: var(--radius); padding: 16px 36px; box-shadow: 4px 4px 0 var(--ink); }
  .countdown-num { font-size: clamp(2.6rem, 10vw, 3.5rem); font-weight: 700; line-height: 1; }
  .countdown-label { font-size: 0.9rem; margin-top: 4px; }
</style>
<section id="hero">
  <div class="hero-svg-wrap">
    <svg viewBox="0 0 420 260" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="雪中的山與鳥居插畫">
      <rect width="420" height="260" rx="20" fill="#EEF7FB" stroke="#3E3A39" stroke-width="3"/>
      <ellipse cx="60" cy="45" rx="38" ry="20" fill="white" stroke="#3E3A39" stroke-width="2.5" class="float-anim-slow"/>
      <ellipse cx="85" cy="38" rx="25" ry="17" fill="white" stroke="#3E3A39" stroke-width="2.5" class="float-anim-slow"/>
      <ellipse cx="300" cy="50" rx="40" ry="18" fill="white" stroke="#3E3A39" stroke-width="2.5" class="float-anim-med"/>
      <circle cx="370" cy="55" r="28" fill="#F6D27A" stroke="#3E3A39" stroke-width="2.5"/>
      <line x1="370" y1="20" x2="370" y2="12" stroke="#3E3A39" stroke-width="2" stroke-linecap="round"/>
      <line x1="395" y1="30" x2="401" y2="24" stroke="#3E3A39" stroke-width="2" stroke-linecap="round"/>
      <line x1="405" y1="55" x2="413" y2="55" stroke="#3E3A39" stroke-width="2" stroke-linecap="round"/>
      <line x1="395" y1="80" x2="401" y2="86" stroke="#3E3A39" stroke-width="2" stroke-linecap="round"/>
      <polygon points="210,60 290,200 130,200" fill="#B9DAA5" stroke="#3E3A39" stroke-width="3" stroke-linejoin="round"/>
      <polygon points="210,60 235,110 185,110" fill="white" stroke="#3E3A39" stroke-width="2.5" stroke-linejoin="round"/>
      <rect x="0" y="200" width="420" height="57" fill="#A8D3E6"/>
      <rect x="0" y="195" width="420" height="12" fill="white"/>
      <rect x="80" y="140" width="8" height="65" rx="3" fill="#F2A497" stroke="#3E3A39" stroke-width="2.5"/>
      <rect x="118" y="140" width="8" height="65" rx="3" fill="#F2A497" stroke="#3E3A39" stroke-width="2.5"/>
      <rect x="72" y="138" width="62" height="10" rx="4" fill="#F2A497" stroke="#3E3A39" stroke-width="2.5"/>
      <rect x="78" y="152" width="50" height="8" rx="3" fill="#F2A497" stroke="#3E3A39" stroke-width="2.5"/>
      <rect x="98" y="162" width="10" height="14" rx="2" fill="#F6D27A" stroke="#3E3A39" stroke-width="2"/>
      <rect x="300" y="145" width="7" height="58" rx="3" fill="#F2A497" stroke="#3E3A39" stroke-width="2.5"/>
      <rect x="333" y="145" width="7" height="58" rx="3" fill="#F2A497" stroke="#3E3A39" stroke-width="2.5"/>
      <rect x="293" y="143" width="54" height="9" rx="4" fill="#F2A497" stroke="#3E3A39" stroke-width="2.5"/>
      <rect x="298" y="155" width="44" height="7" rx="3" fill="#F2A497" stroke="#3E3A39" stroke-width="2.5"/>
      <polygon points="168,165 178,195 158,195" fill="#B9DAA5" stroke="#3E3A39" stroke-width="2.5"/>
      <rect x="165" y="195" width="6" height="10" rx="2" fill="#A87D5F" stroke="#3E3A39" stroke-width="2"/>
      <polygon points="258,160 270,195 246,195" fill="#B9DAA5" stroke="#3E3A39" stroke-width="2.5"/>
      <rect x="255" y="195" width="6" height="10" rx="2" fill="#A87D5F" stroke="#3E3A39" stroke-width="2"/>
      <text x="30" y="90" font-size="14" fill="#7fb6cf" class="float-anim">❄</text>
      <text x="390" y="120" font-size="10" fill="#7fb6cf" class="float-anim-med">❄</text>
      <text x="200" y="30" font-size="12" fill="#7fb6cf" class="float-anim-slow">❄</text>
      <g class="float-anim"><text x="10" y="105" font-size="22" fill="#3E3A39">✈</text></g>
      <ellipse cx="140" cy="228" rx="30" ry="6" fill="none" stroke="white" stroke-width="2" opacity="0.6"/>
      <ellipse cx="310" cy="232" rx="22" ry="5" fill="none" stroke="white" stroke-width="2" opacity="0.6"/>
    </svg>
  </div>
  <div class="hero-title">🌸 日本冬季之旅</div>
  <div class="hero-sub">2026 年 12 月 23 日（三）～ 2027 年 1 月 5 日（二）・14 天 13 夜</div>
  <div class="hero-route muted">東京 → 那須 → 會津・裏磐梯 → 那須 → 宇都宮・日光 → 東京・鎌倉</div>
  <div class="countdown-box">
    <div class="countdown-num" id="countdown-num">?</div>
    <div class="countdown-label">距離出發還有 <span id="countdown-unit">天</span></div>
  </div>
</section>

<!-- ===== FLIGHTS ===== -->
<style>
  .flight-cards { display: grid; grid-template-columns: minmax(0,1fr) minmax(0,1fr); gap: 16px; }
  @media (max-width: 500px) { .flight-cards { grid-template-columns: 1fr; } }
  .flight-card { border: var(--border); border-radius: var(--radius); padding: 18px; background: var(--blue); position: relative; overflow: hidden; }
  .flight-card.return { background: var(--green); }
  .flight-badge { font-size: 0.72rem; font-weight: 700; background: var(--ink); color: var(--bg); border-radius: 999px; padding: 2px 10px; display: inline-block; margin-bottom: 10px; }
  .flight-num { font-size: 1.4rem; font-weight: 700; margin-bottom: 8px; }
  .flight-route { display: flex; align-items: center; gap: 8px; font-size: 1rem; margin-bottom: 10px; flex-wrap: wrap; }
  .flight-times { display: flex; justify-content: space-between; gap: 8px; font-size: 0.85rem; color: #444; flex-wrap: wrap; }
  .flight-extra { font-size: 0.78rem; margin-top: 10px; padding-top: 8px; border-top: 2px dashed rgba(62,58,57,.35); line-height: 1.6; }
  .flight-plane { position: absolute; right: 12px; bottom: 8px; font-size: 40px; opacity: 0.15; }
</style>
<section id="flights">
  <div class="section-title">✈️ 航班資訊</div>
  <div class="flight-cards">
    <div class="flight-card">
      <div class="flight-badge">去程・12/23（三）</div>
      <div class="flight-num">CX 450</div>
      <div class="flight-route"><span>台灣桃園 T1</span><span>→</span><span>成田 T2</span></div>
      <div class="flight-times"><span>🛫 12:50 出發</span><span>🛬 16:50 抵達</span></div>
      <div class="flight-extra">🚃 京成成田 Sky Access 線（直通都營淺草線到東日本橋）<br>班次參考：18:07→19:21／18:33→19:34／19:18→20:24</div>
      <div class="flight-plane" aria-hidden="true">✈</div>
    </div>
    <div class="flight-card return">
      <div class="flight-badge">回程・1/5（二）</div>
      <div class="flight-num">CX 451</div>
      <div class="flight-route"><span>成田 T2</span><span>→</span><span>台灣桃園 T1</span></div>
      <div class="flight-times"><span>🛫 15:30 出發</span><span>🛬 18:40 抵達</span></div>
      <div class="flight-extra">⏰ 建議 12:30 前抵達機場，最晚 11:00 左右從飯店出發</div>
      <div class="flight-plane" aria-hidden="true">✈</div>
    </div>
  </div>
</section>

<!-- ===== ALERTS ===== -->
<style>
  .alert-list { display: grid; gap: 12px; }
  .alert { border: var(--border); border-radius: var(--radius); padding: 14px 16px; background: #FFE3DD; display: grid; grid-template-columns: auto minmax(0,1fr); gap: 4px 12px; align-items: start; }
  .alert.ok { background: #E7F3DF; }
  .alert.info { background: #FFF2CC; }
  .alert-ic { font-size: 1.4rem; line-height: 1.2; grid-row: span 2; }
  .alert-t { font-weight: 700; font-size: 0.95rem; }
  .alert-b { font-size: 0.82rem; line-height: 1.7; }
  .alert-b button { border: 2px solid var(--ink); background: var(--bg); border-radius: 999px; padding: 2px 10px; font-size: 0.75rem; cursor: pointer; margin-left: 4px; }
</style>
<section id="alerts">
  <div class="section-title">⚠️ 年末年始重點提醒</div>
  <div class="alert-list">
    <div class="alert ok">
      <div class="alert-ic">🔄</div>
      <div class="alert-t">12/31 已改成鬼怒川路線</div>
      <div class="alert-b">大谷資料館年末年始（12/26～1/3）休館、八幡山公園卡丁車年末年始也休息，兩個都已拿掉。新路線：鬼怒楯岩大吊橋 → 今市 Bishamon 午餐 → 大谷平和觀音（戶外）→ ろまんちっく村泡湯 → Dontei。<button type="button" data-go="8">看 12/31</button></div>
    </div>
    <div class="alert info">
      <div class="alert-ic">⛩</div>
      <div class="alert-t">1/1 日光、1/3 鎌倉正值新年初詣</div>
      <div class="alert-b">東照宮、二荒山神社、鶴岡八幡宮新年頭三天人潮最多，伊呂坡山道和日光市區也容易塞車。建議 8 點前抵達，停車場先查好。</div>
    </div>
    <div class="alert info">
      <div class="alert-ic">🍽</div>
      <div class="alert-t">12/31 跨年晚餐：Dontei 壽喜燒 18:00・9 位</div>
      <div class="alert-b">宇都宮的餐廳除夕大多 18:00～20:00 就打烊，這個訂位一定要再確認一次。備案：焼肉レストラン 阿吾羅。</div>
    </div>
    <div class="alert ok">
      <div class="alert-ic">✅</div>
      <div class="alert-t">1/4 大宮鐵道博物館有開</div>
      <div class="alert-b">公休是週二和 12/29～1/1，1/4（一）正常開館（10:00～17:00）。建議在超商或官網提前買票。</div>
    </div>
  </div>
</section>

<!-- ===== ITINERARY ===== -->
<style>
  .day-tabs-wrap { overflow-x: auto; padding: 4px 2px 10px; margin-bottom: 20px; scroll-snap-type: x proximity; }
  .day-tabs { display: flex; gap: 8px; width: max-content; }
  .day-tab { scroll-snap-align: center; border: var(--border); border-radius: 999px; padding: 8px 16px; min-height: 40px; cursor: pointer; font-size: 0.82rem; background: var(--bg); transition: background 0.15s, transform 0.15s; white-space: nowrap; font-weight: 600; position: relative; }
  .day-tab:hover { background: var(--yellow); }
  .day-tab.active { background: var(--yellow); box-shadow: 3px 3px 0 var(--ink); transform: translateY(-2px); }
  .day-tab .dot { position: absolute; top: -4px; right: -2px; width: 12px; height: 12px; border-radius: 50%; background: #e2553f; border: 2px solid var(--ink); }
  .day-panel { display: none; }
  .day-panel.active { display: block; animation: popIn 0.35s cubic-bezier(0.34, 1.56, 0.64, 1) both; }
  @keyframes popIn { from { opacity: 0; transform: scale(0.97) translateY(8px); } to { opacity: 1; transform: none; } }
  .day-header { display: flex; align-items: center; gap: 12px; margin-bottom: 8px; flex-wrap: wrap; }
  .day-date-badge { border: var(--border); border-radius: var(--radius); padding: 8px 18px; font-size: 1.1rem; font-weight: 700; white-space: nowrap; }
  .day-hotel { font-size: 0.85rem; color: #666; }
  .day-hotel span { background: var(--green); border: 2px solid var(--ink); border-radius: 999px; padding: 2px 10px; font-size: 0.78rem; color: var(--ink); display: inline-block; margin-top: 3px; }
  .day-theme { font-size: 0.88rem; margin: 0 0 18px; }
  .timeline { position: relative; padding-left: 32px; }
  .timeline::before { content: ''; position: absolute; left: 10px; top: 0; bottom: 0; width: 3px; background: var(--ink); border-radius: 2px; }
  .tl-item { position: relative; margin-bottom: 16px; }
  .tl-dot { position: absolute; left: -27px; top: 8px; width: 14px; height: 14px; border-radius: 50%; border: 3px solid var(--ink); background: var(--yellow); }
  .tl-item.opt .tl-dot { background: var(--bg); }
  .tl-item.warn .tl-dot { background: #e2553f; }
  .tl-card { border: var(--border); border-radius: var(--radius); padding: 12px 14px; background: var(--bg); transition: box-shadow 0.15s; }
  .tl-card:hover { box-shadow: 4px 4px 0 var(--ink); }
  .tl-item.opt .tl-card { border-style: dashed; }
  .tl-item.warn .tl-card { background: #FFE3DD; }
  .tl-top { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }
  .tl-time { font-weight: 700; font-size: 0.85rem; background: var(--ink); color: var(--bg); border-radius: 8px; padding: 1px 7px; white-space: nowrap; }
  .tl-name { font-size: 0.95rem; font-weight: 700; flex: 1 1 160px; }
  .must-go, .tag, .opt-tag, .warn-tag { border: 2px solid var(--ink); border-radius: 999px; font-size: 0.68rem; font-weight: 700; padding: 2px 8px; white-space: nowrap; }
  .must-go { background: var(--coral); }
  .opt-tag { background: var(--bg); }
  .warn-tag { background: #e2553f; color: #fff; }
  .tag-flight { background: var(--blue); } .tag-train { background: var(--yellow); } .tag-car { background: var(--green); } .tag-walk { background: var(--coral); } .tag-bus { background: var(--purple); }
  .tl-note { font-size: 0.8rem; color: #5d5655; margin-top: 6px; line-height: 1.6; }
  .tl-warn { font-size: 0.8rem; margin-top: 6px; font-weight: 700; color: #a3301f; line-height: 1.6; }
  .tl-links { display: flex; gap: 6px; flex-wrap: wrap; margin-top: 8px; }
  .chip { display: inline-flex; align-items: center; gap: 4px; border: 2px solid var(--ink); border-radius: 10px; padding: 3px 9px; font-size: 0.75rem; background: #fff; cursor: pointer; text-decoration: none; color: var(--ink); white-space: nowrap; min-height: 30px; }
  .chip:hover { background: var(--yellow); }
  .chip.done { background: var(--green); }
  .backup { border: 3px dashed var(--ink); border-radius: var(--radius); padding: 12px 14px; margin-top: 6px; background: #F4F0FA; font-size: 0.82rem; line-height: 1.7; }
  .backup b { display: block; margin-bottom: 2px; }
  .day-nav { display: flex; justify-content: space-between; gap: 10px; margin-top: 18px; }
  .day-nav button { border: var(--border); border-radius: 999px; background: var(--bg); padding: 8px 16px; min-height: 44px; cursor: pointer; font-size: 0.85rem; }
  .day-nav button:disabled { opacity: .35; cursor: default; }
  .legend { display: flex; gap: 10px; flex-wrap: wrap; font-size: 0.75rem; margin-bottom: 14px; color: #5d5655; }
</style>
<section id="itinerary">
  <div class="section-title">🗓 每日行程</div>
  <div class="legend"><span>● 實心＝主行程</span><span>○ 虛線框＝有空再去</span><span style="color:#a3301f">● 紅色＝當天休館要調整</span><span>🔴 分頁上的紅點＝有提醒</span></div>
  <div class="day-tabs-wrap"><div class="day-tabs" id="dayTabs" role="tablist"></div></div>
  <div id="dayPanels"></div>
</section>

<!-- ===== HOTELS ===== -->
<style>
  .hotel-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 330px), 1fr)); gap: 14px; }
  .hotel-card { border: var(--border); border-radius: var(--radius); padding: 14px 16px; background: var(--bg); border-top-width: 8px; }
  .hotel-name { font-weight: 700; margin-bottom: 4px; }
  .hotel-meta { font-size: 0.8rem; color: #5d5655; line-height: 1.7; }
  .hotel-nights { display: inline-block; background: var(--ink); color: var(--bg); border-radius: 999px; font-size: 0.7rem; padding: 1px 8px; margin-left: 4px; vertical-align: 2px; }
</style>
<section id="hotels">
  <div class="section-title">🏨 住宿資訊</div>
  <div class="hotel-grid" id="hotel-list"></div>
  <p class="small muted" style="margin-top:10px">訂房代號、check-in 時間可以補在試算表，之後更新到這裡。</p>
</section>

<!-- ===== MAPCODE ===== -->
<style>
  .mc-search { width: 100%; font-size: 16px; padding: 10px 14px; border: var(--border); border-radius: 999px; background: #fff; margin-bottom: 14px; font-family: inherit; }
  .mc-table { width: 100%; border-collapse: separate; border-spacing: 0; border: var(--border); border-radius: var(--radius); overflow: hidden; font-size: 0.85rem; background: #fff; }
  .mc-table th, .mc-table td { padding: 9px 12px; text-align: left; border-bottom: 2px solid #eee4d6; vertical-align: middle; }
  .mc-table th { background: var(--yellow); font-size: 0.78rem; border-bottom: var(--border); }
  .mc-table tr:last-child td { border-bottom: none; }
  .mc-en { font-size: 0.72rem; color: #7a7270; }
  .mc-code { font-variant-numeric: tabular-nums; white-space: nowrap; font-weight: 700; }
  .mc-miss { color: #a3301f; font-size: 0.78rem; }
  @media (max-width: 600px) { .mc-table th:nth-child(2), .mc-table td:nth-child(2) { display: none; } }
</style>
<section id="mapcode">
  <div class="section-title">🧭 自駕 Mapcode</div>
  <p class="small muted" style="margin-bottom:12px">日本車上導航輸入 mapcode 最準。點代碼就能複製。</p>
  <input class="mc-search" id="mcSearch" type="search" placeholder="搜尋地點，例如：大內宿、牧場" aria-label="搜尋 mapcode 地點">
  <table class="mc-table">
    <thead><tr><th>地點</th><th>日期</th><th>Mapcode</th></tr></thead>
    <tbody id="mcBody"></tbody>
  </table>
  <p class="small muted" style="margin-top:10px">還沒有 mapcode 的：中禪寺湖、鬼怒楯岩大吊橋、大谷平和觀音、ろまんちっく村、Dontei 壽喜燒、那須花園暢貨中心等，建議出發前補齊。</p>
</section>

<!-- ===== CHECKLIST ===== -->
<style>
  .checklist { list-style: none; display: grid; grid-template-columns: minmax(0,1fr) minmax(0,1fr); gap: 8px; }
  @media (max-width: 500px) { .checklist { grid-template-columns: 1fr; } }
  .checklist li { display: flex; align-items: center; gap: 10px; border: var(--border); border-radius: 12px; padding: 10px 12px; min-height: 44px; cursor: pointer; transition: background 0.15s; font-size: 0.85rem; user-select: none; }
  .checklist li:hover { background: #f5f0e8; }
  .checklist li.checked { background: var(--green); text-decoration: line-through; opacity: 0.75; }
  .checklist li.hot { border-color: #c0412d; }
  .checklist li.hot::after { content: '優先'; margin-left: auto; font-size: 0.65rem; border: 2px solid var(--ink); border-radius: 999px; padding: 1px 6px; background: var(--coral); text-decoration: none; }
  .check-box { width: 20px; height: 20px; border: 3px solid var(--ink); border-radius: 6px; flex-shrink: 0; display: flex; align-items: center; justify-content: center; font-size: 0.8rem; }
  .checklist li.checked .check-box::after { content: '✓'; }
  .progress { height: 14px; border: var(--border); border-radius: 999px; overflow: hidden; margin-bottom: 14px; background: #fff; }
  .progress > div { height: 100%; background: var(--green); transition: width .3s; }
</style>
<section id="checklist">
  <div class="section-title">✅ 旅行待辦清單</div>
  <div class="progress" aria-hidden="true"><div id="todoBar" style="width:0"></div></div>
  <p class="small muted" style="margin:-6px 0 12px" id="todoCount"></p>
  <ul class="checklist" id="todoList"></ul>
</section>

<!-- ===== LUGGAGE ===== -->
<style>
  .luggage-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(160px, 1fr)); gap: 12px; }
  .luggage-category { border: var(--border); border-radius: var(--radius); padding: 14px; background: var(--bg); border-top-width: 6px; }
  .luggage-cat-title { font-weight: 700; font-size: 0.85rem; margin-bottom: 8px; padding-bottom: 6px; border-bottom: 2px solid var(--ink); }
  .luggage-item { display: flex; align-items: center; gap: 8px; padding: 6px 2px; cursor: pointer; font-size: 0.8rem; border-radius: 6px; user-select: none; }
  .luggage-item:hover { background: #f5f0e8; }
  .luggage-item.checked { text-decoration: line-through; opacity: 0.6; }
  .lug-box { width: 16px; height: 16px; border: 2.5px solid var(--ink); border-radius: 4px; flex-shrink: 0; display: flex; align-items: center; justify-content: center; font-size: 0.65rem; }
  .luggage-item.checked .lug-box::after { content: '✓'; }
</style>
<section id="luggage">
  <div class="section-title">🧳 行李清單</div>
  <div class="luggage-grid" id="luggageGrid"></div>
</section>

<!-- ===== TIPS ===== -->
<style>
  .tips-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 330px), 1fr)); gap: 14px; }
  .tip-card { border: var(--border); border-radius: var(--radius); padding: 16px; background: var(--yellow); }
  .tip-card.wide { grid-column: 1 / -1; }
  .tip-title { font-weight: 700; margin-bottom: 6px; font-size: 0.92rem; }
  .tip-body { font-size: 0.83rem; line-height: 1.75; }
  .spot { margin-top: 10px; }
  .spot b { display: block; }
  footer { text-align: center; padding: 32px 16px; font-size: 0.78rem; color: #8a8381; border-top: var(--border); margin-top: 32px; }
  .toast { position: fixed; left: 50%; bottom: 24px; transform: translate(-50%, 20px); background: var(--ink); color: var(--bg); padding: 10px 18px; border-radius: 999px; font-size: 0.85rem; opacity: 0; pointer-events: none; transition: opacity .2s, transform .2s; z-index: 200; }
  .toast.show { opacity: 1; transform: translate(-50%, 0); }
</style>
<section id="tips">
  <div class="section-title">📋 出發前注意事項</div>
  <div class="tips-grid">
    <div class="tip-card" style="background:var(--coral)">
      <div class="tip-title">🪪 自駕要帶日文譯本，不是國際駕照</div>
      <div class="tip-body">台灣駕照在日本要搭配「日文譯本」使用，台灣核發的國際駕照日本不承認。駕照正本＋日文譯本＋護照三樣要一起帶在身上，譯本可以到監理站申請。</div>
    </div>
    <div class="tip-card" style="background:var(--blue)">
      <div class="tip-title">🚗 雪地自駕</div>
      <div class="tip-body">12/26～1/2 會經過大內宿、會津、裏磐梯等積雪路段，租車務必指定雪胎（studless），建議四驅。加租 ETC 卡，高速公路比較方便。路面結冰時放慢車速、避免急煞。</div>
    </div>
    <div class="tip-card">
      <div class="tip-title">🥾 防滑鞋具必備</div>
      <div class="tip-body">三地（尤其是大內宿階梯和日光神社參道）常有路面結冰（黑冰），建議穿防水防滑雪靴，或加裝簡易冰爪。</div>
    </div>
    <div class="tip-card" style="background:var(--green)">
      <div class="tip-title">🧅 洋蔥式防風穿搭</div>
      <div class="tip-body">日本室內暖氣很強。內層穿發熱衣和毛衣，外層搭防風防水的厚羽絨外套，毛帽、圍巾、手套備齊。</div>
    </div>
    <div class="tip-card" style="background:var(--purple)">
      <div class="tip-title">🛣 休息站方向要注意</div>
      <div class="tip-body">試算表寫的蓮田、羽生休息站都是「上行」（往東京方向），12/26 北上時不會經過，1/2 回東京還車時才會遇到。北上時要停請改找下行的休息站。</div>
    </div>
    <div class="tip-card">
      <div class="tip-title">🏪 年末年始營業</div>
      <div class="tip-body">12/29～1/3 是日本的年末假期，很多店家、博物館公休或縮短營業。出發前一週把每個景點的官網或 Google 地圖營業時間再看一次。</div>
    </div>
    <div class="tip-card wide" style="background:#fff">
      <div class="tip-title">🗾 景點速覽</div>
      <div class="tip-body">
        <div class="spot"><b>日光東照宮</b>關東數一數二的神社，2017 年完成 40 年來最大規模修復，光陽明門就花了超過 10 億日圓。必看三猿、睡貓、鳴龍。</div>
        <div class="spot"><b>神橋</b>大谷川上的朱紅色木橋，日本三大奇橋之一，傳說是山神化身神蛇幫勝道上人渡河，是日光的代表拍照點。</div>
        <div class="spot"><b>伊呂坡山道（車上途經）</b>從東照宮往中禪寺湖的 48 個彎道，就是《頭文字 D》裡的伊呂坡。</div>
        <div class="spot"><b>華嚴瀑布</b>日本三大瀑布之一，中禪寺湖的水從 97 公尺高處傾瀉而下。</div>
        <div class="spot"><b>中禪寺湖</b>栃木縣最大的湖，約 2 萬年前男體山噴發形成。19 世紀末是外國人的避暑勝地，湖邊還有法國、比利時大使館別墅。</div>
        <div class="spot"><b>大內宿</b>江戶時代的驛站，還留有 47 棟茅草屋，沿著約 300 公尺的街道排列，1981 年列為國家重要傳統建造物群保存地區。</div>
        <div class="spot"><b>豬苗代湖</b>日本第四大湖，面積 104 平方公里，湖面倒映磐梯山，又叫「天鏡湖」。往返裏磐梯時可以順路看。</div>
      </div>
    </div>
  </div>
</section>

<footer>🌸 日本冬季之旅 2026–27 ・ 資料來源：japan_trip_final 試算表 ・ 營業資訊以官方公告為準</footer>
<div class="toast" id="toast" role="status" aria-live="polite"></div>

<script>
{
// ===== 每日行程資料 =====
// tags: flight / train / car / walk / bus；must 必去；opt 有空再去；warn 當天休館提醒；mc mapcode；q 地圖搜尋字
const itinerary = [
  { date:"12/23", dow:"三", year:2026, hotel:"東日本橋舒適酒店", color:"coral", theme:"抵達東京，晚上秋葉原逛 UNIQLO",
    items:[
      { time:"12:50", name:"台灣桃園 T1 出發（CX450）", tags:["flight"] },
      { time:"16:50", name:"抵達成田 T2", tags:["flight"] },
      { name:"京成成田 Sky Access 線 → 東日本橋", tags:["train"], note:"直通都營淺草線，不用轉車。班次參考 18:07→19:21／18:33→19:34／19:18→20:24" },
      { name:"飯店 Check in・放行李", tags:["walk"] },
      { name:"UNIQLO（友都八喜 秋葉原）", tags:["train"], must:true, q:"Yodobashi Akiba" },
      { name:"晚餐", tags:["walk"], note:"天丼 天雅 人形町店，之後去 OK Store 超市" },
    ], backup:"晚餐：天丼 天雅 人形町店 → OK Store" },
  { date:"12/24", dow:"四", year:2026, hotel:"東日本橋舒適酒店", color:"blue", theme:"東京迪士尼過聖誕",
    items:[
      { name:"東京迪士尼樂園 🎄", tags:["train"], must:true, note:"門票是指定日期，聖誕夜人潮多，務必提前買票並下載官方 App", q:"Tokyo Disneyland" },
      { name:"怪獸電力公司／美女與野獸", tags:["walk"], must:true },
      { name:"小熊維尼／米奇魔法音樂世界", tags:["walk"] },
      { name:"The D-Groovationz 4／玩具奇妙聖誕", tags:["walk"], note:"演出時間以 App 公告為準" },
    ] },
  { date:"12/25", dow:"五", year:2026, hotel:"東日本橋舒適酒店", color:"yellow", theme:"秋葉原、京橋採買日",
    items:[
      { name:"Beaver Bread 早餐", tags:["walk"], q:"Beaver Bread Tokyo" },
      { name:"秋葉原車站 月台牛奶站", tags:["train"] },
      { name:"Yodobashi Akiba（玩具／UNIQLO／雪鞋）", tags:["walk"], must:true, note:"雪靴、冰爪趁這天買齊，12/26 就要上山", q:"Yodobashi Akiba" },
      { name:"鐵路雜貨鋪 →（書泉）", tags:["walk"] },
      { name:"大丸 ete", tags:["walk"] },
      { name:"午餐", tags:["walk"] },
      { name:"montbell 京橋 →（UNIQLO）", tags:["train"], note:"補齊保暖裝備", q:"montbell Kyobashi" },
      { name:"咖啡店", tags:["walk"] },
      { name:"SHAKE SHACK 晚餐", tags:["walk"] },
    ], backup:"GENERAL STORE／靴の丸善 浅草" },
  { date:"12/26", dow:"六", year:2026, hotel:"東橫 INN 那須鹽原站西口", color:"green", theme:"人形町散步，下午開車北上那須",
    items:[
      { name:"小網神社", tags:["walk"], must:true, note:"以強運除厄聞名，可以洗錢祈求財運", q:"Koami Shrine" },
      { name:"人形燒", tags:["walk"] },
      { name:"Sucrerie 甜點", tags:["walk"] },
      { name:"森乃園", tags:["walk"], note:"人形町焙茶老店" },
      { name:"回飯店拿行李 →（午餐）", tags:["walk"] },
      { name:"船橋集合・取車開往那須", tags:["car"], must:true, note:"約 2.5～3 小時車程，記得確認雪胎與 ETC" },
      { name:"東橫 INN 那須鹽原站西口 Check in", tags:["car"], mc:"121 647 536" },
      { name:"Aeon Town／那須花園暢貨中心", tags:["car"], opt:true, q:"Nasu Garden Outlet" },
    ], backup:"北上請改找下行休息站（試算表寫的蓮田、羽生上行是往東京方向，1/2 回程才會經過）" },
  { date:"12/27", dow:"日", year:2026, hotel:"裏磐梯湖畔渡假村（一泊二食）", color:"coral", theme:"雪中大內宿與鶴城",
    items:[
      { name:"早餐", tags:["walk"] },
      { name:"大內宿", tags:["car"], must:true, mc:"433 583 467", note:"江戶時代茅草屋驛站，冬天路面結冰，穿防滑鞋", q:"Ouchi-juku" },
      { name:"午餐：壽司郎／吉野家／喜多方（Nimaruya Musashitei）", tags:["car"] },
      { name:"會津若松城（鶴之城）", tags:["car"], must:true, mc:"97 261 118", q:"Aizuwakamatsu Castle" },
      { name:"TARO CAFE", tags:["car"], mc:"413 118 586" },
      { name:"裏磐梯湖畔渡假村 Check in", tags:["car"], mc:"413 532 685", note:"一泊二食，晚餐在飯店吃，注意晚餐開始時間", q:"Urabandai Lake Resort" },
    ], backup:"Nakajima（豬排飯）／Nimaruya Musashitei（蕎麥麵）" },
  { date:"12/28", dow:"一", year:2026, hotel:"裏磐梯湖畔渡假村（一泊二食）", color:"blue", theme:"滑雪＋泡湯休息日",
    items:[
      { name:"滑雪 ⛷", tags:["car"], must:true, note:"雪場還沒決定，雪具租借、雪票也要先查" },
      { name:"飯店休息・泡湯", tags:["walk"] },
    ] },
  { date:"12/29", dow:"二", year:2026, hotel:"東橫 INN 那須鹽原站西口", color:"yellow", theme:"奧會津寶可夢公園 → 鹽原溫泉鄉",
    items:[
      { name:"Chansey Park（吉利蛋公園）", tags:["car"], mc:"397 417 066" },
      { name:"小池菓子", tags:["car"], mc:"397 417 754" },
      { name:"尾瀬街道みしま宿（道之驛）", tags:["car"], mc:"397 200 895" },
      { name:"Kamahiko 午餐", tags:["car"], mc:"548 188 481" },
      { name:"七ツ岩園地足湯（免費）", tags:["walk"], must:true, mc:"548 160 637" },
      { name:"Cheese Garden Shiobara Coffee", tags:["car"], mc:"121 664 059" },
      { name:"回那須", tags:["car"] },
    ], backup:"岩井屋菓子店（397 417 433）／カフェレストラン 洋燈／那須野原公園／千本松牧場" },
  { date:"12/30", dow:"三", year:2026, hotel:"東橫 INN 那須鹽原站西口", color:"green", theme:"那須高原：草莓、牧場、黑磯",
    items:[
      { name:"採草莓（那須高原農園 いちごの森）", tags:["car"], must:true, mc:"203 034 726", note:"建議先預約" },
      { name:"（Cheese Garden）", tags:["car"], opt:true },
      { name:"殺生石", tags:["car"], must:true, mc:"203 330 521", note:"傳說九尾狐化成的石頭，2022 年裂成兩半" },
      { name:"那須 北匠庵 午餐", tags:["car"], mc:"203 271 254" },
      { name:"Penny Lane Bakery", tags:["car"], mc:"203 210 792", note:"披頭四主題麵包店" },
      { name:"南ヶ丘牧場", tags:["car"], mc:"203 270 194", note:"免費入場，冬季營業時間較短" },
      { name:"黑磯站東口散步", tags:["walk"], must:true, mc:"121 801 224", note:"SHOZO 黒磯本店一帶的咖啡、雜貨小店" },
    ], backup:"Strawberry Forest" },
  { date:"12/31", dow:"四", year:2026, hotel:"宇都宮站前里士滿酒店附樓", color:"coral", theme:"鬼怒川溪谷 → 今市焼きうどん → 大谷 → 泡湯，除夕吃壽喜燒", alert:true,
    items:[
      { time:"9:00", name:"東橫 INN 退房，開往鬼怒川", tags:["car"], note:"車程約 1 小時" },
      { time:"10:00", name:"鬼怒楯岩大吊橋＋楯岩展望台", tags:["walk"], must:true, note:"戶外免費，散步約 30～40 分鐘看溪谷", q:"Kinu Tateiwa Otsuribashi" },
      { name:"龍王峽（走一小段）", tags:["car"], opt:true, note:"24 小時免費開放。冬天石階可能結冰，穿防滑鞋，走到虹見瀑布就折返", q:"Ryuokyo" },
      { name:"（順路）鬼怒川溫泉站看 SL 大樹", tags:["walk"], opt:true, note:"12/31 有運行，往鬼怒川的班次 9:33、13:30 從下今市出發", q:"Kinugawa Onsen Station" },
      { time:"12:15", name:"Bishamon（びしゃもん）焼きうどん 午餐", tags:["car"], must:true, mc:"132 787 341", note:"在今市，鐵板炒烏龍麵名店。11:00～15:30（LO 15:00），週二、三公休。常客滿，建議 11 點多就到；年末營業請先確認", q:"びしゃもん 日光市平ケ崎" },
      { time:"13:45", name:"大谷平和觀音＋大谷景觀公園", tags:["car"], note:"戶外，不受大谷資料館年末休館影響", q:"Oya Heiwa Kannon" },
      { time:"14:45", name:"道之驛 ろまんちっく村（溫泉、物產館）", tags:["car"], must:true, note:"年末年始無休，泡完湯剛好去吃晚餐", q:"道の駅うつのみや ろまんちっく村" },
      { time:"17:30", name:"宇都宮站前里士滿酒店附樓 Check in", tags:["car"], mc:"39 482 508" },
      { time:"18:00", name:"晚餐 Dontei 壽喜燒（9 位）", tags:["walk"], must:true, note:"除夕訂位請再確認一次" },
    ], backup:"日光江戶村：12/31 有開（9:30～16:00），可改成上午玩到 13:00 再去 Bishamon，但大谷或溫泉要擇一／東武世界廣場：12/31 是否營業請查官網／むさしの森珈琲 宇都宮八幡山公園店（39 541 533）／焼肉レストラン 阿吾羅（晚餐備案）。大谷資料館（12/26～1/3 休館）、八幡山公園卡丁車（年末年始休）已從行程移除" },
  { date:"1/1", dow:"五", year:2027, hotel:"宇都宮站前里士滿酒店附樓", color:"yellow", theme:"元旦日光：東照宮初詣、華嚴瀑布", alert:true,
    items:[
      { name:"日光東照宮＋二荒山神社 ⛩", tags:["car"], must:true, mc:"367 312 517", note:"元旦初詣人潮最多，建議 8 點前到，順路看神橋", q:"Nikko Toshogu" },
      { name:"午餐（日光市區或華嚴瀑布附近）", tags:["walk"] },
      { name:"伊呂坡山道（車上途經）", tags:["car"] },
      { name:"華嚴瀑布", tags:["car"], must:true, mc:"367 240 168", q:"Kegon Falls" },
      { name:"中禪寺湖（湯瀧瀑布）", tags:["car"], q:"Lake Chuzenji", note:"mapcode 待補" },
      { name:"日光車站周邊逛逛", tags:["walk"] },
    ], backup:"日光車站附近草莓大福：菓匠 おしやま" },
  { date:"1/2", dow:"六", year:2027, hotel:"東日本橋舒適酒店", color:"blue", theme:"回東京還車，錦糸町採買",
    items:[
      { time:"12:00", name:"東京還車", tags:["car"], must:true, note:"宇都宮出發約 2 小時，抓 9:30 前出發；回程可停蓮田、羽生休息站（上行）" },
      { name:"回飯店放行李", tags:["walk"] },
      { name:"Olinas 錦糸町", tags:["train"], q:"Olinas Kinshicho" },
      { name:"ROPÉ PICNIC／MUJI／Life 超市", tags:["walk"] },
    ] },
  { date:"1/3", dow:"日", year:2027, hotel:"東日本橋舒適酒店", color:"green", theme:"鎌倉一日遊＋江之電", alert:true,
    items:[
      { name:"鎌倉紅谷 小町通店（咖啡）", tags:["train"], must:true, q:"Kamakura Beniya Komachi" },
      { name:"大佛燒", tags:["walk"] },
      { name:"鶴岡八幡宮 ⛩", tags:["walk"], must:true, note:"新年第三天仍是初詣人潮", q:"Tsurugaoka Hachimangu" },
      { name:"若宮大路土產街", tags:["walk"] },
      { name:"江之島電車 🚃", tags:["train"], must:true, note:"江之電一日券「のりおりくん」" },
      { name:"藤澤站回東京", tags:["train"] },
    ] },
  { date:"1/4", dow:"一", year:2027, hotel:"東日本橋舒適酒店", color:"coral", theme:"大宮鐵道博物館",
    items:[
      { name:"大宮鐵道博物館 🚂", tags:["train"], must:true, note:"10:00～17:00，週二休館，1/4 正常開館。可提前在超商買票", q:"The Railway Museum Saitama" },
      { name:"午餐（館內或大宮站）", tags:["walk"] },
      { name:"下午尚未安排", tags:["walk"], opt:true, note:"可以待到閉館，或回大宮站逛站內商場、補伴手禮" },
    ] },
  { date:"1/5", dow:"二", year:2027, hotel:"🏠 回台灣", color:"blue", theme:"回家囉",
    items:[
      { time:"11:00", name:"從飯店出發前往成田 T2", tags:["train"], note:"京成 Sky Access 線約 1 小時，12:30 前到機場" },
      { time:"15:30", name:"CX451 起飛", tags:["flight"] },
      { time:"18:40", name:"抵達台灣桃園 T1 🎉", tags:["flight"] },
    ] },
];

const hotels = [
  { name:"東日本橋舒適酒店", dates:"12/23–12/26・1/2–1/5", nights:6, note:"東京市區，都營淺草線東日本橋站旁", color:"coral" },
  { name:"東橫 INN 那須鹽原站西口", dates:"12/26–12/27・12/29–12/31", nights:3, note:"那須自駕基地", mc:"121 647 536", color:"green" },
  { name:"裏磐梯湖畔渡假村", dates:"12/27–12/29", nights:2, note:"一泊二食（含早晚餐）", mc:"413 532 685", color:"blue" },
  { name:"宇都宮站前里士滿酒店附樓", dates:"12/31–1/2", nights:2, note:"宇都宮站前，去日光方便", mc:"39 482 508", color:"yellow" },
];

const todos = [
  { id:"todo-0", t:"機票 CX450／CX451" },
  { id:"todo-1", t:"東京迪士尼 12/24 門票＋下載 App", hot:true },
  { id:"todo-2", t:"確認四間飯店訂房（共 13 晚）" },
  { id:"todo-3", t:"租車：雪胎、四驅、ETC 卡、船橋取車／東京還車", hot:true },
  { id:"todo-4", t:"申請駕照日文譯本（監理站）", hot:true },
  { id:"todo-5", t:"確認 12/31 Dontei 壽喜燒 18:00・9 位", hot:true },
  { id:"todo-6", t:"確認 12/31 Bishamon、ろまんちっく村年末營業", hot:true },
  { id:"todo-7", t:"決定 12/28 雪場、查雪具租借" },
  { id:"todo-8", t:"預約 12/30 採草莓" },
  { id:"todo-9", t:"鐵道博物館 1/4 門票（超商預購較便宜）" },
  { id:"todo-10", t:"安排 1/4 下午行程" },
  { id:"todo-11", t:"補齊缺少的 mapcode" },
  { id:"todo-12", t:"買雪靴／冰爪（12/25 Yodobashi）" },
  { id:"todo-13", t:"日本 eSIM／網卡" },
  { id:"todo-14", t:"換日幣" },
  { id:"todo-15", t:"Suica（手機或實體卡）" },
  { id:"todo-16", t:"Google Maps 離線地圖" },
  { id:"todo-17", t:"Google 翻譯日語離線包" },
  { id:"todo-18", t:"旅遊保險（含雪地活動）" },
  { id:"todo-19", t:"列印行程與訂房確認信" },
];

const luggage = [
  { category:"🛂 證件", items:["護照（效期 6 個月以上）","護照影本","台灣駕照正本","駕照日文譯本","訂房確認信","緊急聯絡卡"] },
  { category:"💴 金錢", items:["日幣現金","信用卡（海外刷卡）","Suica 卡","eSIM／網卡"] },
  { category:"🧥 保暖衣物", items:["發熱衣（2 件以上）","毛衣／厚上衣","羽絨外套","防風防水外層","保暖長褲","毛帽","圍巾","手套","厚襪子（3 雙以上）"] },
  { category:"👟 鞋類", items:["防水防滑雪靴","簡易冰爪","室內拖鞋"] },
  { category:"🎿 滑雪", items:["雪褲（若未租）","滑雪手套","護目鏡","安全帽（若未租）","防曬乳 SPF50+"] },
  { category:"💊 醫藥", items:["感冒藥","腸胃藥","暈車藥","OK 繃","保濕護唇膏","護手霜","暖暖包"] },
  { category:"🔌 3C", items:["手機充電線","行動電源","相機＋記憶卡","轉接插頭（日本雙孔 A 型）","車用手機架","耳機"] },
  { category:"🧴 盥洗", items:["洗面乳","牙刷牙膏","洗髮精（小瓶）","保濕乳液","刮鬍刀","隱形眼鏡用品"] },
  { category:"👜 其他", items:["環保購物袋","垃圾袋","睡眠眼罩","摺疊傘","零食"] },
];

const colorBg = { coral:'#F2A497', yellow:'#F6D27A', blue:'#A8D3E6', green:'#B9DAA5' };
const tagMap = { flight:['✈ 航班','tag-flight'], train:['🚃 電車','tag-train'], car:['🚗 自駕','tag-car'], walk:['🚶 步行','tag-walk'], bus:['🚌 巴士','tag-bus'] };
const esc = s => String(s ?? '').replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const mapUrl = q => 'https://www.google.com/maps/search/?api=1&query=' + encodeURIComponent(q);
const store = {
  get(k){ try { return JSON.parse(localStorage.getItem(k) || '{}'); } catch(e){ return {}; } },
  set(k,v){ try { localStorage.setItem(k, JSON.stringify(v)); } catch(e){} }
};
const toastEl = document.getElementById('toast');
let toastTimer;
function toast(msg){ toastEl.textContent = msg; toastEl.classList.add('show'); clearTimeout(toastTimer); toastTimer = setTimeout(() => toastEl.classList.remove('show'), 1600); }
async function copyText(text, btn){
  let ok = false;
  try { await navigator.clipboard.writeText(text); ok = true; } catch(e){
    try { const ta = document.createElement('textarea'); ta.value = text; document.body.appendChild(ta); ta.select(); ok = document.execCommand('copy'); ta.remove(); } catch(e2){}
  }
  toast(ok ? '已複製 ' + text : '複製失敗，請手動輸入 ' + text);
  if (ok && btn){ btn.classList.add('done'); setTimeout(() => btn.classList.remove('done'), 1200); }
}

// ===== 行程 =====
function itemHTML(it){
  const cls = ['tl-item', it.opt ? 'opt' : '', it.warn ? 'warn' : ''].join(' ');
  const links = [];
  if (it.mc) links.push(`<button type="button" class="chip" data-copy="${esc(it.mc)}">🧭 ${esc(it.mc)}</button>`);
  if (it.mc || it.q) links.push(`<a class="chip" href="${mapUrl(it.q || it.name.replace(/[（(].*?[）)]/g,''))}" target="_blank" rel="noopener">📍 地圖</a>`);
  return `<div class="${cls}"><div class="tl-dot"></div><div class="tl-card">
    <div class="tl-top">
      ${it.time ? `<span class="tl-time">${esc(it.time)}</span>` : ''}
      <div class="tl-name">${esc(it.name)}</div>
      ${it.warn ? '<span class="warn-tag">⚠ 休館</span>' : ''}
      ${it.must ? '<span class="must-go">⭐ 必去</span>' : ''}
      ${it.opt ? '<span class="opt-tag">有空再去</span>' : ''}
      ${it.tags.map(t => `<span class="tag ${tagMap[t]?.[1]||''}">${tagMap[t]?.[0]||esc(t)}</span>`).join('')}
    </div>
    ${it.warn ? `<div class="tl-warn">⚠️ ${esc(it.warn)}</div>` : ''}
    ${it.note ? `<div class="tl-note">💬 ${esc(it.note)}</div>` : ''}
    ${links.length ? `<div class="tl-links">${links.join('')}</div>` : ''}
  </div></div>`;
}
const tabs = document.getElementById('dayTabs');
const panels = document.getElementById('dayPanels');
tabs.innerHTML = itinerary.map((d,i) => `<button type="button" role="tab" class="day-tab" data-day="${i}">${esc(d.date)}（${esc(d.dow)}）${d.alert ? '<span class="dot" aria-label="有提醒"></span>' : ''}</button>`).join('');
panels.innerHTML = itinerary.map((d,i) => `<div class="day-panel" role="tabpanel" id="panel-${i}">
  <div class="day-header">
    <div class="day-date-badge" style="background:${colorBg[d.color]}">Day ${i+1}・${d.year}/${esc(d.date)}（${esc(d.dow)}）</div>
    <div class="day-hotel">今晚住宿<br><span>${esc(d.hotel)}</span></div>
  </div>
  <p class="day-theme muted">${esc(d.theme)}</p>
  <div class="timeline">${d.items.map(itemHTML).join('')}</div>
  ${d.backup ? `<div class="backup"><b>🔁 備案／其他</b>${esc(d.backup)}</div>` : ''}
  <div class="day-nav"><button type="button" data-step="-1" ${i===0?'disabled':''}>← 前一天</button><button type="button" data-step="1" ${i===itinerary.length-1?'disabled':''}>後一天 →</button></div>
</div>`).join('');

let current = 0;
function switchDay(idx, scroll){
  current = Math.max(0, Math.min(itinerary.length - 1, idx));
  document.querySelectorAll('.day-tab').forEach((t,i) => { t.classList.toggle('active', i===current); t.setAttribute('aria-selected', i===current); });
  document.querySelectorAll('.day-panel').forEach((p,i) => p.classList.toggle('active', i===current));
  document.querySelectorAll('.day-tab')[current]?.scrollIntoView({ behavior:'smooth', block:'nearest', inline:'center' });
  if (scroll) document.getElementById('itinerary').scrollIntoView({ behavior:'smooth' });
  store.set('day', { i: current });
}
tabs.addEventListener('click', e => { const b = e.target.closest('[data-day]'); if (b) switchDay(+b.dataset.day); });
panels.addEventListener('click', e => { const b = e.target.closest('[data-step]'); if (b) switchDay(current + (+b.dataset.step), true); });
tabs.addEventListener('keydown', e => { if (e.key === 'ArrowRight') { switchDay(current+1); tabs.children[current].focus(); } if (e.key === 'ArrowLeft') { switchDay(current-1); tabs.children[current].focus(); } });
document.getElementById('alerts').addEventListener('click', e => { const b = e.target.closest('[data-go]'); if (b) switchDay(+b.dataset.go, true); });

// 預設：旅途中自動跳到今天，否則回到上次看的那天
(function(){
  const now = new Date();
  const idx = itinerary.findIndex(d => { const [m,dd] = d.date.split('/').map(Number); return now.getFullYear()===d.year && now.getMonth()+1===m && now.getDate()===dd; });
  switchDay(idx >= 0 ? idx : (store.get('day').i || 0));
})();

// ===== 住宿 =====
document.getElementById('hotel-list').innerHTML = hotels.map(h => `<div class="hotel-card" style="border-top-color:${colorBg[h.color]}">
  <div class="hotel-name">🏨 ${esc(h.name)}<span class="hotel-nights">${h.nights} 晚</span></div>
  <div class="hotel-meta">📅 ${esc(h.dates)}<br>📍 ${esc(h.note)}</div>
  ${h.mc ? `<div class="tl-links"><button type="button" class="chip" data-copy="${esc(h.mc)}">🧭 ${esc(h.mc)}</button></div>` : ''}
</div>`).join('');

// ===== Mapcode 表 =====
const mcRows = [];
itinerary.forEach(d => d.items.forEach(it => { if (it.mc) mcRows.push({ name: it.name.replace(/（.*?）$/,'').replace(/ Check in$/,''), date: d.date, mc: it.mc }); }));
mcRows.push({ name:'岩井屋菓子店', date:'12/29 備案', mc:'397 417 433' });
mcRows.push({ name:'むさしの森珈琲 宇都宮八幡山公園店', date:'12/31 備案', mc:'39 541 533' });
mcRows.push({ name:'中禪寺湖', date:'1/1', mc:'' });
const enName = { '大內宿':'Ouchi-juku','會津若松城':'Aizuwakamatsu Castle','殺生石':'Killing Stone','南ヶ丘牧場':'Minamigaoka Farm','大谷資料館':'Oya History Museum','日光東照宮＋二荒山神社 ⛩':'Nikko Toshogu','華嚴瀑布':'Kegon Falls','裏磐梯湖畔渡假村':'Urabandai Lake Resort' };
function renderMc(filter){
  const f = (filter || '').trim().toLowerCase();
  const rows = mcRows.filter(r => !f || (r.name + r.date + r.mc + (enName[r.name]||'')).toLowerCase().includes(f));
  document.getElementById('mcBody').innerHTML = rows.length ? rows.map(r => `<tr>
    <td>${esc(r.name)}${enName[r.name] ? `<div class="mc-en">${esc(enName[r.name])}</div>` : ''}</td>
    <td style="white-space:nowrap">${esc(r.date)}</td>
    <td>${r.mc ? `<button type="button" class="chip mc-code" data-copy="${esc(r.mc)}">${esc(r.mc)}</button>` : '<span class="mc-miss">待補</span>'}</td>
  </tr>`).join('') : '<tr><td colspan="3" class="muted">找不到符合的地點</td></tr>';
}
renderMc();
document.getElementById('mcSearch').addEventListener('input', e => renderMc(e.target.value));
document.addEventListener('click', e => { const b = e.target.closest('[data-copy]'); if (b) copyText(b.dataset.copy, b); });

// ===== 待辦 =====
const todoState = store.get('todo');
const todoList = document.getElementById('todoList');
todoList.innerHTML = todos.map(t => `<li role="checkbox" tabindex="0" aria-checked="${!!todoState[t.id]}" data-id="${t.id}" class="${todoState[t.id]?'checked':''} ${t.hot?'hot':''}"><div class="check-box"></div>${esc(t.t)}</li>`).join('');
function updateTodo(){
  const done = todos.filter(t => todoState[t.id]).length;
  document.getElementById('todoBar').style.width = (done / todos.length * 100) + '%';
  document.getElementById('todoCount').textContent = `已完成 ${done} / ${todos.length}`;
}
function toggleTodo(li){ const id = li.dataset.id; todoState[id] = !todoState[id]; li.classList.toggle('checked', todoState[id]); li.setAttribute('aria-checked', todoState[id]); store.set('todo', todoState); updateTodo(); }
todoList.addEventListener('click', e => { const li = e.target.closest('li'); if (li) toggleTodo(li); });
todoList.addEventListener('keydown', e => { if ((e.key===' '||e.key==='Enter') && e.target.matches('li')) { e.preventDefault(); toggleTodo(e.target); } });
updateTodo();

// ===== 行李 =====
const lugState = store.get('lug');
const lugColors = ['coral','yellow','blue','green'];
const grid = document.getElementById('luggageGrid');
grid.innerHTML = luggage.map((cat,ci) => `<div class="luggage-category" style="border-top-color:var(--${lugColors[ci%4]})">
  <div class="luggage-cat-title">${esc(cat.category)}</div>
  ${cat.items.map((item,ii) => { const id = `lug-${ci}-${ii}`; return `<div class="luggage-item ${lugState[id]?'checked':''}" role="checkbox" tabindex="0" aria-checked="${!!lugState[id]}" data-id="${id}"><div class="lug-box"></div>${esc(item)}</div>`; }).join('')}
</div>`).join('');
function toggleLug(el){ const id = el.dataset.id; lugState[id] = !lugState[id]; el.classList.toggle('checked', lugState[id]); el.setAttribute('aria-checked', lugState[id]); store.set('lug', lugState); }
grid.addEventListener('click', e => { const el = e.target.closest('.luggage-item'); if (el) toggleLug(el); });
grid.addEventListener('keydown', e => { if ((e.key===' '||e.key==='Enter') && e.target.matches('.luggage-item')) { e.preventDefault(); toggleLug(e.target); } });

// ===== 倒數 =====
function updateCountdown(){
  const diff = new Date('2026-12-23T12:50:00+08:00') - new Date();
  const el = document.getElementById('countdown-num');
  const unit = document.getElementById('countdown-unit');
  if (diff <= 0) {
    const back = new Date('2027-01-05T18:40:00+08:00') - new Date();
    el.textContent = back > 0 ? '🎉' : '🏠';
    unit.textContent = back > 0 ? '已出發！旅途愉快！' : '平安回家！';
    return;
  }
  const days = Math.floor(diff / 86400000);
  const hrs = Math.floor((diff % 86400000) / 3600000);
  const mins = Math.floor((diff % 3600000) / 60000);
  if (days > 0) { el.textContent = days; unit.textContent = `天（又 ${hrs} 小時）`; }
  else { el.textContent = `${hrs}:${String(mins).padStart(2,'0')}`; unit.textContent = '小時分鐘後出發！'; }
}
updateCountdown();
setInterval(updateCountdown, 60000);
}
</script>
</body>
</html>
