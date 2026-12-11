<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>NOGIZAKA46 LIVE HUB | ARENA COUNTDOWN</title>
  <style>
    :root {
      --arena-bg: #070510;
      --arena-panel: rgba(18, 12, 36, 0.86);
      --arena-card: rgba(24, 16, 48, 0.92);
      --ink-main: #fbf9ff;
      --ink-sub: #c6b8eb;
      --purple: #9b5de5;
      --pink: #ff5ec4;
      --cyan: #5ce1e6;
      --gold: #ffd166;
      --border: rgba(216, 180, 254, 0.22);
      --radius-xl: 26px;
      --radius-lg: 18px;
      --radius-md: 12px;
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: "Hiragino Kaku Gothic ProN", "Yu Gothic", "Meiryo", sans-serif;
      color: var(--ink-main);
      line-height: 1.65;
      background-color: var(--arena-bg);
      background-image:
        radial-gradient(circle at 22% 8%, rgba(155, 93, 229, 0.36), transparent 42%),
        radial-gradient(circle at 78% 12%, rgba(255, 94, 196, 0.28), transparent 40%),
        radial-gradient(circle at 50% 95%, rgba(92, 225, 230, 0.16), transparent 55%),
        linear-gradient(180deg, #070510 0%, #0d071c 55%, #06040d 100%);
      overflow-x: hidden;
    }

    /* ステージ照明のビーム */
    .stage-beams {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
      opacity: 0.55;
      background:
        conic-gradient(from 165deg at 18% -8%, transparent 0deg, rgba(155, 93, 229, 0.22) 18deg, transparent 36deg),
        conic-gradient(from 195deg at 50% -10%, transparent 0deg, rgba(255, 255, 255, 0.12) 14deg, transparent 28deg),
        conic-gradient(from 225deg at 82% -8%, transparent 0deg, rgba(255, 94, 196, 0.22) 18deg, transparent 36deg);
    }

    /* ヘッダー */
    .topbar {
      position: sticky;
      top: 0;
      z-index: 60;
      backdrop-filter: blur(16px);
      background: rgba(7, 5, 16, 0.84);
      border-bottom: 1px solid var(--border);
    }
    .topbar-inner {
      max-width: 1040px;
      margin: 0 auto;
      padding: 12px 20px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
      flex-wrap: wrap;
    }
    .brand {
      font-weight: 900;
      letter-spacing: 0.14em;
      font-size: 0.94rem;
      display: flex;
      align-items: center;
      gap: 9px;
      text-shadow: 0 0 18px rgba(155, 93, 229, 0.65);
    }
    .brand-dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--pink), var(--cyan));
      box-shadow: 0 0 14px var(--pink);
    }
    .nav { display: flex; gap: 4px; flex-wrap: wrap; }
    .nav a {
      color: var(--ink-sub);
      text-decoration: none;
      font-size: 0.84rem;
      padding: 6px 12px;
      border-radius: 999px;
      transition: 0.18s ease;
    }
    .nav a:hover {
      color: #fff;
      background: rgba(155, 93, 229, 0.24);
    }

    /* メインステージ */
    .stage-wrap {
      position: relative;
      z-index: 1;
      max-width: 1040px;
      margin: 26px auto 80px;
      padding: 0 20px;
      display: grid;
      gap: 22px;
    }

    .hero {
      position: relative;
      overflow: hidden;
      border-radius: var(--radius-xl);
      padding: 38px 28px 30px;
      border: 1px solid rgba(255, 94, 196, 0.36);
      background:
        radial-gradient(circle at 50% 0%, rgba(255, 94, 196, 0.24), transparent 55%),
        linear-gradient(160deg, rgba(24, 13, 54, 0.96), rgba(11, 7, 26, 0.98));
      box-shadow:
        0 0 0 1px rgba(155, 93, 229, 0.25) inset,
        0 28px 80px rgba(0, 0, 0, 0.65),
        0 0 50px rgba(155, 93, 229, 0.22);
    }

    .hero-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
      margin-bottom: 16px;
    }
    .pill {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 0.76rem;
      font-weight: 800;
      letter-spacing: 0.12em;
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid rgba(255, 255, 255, 0.22);
    }
    .pill-live::before {
      content: "";
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: var(--cyan);
      box-shadow: 0 0 12px var(--cyan);
      animation: pulse 1.6s infinite ease-in-out;
    }
    @keyframes pulse {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.4; transform: scale(0.75); }
    }

    .hero h1 {
      margin: 0;
      font-size: clamp(1.85rem, 4.5vw, 3rem);
      line-height: 1.15;
      text-shadow: 0 0 28px rgba(255, 94, 196, 0.35);
    }
    .hero-lead {
      margin: 10px 0 20px;
      color: var(--ink-sub);
      font-size: 0.96rem;
    }
    .tag-venue { color: #ff85d0; font-weight: 700; }
    .tag-stream { color: #7ceeff; font-weight: 700; }

    .selector-row {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 22px;
    }
    select {
      flex: 1 1 320px;
      padding: 12px 16px;
      border-radius: var(--radius-md);
      border: 1px solid rgba(155, 93, 229, 0.55);
      background: rgba(6, 4, 14, 0.9);
      color: #fff;
      font-size: 0.96rem;
    }
    .status-chip {
      padding: 11px 16px;
      border-radius: var(--radius-md);
      background: rgba(155, 93, 229, 0.16);
      border: 1px solid var(--border);
      font-size: 0.86rem;
      color: #f5eaff;
    }

    /* LED風カウントダウン */
    .countdown-grid {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 12px;
    }
    .time-box {
      position: relative;
      overflow: hidden;
      border-radius: var(--radius-lg);
      padding: 20px 12px 16px;
      text-align: center;
      background:
        repeating-linear-gradient(
          0deg,
          rgba(255, 255, 255, 0.025) 0px,
          rgba(255, 255, 255, 0.025) 1px,
          transparent 1px,
          transparent 4px
        ),
        rgba(6, 4, 16, 0.88);
      border: 1px solid rgba(92, 225, 230, 0.35);
      box-shadow: 0 0 24px rgba(155, 93, 229, 0.2) inset;
    }
    .time-box::before {
      content: "";
      position: absolute;
      inset: 0 0 auto 0;
      height: 3px;
      background: linear-gradient(90deg, var(--purple), var(--pink), var(--cyan));
    }
    .time-num {
      font-size: clamp(2.1rem, 5.2vw, 3.3rem);
      font-weight: 900;
      line-height: 1.05;
      font-variant-numeric: tabular-nums;
      color: #fff;
      text-shadow: 0 0 18px rgba(92, 225, 230, 0.45), 0 0 34px rgba(255, 94, 196, 0.35);
    }
    .time-unit {
      margin-top: 7px;
      font-size: 0.74rem;
      letter-spacing: 0.2em;
      color: var(--ink-sub);
      font-weight: 800;
    }

    /* ペンライト海ステージバナー */
    .arena-banner {
      position: relative;
      margin-top: 24px;
      height: 152px;
      border-radius: var(--radius-lg);
      overflow: hidden;
      border: 1px solid var(--border);
      background:
        radial-gradient(circle at 50% 120%, rgba(155, 93, 229, 0.65), rgba(255, 94, 196, 0.22) 45%, #070510 78%);
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      padding: 18px 20px;
      gap: 12px;
      flex-wrap: wrap;
    }
    .penlight-sea {
      position: absolute;
      inset: auto 0 0 0;
      height: 62px;
      background-image:
        radial-gradient(2px 2px at 8% 70%, #d8b4fe 99%, transparent),
        radial-gradient(2.5px 2.5px at 16% 45%, #ff5ec4 99%, transparent),
        radial-gradient(2px 2px at 24% 80%, #5ce1e6 99%, transparent),
        radial-gradient(2.5px 2.5px at 33% 52%, #c084fc 99%, transparent),
        radial-gradient(2px 2px at 42% 72%, #ffd166 99%, transparent),
        radial-gradient(2.5px 2.5px at 51% 40%, #ff5ec4 99%, transparent),
        radial-gradient(2px 2px at 60% 78%, #a855f7 99%, transparent),
        radial-gradient(2.5px 2.5px at 69% 50%, #5ce1e6 99%, transparent),
        radial-gradient(2px 2px at 78% 74%, #f472b6 99%, transparent),
        radial-gradient(2.5px 2.5px at 87% 46%, #c084fc 99%, transparent),
        radial-gradient(2px 2px at 94% 76%, #5ce1e6 99%, transparent);
      background-size: 240px 62px;
      background-repeat: repeat-x;
      opacity: 0.92;
      pointer-events: none;
    }
    .banner-title {
      position: relative;
      z-index: 1;
      font-size: clamp(1.15rem, 2.8vw, 1.75rem);
      font-weight: 900;
      letter-spacing: 0.14em;
    }
    .banner-sub {
      position: relative;
      z-index: 1;
      font-size: 0.82rem;
      color: var(--ink-sub);
      margin-top: 2px;
    }
    .banner-clock {
      position: relative;
      z-index: 1;
      font-size: 0.82rem;
      padding: 7px 13px;
      border-radius: 999px;
      background: rgba(7, 5, 16, 0.72);
      border: 1px solid var(--border);
    }

    /* セクション */
    .section {
      background: var(--arena-panel);
      border: 1px solid var(--border);
      border-radius: var(--radius-xl);
      padding: 26px;
      backdrop-filter: blur(12px);
      box-shadow: 0 18px 46px rgba(0, 0, 0, 0.42);
    }
    .section-head {
      display: flex;
      align-items: baseline;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
      margin-bottom: 18px;
    }
    .section h2 {
      margin: 0;
      font-size: 1.24rem;
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .section h2::before {
      content: "";
      width: 6px;
      height: 22px;
      border-radius: 999px;
      background: linear-gradient(180deg, var(--cyan), var(--pink));
    }
    .note { font-size: 0.84rem; color: var(--ink-sub); }

    .table-wrap { overflow-x: auto; }
    table { width: 100%; border-collapse: separate; border-spacing: 0; font-size: 0.94rem; }
    th, td { padding: 13px 14px; border-bottom: 1px solid rgba(255, 255, 255, 0.09); text-align: left; }
    th {
      background: rgba(155, 93, 229, 0.2);
      color: #f3e8ff;
      font-size: 0.83rem;
      letter-spacing: 0.05em;
    }
    tbody tr:hover td { background: rgba(255, 255, 255, 0.04); }

    .swatch {
      display: inline-block;
      width: 16px;
      height: 16px;
      border-radius: 5px;
      vertical-align: -3px;
      margin-right: 8px;
      border: 1px solid rgba(255, 255, 255, 0.45);
      box-shadow: 0 0 10px rgba(255, 255, 255, 0.22);
    }

    .vote-toolbar { display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 18px; }
    button { font: inherit; cursor: pointer; border-radius: var(--radius-md); transition: transform 0.12s ease; }
    button:active { transform: scale(0.97); }
    .btn-vote {
      border: none;
      color: #fff;
      font-weight: 700;
      padding: 10px 16px;
      background: linear-gradient(135deg, var(--purple), var(--pink));
      box-shadow: 0 6px 20px rgba(255, 94, 196, 0.26);
    }
    .btn-ghost {
      background: rgba(255, 255, 255, 0.06);
      color: var(--ink-sub);
      border: 1px solid var(--border);
      padding: 10px 14px;
      font-weight: 600;
    }
    .bar-row { margin-bottom: 12px; }
    .bar-meta { display: flex; justify-content: space-between; font-size: 0.92rem; font-weight: 600; margin-bottom: 5px; }
    .bar-track { height: 11px; border-radius: 999px; background: rgba(255, 255, 255, 0.1); overflow: hidden; }
    .bar-fill {
      height: 100%;
      width: 0%;
      border-radius: 999px;
      background: linear-gradient(90deg, var(--purple), var(--pink), var(--cyan));
      transition: width 0.28s ease;
    }

    .progress-head { display: flex; justify-content: space-between; margin-bottom: 8px; font-size: 0.92rem; font-weight: 700; }
    .checklist {
      list-style: none;
      padding: 0;
      margin: 16px 0 0;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 10px;
    }
    .checklist li {
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: var(--radius-md);
      padding: 12px 14px;
      display: flex;
      align-items: center;
      gap: 10px;
      background: rgba(255, 255, 255, 0.04);
    }
    .checklist label.done { text-decoration: line-through; color: #8c7db3; }

    .link-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 12px;
    }
    .link-card {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 16px 18px;
      border-radius: var(--radius-lg);
      border: 1px solid var(--border);
      text-decoration: none;
      color: var(--ink-main);
      font-weight: 700;
      background: rgba(255, 255, 255, 0.05);
      transition: transform 0.15s ease, border-color 0.15s ease;
    }
    .link-card:hover { transform: translateY(-2px); border-color: var(--pink); }

    @media (max-width: 680px) {
      .countdown-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .hero { padding: 28px 18px 22px; }
      .section { padding: 20px 16px; }
    }
    @media (prefers-reduced-motion: reduce) {
      .pill-live::before, .bar-fill, .link-card, button { animation: none; transition: none; }
    }
  </style>
</head>
<body>
  <div class="stage-beams" aria-hidden="true"></div>

  <header class="topbar">
    <div class="topbar-inner">
      <div class="brand"><span class="brand-dot"></span>NOGIZAKA46 ARENA HUB</div>
      <nav class="nav">
        <a href="#sec-countdown">カウントダウン</a>
        <a href="#sec-schedule">スケジュール</a>
        <a href="#sec-penlight">ペンライト</a>
        <a href="#sec-vote">セトリ投票</a>
        <a href="#sec-check">持ち物</a>
        <a href="#sec-links">リンク</a>
      </nav>
    </div>
  </header>

  <div class="stage-wrap">
    <section class="hero" id="sec-countdown">
      <div class="hero-top">
        <span class="pill">NIPPON BUDOKAN · ARENA STAGE</span>
        <span class="pill pill-live" id="liveBadge">AUTO SYNC</span>
      </div>
      <h1>次回ライブ カウントダウン</h1>
      <p class="hero-lead">
        開演時刻に合わせて次公演へ自動連動（<span class="tag-venue">現地参戦</span> / <span class="tag-stream">配信視聴</span>）
      </p>

      <div class="selector-row">
        <select id="targetSelect" aria-label="対象公演">
          <option value="2026-12-16T18:00:00+09:00">6期生全国ツアー2026 FINAL! (12/16)</option>
          <option value="2026-12-17T18:30:00+09:00">43rdSGアンダーライブ DAY1 (12/17)</option>
          <option value="2026-12-18T18:30:00+09:00">43rdSGアンダーライブ DAY2 (12/18)</option>
          <option value="2026-12-19T18:00:00+09:00">乃木坂46 大感謝祭2026 (12/19)</option>
        </select>
        <div class="status-chip" id="statusText">同期中...</div>
      </div>

      <div class="countdown-grid" aria-live="polite">
        <div class="time-box"><div class="time-num" id="cdDays">00</div><div class="time-unit">DAYS</div></div>
        <div class="time-box"><div class="time-num" id="cdHours">00</div><div class="time-unit">HOURS</div></div>
        <div class="time-box"><div class="time-num" id="cdMins">00</div><div class="time-unit">MINUTES</div></div>
        <div class="time-box"><div class="time-num" id="cdSecs">00</div><div class="time-unit">SECONDS</div></div>
      </div>

      <div class="arena-banner">
        <div>
          <div class="banner-title">MAIN STAGE &amp; PENLIGHT SEA</div>
          <div class="banner-sub">4DAYS COUNTDOWN · SETLIST VOTE · PACKING CHECKLIST</div>
        </div>
        <div class="banner-clock" id="targetClock">目標時刻: --</div>
        <div class="penlight-sea" aria-hidden="true"></div>
      </div>
    </section>

    <section class="section" id="sec-schedule">
      <div class="section-head">
        <h2>スケジュール</h2>
        <span class="note">日本武道館 4DAYS</span>
      </div>
      <div class="table-wrap">
        <table>
          <thead><tr><th>日程</th><th>公演名</th><th>会場</th><th>メモ</th></tr></thead>
          <tbody>
            <tr><td>2026/12/16(水)</td><td>6期生全国ツアー2026 FINAL!</td><td>日本武道館</td><td>ツアー千秋楽</td></tr>
            <tr><td>2026/12/17(木)</td><td>43rdSGアンダーライブ DAY1</td><td>日本武道館</td><td>18:30開演目安</td></tr>
            <tr><td>2026/12/18(金)</td><td>43rdSGアンダーライブ DAY2</td><td>日本武道館</td><td>卒業セレモニー予定</td></tr>
            <tr><td>2026/12/19(土)</td><td>乃木坂46 大感謝祭2026</td><td>日本武道館</td><td>年末スペシャル</td></tr>
          </tbody>
        </table>
      </div>
    </section>

    <section class="section" id="sec-penlight">
      <div class="section-head">
        <h2>ペンライトカラー早見表</h2>
        <span class="note">※公式案内・推し指定を優先</span>
      </div>
      <div class="table-wrap">
        <table>
          <thead><tr><th>対象</th><th>カラー構成</th><th>メモ</th></tr></thead>
          <tbody>
            <tr><td>グループ共通</td><td><span class="swatch" style="background:#7e22ce;"></span>パープル</td><td>迷ったら基本カラー</td></tr>
            <tr><td>コール曲例</td><td><span class="swatch" style="background:#f472b6;"></span>ピンク × <span class="swatch" style="background:#38bdf8;"></span>水色</td><td>サビで揃えると一体感</td></tr>
            <tr><td>終盤枠例</td><td><span class="swatch" style="background:#f8fafc;"></span>ホワイト → <span class="swatch" style="background:#f59e0b;"></span>オレンジ</td><td>バラード〜終盤向け</td></tr>
          </tbody>
        </table>
      </div>
    </section>

    <section class="section" id="sec-vote">
      <div class="section-head">
        <h2>セットリスト予想・投票</h2>
        <span class="note">ブラウザに自動保存</span>
      </div>
      <div class="vote-toolbar" id="voteButtons"></div>
      <div id="voteResults"></div>
    </section>

    <section class="section" id="sec-check">
      <div class="section-head">
        <h2>持ち物チェックリスト</h2>
        <button type="button" class="btn-ghost" id="resetChecks">リセット</button>
      </div>
      <div class="progress-head"><span id="checkCount">達成率: 0% (0/6)</span></div>
      <div class="bar-track"><div class="bar-fill" id="checkBar"></div></div>
      <ul class="checklist" id="checklist"></ul>
    </section>

    <section class="section" id="sec-links">
      <div class="section-head">
        <h2>外部リンク</h2>
        <span class="note">公式情報</span>
      </div>
      <div class="link-grid">
        <a class="link-card" href="https://www.nogizaka46.com/" target="_blank" rel="noopener">
          <span>乃木坂46 公式サイト</span><span>↗</span>
        </a>
        <a class="link-card" href="https://www.nipponbudokan.or.jp/" target="_blank" rel="noopener">
          <span>日本武道館 公式サイト</span><span>↗</span>
        </a>
      </div>
    </section>
  </div>

  <script>
    window.addEventListener("DOMContentLoaded", () => {
      const select = document.getElementById("targetSelect");
      const dEl = document.getElementById("cdDays");
      const hEl = document.getElementById("cdHours");
      const mEl = document.getElementById("cdMins");
      const sEl = document.getElementById("cdSecs");
      const statusEl = document.getElementById("statusText");
      const badgeEl = document.getElementById("liveBadge");
      const clockEl = document.getElementById("targetClock");

      const EVENTS = Array.from(select.options).map((o) => ({
        value: o.value,
        label: o.textContent,
        time: Date.parse(o.value),
      }));
      let manual = false;

      function tick() {
        const now = Date.now();
        if (!manual) {
          const next = EVENTS.find((e) => e.time > now);
          if (next) select.value = next.value;
        }
        const opt = select.options[select.selectedIndex];
        const target = Date.parse(select.value);
        const diff = target - now;

        clockEl.textContent = "目標時刻: " + new Date(target).toLocaleString("ja-JP");

        if (diff <= 0) {
          dEl.textContent = hEl.textContent = mEl.textContent = sEl.textContent = "00";
          badgeEl.textContent = "FINISHED";
          statusEl.textContent = "対象公演は終了しました";
          return;
        }
        const sec = Math.floor(diff / 1000);
        dEl.textContent = String(Math.floor(sec / 86400)).padStart(2, "0");
        hEl.textContent = String(Math.floor((sec % 86400) / 3600)).padStart(2, "0");
        mEl.textContent = String(Math.floor((sec % 3600) / 60)).padStart(2, "0");
        sEl.textContent = String(sec % 60).padStart(2, "0");
        badgeEl.textContent = manual ? "MANUAL" : "AUTO SYNC";
        statusEl.textContent = (manual ? "手動: " : "自動: ") + opt.textContent;
      }

      select.addEventListener("change", () => { manual = true; tick(); });
      tick();
      setInterval(tick, 250);

      const SONGS = ["日常", "嫉妬の権利", "気づいたら片想い", "君に叱られた", "その他・サプライズ枠"];
      const VKEY = "nogi_v_arena1";
      let votes = null;
      try { votes = JSON.parse(localStorage.getItem(VKEY)); } catch (_) {}
      if (!votes) votes = Object.fromEntries(SONGS.map((s) => [s, 0]));

      const vb = document.getElementById("voteButtons");
      const vr = document.getElementById("voteResults");

      function renderVotes() {
        const total = Object.values(votes).reduce((a, b) => a + b, 0);
        vr.innerHTML = SONGS.map((s) => {
          const c = votes[s] || 0;
          const p = total ? Math.round((c / total) * 100) : 0;
          return `<div class="bar-row"><div class="bar-meta"><span>${s}</span><span>${c}票 (${p}%)</span></div><div class="bar-track"><div class="bar-fill" style="width:${p}%"></div></div></div>`;
        }).join("");
      }

      SONGS.forEach((s) => {
        const b = document.createElement("button");
        b.type = "button";
        b.className = "btn-vote";
        b.textContent = "+ " + s;
        b.onclick = () => {
          votes[s] = (votes[s] || 0) + 1;
          try { localStorage.setItem(VKEY, JSON.stringify(votes)); } catch (_) {}
          renderVotes();
        };
        vb.appendChild(b);
      });

      const rVote = document.createElement("button");
      rVote.type = "button";
      rVote.className = "btn-ghost";
      rVote.textContent = "投票リセット";
      rVote.onclick = () => {
        votes = Object.fromEntries(SONGS.map((s) => [s, 0]));
        try { localStorage.setItem(VKEY, JSON.stringify(votes)); } catch (_) {}
        renderVotes();
      };
      vb.appendChild(rVote);
      renderVotes();

      const ITEMS = [
        "チケット・電子端末のログイン確認",
        "身分証明書",
        "ペンライト＆予備電池",
        "モバイルバッテリー＆ケーブル",
        "双眼鏡（必要な場合）",
        "防寒具・カイロ・タオル"
      ];
      const CKEY = "nogi_c_arena1";
      let checks = [];
      try { checks = JSON.parse(localStorage.getItem(CKEY) || "[]"); } catch (_) {}
      const ul = document.getElementById("checklist");
      const cnt = document.getElementById("checkCount");
      const bar = document.getElementById("checkBar");

      function renderChecks() {
        ul.innerHTML = "";
        ITEMS.forEach((item, i) => {
          const done = checks.includes(i);
          const li = document.createElement("li");
          const cb = document.createElement("input");
          cb.type = "checkbox";
          cb.id = "c" + i;
          cb.checked = done;
          const lb = document.createElement("label");
          lb.htmlFor = "c" + i;
          lb.textContent = item;
          if (done) lb.className = "done";
          cb.onchange = () => {
            checks = cb.checked ? [...new Set([...checks, i])] : checks.filter((x) => x !== i);
            try { localStorage.setItem(CKEY, JSON.stringify(checks)); } catch (_) {}
            renderChecks();
          };
          li.append(cb, lb);
          ul.appendChild(li);
        });
        const p = Math.round((checks.length / ITEMS.length) * 100);
        cnt.textContent = `達成率: ${p}% (${checks.length}/${ITEMS.length})`;
        bar.style.width = p + "%";
      }

      document.getElementById("resetChecks").onclick = () => {
        checks = [];
        try { localStorage.setItem(CKEY, "[]"); } catch (_) {}
        renderChecks();
      };
      renderChecks();
    });
  </script>
</body>
</html>