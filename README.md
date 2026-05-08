<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>The Five Game Series</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Black+Han+Sans&family=Bebas+Neue&family=IBM+Plex+Mono:wght@400;600&family=Playfair+Display:ital,wght@0,700;1,400&display=swap" rel="stylesheet">

<style>
  :root {
    --cream: #f5f0e8;
    --aged: #e8dfc8;
    --brown: #3d2b1f;
    --dark: #1a0f0a;
    --amber: #c8860a;
    --amber-light: #e8a020;
    --green: #2d5a27;
    --green-bright: #4a8f42;
    --red: #8b1a1a;
    --red-bright: #c42b2b;
    --gold: #d4a843;
    --chalk: #f0ead8;
    --shadow: rgba(0,0,0,0.5);
    --board-bg: #1c1208;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    background-color: var(--dark);
    background-image:
      radial-gradient(ellipse at 20% 50%, rgba(100, 60, 10, 0.15) 0%, transparent 60%),
      radial-gradient(ellipse at 80% 20%, rgba(80, 40, 5, 0.12) 0%, transparent 50%),
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='300' height='300'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3CfeColorMatrix type='saturate' values='0'/%3E%3C/filter%3E%3Crect width='300' height='300' filter='url(%23noise)' opacity='0.035'/%3E%3C/svg%3E");
    min-height: 100vh;
    font-family: 'IBM Plex Mono', monospace;
    color: var(--cream);
    overflow-x: hidden;
  }

  /* ===== HEADER ===== */
  header {
    text-align: center;
    padding: 60px 20px 0;
    position: relative;
  }

  .marquee-strip {
    background: var(--amber);
    overflow: hidden;
    padding: 8px 0;
    margin-bottom: 40px;
    border-top: 3px solid var(--gold);
    border-bottom: 3px solid var(--gold);
    position: relative;
  }

  .marquee-strip::before,
  .marquee-strip::after {
    content: '';
    position: absolute;
    top: 0; bottom: 0;
    width: 60px;
    z-index: 2;
  }
  .marquee-strip::before { left: 0; background: linear-gradient(to right, var(--amber), transparent); }
  .marquee-strip::after { right: 0; background: linear-gradient(to left, var(--amber), transparent); }

  .marquee-inner {
    display: flex;
    gap: 60px;
    white-space: nowrap;
    animation: scroll-left 20s linear infinite;
    width: max-content;
  }

  .marquee-inner span {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 14px;
    letter-spacing: 4px;
    color: var(--dark);
  }

  @keyframes scroll-left {
    0% { transform: translateX(0); }
    100% { transform: translateX(-50%); }
  }

  .title-eyebrow {
    font-family: 'IBM Plex Mono', monospace;
    font-size: 11px;
    letter-spacing: 8px;
    color: var(--amber);
    text-transform: uppercase;
    margin-bottom: 16px;
    opacity: 0;
    animation: fade-up 0.8s ease forwards 0.2s;
  }

  .main-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(64px, 12vw, 140px);
    line-height: 0.9;
    letter-spacing: 4px;
    color: var(--cream);
    text-shadow:
      4px 4px 0px var(--brown),
      8px 8px 0px rgba(0,0,0,0.4);
    opacity: 0;
    animation: fade-up 0.8s ease forwards 0.4s;
  }

  .main-title .accent { color: var(--amber); }

  .subtitle {
    font-family: 'Playfair Display', serif;
    font-style: italic;
    font-size: clamp(16px, 2.5vw, 22px);
    color: var(--aged);
    margin-top: 20px;
    opacity: 0;
    animation: fade-up 0.8s ease forwards 0.6s;
    max-width: 500px;
    margin-left: auto;
    margin-right: auto;
    line-height: 1.6;
  }

  @keyframes fade-up {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /* ===== DIVIDER ===== */
  .divider {
    display: flex;
    align-items: center;
    gap: 20px;
    max-width: 800px;
    margin: 50px auto;
    padding: 0 20px;
  }
  .divider-line {
    flex: 1;
    height: 1px;
    background: linear-gradient(to right, transparent, var(--amber), transparent);
  }
  .divider-icon {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 24px;
    color: var(--amber);
    letter-spacing: 2px;
  }

  /* ===== PHILOSOPHY SECTION ===== */
  .philosophy {
    max-width: 760px;
    margin: 0 auto 60px;
    padding: 0 24px;
    opacity: 0;
    animation: fade-up 1s ease forwards 0.8s;
  }

  .philosophy-card {
    background: linear-gradient(135deg, rgba(200, 134, 10, 0.08), rgba(200, 134, 10, 0.03));
    border: 1px solid rgba(200, 134, 10, 0.3);
    border-left: 4px solid var(--amber);
    padding: 32px 36px;
    position: relative;
    overflow: hidden;
  }

  .philosophy-card::before {
    content: '"';
    position: absolute;
    top: -20px;
    left: 16px;
    font-family: 'Playfair Display', serif;
    font-size: 160px;
    color: rgba(200, 134, 10, 0.08);
    line-height: 1;
    pointer-events: none;
  }

  .philosophy p {
    font-family: 'Playfair Display', serif;
    font-size: clamp(16px, 2vw, 19px);
    line-height: 1.85;
    color: var(--aged);
    position: relative;
    z-index: 1;
  }

  .philosophy p + p { margin-top: 16px; }

  .philosophy strong {
    color: var(--amber-light);
    font-style: normal;
    font-weight: 700;
  }

  /* ===== SCOREBOARD CONTAINER ===== */
  .scoreboard-section {
    max-width: 960px;
    margin: 0 auto;
    padding: 0 20px 80px;
    opacity: 0;
    animation: fade-up 1s ease forwards 1.2s;
  }

  .section-label {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 13px;
    letter-spacing: 8px;
    color: var(--amber);
    text-align: center;
    margin-bottom: 24px;
  }

  .scoreboard {
    background: var(--board-bg);
    border: 3px solid var(--amber);
    border-radius: 4px;
    overflow: hidden;
    box-shadow:
      0 0 0 1px rgba(200,134,10,0.2),
      0 0 40px rgba(200, 134, 10, 0.08),
      inset 0 1px 0 rgba(255,255,255,0.04),
      0 20px 60px rgba(0,0,0,0.6);
    position: relative;
  }

  .scoreboard::before {
    content: '';
    position: absolute;
    inset: 0;
    background: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='400' height='400'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='3' stitchTiles='stitch'/%3E%3CfeColorMatrix type='saturate' values='0'/%3E%3C/filter%3E%3Crect width='400' height='400' filter='url(%23noise)' opacity='0.05'/%3E%3C/svg%3E");
    pointer-events: none;
    z-index: 10;
  }

  /* Board Header */
  .board-header {
    background: linear-gradient(180deg, #2a1a08 0%, #1c1208 100%);
    border-bottom: 2px solid var(--amber);
    padding: 20px 32px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
  }

  .board-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(24px, 4vw, 38px);
    letter-spacing: 5px;
    color: var(--amber);
    text-shadow: 0 0 20px rgba(200,134,10,0.4);
  }

  .board-week-selector {
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .week-btn {
    background: transparent;
    border: 1px solid rgba(200,134,10,0.4);
    color: var(--amber);
    font-family: 'IBM Plex Mono', monospace;
    font-size: 18px;
    width: 32px;
    height: 32px;
    cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    transition: all 0.15s;
  }
  .week-btn:hover { background: rgba(200,134,10,0.15); border-color: var(--amber); }

  .week-label {
    font-family: 'IBM Plex Mono', monospace;
    font-size: 12px;
    color: var(--cream);
    letter-spacing: 2px;
    text-align: center;
    min-width: 110px;
  }

  /* Score row */
  .score-row {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    border-bottom: 2px solid rgba(200,134,10,0.25);
  }

  .day-col {
    border-right: 1px solid rgba(200,134,10,0.2);
    display: flex;
    flex-direction: column;
  }
  .day-col:last-child { border-right: none; }

  .day-header {
    background: rgba(200,134,10,0.06);
    border-bottom: 1px solid rgba(200,134,10,0.2);
    padding: 12px 8px;
    text-align: center;
  }

  .day-name {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(20px, 3vw, 30px);
    letter-spacing: 3px;
    color: var(--cream);
    display: block;
  }

  .day-short {
    font-family: 'IBM Plex Mono', monospace;
    font-size: 10px;
    letter-spacing: 3px;
    color: rgba(240, 234, 216, 0.4);
    display: block;
    margin-top: 2px;
  }

  .day-game-box {
    padding: 20px 12px;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 12px;
    flex: 1;
  }

  /* Flip board cell */
  .flip-cell {
    width: 100%;
    aspect-ratio: 1;
    max-width: 90px;
    perspective: 400px;
    cursor: pointer;
  }

  .flip-inner {
    width: 100%;
    height: 100%;
    position: relative;
    transform-style: preserve-3d;
    transition: transform 0.5s cubic-bezier(0.4, 0, 0.2, 1);
    border: 2px solid rgba(200,134,10,0.2);
  }

  .flip-cell.win .flip-inner { transform: rotateY(180deg); }

  .flip-face {
    position: absolute;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    backface-visibility: hidden;
    -webkit-backface-visibility: hidden;
    font-family: 'Bebas Neue', sans-serif;
  }

  .flip-front {
    background: linear-gradient(160deg, #2a1e10, #1a1108);
    color: rgba(240,234,216,0.15);
    font-size: clamp(28px, 4vw, 48px);
    border: 1px solid rgba(200,134,10,0.1);
    letter-spacing: 2px;
  }

  .flip-back-win {
    background: linear-gradient(160deg, #1e3d1a, #0f2008);
    border: 2px solid var(--green-bright);
    transform: rotateY(180deg);
    font-size: clamp(22px, 3.5vw, 40px);
    color: var(--green-bright);
    text-shadow: 0 0 20px rgba(74,143,66,0.5);
    letter-spacing: 2px;
    flex-direction: column;
    gap: 4px;
  }

  .flip-cell.loss .flip-inner { transform: rotateY(180deg); }

  .flip-back-loss {
    background: linear-gradient(160deg, #3d1010, #200808);
    border: 2px solid var(--red-bright);
    transform: rotateY(180deg);
    font-size: clamp(22px, 3.5vw, 40px);
    color: var(--red-bright);
    text-shadow: 0 0 20px rgba(196,43,43,0.5);
    letter-spacing: 2px;
  }

  .flip-cell.unset .flip-back-win,
  .flip-cell.unset .flip-back-loss { display: none; }

  .flip-cell:not(.win) .flip-back-win { display: none; }
  .flip-cell:not(.loss) .flip-back-loss { display: none; }
  .flip-cell.win .flip-back-win { display: flex; }
  .flip-cell.loss .flip-back-loss { display: flex; }

  .win-sub { font-size: 11px; letter-spacing: 3px; opacity: 0.7; font-family: 'IBM Plex Mono', monospace; }

  /* Day toggle buttons */
  .day-btns {
    display: flex;
    gap: 6px;
    width: 100%;
    justify-content: center;
  }

  .day-btn {
    flex: 1;
    max-width: 44px;
    padding: 6px 0;
    border: 1px solid;
    background: transparent;
    font-family: 'Bebas Neue', sans-serif;
    font-size: 12px;
    letter-spacing: 2px;
    cursor: pointer;
    transition: all 0.2s;
    color: inherit;
  }

  .day-btn.btn-win {
    border-color: rgba(74,143,66,0.4);
    color: rgba(74,143,66,0.5);
  }
  .day-btn.btn-win:hover,
  .day-btn.btn-win.active {
    background: rgba(74,143,66,0.15);
    border-color: var(--green-bright);
    color: var(--green-bright);
  }

  .day-btn.btn-loss {
    border-color: rgba(196,43,43,0.4);
    color: rgba(196,43,43,0.5);
  }
  .day-btn.btn-loss:hover,
  .day-btn.btn-loss.active {
    background: rgba(196,43,43,0.15);
    border-color: var(--red-bright);
    color: var(--red-bright);
  }

  .day-btn.btn-clear {
    border-color: rgba(240,234,216,0.15);
    color: rgba(240,234,216,0.2);
    font-size: 10px;
  }
  .day-btn.btn-clear:hover {
    border-color: rgba(240,234,216,0.4);
    color: rgba(240,234,216,0.5);
  }

  /* ===== TOTALS BAR ===== */
  .totals-bar {
    background: linear-gradient(180deg, #1c1208, #150e06);
    border-top: 2px solid rgba(200,134,10,0.25);
    padding: 24px 32px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
    flex-wrap: wrap;
  }

  .totals-score {
    display: flex;
    align-items: center;
    gap: 16px;
  }

  .score-block {
    text-align: center;
  }

  .score-number {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(42px, 7vw, 72px);
    line-height: 1;
    text-shadow: 0 0 30px currentColor;
    display: block;
  }

  .score-number.wins { color: var(--green-bright); }
  .score-number.losses { color: var(--red-bright); }

  .score-sublabel {
    font-family: 'IBM Plex Mono', monospace;
    font-size: 10px;
    letter-spacing: 4px;
    color: rgba(240,234,216,0.4);
    margin-top: 4px;
    display: block;
    text-transform: uppercase;
  }

  .score-dash {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 48px;
    color: rgba(200,134,10,0.3);
    line-height: 1;
    margin-bottom: 16px;
  }

  .series-verdict {
    flex: 1;
    min-width: 200px;
    text-align: right;
  }

  .verdict-badge {
    display: inline-block;
    padding: 12px 28px;
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(18px, 3vw, 26px);
    letter-spacing: 5px;
    border: 2px solid;
    position: relative;
    overflow: hidden;
    transition: all 0.4s ease;
  }

  .verdict-badge::before {
    content: '';
    position: absolute;
    inset: 0;
    opacity: 0.1;
    transition: opacity 0.3s;
  }

  .verdict-badge.pending {
    border-color: rgba(200,134,10,0.3);
    color: rgba(200,134,10,0.4);
  }

  .verdict-badge.winning {
    border-color: var(--green-bright);
    color: var(--green-bright);
    text-shadow: 0 0 20px rgba(74,143,66,0.4);
    box-shadow: 0 0 20px rgba(74,143,66,0.1);
  }
  .verdict-badge.winning::before { background: var(--green-bright); opacity: 0.08; }

  .verdict-badge.series-win {
    border-color: var(--gold);
    color: var(--gold);
    text-shadow: 0 0 20px rgba(212,168,67,0.5);
    box-shadow: 0 0 30px rgba(212,168,67,0.15);
    animation: pulse-gold 2s ease-in-out infinite;
  }
  .verdict-badge.series-win::before { background: var(--gold); opacity: 0.1; }

  .verdict-badge.losing {
    border-color: var(--red-bright);
    color: var(--red-bright);
  }
  .verdict-badge.losing::before { background: var(--red-bright); opacity: 0.05; }

  .verdict-badge.series-loss {
    border-color: rgba(196,43,43,0.6);
    color: rgba(196,43,43,0.8);
  }

  @keyframes pulse-gold {
    0%, 100% { box-shadow: 0 0 30px rgba(212,168,67,0.15); }
    50% { box-shadow: 0 0 50px rgba(212,168,67,0.3); }
  }

  .verdict-sub {
    font-family: 'IBM Plex Mono', monospace;
    font-size: 10px;
    letter-spacing: 3px;
    color: rgba(240,234,216,0.3);
    margin-top: 8px;
    text-align: right;
  }

  /* ===== TREND HISTORY ===== */
  .history-section {
    max-width: 960px;
    margin: 0 auto 100px;
    padding: 0 20px;
    opacity: 0;
    animation: fade-up 1s ease forwards 1.6s;
  }

  .history-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 20px;
  }

  .history-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 13px;
    letter-spacing: 8px;
    color: var(--amber);
  }

  .clear-all-btn {
    background: transparent;
    border: 1px solid rgba(196,43,43,0.3);
    color: rgba(196,43,43,0.5);
    font-family: 'IBM Plex Mono', monospace;
    font-size: 10px;
    letter-spacing: 2px;
    padding: 6px 14px;
    cursor: pointer;
    transition: all 0.2s;
  }
  .clear-all-btn:hover { border-color: var(--red-bright); color: var(--red-bright); }

  .history-grid {
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  .history-row {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 14px 20px;
    background: rgba(200,134,10,0.03);
    border: 1px solid rgba(200,134,10,0.12);
    transition: background 0.2s;
  }
  .history-row:hover { background: rgba(200,134,10,0.06); }

  .history-week-label {
    font-family: 'IBM Plex Mono', monospace;
    font-size: 11px;
    letter-spacing: 2px;
    color: rgba(240,234,216,0.4);
    min-width: 90px;
  }

  .history-dots {
    display: flex;
    gap: 6px;
    flex: 1;
  }

  .h-dot {
    width: 28px;
    height: 28px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: 'Bebas Neue', sans-serif;
    font-size: 13px;
    letter-spacing: 1px;
    border: 1px solid;
  }

  .h-dot.win {
    background: rgba(74,143,66,0.12);
    border-color: rgba(74,143,66,0.5);
    color: var(--green-bright);
  }

  .h-dot.loss {
    background: rgba(196,43,43,0.1);
    border-color: rgba(196,43,43,0.4);
    color: var(--red-bright);
  }

  .h-dot.empty {
    background: transparent;
    border-color: rgba(200,134,10,0.12);
    color: rgba(200,134,10,0.2);
  }

  .history-result {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 14px;
    letter-spacing: 4px;
    min-width: 80px;
    text-align: right;
  }

  .history-result.series-win { color: var(--gold); }
  .history-result.series-loss { color: var(--red-bright); opacity: 0.7; }
  .history-result.in-progress { color: rgba(200,134,10,0.4); }

  .no-history {
    padding: 40px;
    text-align: center;
    border: 1px dashed rgba(200,134,10,0.15);
    font-family: 'Playfair Display', serif;
    font-style: italic;
    color: rgba(240,234,216,0.2);
    font-size: 16px;
  }

  /* ===== FOOTER ===== */
  footer {
    text-align: center;
    padding: 40px 20px 60px;
    border-top: 1px solid rgba(200,134,10,0.1);
  }

  .footer-tagline {
    font-family: 'Playfair Display', serif;
    font-style: italic;
    font-size: 16px;
    color: rgba(240,234,216,0.25);
  }

  /* ===== WIN FLASH ===== */
  .confetti-layer {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 100;
    overflow: hidden;
    opacity: 0;
    transition: opacity 0.5s;
  }

  .confetti-layer.active { opacity: 1; }

  /* ===== RESPONSIVE ===== */
  @media (max-width: 600px) {
    .board-header { flex-direction: column; gap: 12px; text-align: center; }
    .totals-bar { flex-direction: column; align-items: center; text-align: center; }
    .series-verdict { text-align: center; }
    .verdict-sub { text-align: center; }
    .day-btns { gap: 4px; }
    .day-btn { font-size: 10px; padding: 5px 0; }
  }
</style>

</head>
<body>

<!-- Marquee -->

<div class="marquee-strip">
  <div class="marquee-inner" id="marquee">
    <span>YOU ONLY NEED THREE TO WIN</span>
    <span>★</span>
    <span>EVERY LOSS IS JUST ONE GAME</span>
    <span>★</span>
    <span>THE SERIES ISN'T OVER</span>
    <span>★</span>
    <span>PROGRESS OVER PERFECTION</span>
    <span>★</span>
    <span>PLAY YOUR GAME</span>
    <span>★</span>
    <span>YOU ONLY NEED THREE TO WIN</span>
    <span>★</span>
    <span>EVERY LOSS IS JUST ONE GAME</span>
    <span>★</span>
    <span>THE SERIES ISN'T OVER</span>
    <span>★</span>
    <span>PROGRESS OVER PERFECTION</span>
    <span>★</span>
    <span>PLAY YOUR GAME</span>
    <span>★</span>
  </div>
</div>

<!-- Header -->

<header>
  <p class="title-eyebrow">A Mindset Trainer for Overcoming Perfectionism</p>
  <h1 class="main-title">The <span class="accent">Five</span><br>Game<br>Series</h1>
  <p class="subtitle">The week isn't something to survive perfectly. It's a series to win.</p>
</header>

<div class="divider">
  <div class="divider-line"></div>
  <div class="divider-icon">★</div>
  <div class="divider-line"></div>
</div>

<!-- Philosophy -->

<div class="philosophy">
  <div class="philosophy-card">
    <p>Perfectionism tells you that every day must be a win — that a single off day ruins everything. But that's not how champions think. They think in <strong>series</strong>.</p>
    <p>A baseball team doesn't hang their head after Game 1. They know the math: <strong>win 3 of 5, and the series is yours.</strong> You can lose two entire games and still walk away the champion.</p>
    <p>Give yourself the same grace. Mark each day honestly. A loss isn't failure — it's <strong>just one game.</strong> The series is still yours to win.</p>
  </div>
</div>

<!-- Scoreboard -->

<div class="scoreboard-section">
  <p class="section-label">◆ &nbsp; This Week's Series &nbsp; ◆</p>

  <div class="scoreboard">
    <!-- Board Header -->
    <div class="board-header">
      <div class="board-title">SCOREBOARD</div>
      <div class="board-week-selector">
        <button class="week-btn" id="prev-week">‹</button>
        <div class="week-label" id="week-label">LOADING...</div>
        <button class="week-btn" id="next-week">›</button>
      </div>
    </div>

```
<!-- Days -->
<div class="score-row" id="score-row">
  <!-- Generated by JS -->
</div>

<!-- Totals -->
<div class="totals-bar">
  <div class="totals-score">
    <div class="score-block">
      <span class="score-number wins" id="total-wins">0</span>
      <span class="score-sublabel">Wins</span>
    </div>
    <div class="score-dash">—</div>
    <div class="score-block">
      <span class="score-number losses" id="total-losses">0</span>
      <span class="score-sublabel">Losses</span>
    </div>
  </div>
  <div class="series-verdict">
    <div class="verdict-badge pending" id="verdict-badge">SERIES OPEN</div>
    <div class="verdict-sub" id="verdict-sub">Mark your days above</div>
  </div>
</div>
```

  </div>
</div>

<!-- History -->

<div class="history-section">
  <div class="history-header">
    <p class="history-title">◆ &nbsp; Series History &nbsp; ◆</p>
    <button class="clear-all-btn" id="clear-history-btn">CLEAR HISTORY</button>
  </div>
  <div class="history-grid" id="history-grid">
    <div class="no-history" id="no-history-msg">Your past series will appear here — start tracking this week.</div>
  </div>
</div>

<!-- Footer -->

<footer>
  <p class="footer-tagline">"You only need three to win the series."</p>
</footer>

<script>
  const DAYS = ['MON','TUE','WED','THU','FRI'];
  const DAY_FULL = ['Monday','Tuesday','Wednesday','Thursday','Friday'];

  // ===== Week helpers =====
  function getMonday(d) {
    const dt = new Date(d);
    const day = dt.getDay();
    const diff = (day === 0) ? -6 : 1 - day;
    dt.setDate(dt.getDate() + diff);
    dt.setHours(0,0,0,0);
    return dt;
  }

  function weekKey(monday) {
    return monday.toISOString().slice(0,10);
  }

  function formatWeekLabel(monday) {
    const fri = new Date(monday);
    fri.setDate(fri.getDate() + 4);
    const opts = { month: 'short', day: 'numeric' };
    return monday.toLocaleDateString('en-US', opts).toUpperCase() + ' – ' + fri.toLocaleDateString('en-US', opts).toUpperCase();
  }

  // ===== State =====
  let currentMonday = getMonday(new Date());
  let allData = JSON.parse(localStorage.getItem('fgs_data') || '{}');

  function getWeekData(key) {
    if (!allData[key]) allData[key] = { days: [null,null,null,null,null] };
    return allData[key];
  }

  function saveData() {
    localStorage.setItem('fgs_data', JSON.stringify(allData));
  }

  // ===== Render scoreboard =====
  function renderScoreboard() {
    const key = weekKey(currentMonday);
    const data = getWeekData(key);

    document.getElementById('week-label').textContent = formatWeekLabel(currentMonday);

    const row = document.getElementById('score-row');
    row.innerHTML = '';

    DAYS.forEach((day, i) => {
      const val = data.days[i]; // null | 'win' | 'loss'

      const col = document.createElement('div');
      col.className = 'day-col';
      col.innerHTML = `
        <div class="day-header">
          <span class="day-name">${day}</span>
          <span class="day-short">${DAY_FULL[i].toUpperCase()}</span>
        </div>
        <div class="day-game-box">
          <div class="flip-cell ${val || 'unset'}" id="flip-${i}">
            <div class="flip-inner">
              <div class="flip-face flip-front">G${i+1}</div>
              <div class="flip-face flip-back-win">
                <span>WIN</span>
                <span class="win-sub">GAME ${i+1}</span>
              </div>
              <div class="flip-face flip-back-loss">L</div>
            </div>
          </div>
          <div class="day-btns">
            <button class="day-btn btn-win ${val==='win'?'active':''}" data-day="${i}" data-val="win">W</button>
            <button class="day-btn btn-loss ${val==='loss'?'active':''}" data-day="${i}" data-val="loss">L</button>
            <button class="day-btn btn-clear" data-day="${i}" data-val="clear">—</button>
          </div>
        </div>
      `;
      row.appendChild(col);
    });

    // Attach listeners
    row.querySelectorAll('.day-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const idx = parseInt(btn.dataset.day);
        const v = btn.dataset.val;
        const k = weekKey(currentMonday);
        const wd = getWeekData(k);
        wd.days[idx] = (v === 'clear') ? null : v;
        saveData();
        renderScoreboard();
        renderHistory();
        maybeFireSeriesWin(k);
      });
    });

    // Totals
    const wins = data.days.filter(d => d === 'win').length;
    const losses = data.days.filter(d => d === 'loss').length;
    document.getElementById('total-wins').textContent = wins;
    document.getElementById('total-losses').textContent = losses;

    // Verdict
    const badge = document.getElementById('verdict-badge');
    const sub = document.getElementById('verdict-sub');
    badge.className = 'verdict-badge';

    if (wins >= 3) {
      badge.textContent = '🏆 SERIES WIN';
      badge.classList.add('series-win');
      sub.textContent = `You won the series ${wins}–${losses}`;
    } else if (losses >= 3) {
      badge.textContent = 'SERIES LOSS';
      badge.classList.add('series-loss');
      sub.textContent = `${losses} losses — but next series starts Monday`;
    } else if (wins > losses && (wins + losses) > 0) {
      badge.textContent = `LEADING ${wins}–${losses}`;
      badge.classList.add('winning');
      const needed = 3 - wins;
      sub.textContent = `${needed} more win${needed!==1?'s':''} to clinch the series`;
    } else if (losses > wins && (wins + losses) > 0) {
      badge.textContent = `TRAILING ${wins}–${losses}`;
      badge.classList.add('losing');
      const needed = 3 - wins;
      sub.textContent = `You need ${needed} of the remaining ${5 - wins - losses} game${5-wins-losses!==1?'s':''}`;
    } else if ((wins + losses) > 0) {
      badge.textContent = `TIED ${wins}–${losses}`;
      badge.classList.add('winning');
      sub.textContent = `${3 - wins} wins to clinch`;
    } else {
      badge.textContent = 'SERIES OPEN';
      badge.classList.add('pending');
      sub.textContent = 'Mark your days above';
    }
  }

  // ===== Series win flash =====
  let lastSeriesWin = null;
  function maybeFireSeriesWin(key) {
    const data = getWeekData(key);
    const wins = data.days.filter(d => d === 'win').length;
    if (wins >= 3 && lastSeriesWin !== key) {
      lastSeriesWin = key;
      fireConfetti();
    }
  }

  function fireConfetti() {
    // Simple CSS confetti using random divs
    const layer = document.createElement('div');
    layer.className = 'confetti-layer active';
    document.body.appendChild(layer);

    const colors = ['#d4a843','#4a8f42','#c8860a','#f5f0e8','#c42b2b'];
    for (let i = 0; i < 60; i++) {
      const piece = document.createElement('div');
      const color = colors[Math.floor(Math.random() * colors.length)];
      const size = Math.random() * 8 + 5;
      const left = Math.random() * 100;
      const delay = Math.random() * 1.5;
      const dur = Math.random() * 2 + 2;
      piece.style.cssText = `
        position: absolute;
        width: ${size}px; height: ${size}px;
        background: ${color};
        left: ${left}%;
        top: -20px;
        opacity: 0.9;
        transform: rotate(${Math.random()*360}deg);
        animation: fall ${dur}s ${delay}s ease-in forwards;
      `;
      layer.appendChild(piece);
    }

    const style = document.createElement('style');
    style.textContent = `@keyframes fall {
      0% { transform: translateY(0) rotate(0deg); opacity: 0.9; }
      100% { transform: translateY(110vh) rotate(${Math.random()*720}deg); opacity: 0; }
    }`;
    document.head.appendChild(style);

    setTimeout(() => { layer.remove(); style.remove(); }, 5000);
  }

  // ===== Render history =====
  function renderHistory() {
    const grid = document.getElementById('history-grid');
    const noMsg = document.getElementById('no-history-msg');

    // Collect all weeks sorted descending
    const entries = Object.entries(allData)
      .filter(([k, v]) => v.days.some(d => d !== null))
      .sort((a, b) => b[0].localeCompare(a[0]));

    if (entries.length === 0) {
      grid.innerHTML = '';
      grid.appendChild(noMsg);
      return;
    }

    grid.innerHTML = '';
    entries.forEach(([key, data]) => {
      const monday = new Date(key + 'T00:00:00');
      const friday = new Date(monday);
      friday.setDate(friday.getDate() + 4);
      const label = monday.toLocaleDateString('en-US', { month: 'short', day: 'numeric' });

      const wins = data.days.filter(d => d === 'win').length;
      const losses = data.days.filter(d => d === 'loss').length;
      const played = wins + losses;

      let resultClass, resultText;
      if (wins >= 3) { resultClass = 'series-win'; resultText = `WON ${wins}-${losses}`; }
      else if (losses >= 3) { resultClass = 'series-loss'; resultText = `LOST ${wins}-${losses}`; }
      else if (played === 5) { resultClass = 'series-loss'; resultText = `${wins}-${losses}`; }
      else { resultClass = 'in-progress'; resultText = `${wins}-${losses}`; }

      const dotsHtml = DAYS.map((d, i) => {
        const v = data.days[i];
        const cls = v === 'win' ? 'win' : v === 'loss' ? 'loss' : 'empty';
        const txt = v === 'win' ? 'W' : v === 'loss' ? 'L' : d[0];
        return `<div class="h-dot ${cls}">${txt}</div>`;
      }).join('');

      const row = document.createElement('div');
      row.className = 'history-row';
      row.innerHTML = `
        <div class="history-week-label">${label.toUpperCase()}</div>
        <div class="history-dots">${dotsHtml}</div>
        <div class="history-result ${resultClass}">${resultText}</div>
      `;
      grid.appendChild(row);
    });
  }

  // ===== Nav =====
  document.getElementById('prev-week').addEventListener('click', () => {
    currentMonday.setDate(currentMonday.getDate() - 7);
    renderScoreboard();
  });

  document.getElementById('next-week').addEventListener('click', () => {
    const now = getMonday(new Date());
    if (weekKey(currentMonday) < weekKey(now)) {
      currentMonday.setDate(currentMonday.getDate() + 7);
      renderScoreboard();
    }
  });

  document.getElementById('clear-history-btn').addEventListener('click', () => {
    if (confirm('Clear all series history? This cannot be undone.')) {
      allData = {};
      saveData();
      renderScoreboard();
      renderHistory();
    }
  });

  // ===== Init =====
  renderScoreboard();
  renderHistory();

  // Check if current week is already a series win
  maybeFireSeriesWin(weekKey(currentMonday));
</script>

</body>
</html>
