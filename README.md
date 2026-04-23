<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DESIGNWAVE — グラフィックの波に乗れ</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Space+Mono:ital,wght@0,400;0,700;1,400&family=Bebas+Neue&family=Noto+Sans+JP:wght@300;400;700&display=swap');

  :root {
    --bg: #0a0a0a;
    --surface: #111111;
    --surface2: #1a1a1a;
    --border: #2a2a2a;
    --accent: #ff3c00;
    --accent2: #00e5ff;
    --accent3: #ffe600;
    --text: #f0f0f0;
    --muted: #666;
    --card-h: 280px;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'Noto Sans JP', sans-serif;
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* ─── NOISE OVERLAY ─── */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events: none;
    z-index: 9999;
    opacity: 0.6;
  }

  /* ─── NAV ─── */
  nav {
    position: sticky;
    top: 0;
    z-index: 100;
    background: rgba(10,10,10,0.92);
    backdrop-filter: blur(20px);
    border-bottom: 1px solid var(--border);
    padding: 0 32px;
    height: 60px;
    display: flex;
    align-items: center;
    gap: 32px;
  }

  .logo {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 28px;
    letter-spacing: 4px;
    color: var(--text);
    text-decoration: none;
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .logo-dot {
    width: 8px; height: 8px;
    background: var(--accent);
    border-radius: 50%;
    animation: pulse 2s ease-in-out infinite;
  }
  @keyframes pulse {
    0%,100% { transform: scale(1); opacity: 1; }
    50% { transform: scale(1.5); opacity: 0.6; }
  }

  .nav-links {
    display: flex;
    gap: 0;
    list-style: none;
    margin-left: 16px;
  }
  .nav-links a {
    color: var(--muted);
    text-decoration: none;
    font-family: 'Space Mono', monospace;
    font-size: 11px;
    letter-spacing: 1px;
    text-transform: uppercase;
    padding: 8px 16px;
    transition: color 0.2s;
    border-bottom: 2px solid transparent;
  }
  .nav-links a:hover, .nav-links a.active {
    color: var(--text);
    border-bottom-color: var(--accent);
  }

  .nav-right {
    margin-left: auto;
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .search-bar {
    background: var(--surface2);
    border: 1px solid var(--border);
    color: var(--text);
    padding: 8px 16px;
    font-family: 'Space Mono', monospace;
    font-size: 11px;
    width: 220px;
    outline: none;
    transition: border-color 0.2s;
  }
  .search-bar::placeholder { color: var(--muted); }
  .search-bar:focus { border-color: var(--accent2); }

  .btn {
    font-family: 'Space Mono', monospace;
    font-size: 11px;
    letter-spacing: 1px;
    text-transform: uppercase;
    padding: 8px 16px;
    cursor: pointer;
    border: none;
    transition: all 0.2s;
  }
  .btn-ghost {
    background: transparent;
    color: var(--muted);
    border: 1px solid var(--border);
  }
  .btn-ghost:hover { border-color: var(--text); color: var(--text); }
  .btn-primary {
    background: var(--accent);
    color: #fff;
  }
  .btn-primary:hover { background: #ff5522; }

  .avatar {
    width: 32px; height: 32px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    display: flex; align-items: center; justify-content: center;
    font-family: 'Space Mono', monospace;
    font-size: 12px;
    cursor: pointer;
  }

  /* ─── HERO ─── */
  .hero {
    padding: 80px 32px 60px;
    position: relative;
    overflow: hidden;
    border-bottom: 1px solid var(--border);
  }

  .hero-bg {
    position: absolute;
    inset: 0;
    background:
      radial-gradient(ellipse 60% 80% at 80% 50%, rgba(255,60,0,0.07) 0%, transparent 70%),
      radial-gradient(ellipse 40% 60% at 20% 80%, rgba(0,229,255,0.05) 0%, transparent 60%);
  }

  .hero-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 64px;
    max-width: 1200px;
    margin: 0 auto;
    align-items: center;
    position: relative;
    z-index: 1;
  }

  .hero-tag {
    font-family: 'Space Mono', monospace;
    font-size: 10px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--accent);
    margin-bottom: 20px;
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .hero-tag::before {
    content: '';
    display: block;
    width: 24px; height: 1px;
    background: var(--accent);
  }

  .hero h1 {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(56px, 8vw, 96px);
    line-height: 0.9;
    letter-spacing: 2px;
    margin-bottom: 24px;
  }
  .hero h1 span {
    display: block;
    color: var(--accent);
    -webkit-text-stroke: 1px var(--accent);
  }
  .hero h1 em {
    font-style: normal;
    color: transparent;
    -webkit-text-stroke: 1px var(--text);
  }

  .hero-desc {
    color: var(--muted);
    font-size: 14px;
    line-height: 1.8;
    max-width: 440px;
    margin-bottom: 32px;
  }

  .hero-actions { display: flex; gap: 12px; }

  .hero-stats {
    display: flex;
    gap: 32px;
    margin-top: 48px;
  }
  .stat-item { }
  .stat-num {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 36px;
    letter-spacing: 2px;
    color: var(--accent2);
    display: block;
  }
  .stat-label {
    font-family: 'Space Mono', monospace;
    font-size: 10px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--muted);
  }

  /* ─── HERO VISUAL ─── */
  .hero-visual {
    position: relative;
    height: 420px;
  }

  .hero-card {
    position: absolute;
    background: var(--surface);
    border: 1px solid var(--border);
    overflow: hidden;
    animation: float 6s ease-in-out infinite;
  }
  .hero-card:nth-child(1) {
    width: 240px; height: 240px;
    top: 0; right: 60px;
    animation-delay: 0s;
  }
  .hero-card:nth-child(2) {
    width: 180px; height: 220px;
    top: 60px; right: 0;
    animation-delay: -2s;
    border-color: var(--accent);
  }
  .hero-card:nth-child(3) {
    width: 200px; height: 160px;
    bottom: 0; right: 80px;
    animation-delay: -4s;
  }
  @keyframes float {
    0%,100% { transform: translateY(0px); }
    50% { transform: translateY(-12px); }
  }

  .hero-card-img {
    width: 100%; height: 100%;
    display: flex; align-items: center; justify-content: center;
    font-size: 64px;
  }
  .hc1 { background: linear-gradient(135deg, #1a0a00, #3d1200); }
  .hc2 { background: linear-gradient(135deg, #001a1a, #003d3d); }
  .hc3 { background: linear-gradient(135deg, #1a1a00, #3d3d00); }

  /* ─── MAIN LAYOUT ─── */
  .main {
    max-width: 1300px;
    margin: 0 auto;
    padding: 0 32px 80px;
  }

  /* ─── SECTION HEADER ─── */
  .section-header {
    display: flex;
    align-items: baseline;
    gap: 16px;
    margin: 48px 0 24px;
  }
  .section-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 32px;
    letter-spacing: 3px;
    color: var(--text);
  }
  .section-sub {
    font-family: 'Space Mono', monospace;
    font-size: 10px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--muted);
  }
  .section-line {
    flex: 1;
    height: 1px;
    background: var(--border);
    margin-left: 16px;
  }
  .section-more {
    font-family: 'Space Mono', monospace;
    font-size: 10px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--accent2);
    text-decoration: none;
    cursor: pointer;
    background: none;
    border: none;
    padding: 0;
  }

  /* ─── FILTER TABS ─── */
  .filter-tabs {
    display: flex;
    gap: 4px;
    margin-bottom: 28px;
    border-bottom: 1px solid var(--border);
    padding-bottom: 0;
  }
  .filter-tab {
    font-family: 'Space Mono', monospace;
    font-size: 10px;
    letter-spacing: 1px;
    text-transform: uppercase;
    padding: 10px 18px;
    cursor: pointer;
    background: none;
    border: none;
    color: var(--muted);
    border-bottom: 2px solid transparent;
    margin-bottom: -1px;
    transition: all 0.2s;
  }
  .filter-tab:hover { color: var(--text); }
  .filter-tab.active { color: var(--text); border-bottom-color: var(--accent); }

  /* ─── FEATURED WORK (large grid) ─── */
  .featured-grid {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr;
    grid-template-rows: 320px 200px;
    gap: 3px;
    margin-bottom: 3px;
  }

  .work-card {
    position: relative;
    overflow: hidden;
    cursor: pointer;
    background: var(--surface2);
  }
  .work-card:hover .work-overlay { opacity: 1; }
  .work-card:hover .work-img-inner { transform: scale(1.04); }

  .work-card.span-col { grid-column: span 1; }
  .work-card.span-row { grid-row: span 2; }

  .work-img {
    width: 100%; height: 100%;
    overflow: hidden;
  }
  .work-img-inner {
    width: 100%; height: 100%;
    transition: transform 0.5s cubic-bezier(0.25,0.46,0.45,0.94);
    display: flex; align-items: center; justify-content: center;
    font-size: 80px;
  }

  /* Fake artwork backgrounds */
  .art-1 { background: linear-gradient(160deg, #ff3c00 0%, #1a0000 40%, #000 100%); }
  .art-2 { background: linear-gradient(45deg, #001133 0%, #003399 50%, #00e5ff 100%); }
  .art-3 { background: radial-gradient(circle at 30% 70%, #ffe600, #ff3c00, #1a0000); }
  .art-4 { background: conic-gradient(from 180deg, #0a0a0a, #333, #0a0a0a, #222, #0a0a0a); }
  .art-5 { background: linear-gradient(135deg, #003300, #00cc44, #001100); }
  .art-6 { background: linear-gradient(225deg, #330033, #9900ff, #1a001a); }
  .art-7 { background: repeating-linear-gradient(45deg, #111 0px, #111 10px, #1a1a1a 10px, #1a1a1a 20px); }
  .art-8 { background: radial-gradient(ellipse at top, #ff3c00, #330000 60%); }
  .art-9 { background: linear-gradient(to bottom, #00001a, #0000ff, #00001a); }
  .art-10 { background: conic-gradient(from 0deg, #ff3c00, #ffe600, #00e5ff, #9900ff, #ff3c00); }
  .art-11 { background: linear-gradient(170deg, #1a1a00, #ffff00, #1a1a00); }
  .art-12 { background: radial-gradient(circle, #003333, #00e5ff 60%, #001a1a); }

  .work-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(to top, rgba(0,0,0,0.85) 0%, transparent 50%);
    opacity: 0;
    transition: opacity 0.3s;
    display: flex;
    flex-direction: column;
    justify-content: flex-end;
    padding: 16px;
  }

  .work-title {
    font-family: 'Space Mono', monospace;
    font-size: 12px;
    font-weight: 700;
    letter-spacing: 1px;
    margin-bottom: 4px;
  }
  .work-author {
    font-size: 11px;
    color: var(--muted);
    font-family: 'Space Mono', monospace;
    display: flex; align-items: center; gap: 6px;
  }
  .work-author-dot {
    width: 16px; height: 16px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    display: inline-block;
    flex-shrink: 0;
  }

  .work-tags {
    position: absolute;
    top: 12px; left: 12px;
    display: flex; gap: 4px;
    flex-wrap: wrap;
  }
  .work-tag {
    font-family: 'Space Mono', monospace;
    font-size: 9px;
    letter-spacing: 1px;
    text-transform: uppercase;
    padding: 3px 8px;
    background: rgba(0,0,0,0.7);
    backdrop-filter: blur(8px);
    border: 1px solid rgba(255,255,255,0.1);
    color: var(--text);
  }

  .work-actions {
    position: absolute;
    top: 12px; right: 12px;
    display: flex; gap: 6px;
    opacity: 0;
    transition: opacity 0.3s;
  }
  .work-card:hover .work-actions { opacity: 1; }
  .work-action-btn {
    width: 32px; height: 32px;
    background: rgba(0,0,0,0.7);
    backdrop-filter: blur(8px);
    border: 1px solid rgba(255,255,255,0.15);
    color: var(--text);
    cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    font-size: 14px;
    transition: background 0.2s;
  }
  .work-action-btn:hover { background: var(--accent); }

  /* ─── NORMAL GRID ─── */
  .works-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 3px;
  }

  .works-grid .work-card {
    height: 220px;
  }

  /* ─── TRENDING ROW ─── */
  .trending-row {
    display: flex;
    gap: 3px;
    overflow-x: auto;
    scrollbar-width: none;
    padding-bottom: 4px;
  }
  .trending-row::-webkit-scrollbar { display: none; }
  .trending-item {
    flex-shrink: 0;
    width: 160px;
  }
  .trending-thumb {
    height: 160px;
    overflow: hidden;
    position: relative;
    cursor: pointer;
  }
  .trending-thumb-inner {
    width: 100%; height: 100%;
    display: flex; align-items: center; justify-content: center;
    font-size: 40px;
    transition: transform 0.4s;
  }
  .trending-thumb:hover .trending-thumb-inner { transform: scale(1.08); }
  .trending-info {
    padding: 10px 0 4px;
  }
  .trending-rank {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 28px;
    letter-spacing: 2px;
    color: var(--border);
    line-height: 1;
  }
  .trending-title {
    font-family: 'Space Mono', monospace;
    font-size: 11px;
    color: var(--text);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }
  .trending-author-name {
    font-size: 10px;
    color: var(--muted);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  /* ─── CREATOR SPOTLIGHT ─── */
  .creators-grid {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 12px;
  }
  .creator-card {
    background: var(--surface);
    border: 1px solid var(--border);
    padding: 20px 16px;
    text-align: center;
    cursor: pointer;
    transition: border-color 0.2s, transform 0.2s;
    position: relative;
    overflow: hidden;
  }
  .creator-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 3px;
    background: var(--accent);
    transform: scaleX(0);
    transition: transform 0.3s;
    transform-origin: left;
  }
  .creator-card:hover { border-color: var(--accent); transform: translateY(-2px); }
  .creator-card:hover::before { transform: scaleX(1); }

  .creator-avatar {
    width: 56px; height: 56px;
    border-radius: 50%;
    margin: 0 auto 12px;
    display: flex; align-items: center; justify-content: center;
    font-size: 22px;
    font-weight: 700;
    font-family: 'Bebas Neue', sans-serif;
    letter-spacing: 1px;
  }
  .creator-name {
    font-family: 'Space Mono', monospace;
    font-size: 12px;
    font-weight: 700;
    margin-bottom: 4px;
  }
  .creator-handle {
    font-family: 'Space Mono', monospace;
    font-size: 10px;
    color: var(--muted);
    margin-bottom: 12px;
  }
  .creator-stats {
    display: flex;
    justify-content: center;
    gap: 12px;
    margin-bottom: 12px;
  }
  .creator-stat {
    text-align: center;
  }
  .creator-stat-n {
    font-family: 'Bebas Neue', monospace;
    font-size: 20px;
    letter-spacing: 1px;
    display: block;
    color: var(--accent2);
  }
  .creator-stat-l {
    font-family: 'Space Mono', monospace;
    font-size: 9px;
    color: var(--muted);
    text-transform: uppercase;
    letter-spacing: 1px;
  }
  .follow-btn {
    width: 100%;
    padding: 6px;
    font-family: 'Space Mono', monospace;
    font-size: 9px;
    letter-spacing: 2px;
    text-transform: uppercase;
    background: transparent;
    border: 1px solid var(--border);
    color: var(--muted);
    cursor: pointer;
    transition: all 0.2s;
  }
  .follow-btn:hover {
    background: var(--accent);
    border-color: var(--accent);
    color: #fff;
  }

  /* ─── UPLOAD MODAL BTN (FAB) ─── */
  .fab {
    position: fixed;
    bottom: 32px; right: 32px;
    width: 56px; height: 56px;
    background: var(--accent);
    border: none;
    cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    font-size: 24px;
    color: #fff;
    z-index: 200;
    transition: transform 0.2s, background 0.2s;
    box-shadow: 0 4px 24px rgba(255,60,0,0.4);
  }
  .fab:hover { transform: scale(1.1) rotate(90deg); background: #ff5522; }

  /* ─── UPLOAD MODAL ─── */
  .modal-overlay {
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.85);
    backdrop-filter: blur(12px);
    z-index: 300;
    display: flex; align-items: center; justify-content: center;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.3s;
  }
  .modal-overlay.open { opacity: 1; pointer-events: all; }

  .modal {
    background: var(--surface);
    border: 1px solid var(--border);
    width: 560px;
    max-width: 90vw;
    padding: 36px;
    transform: translateY(20px);
    transition: transform 0.3s;
  }
  .modal-overlay.open .modal { transform: translateY(0); }

  .modal-header {
    display: flex; justify-content: space-between; align-items: center;
    margin-bottom: 28px;
  }
  .modal-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 28px;
    letter-spacing: 3px;
  }
  .modal-close {
    background: none; border: none; color: var(--muted);
    font-size: 20px; cursor: pointer;
    transition: color 0.2s;
  }
  .modal-close:hover { color: var(--text); }

  .upload-zone {
    border: 2px dashed var(--border);
    padding: 48px;
    text-align: center;
    margin-bottom: 20px;
    transition: border-color 0.2s;
    cursor: pointer;
    position: relative;
  }
  .upload-zone:hover { border-color: var(--accent2); }
  .upload-zone-icon { font-size: 36px; margin-bottom: 12px; }
  .upload-zone-text {
    font-family: 'Space Mono', monospace;
    font-size: 12px;
    color: var(--muted);
    line-height: 1.8;
  }
  .upload-zone-text strong { color: var(--accent2); }
  .upload-zone input[type="file"] {
    position: absolute; inset: 0; opacity: 0; cursor: pointer;
  }

  .form-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    margin-bottom: 12px;
  }
  .form-field { display: flex; flex-direction: column; gap: 6px; }
  .form-field.full { grid-column: span 2; }
  .form-label {
    font-family: 'Space Mono', monospace;
    font-size: 10px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--muted);
  }
  .form-input, .form-select, .form-textarea {
    background: var(--surface2);
    border: 1px solid var(--border);
    color: var(--text);
    padding: 10px 12px;
    font-family: 'Space Mono', monospace;
    font-size: 12px;
    outline: none;
    transition: border-color 0.2s;
    width: 100%;
  }
  .form-input:focus, .form-select:focus, .form-textarea:focus {
    border-color: var(--accent2);
  }
  .form-textarea { resize: vertical; min-height: 80px; }
  .form-select option { background: var(--surface2); }

  .modal-actions {
    display: flex; gap: 12px; justify-content: flex-end;
    margin-top: 24px;
  }

  /* ─── TOAST ─── */
  .toast {
    position: fixed;
    bottom: 100px; right: 32px;
    background: var(--surface2);
    border: 1px solid var(--accent2);
    padding: 14px 20px;
    font-family: 'Space Mono', monospace;
    font-size: 11px;
    letter-spacing: 1px;
    z-index: 400;
    transform: translateX(120%);
    transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
    display: flex; align-items: center; gap: 10px;
  }
  .toast.show { transform: translateX(0); }
  .toast-dot {
    width: 8px; height: 8px;
    background: var(--accent2);
    border-radius: 50%;
    flex-shrink: 0;
  }

  /* ─── FOOTER ─── */
  footer {
    border-top: 1px solid var(--border);
    padding: 32px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    max-width: 1300px;
    margin: 0 auto;
  }
  .footer-logo {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 20px;
    letter-spacing: 4px;
    color: var(--muted);
  }
  .footer-links {
    display: flex; gap: 24px;
  }
  .footer-links a {
    font-family: 'Space Mono', monospace;
    font-size: 10px;
    letter-spacing: 1px;
    text-transform: uppercase;
    color: var(--muted);
    text-decoration: none;
    transition: color 0.2s;
  }
  .footer-links a:hover { color: var(--text); }
  .footer-copy {
    font-family: 'Space Mono', monospace;
    font-size: 10px;
    color: var(--muted);
  }

  /* ─── ANIMATIONS ─── */
  @keyframes slideIn {
    from { opacity: 0; transform: translateY(24px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .animate { animation: slideIn 0.6s ease forwards; }
  .delay-1 { animation-delay: 0.1s; opacity: 0; }
  .delay-2 { animation-delay: 0.2s; opacity: 0; }
  .delay-3 { animation-delay: 0.3s; opacity: 0; }
  .delay-4 { animation-delay: 0.4s; opacity: 0; }

  /* ─── RESPONSIVE ─── */
  @media (max-width: 900px) {
    .hero-grid { grid-template-columns: 1fr; }
    .hero-visual { display: none; }
    .works-grid { grid-template-columns: repeat(2, 1fr); }
    .featured-grid { grid-template-columns: 1fr 1fr; grid-template-rows: auto; }
    .creators-grid { grid-template-columns: repeat(2, 1fr); }
    .form-row { grid-template-columns: 1fr; }
    .form-field.full { grid-column: span 1; }
  }
</style>
</head>
<body>

<nav>
  <a class="logo" href="#">
    <div class="logo-dot"></div>
    DESIGNWAVE
  </a>
  <ul class="nav-links">
    <li><a href="#" class="active">Explore</a></li>
    <li><a href="#">Following</a></li>
    <li><a href="#">Collections</a></li>
    <li><a href="#">Challenges</a></li>
  </ul>
  <div class="nav-right">
    <input class="search-bar" type="text" placeholder="作品、クリエイター、タグを検索...">
    <button class="btn btn-ghost">ログイン</button>
    <button class="btn btn-primary">無料登録</button>
    <div class="avatar">YK</div>
  </div>
</nav>

<section class="hero">
  <div class="hero-bg"></div>
  <div class="hero-grid">
    <div>
      <div class="hero-tag animate">グラフィック特化プラットフォーム</div>
      <h1 class="animate delay-1">
        YOUR<br>
        <span>DESIGN</span><br>
        <em>LIVES</em><br>
        HERE
      </h1>
      <p class="hero-desc animate delay-2">
        グラフィックデザイナー、コラージュアーティスト、ビジュアルクリエイターのための場所。
        作品を発表し、繋がり、インスパイアされる。
      </p>
      <div class="hero-actions animate delay-3">
        <button class="btn btn-primary" style="padding:12px 28px;font-size:12px;" onclick="openModal()">作品を投稿する</button>
        <button class="btn btn-ghost" style="padding:12px 28px;font-size:12px;">作品を見る</button>
      </div>
      <div class="hero-stats animate delay-4">
        <div class="stat-item">
          <span class="stat-num">48K</span>
          <span class="stat-label">クリエイター</span>
        </div>
        <div class="stat-item">
          <span class="stat-num">312K</span>
          <span class="stat-label">作品数</span>
        </div>
        <div class="stat-item">
          <span class="stat-num">2.1M</span>
          <span class="stat-label">いいね数</span>
        </div>
      </div>
    </div>
    <div class="hero-visual">
      <div class="hero-card">
        <div class="hero-card-img hc1">🔴</div>
      </div>
      <div class="hero-card">
        <div class="hero-card-img hc2">◼</div>
      </div>
      <div class="hero-card">
        <div class="hero-card-img hc3">△</div>
      </div>
    </div>
  </div>
</section>

<main class="main">

  <div class="section-header">
    <span class="section-title">FEATURED</span>
    <span class="section-sub">今週のピックアップ</span>
    <div class="section-line"></div>
    <button class="section-more">すべて見る →</button>
  </div>

  <div class="filter-tabs">
    <button class="filter-tab active" onclick="setTab(this)">ALL</button>
    <button class="filter-tab" onclick="setTab(this)">GRAPHIC</button>
    <button class="filter-tab" onclick="setTab(this)">COLLAGE</button>
    <button class="filter-tab" onclick="setTab(this)">ILLUSTRATION</button>
    <button class="filter-tab" onclick="setTab(this)">TYPOGRAPHY</button>
    <button class="filter-tab" onclick="setTab(this)">MOTION</button>
    <button class="filter-tab" onclick="setTab(this)">3D</button>
    <button class="filter-tab" onclick="setTab(this)">BRANDING</button>
  </div>

  <div class="featured-grid">
    <div class="work-card span-row">
      <div class="work-img"><div class="work-img-inner art-1"></div></div>
      <div class="work-tags"><span class="work-tag">コラージュ</span><span class="work-tag">実験的</span></div>
      <div class="work-actions">
        <button class="work-action-btn" onclick="like(this)">♡</button>
        <button class="work-action-btn">⊕</button>
      </div>
      <div class="work-overlay">
        <div class="work-title">BURNING MIND vol.3</div>
        <div class="work-author"><span class="work-author-dot"></span> @matsuda_yuki</div>
      </div>
    </div>
    <div class="work-card">
      <div class="work-img"><div class="work-img-inner art-2"></div></div>
      <div class="work-tags"><span class="work-tag">タイポ</span></div>
      <div class="work-actions">
        <button class="work-action-btn" onclick="like(this)">♡</button>
        <button class="work-action-btn">⊕</button>
      </div>
      <div class="work-overlay">
        <div class="work-title">Deep Blue Type</div>
        <div class="work-author"><span class="work-author-dot"></span> @ito_design</div>
      </div>
    </div>
    <div class="work-card">
      <div class="work-img"><div class="work-img-inner art-3"></div></div>
      <div class="work-tags"><span class="work-tag">グラフィック</span></div>
      <div class="work-actions">
        <button class="work-action-btn" onclick="like(this)">♡</button>
        <button class="work-action-btn">⊕</button>
      </div>
      <div class="work-overlay">
        <div class="work-title">Solar Flare #09</div>
        <div class="work-author"><span class="work-author-dot"></span> @naka_arts</div>
      </div>
    </div>
    <div class="work-card">
      <div class="work-img"><div class="work-img-inner art-4"></div></div>
      <div class="work-tags"><span class="work-tag">ブランディング</span></div>
      <div class="work-actions">
        <button class="work-action-btn" onclick="like(this)">♡</button>
        <button class="work-action-btn">⊕</button>
      </div>
      <div class="work-overlay">
        <div class="work-title">Grid System Study</div>
        <div class="work-author"><span class="work-author-dot"></span> @tanaka_f</div>
      </div>
    </div>
    <div class="work-card">
      <div class="work-img"><div class="work-img-inner art-5"></div></div>
      <div class="work-tags"><span class="work-tag">イラスト</span></div>
      <div class="work-actions">
        <button class="work-action-btn" onclick="like(this)">♡</button>
        <button class="work-action-btn">⊕</button>
      </div>
      <div class="work-overlay">
        <div class="work-title">Forest Signal</div>
        <div class="work-author"><span class="work-author-dot"></span> @greenroom</div>
      </div>
    </div>
  </div>

  <div class="section-header">
    <span class="section-title">TRENDING</span>
    <span class="section-sub">今日の注目</span>
    <div class="section-line"></div>
    <button class="section-more">すべて見る →</button>
  </div>

  <div class="trending-row" id="trendingRow"></div>

  <div class="section-header">
    <span class="section-title">NEW WORKS</span>
    <span class="section-sub">最新投稿</span>
    <div class="section-line"></div>
    <button class="section-more">すべて見る →</button>
  </div>

  <div class="works-grid" id="newWorksGrid"></div>

  <div class="section-header" style="margin-top:56px;">
    <span class="section-title">CREATORS</span>
    <span class="section-sub">注目のクリエイター</span>
    <div class="section-line"></div>
    <button class="section-more">全員見る →</button>
  </div>

  <div class="creators-grid" id="creatorsGrid"></div>

</main>

<footer>
  <div class="footer-logo">DESIGNWAVE</div>
  <div class="footer-links">
    <a href="#">About</a>
    <a href="#">Press</a>
    <a href="#">Blog</a>
    <a href="#">Careers</a>
    <a href="#">API</a>
    <a href="#">Guidelines</a>
  </div>
  <div class="footer-copy">© 2025 DESIGNWAVE</div>
</footer>

<button class="fab" onclick="openModal()" title="作品を投稿">＋</button>

<div class="modal-overlay" id="modalOverlay" onclick="handleOverlayClick(event)">
  <div class="modal">
    <div class="modal-header">
      <span class="modal-title">作品を投稿</span>
      <button class="modal-close" onclick="closeModal()">✕</button>
    </div>
    <div class="upload-zone" id="uploadZone">
      <input type="file" accept="image/*,.pdf,.ai,.psd,.fig" onchange="handleFileSelect(event)">
      <div class="upload-zone-icon">⬆</div>
      <div class="upload-zone-text">
        <strong>クリックまたはドロップ</strong>してファイルを選択<br>
        JPG, PNG, GIF, SVG, PDF, AI, PSD, FIG 対応<br>
        最大 50MB
      </div>
    </div>
    <div class="form-row">
      <div class="form-field">
        <label class="form-label">タイトル</label>
        <input class="form-input" type="text" placeholder="作品名を入力..." id="workTitle">
      </div>
      <div class="form-field">
        <label class="form-label">カテゴリ</label>
        <select class="form-select" id="workCategory">
          <option value="">選択してください</option>
          <option>グラフィックデザイン</option>
          <option>コラージュ</option>
          <option>イラストレーション</option>
          <option>タイポグラフィ</option>
          <option>モーションデザイン</option>
          <option>3D / CGI</option>
          <option>ブランディング</option>
          <option>UI / UX</option>
          <option>その他</option>
        </select>
      </div>
      <div class="form-field full">
        <label class="form-label">説明</label>
        <textarea class="form-textarea" placeholder="制作背景、使用ツール、コンセプトなど..." id="workDesc"></textarea>
      </div>
      <div class="form-field full">
        <label class="form-label">タグ（スペース区切り）</label>
        <input class="form-input" type="text" placeholder="コラージュ ポスター アブストラクト..." id="workTags">
      </div>
    </div>
    <div class="modal-actions">
      <button class="btn btn-ghost" onclick="closeModal()">キャンセル</button>
      <button class="btn btn-primary" onclick="submitWork()">投稿する</button>
    </div>
  </div>
</div>

<div class="toast" id="toast">
  <div class="toast-dot"></div>
  <span id="toastMsg"></span>
</div>

<script>
// ─── DATA ───
const artClasses = ['art-1','art-2','art-3','art-4','art-5','art-6','art-7','art-8','art-9','art-10','art-11','art-12'];

const trendingData = [
  { title: 'Void Space', author: '@echo_lab', tag: 'コラージュ', art: 'art-6' },
  { title: 'Neon Drift', author: '@maru_d', tag: 'グラフィック', art: 'art-9' },
  { title: 'Grain & Sand', author: '@texture_w', tag: 'テクスチャ', art: 'art-7' },
  { title: 'ROUTE 16 Signage', author: '@highway_arts', tag: 'グラフィック', art: 'art-8' },
  { title: 'Ultrawave', author: '@synth_v', tag: 'モーション', art: 'art-2' },
  { title: 'Mono Block', author: '@blck_form', tag: 'タイポ', art: 'art-4' },
  { title: 'Garden Type', author: '@leaf_s', tag: 'イラスト', art: 'art-5' },
  { title: 'Arc VII', author: '@arc_design', tag: 'ブランド', art: 'art-10' },
];

const newWorksData = [
  { title: 'Signal Noise', author: '@noise_a', tag: 'グラフィック', art: 'art-11' },
  { title: 'Welcome 2026', author: '@future_type', tag: 'タイポ', art: 'art-12' },
  { title: 'Hollow Sun', author: '@sun_k', tag: 'ポスター', art: 'art-3' },
  { title: 'Dark Matter', author: '@dm_lab', tag: 'アブストラクト', art: 'art-1' },
  { title: 'Type Animal', author: '@ta_works', tag: 'タイポ', art: 'art-7' },
  { title: 'Bloom 04', author: '@bloom_f', tag: 'イラスト', art: 'art-5' },
  { title: 'Electric Eye', author: '@ee_studio', tag: 'グラフィック', art: 'art-9' },
  { title: 'Fold Theory', author: '@fold_r', tag: 'ブランド', art: 'art-4' },
];

const creatorsData = [
  { name: 'Yuki M.', handle: '@matsuda_yuki', works: 84, likes: '12.4K', initial: 'YM', grad: 'linear-gradient(135deg,#ff3c00,#ff7700)' },
  { name: 'Ken Ito', handle: '@ito_design', works: 142, likes: '45.1K', initial: 'KI', grad: 'linear-gradient(135deg,#00e5ff,#0055ff)' },
  { name: 'A. Tanaka', handle: '@tanaka_f', works: 215, likes: '98.2K', initial: 'AT', grad: 'linear-gradient(135deg,#ffe600,#ff8800)' },
  { name: 'Naka Arts', handle: '@naka_arts', works: 56, likes: '8.9K', initial: 'NA', grad: 'linear-gradient(135deg,#333333,#0a0a0a)' },
  { name: 'Green Room', handle: '@greenroom', works: 102, likes: '33.5K', initial: 'GR', grad: 'linear-gradient(135deg,#00cc44,#005511)' }
];

// ─── RENDER FUNCTIONS ───

function renderTrending() {
  const container = document.getElementById('trendingRow');
  container.innerHTML = trendingData.map((item, index) => `
    <div class="trending-item">
      <div class="trending-thumb">
        <div class="trending-thumb-inner ${item.art}"></div>
      </div>
      <div class="trending-info">
        <div style="display:flex; gap:8px; align-items:baseline;">
          <span class="trending-rank">0${index + 1}</span>
          <div style="overflow:hidden;">
            <div class="trending-title">${item.title}</div>
            <div class="trending-author-name">${item.author}</div>
          </div>
        </div>
      </div>
    </div>
  `).join('');
}

function renderNewWorks() {
  const container = document.getElementById('newWorksGrid');
  container.innerHTML = newWorksData.map((item) => `
    <div class="work-card">
      <div class="work-img"><div class="work-img-inner ${item.art}"></div></div>
      <div class="work-tags"><span class="work-tag">${item.tag}</span></div>
      <div class="work-actions">
        <button class="work-action-btn" onclick="like(this)">♡</button>
        <button class="work-action-btn">⊕</button>
      </div>
      <div class="work-overlay">
        <div class="work-title">${item.title}</div>
        <div class="work-author"><span class="work-author-dot"></span> ${item.author}</div>
      </div>
    </div>
  `).join('');
}

function renderCreators() {
  const container = document.getElementById('creatorsGrid');
  container.innerHTML = creatorsData.map((creator) => `
    <div class="creator-card">
      <div class="creator-avatar" style="background: ${creator.grad}; color: #fff;">${creator.initial}</div>
      <div class="creator-name">${creator.name}</div>
      <div class="creator-handle">${creator.handle}</div>
      <div class="creator-stats">
        <div class="creator-stat">
          <span class="creator-stat-n">${creator.works}</span>
          <span class="creator-stat-l">Works</span>
        </div>
        <div class="creator-stat">
          <span class="creator-stat-n">${creator.likes}</span>
          <span class="creator-stat-l">Likes</span>
        </div>
      </div>
      <button class="follow-btn" onclick="toggleFollow(this)">Follow</button>
    </div>
  `).join('');
}

// ─── INTERACTION LOGIC ───

function setTab(element) {
  document.querySelectorAll('.filter-tab').forEach(el => el.classList.remove('active'));
  element.classList.add('active');
}

function like(btn) {
  if(btn.innerText === '♡') {
    btn.innerText = '♥';
    btn.style.color = 'var(--accent)';
    showToast('作品に「いいね」しました');
  } else {
    btn.innerText = '♡';
    btn.style.color = 'var(--text)';
  }
}

function toggleFollow(btn) {
  if(btn.innerText === 'FOLLOW') {
    btn.innerText = 'FOLLOWING';
    btn.style.background = 'var(--accent)';
    btn.style.color = '#fff';
    btn.style.borderColor = 'var(--accent)';
    showToast('クリエイターをフォローしました');
  } else {
    btn.innerText = 'FOLLOW';
    btn.style.background = 'transparent';
    btn.style.color = 'var(--muted)';
    btn.style.borderColor = 'var(--border)';
  }
}

// ─── MODAL & UPLOAD LOGIC ───

function openModal() {
  document.getElementById('modalOverlay').classList.add('open');
}

function closeModal() {
  document.getElementById('modalOverlay').classList.remove('open');
}

function handleOverlayClick(e) {
  if(e.target === document.getElementById('modalOverlay')) {
    closeModal();
  }
}

function handleFileSelect(e) {
  const file = e.target.files[0];
  if(file) {
    const textElement = document.querySelector('.upload-zone-text');
    textElement.innerHTML = `<strong style="color:var(--accent2)">${file.name}</strong><br>を選択中 (${(file.size/1024/1024).toFixed(2)} MB)`;
    document.getElementById('uploadZone').style.borderColor = 'var(--accent2)';
  }
}

function submitWork() {
  const title = document.getElementById('workTitle').value;
  if(!title) {
    showToast('タイトルを入力してください');
    return;
  }
  
  closeModal();
  showToast(`「${title}」を投稿しました！`);
  
  // Form reset
  document.getElementById('workTitle').value = '';
  document.getElementById('workCategory').value = '';
  document.getElementById('workDesc').value = '';
  document.getElementById('workTags').value = '';
  document.querySelector('.upload-zone-text').innerHTML = '<strong>クリックまたはドロップ</strong>してファイルを選択<br>JPG, PNG, GIF, SVG, PDF, AI, PSD, FIG 対応<br>最大 50MB';
  document.getElementById('uploadZone').style.borderColor = 'var(--border)';
}

function showToast(message) {
  const toast = document.getElementById('toast');
  document.getElementById('toastMsg').innerText = message;
  toast.classList.add('show');
  
  setTimeout(() => {
    toast.classList.remove('show');
  }, 3000);
}

// ─── INITIALIZE ───
window.onload = () => {
  renderTrending();
  renderNewWorks();
  renderCreators();
};

</script>
</body>
</html>
