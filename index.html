<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>گزارش‌ساز کنکور</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
<style>
  *, *::before, *::after { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }

  :root {
    --bg-0: #050813;
    --fg: #E8EEF9;
    --fg-dim: #94A3B8;
    --primary: #6366F1;
    --primary-2: #8B5CF6;
    --pink: #EC4899;
  }

  html, body {
    margin: 0; padding: 0;
    min-height: 100vh;
    font-family: 'Vazirmatn', Tahoma, sans-serif;
    background: var(--bg-0);
    color: var(--fg);
    overflow-x: hidden;
  }

  #particles {
    position: fixed; inset: 0; z-index: 0;
    pointer-events: none;
  }

  .orbs {
    position: fixed; inset: 0; z-index: 1;
    pointer-events: none; overflow: hidden;
  }
  .orb {
    position: absolute;
    border-radius: 50%;
    filter: blur(80px);
    opacity: 0.5;
    animation: float 20s ease-in-out infinite;
  }
  .orb-a { width: 400px; height: 400px; background: #6366F1; top: -120px; right: -120px; }
  .orb-b { width: 360px; height: 360px; background: #EC4899; bottom: -100px; left: -100px; animation-delay: -7s; }
  .orb-c { width: 320px; height: 320px; background: #06B6D4; top: 45%; left: 40%; animation-delay: -14s; opacity: 0.3; }
  @keyframes float {
    0%, 100% { transform: translate(0, 0) scale(1); }
    33% { transform: translate(30px, -50px) scale(1.1); }
    66% { transform: translate(-30px, 30px) scale(0.95); }
  }

  /* ============ LAYOUT ============ */
  .app {
    position: relative;
    z-index: 2;
    max-width: 1400px;
    margin: 0 auto;
    padding: 24px 16px 40px;
    display: grid;
    grid-template-columns: minmax(0, 1fr) 520px;
    gap: 24px;
    align-items: start;
  }
  @media (max-width: 1000px) {
    .app { grid-template-columns: 1fr; padding: 16px 12px 32px; gap: 18px; }
  }

  /* ============ PANEL ============ */
  .panel {
    position: relative;
    padding: 24px;
    border-radius: 28px;
    background: linear-gradient(135deg, rgba(255,255,255,0.055), rgba(255,255,255,0.015));
    backdrop-filter: blur(24px) saturate(180%);
    -webkit-backdrop-filter: blur(24px) saturate(180%);
    border: 1px solid rgba(255,255,255,0.08);
    box-shadow: 0 40px 100px -30px rgba(0,0,0,0.9), inset 0 1px 0 rgba(255,255,255,0.1);
    overflow: hidden;
  }
  .panel::before {
    content: '';
    position: absolute; top: 0; left: 0; right: 0; height: 1px;
    background: linear-gradient(90deg, transparent, rgba(139,92,246,0.6), transparent);
  }
  @media (max-width: 600px) {
    .panel { padding: 18px 14px; border-radius: 22px; }
  }

  .panel-head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    margin-bottom: 20px;
    flex-wrap: wrap;
    position: relative;
    z-index: 1;
  }
  .brand { display: flex; align-items: center; gap: 12px; }
  .brand-icon {
    width: 48px; height: 48px;
    border-radius: 14px;
    background: linear-gradient(135deg, var(--primary), var(--primary-2), var(--pink));
    display: grid; place-items: center;
    font-size: 22px;
    box-shadow: 0 12px 28px -8px rgba(139,92,246,0.7), inset 0 1px 0 rgba(255,255,255,0.3);
    flex-shrink: 0;
  }
  .brand h1 {
    font-size: 18px;
    font-weight: 900;
    margin: 0;
    background: linear-gradient(135deg, #FFFFFF, #A78BFA 60%, #F472B6);
    -webkit-background-clip: text;
    background-clip: text;
    -webkit-text-fill-color: transparent;
  }
  .brand p {
    font-size: 12px;
    color: var(--fg-dim);
    margin: 3px 0 0;
    font-weight: 600;
  }

  /* ============ DATE PILL (white) ============ */
  .date-pill {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 6px 14px;
    border-radius: 12px;
    background: #FFFFFF;
    border: 1.5px solid #E2E8F0;
    box-shadow: 0 4px 12px -4px rgba(0,0,0,0.15);
    transition: all 0.2s;
  }
  .date-pill:focus-within {
    border-color: #8B5CF6;
    box-shadow: 0 0 0 3px rgba(139,92,246,0.22);
  }
  .date-pill span { font-size: 15px; }
  .date-pill input {
    border: 0;
    background: transparent;
    color: #0F172A;
    font: inherit;
    font-size: 14px;
    font-weight: 800;
    outline: none;
    width: 100px;
    text-align: center;
  }

  /* ============ PARTS ============ */
  .parts-list {
    display: flex;
    flex-direction: column;
    gap: 10px;
    position: relative;
    z-index: 1;
  }

  /* ---------- MOBILE layout (default) ---------- */
  .part-row {
    display: grid;
    grid-template-columns: 44px 1fr 1fr 1fr;
    grid-template-areas:
      "num subject subject subject"
      "topic topic topic topic"
      ". minutes tests percent";
    gap: 8px;
    padding: 12px 14px;
    background: rgba(255,255,255,0.03);
    border: 1.5px solid rgba(255,255,255,0.08);
    border-radius: 18px;
    position: relative;
    transition: all 0.25s;
    align-items: center;
  }
  .part-row::before {
    content: '';
    position: absolute;
    right: 0; top: 20%; bottom: 20%;
    width: 3px;
    border-radius: 2px 0 0 2px;
    background: var(--row-color, #8B5CF6);
    box-shadow: 0 0 12px var(--row-color, #8B5CF6);
  }
  .part-row:focus-within {
    background: rgba(139,92,246,0.06);
    border-color: rgba(139,92,246,0.4);
    box-shadow: 0 8px 24px -8px rgba(139,92,246,0.4);
  }

  .part-num {
    grid-area: num;
    width: 36px; height: 36px;
    border-radius: 10px;
    display: grid; place-items: center;
    font-size: 13px; font-weight: 900;
    color: #FFFFFF;
    background: var(--row-color, #8B5CF6);
    box-shadow: 0 4px 12px -2px var(--row-color, #8B5CF6);
    flex-shrink: 0;
  }

  .part-row .subject { grid-area: subject; }
  .part-row .topic   { grid-area: topic; }
  .part-row .minutes { grid-area: minutes; }
  .part-row .tests   { grid-area: tests; }
  .part-row .percent { grid-area: percent; }

  /* Inputs (WHITE, clear) */
  .part-row input {
    width: 100%;
    min-width: 0;
    padding: 11px 12px;
    background: #FFFFFF;
    border: 1.5px solid #E2E8F0;
    border-radius: 10px;
    color: #0F172A;
    font: inherit;
    font-size: 14px;
    font-weight: 700;
    outline: none;
    transition: border-color 0.15s, box-shadow 0.15s;
  }
  .part-row input::placeholder {
    color: #94A3B8;
    font-weight: 600;
  }
  .part-row input:focus {
    border-color: #8B5CF6;
    box-shadow: 0 0 0 3px rgba(139,92,246,0.22);
  }
  .part-row .minutes,
  .part-row .tests,
  .part-row .percent { text-align: center; }

  @media (max-width: 380px) {
    .part-row {
      grid-template-columns: 40px 1fr 1fr 1fr;
      padding: 10px 10px;
      gap: 6px;
    }
    .part-row input {
      padding: 9px 8px;
      font-size: 13px;
    }
    .part-num {
      width: 32px; height: 32px;
      font-size: 12px;
    }
  }

  /* ---------- DESKTOP layout ---------- */
  @media (min-width: 900px) {
    .part-row {
      display: flex;
      flex-wrap: nowrap;
      align-items: center;
      gap: 8px;
      padding: 12px 16px;
    }
    .part-row > .part-num {
      width: 40px; height: 40px;
      flex-shrink: 0;
    }
    .part-row > .subject,
    .part-row > .topic {
      flex: 1 1 0;
      min-width: 0;
    }
    .part-row > .minutes,
    .part-row > .tests,
    .part-row > .percent {
      width: 88px;
      flex-shrink: 0;
    }
  }

  /* ============ ACTIONS ============ */
  .actions {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
    margin-top: 20px;
    position: relative;
    z-index: 1;
    flex-wrap: wrap;
  }
  @media (max-width: 500px) {
    .actions { flex-direction: column; }
    .actions button { width: 100%; justify-content: center; }
  }

  .btn-primary {
    position: relative;
    padding: 13px 28px;
    border: 0;
    border-radius: 14px;
    background: linear-gradient(135deg, var(--primary), var(--primary-2), var(--pink));
    background-size: 200% 200%;
    color: #fff;
    font: inherit;
    font-size: 15px;
    font-weight: 900;
    cursor: pointer;
    display: inline-flex;
    align-items: center;
    gap: 8px;
    box-shadow: 0 14px 32px -10px rgba(139,92,246,0.9), inset 0 1px 0 rgba(255,255,255,0.3);
    animation: gradientShift 4s ease infinite;
    transition: transform 0.2s;
  }
  @keyframes gradientShift {
    0%, 100% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
  }
  .btn-primary:hover:not(:disabled) { transform: translateY(-2px); }
  .btn-primary:disabled { opacity: 0.6; cursor: not-allowed; }

  .btn-clear {
    display: flex;
    align-items: center;
    gap: 6px;
    padding: 12px 20px;
    border-radius: 12px;
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(255,255,255,0.1);
    color: var(--fg-dim);
    font: inherit;
    font-size: 13px;
    font-weight: 700;
    cursor: pointer;
    transition: all 0.2s;
  }
  .btn-clear:hover {
    color: #F87171;
    border-color: rgba(248,113,113,0.4);
    background: rgba(248,113,113,0.08);
  }

  /* ============ SIDE (PREVIEW) ============ */
  .side {
    position: sticky;
    top: 24px;
    display: flex;
    flex-direction: column;
    gap: 12px;
  }
  @media (max-width: 1000px) {
    .side { position: static; }
  }

  .preview-head {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 0 4px;
    font-size: 12px;
    font-weight: 800;
    color: var(--fg-dim);
    letter-spacing: 0.5px;
  }
  .live-dot {
    position: relative;
    width: 8px; height: 8px;
    border-radius: 50%;
    background: #10B981;
    box-shadow: 0 0 0 3px rgba(16,185,129,0.15);
  }
  .live-dot::after {
    content: '';
    position: absolute;
    inset: 0;
    border-radius: 50%;
    background: #10B981;
    animation: ping 1.5s cubic-bezier(0,0,0.2,1) infinite;
  }
  @keyframes ping {
    75%, 100% { transform: scale(2.2); opacity: 0; }
  }

  /* Preview shell */
  .preview-shell {
    display: flex;
    justify-content: center;
    width: 100%;
    padding: 16px;
    border-radius: 24px;
    background: rgba(255,255,255,0.02);
    border: 1px solid rgba(255,255,255,0.06);
    position: relative;
    overflow: hidden;
  }
  .preview-shell::before {
    content: '';
    position: absolute;
    inset: 0;
    background:
      radial-gradient(400px 400px at 20% 20%, rgba(139,92,246,0.1), transparent 70%),
      radial-gradient(400px 400px at 80% 80%, rgba(236,72,153,0.1), transparent 70%);
    pointer-events: none;
  }

  .preview-wrap {
    width: 480px;
    height: 720px;
    flex-shrink: 0;
    position: relative;
    z-index: 1;
  }

  /* Mobile: scale down preview */
  @media (max-width: 540px) {
    .preview-shell {
      height: 520px;
      padding: 0;
      overflow: hidden;
    }
    .preview-wrap {
      transform: scale(0.7);
      transform-origin: top center;
      position: absolute;
      top: 0;
      left: 50%;
      margin-left: -240px;
    }
  }
  @media (max-width: 380px) {
    .preview-shell { height: 470px; }
    .preview-wrap {
      transform: scale(0.63);
      margin-left: -240px;
    }
  }

  /* ============================================
     REPORT CARD — همان طرح تیره‌ی قبلی
     ============================================ */
  .report-card {
    position: relative;
    width: 480px;
    height: 720px;
    border-radius: 28px;
    padding: 22px;
    overflow: hidden;
    background:
      radial-gradient(ellipse at 50% -10%, rgba(139,92,246,0.25), transparent 55%),
      radial-gradient(ellipse at 50% 110%, rgba(236,72,153,0.18), transparent 55%),
      linear-gradient(180deg, #0B1020 0%, #141A2E 50%, #0B1020 100%);
    border: 1px solid rgba(255,255,255,0.06);
    display: flex;
    flex-direction: column;
    gap: 14px;
    color: #E8EEF9;
    font-family: 'Vazirmatn', Tahoma, sans-serif;
    direction: rtl;
  }
  .report-card::before {
    content: '';
    position: absolute;
    inset: 0;
    background-image:
      linear-gradient(rgba(255,255,255,0.02) 1px, transparent 1px),
      linear-gradient(90deg, rgba(255,255,255,0.02) 1px, transparent 1px);
    background-size: 24px 24px;
    pointer-events: none;
    opacity: 0.5;
  }
  .report-card::after {
    content: '';
    position: absolute;
    top: -80px; right: -80px;
    width: 240px; height: 240px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(139,92,246,0.35), transparent 70%);
    pointer-events: none;
  }

  /* Header */
  .rc-head {
    position: relative;
    z-index: 1;
    border-radius: 20px;
    padding: 18px 20px;
    background: linear-gradient(135deg, #6366F1 0%, #8B5CF6 50%, #EC4899 100%);
    box-shadow: 0 20px 44px -18px rgba(139,92,246,0.9), inset 0 1px 0 rgba(255,255,255,0.35);
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    overflow: hidden;
  }
  .rc-head::before {
    content: '';
    position: absolute;
    top: -60%; left: -10%;
    width: 200px; height: 200px;
    border-radius: 50%;
    background: rgba(255,255,255,0.15);
    pointer-events: none;
  }
  .rc-head::after {
    content: '';
    position: absolute;
    bottom: -80%; right: -5%;
    width: 180px; height: 180px;
    border-radius: 50%;
    background: rgba(255,255,255,0.1);
    pointer-events: none;
  }
  .rc-head-info {
    display: flex;
    align-items: center;
    gap: 12px;
    position: relative;
    z-index: 1;
  }
  .rc-badge {
    width: 44px; height: 44px;
    border-radius: 14px;
    background: rgba(255,255,255,0.22);
    border: 1px solid rgba(255,255,255,0.35);
    display: grid; place-items: center;
    font-size: 22px;
    box-shadow: inset 0 1px 0 rgba(255,255,255,0.4);
  }
  .rc-title {
    font-size: 17px;
    font-weight: 900;
    line-height: 1.2;
    text-shadow: 0 1px 2px rgba(0,0,0,0.2);
  }
  .rc-subtitle {
    font-size: 11px;
    opacity: 0.9;
    margin-top: 3px;
    font-weight: 600;
  }
  .rc-date {
    position: relative;
    z-index: 1;
    background: rgba(255,255,255,0.22);
    border: 1px solid rgba(255,255,255,0.35);
    padding: 8px 12px;
    border-radius: 11px;
    font-size: 12px;
    font-weight: 800;
    white-space: nowrap;
    box-shadow: inset 0 1px 0 rgba(255,255,255,0.3);
  }

  /* Rings */
  .rc-rings {
    position: relative;
    z-index: 1;
    display: flex;
    justify-content: space-between;
    gap: 8px;
    padding: 12px 8px;
    border-radius: 20px;
    background: rgba(255,255,255,0.025);
    border: 1px solid rgba(255,255,255,0.05);
  }
  .rc-ring {
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 6px;
  }
  .rc-ring-svg-wrap {
    position: relative;
    width: 110px;
    height: 110px;
    display: grid;
    place-items: center;
  }
  .rc-ring-svg {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
  }
  .rc-ring-value {
    position: relative;
    z-index: 1;
    font-size: 20px;
    font-weight: 900;
    line-height: 1;
    color: #fff;
    letter-spacing: -0.5px;
  }

  /* Parts */
  .rc-parts {
    position: relative;
    z-index: 1;
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  .rc-empty {
    text-align: center;
    padding: 48px 24px;
    color: #64748B;
    font-size: 13px;
    font-weight: 700;
    border: 2px dashed rgba(255,255,255,0.08);
    border-radius: 16px;
  }
  .rc-part {
    position: relative;
    padding: 12px 14px 12px 18px;
    border-radius: 14px;
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(255,255,255,0.06);
    display: flex;
    flex-direction: column;
    gap: 8px;
    overflow: hidden;
  }
  .rc-part::before {
    content: '';
    position: absolute;
    right: 0; top: 15%; bottom: 15%;
    width: 3px;
    border-radius: 2px 0 0 2px;
    background: var(--accent, #8B5CF6);
    box-shadow: 0 0 14px var(--accent, #8B5CF6);
  }
  .rc-part::after {
    content: '';
    position: absolute;
    top: 0; right: 0;
    width: 100px; height: 100%;
    background: linear-gradient(90deg, transparent, var(--accent, #8B5CF6));
    opacity: 0.04;
    pointer-events: none;
  }
  .rc-part-head {
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .rc-part-num {
    width: 24px; height: 24px;
    border-radius: 8px;
    background: var(--accent, #8B5CF6);
    color: #fff;
    font-size: 11px;
    font-weight: 900;
    display: grid; place-items: center;
    flex-shrink: 0;
    box-shadow: 0 4px 12px -2px var(--accent, #8B5CF6);
  }
  .rc-part-subject {
    font-weight: 900;
    font-size: 13px;
    color: #fff;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    max-width: 160px;
  }
  .rc-part-topic {
    font-size: 11px;
    color: #94A3B8;
    font-weight: 600;
    margin-right: auto;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    max-width: 130px;
  }
  .rc-part-stats {
    display: flex;
    gap: 5px;
    flex-wrap: wrap;
  }
  .rc-pill {
    display: inline-flex;
    align-items: center;
    gap: 4px;
    padding: 4px 9px;
    border-radius: 8px;
    font-size: 10.5px;
    font-weight: 700;
    color: #CBD5E1;
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(255,255,255,0.06);
  }
  .rc-pill b { color: #fff; font-weight: 900; }

  .rc-foot {
    position: relative;
    z-index: 1;
    margin-top: auto;
    padding: 14px;
    border-radius: 14px;
    text-align: center;
    font-size: 12px;
    font-weight: 800;
    background: linear-gradient(90deg, rgba(139,92,246,0.15), rgba(236,72,153,0.15));
    border: 1px solid rgba(139,92,246,0.2);
    color: #DDD6FE;
    letter-spacing: 0.3px;
  }

  /* ============ MODAL ============ */
  .image-modal {
    position: fixed;
    inset: 0;
    z-index: 9999;
    display: grid;
    place-items: center;
    padding: 16px;
  }
  .image-modal[hidden] { display: none; }
  .image-modal-backdrop {
    position: absolute;
    inset: 0;
    background: rgba(5, 8, 19, 0.85);
    backdrop-filter: blur(12px);
  }
  .image-modal-card {
    position: relative;
    background: linear-gradient(180deg, #0F172A, #050813);
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: 24px;
    padding: 24px;
    max-width: 440px;
    width: 100%;
    max-height: 92vh;
    overflow-y: auto;
    box-shadow: 0 40px 100px -20px rgba(0,0,0,0.9);
    display: flex;
    flex-direction: column;
    gap: 14px;
  }
  .image-modal-close {
    position: absolute;
    top: 14px; left: 14px;
    width: 36px; height: 36px;
    border-radius: 50%;
    border: 1px solid rgba(255,255,255,0.1);
    background: rgba(255,255,255,0.05);
    color: #E8EEF9;
    font-size: 20px;
    font-weight: 700;
    cursor: pointer;
    display: grid; place-items: center;
    line-height: 1;
  }
  .image-modal-close:hover { background: rgba(248,113,113,0.15); color: #F87171; }
  .image-modal-title {
    font-size: 17px;
    font-weight: 900;
    padding-left: 46px;
  }
  .image-modal-image-wrap {
    border-radius: 16px;
    overflow: hidden;
    background: #0B1020;
    border: 1px solid rgba(255,255,255,0.08);
    display: flex;
    justify-content: center;
  }
  .image-modal-image-wrap img {
    width: 100%;
    height: auto;
    display: block;
    -webkit-touch-callout: default;
    user-select: auto;
    -webkit-user-select: auto;
  }
  .image-modal-hint {
    padding: 12px 14px;
    border-radius: 12px;
    background: rgba(99,102,241,0.1);
    border: 1px dashed rgba(99,102,241,0.4);
    font-size: 12.5px;
    line-height: 1.9;
    color: #C7D2FE;
    font-weight: 600;
    text-align: center;
  }
  .image-modal-hint b { color: #fff; }
  .image-modal-actions {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap
