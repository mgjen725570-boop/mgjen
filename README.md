<!DOCTYPE html>
<html lang="my">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MGJEN-PHOTO STUDIO v8 — Batch Darkroom</title>
<style>
  :root {
    --bg: #0b0d11;
    --panel: #12151c;
    --card: #191d27;
    --card-2: #202532;
    --line: rgba(255, 255, 255, 0.08);
    --line-strong: rgba(255, 255, 255, 0.16);
    --accent: #3b82f6;
    --accent-soft: rgba(59, 130, 246, 0.16);
    --rose: #ec4899;
    --rose-soft: rgba(236, 72, 153, 0.16);
    --green: #10b981;
    --red: #ef4444;
    --amber: #f59e0b;
    --tg: #229ed9;
    --text: #eef2f7;
    --muted: #9aa4b2;
  }

  * {
    box-sizing: border-box;
    user-select: none;
  }

  html, body {
    margin: 0;
    height: 100%;
    overflow: hidden;
    background: var(--bg);
    color: var(--text);
    font: 13px/1.45 -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  }

  button, input, select {
    font: inherit;
    color: inherit;
  }

  button {
    border: none;
    background: none;
    cursor: pointer;
    transition: background 0.14s ease, border-color 0.14s ease, transform 0.1s ease;
  }

  button:active:not(:disabled) {
    transform: scale(0.98);
  }

  button:disabled {
    opacity: 0.38;
    cursor: not-allowed;
  }

  /* Top Header */
  .topbar {
    height: 52px;
    padding: 0 14px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: var(--panel);
    border-bottom: 1px solid var(--line);
    gap: 10px;
  }

  .brand {
    display: flex;
    align-items: center;
    gap: 9px;
    font-weight: 800;
    font-size: 14px;
    white-space: nowrap;
  }

  .brand .badge {
    font-size: 10px;
    font-weight: 700;
    color: #f9a8d4;
    background: var(--rose-soft);
    border: 1px solid rgba(236, 72, 153, 0.35);
    padding: 2px 7px;
    border-radius: 999px;
  }

  .top-meta {
    font-size: 11px;
    color: var(--muted);
    display: flex;
    gap: 10px;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .top-actions {
    display: flex;
    align-items: center;
    gap: 6px;
    flex-wrap: nowrap;
  }

  .btn {
    height: 33px;
    padding: 0 10px;
    border-radius: 8px;
    background: var(--card);
    border: 1px solid var(--line);
    font-size: 12px;
    font-weight: 600;
    display: inline-flex;
    align-items: center;
    gap: 5px;
    white-space: nowrap;
  }

  .btn:hover:not(:disabled) {
    background: var(--card-2);
    border-color: var(--line-strong);
  }

  .btn.primary {
    background: var(--accent);
    border-color: var(--accent);
    color: #fff;
  }

  .btn.sync {
    background: rgba(245, 158, 11, 0.16);
    border-color: rgba(245, 158, 11, 0.45);
    color: #fcd34d;
  }

  .btn.save {
    background: linear-gradient(135deg, #10b981, #059669);
    border-color: transparent;
    color: #fff;
  }

  .btn.danger {
    background: rgba(239, 68, 68, 0.14);
    border-color: rgba(239, 68, 68, 0.35);
    color: #fca5a5;
  }

  .btn.lang {
    background: var(--accent-soft);
    border-color: rgba(59, 130, 246, 0.4);
    color: #93c5fd;
  }

  /* 3-Column Desktop Shell */
  .app {
    height: calc(100% - 52px);
    display: grid;
    grid-template-columns: 295px 1fr 365px;
    min-height: 0;
  }

  /* Left Sidebar: Presets */
  .sidebar-left {
    background: var(--panel);
    border-right: 1px solid var(--line);
    display: flex;
    flex-direction: column;
    min-height: 0;
  }

  .sec-head {
    padding: 11px 13px;
    border-bottom: 1px solid var(--line);
    display: flex;
    align-items: center;
    justify-content: space-between;
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 0.4px;
    color: var(--muted);
  }

  .scroll-area {
    flex: 1;
    overflow-y: auto;
    padding: 10px 12px 16px;
  }

  .group-title {
    font-size: 10.5px;
    font-weight: 800;
    letter-spacing: 0.5px;
    color: #cbd5e1;
    margin: 12px 0 7px;
  }

  .group-title:first-child { margin-top: 2px; }

  .preset-grid {
    display: grid;
    grid-template-columns: 1fr;
    gap: 6px;
  }

  .preset-card {
    background: var(--card);
    border: 1px solid var(--line);
    border-radius: 8px;
    padding: 8px 10px;
    text-align: left;
    font-size: 11.5px;
    font-weight: 600;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 6px;
  }

  .preset-card:hover { border-color: var(--line-strong); background: var(--card-2); }
  .preset-card.active { background: var(--rose-soft); border-color: var(--rose); color: #fff; }

  .preset-del {
    font-size: 13px;
    line-height: 1;
    color: var(--muted);
    padding: 1px 5px;
    border-radius: 4px;
  }
  .preset-del:hover { background: var(--red); color: #fff; }

  .info-box {
    margin-top: 14px;
    background: var(--card);
    border: 1px solid var(--line);
    border-radius: 10px;
    padding: 10px 12px;
    font-size: 11px;
    color: var(--muted);
    display: grid;
    gap: 5px;
  }
  .info-row { display: flex; justify-content: space-between; }
  .info-row b { color: var(--text); font-weight: 600; }

  /* Center Column: Stage + Filmstrip */
  .center-col {
    display: flex;
    flex-direction: column;
    min-width: 0;
    min-height: 0;
    background: radial-gradient(circle at center, #1b202c 0%, #090b0f 85%);
  }

  .stage {
    position: relative;
    flex: 1;
    min-height: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 20px;
    overflow: hidden;
  }

  .stage.panning { cursor: grab; }
  .stage.panning.grabbing { cursor: grabbing; }

  .empty-drop {
    width: 420px;
    max-width: 90%;
    padding: 40px 28px;
    border: 1.5px dashed rgba(255, 255, 255, 0.18);
    border-radius: 18px;
    text-align: center;
    background: rgba(18, 21, 28, 0.72);
    cursor: pointer;
  }
  .empty-drop.dragover { border-color: var(--accent); background: var(--accent-soft); }
  .empty-drop .ico { font-size: 36px; margin-bottom: 10px; }
  .empty-drop h3 { margin: 0 0 6px; font-size: 16px; }
  .empty-drop p { margin: 0; color: var(--muted); font-size: 12px; }

  .canvas-wrap {
    position: relative;
    display: none;
    max-width: 100%;
    max-height: 100%;
    box-shadow: 0 22px 60px rgba(0, 0, 0, 0.75);
    border-radius: 4px;
    overflow: hidden;
    transform-origin: center center;
    transition: transform 0.08s ease-out;
  }

  #canvas {
    display: block;
    max-width: 100%;
    max-height: calc(100vh - 235px);
    object-fit: contain;
  }

  /* Freehand Mouse Crop */
  .crop-overlay {
    display: none;
    position: absolute;
    inset: 0;
    background: rgba(0, 0, 0, 0.45);
    z-index: 6;
  }
  .crop-overlay.active { display: block; }

  .crop-box {
    position: absolute;
    border: 2px solid #fff;
    box-shadow: 0 0 0 9999px rgba(0, 0, 0, 0.55);
    cursor: move;
  }

  .crop-box::before {
    content: "";
    position: absolute;
    inset: 0;
    pointer-events: none;
    background-image:
      linear-gradient(to right, rgba(255,255,255,0.28) 1px, transparent 1px),
      linear-gradient(to bottom, rgba(255,255,255,0.28) 1px, transparent 1px);
    background-size: 33.33% 100%, 100% 33.33%;
  }

  .handle {
    position: absolute;
    width: 12px;
    height: 12px;
    background: var(--accent);
    border: 2px solid #fff;
    border-radius: 2px;
  }
  .handle.nw { top: -6px; left: -6px; cursor: nwse-resize; }
  .handle.ne { top: -6px; right: -6px; cursor: nesw-resize; }
  .handle.sw { bottom: -6px; left: -6px; cursor: nesw-resize; }
  .handle.se { bottom: -6px; right: -6px; cursor: nwse-resize; }
  .handle.n  { top: -6px; left: 50%; transform: translateX(-50%); cursor: ns-resize; }
  .handle.s  { bottom: -6px; left: 50%; transform: translateX(-50%); cursor: ns-resize; }
  .handle.w  { left: -6px; top: 50%; transform: translateY(-50%); cursor: ew-resize; }
  .handle.e  { right: -6px; top: 50%; transform: translateY(-50%); cursor: ew-resize; }

  .stage-float {
    position: absolute;
    bottom: 12px;
    left: 50%;
    transform: translateX(-50%);
    display: none;
    align-items: center;
    gap: 5px;
    background: rgba(18, 21, 28, 0.92);
    border: 1px solid var(--line-strong);
    backdrop-filter: blur(8px);
    padding: 5px 8px;
    border-radius: 999px;
    z-index: 10;
  }

  .pill {
    padding: 5px 10px;
    border-radius: 999px;
    font-size: 11px;
    font-weight: 700;
    background: var(--card);
    white-space: nowrap;
  }
  .pill.active { background: var(--accent); color: #fff; }
  .zoom-readout {
    font-size: 11px;
    font-weight: 700;
    padding: 0 6px;
    color: #93c5fd;
    font-variant-numeric: tabular-nums;
  }

  /* Filmstrip */
  .filmstrip {
    height: 106px;
    background: var(--panel);
    border-top: 1px solid var(--line);
    display: flex;
    flex-direction: column;
  }
  .film-head {
    padding: 5px 12px;
    font-size: 11px;
    color: var(--muted);
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 1px solid var(--line);
  }
  .film-list {
    flex: 1;
    display: flex;
    gap: 8px;
    padding: 8px 12px;
    overflow-x: auto;
    align-items: center;
  }
  .thumb {
    position: relative;
    flex: 0 0 88px;
    height: 62px;
    border-radius: 7px;
    overflow: hidden;
    border: 2px solid transparent;
    background: var(--card);
    cursor: pointer;
  }
  .thumb.active { border-color: var(--accent); box-shadow: 0 0 0 2px var(--accent-soft); }
  .thumb img { width: 100%; height: 100%; object-fit: cover; display: block; }
  .thumb-badge {
    position: absolute; left: 4px; bottom: 3px;
    font-size: 9px; font-weight: 700;
    background: rgba(0,0,0,0.72); color: #fff;
    padding: 1px 5px; border-radius: 4px;
    max-width: 80px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap;
  }
  .thumb-rm {
    position: absolute; top: 3px; right: 3px;
    width: 16px; height: 16px; border-radius: 50%;
    background: rgba(0,0,0,0.72); color: #fff;
    font-size: 10px; line-height: 16px; text-align: center; opacity: 0;
  }
  .thumb:hover .thumb-rm { opacity: 1; }
  .thumb-rm:hover { background: var(--red); }

  /* Right Inspector */
  .inspector {
    background: var(--panel);
    border-left: 1px solid var(--line);
    display: flex;
    flex-direction: column;
    min-height: 0;
  }

  .tab-bar {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    border-bottom: 1px solid var(--line);
    background: #0e1117;
  }

  .tab-btn {
    padding: 11px 2px;
    font-size: 10px;
    font-weight: 700;
    color: var(--muted);
    position: relative;
  }
  .tab-btn.active { color: #fff; }
  .tab-btn.active::after {
    content: "";
    position: absolute;
    left: 10%; right: 10%; bottom: 0;
    height: 2px;
    background: var(--accent);
  }

  .tab-pane {
    display: none;
    flex: 1;
    overflow-y: auto;
    padding: 12px;
    gap: 10px;
    flex-direction: column;
  }
  .tab-pane.active { display: flex; }

  .slider-card {
    background: var(--card);
    border: 1px solid var(--line);
    border-radius: 10px;
    padding: 9px 12px;
  }

  .slider-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 6px;
    font-size: 11.5px;
    font-weight: 600;
    gap: 8px;
  }

  .swatch {
    width: 11px; height: 11px; border-radius: 50%;
    display: inline-block; margin-right: 6px;
    border: 1px solid rgba(255,255,255,0.35); vertical-align: -1px;
  }

  .slider-val {
    color: #93c5fd; font-variant-numeric: tabular-nums;
    cursor: pointer; padding: 1px 6px; border-radius: 5px;
    background: var(--accent-soft); font-size: 11px; white-space: nowrap;
  }

  input[type="range"] { width: 100%; accent-color: var(--accent); cursor: pointer; }

  .note-box {
    background: rgba(245, 158, 11, 0.1);
    border: 1px solid rgba(245, 158, 11, 0.3);
    color: #fcd34d;
    border-radius: 10px;
    padding: 10px 12px;
    font-size: 11px;
    line-height: 1.5;
  }

  .ratio-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 6px; }
  .ratio-btn { background: var(--card); border: 1px solid var(--line); border-radius: 8px; padding: 8px 6px; font-size: 11px; font-weight: 600; }
  .ratio-btn.active { background: var(--accent); border-color: var(--accent); color: #fff; }
  .transform-row, .crop-actions { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 8px; }

  /* Modal */
  .modal {
    display: none; position: fixed; inset: 0;
    background: rgba(0,0,0,0.72); backdrop-filter: blur(5px);
    z-index: 50; align-items: center; justify-content: center; padding: 20px;
  }
  .modal.open { display: flex; }
  .dialog { width: 100%; max-width: 400px; background: var(--panel); border: 1px solid var(--line-strong); border-radius: 16px; padding: 20px; }
  .dialog h3 { margin: 0 0 12px; font-size: 15px; display: flex; justify-content: space-between; align-items: center; }
  .dialog input[type="text"] { width: 100%; padding: 10px 12px; border-radius: 9px; border: 1px solid var(--line-strong); background: var(--bg); user-select: text; }
  .dialog-actions { display: flex; justify-content: flex-end; gap: 8px; margin-top: 14px; }
  .setting-row { display: flex; justify-content: space-between; align-items: center; padding: 10px 0; border-bottom: 1px solid var(--line); font-size: 12px; }
  .setting-row select { background: var(--card); border: 1px solid var(--line); border-radius: 7px; padding: 5px 8px; }
  .about-card { margin-top: 12px; padding: 12px; border-radius: 10px; background: var(--card); border: 1px solid var(--line); font-size: 12px; color: var(--muted); line-height: 1.6; }
  .tg-link { display: flex; align-items: center; justify-content: center; gap: 8px; margin-top: 12px; padding: 10px; border-radius: 10px; background: var(--tg); color: #fff; font-weight: 700; text-decoration: none; font-size: 12px; }

  .toast {
    position: fixed; top: 64px; left: 50%; transform: translateX(-50%);
    background: var(--green); color: #fff; padding: 8px 16px; border-radius: 999px;
    font-size: 12px; font-weight: 700; opacity: 0; pointer-events: none; transition: opacity 0.2s; z-index: 80;
  }
  .toast.show { opacity: 1; }
  #fileInput { display: none; }
</style>
</head>
<body>

<header class="topbar">
  <div class="brand">
    <span>📷 MGJEN-PHOTO STUDIO</span>
    <span class="badge">v8</span>
  </div>
  <div class="top-meta" id="imgMeta">
    <span data-i18n="noPhoto">ပုံမရွေးရသေးပါ</span>
  </div>
  <div class="top-actions">
    <button class="btn lang" id="langBtn">🌐 EN</button>
    <button class="btn primary" id="openBtn" data-i18n="addPhotos">📂 ပုံများထည့်</button>
    <button class="btn sync" id="syncAllBtn" disabled data-i18n="syncAll">⚡ Sync All</button>
    <button class="btn danger" id="resetBtn" disabled data-i18n="resetOne">↺ Reset</button>
    <button class="btn danger" id="resetAllBtn" disabled data-i18n="resetAll">⟲ All Reset</button>
    <button class="btn" id="saveBtn" disabled data-i18n="saveOne">💾 Save</button>
    <button class="btn save" id="saveAllBtn" disabled data-i18n="saveAll">📦 Save All</button>
    <button class="btn" id="settingsBtn">⚙️</button>
  </div>
</header>

<input id="fileInput" type="file" accept="image/*" multiple>

<div class="app">
  <!-- Left Sidebar: Presets -->
  <aside class="sidebar-left">
    <div class="sec-head">
      <span data-i18n="presetsLib">Presets (ထပ်နှိပ်ရင်ဖြုတ်နိုင်)</span>
      <button class="btn" style="height:24px;padding:0 8px;font-size:11px;" id="savePresetBtn" disabled>+ Save</button>
    </div>
    <div class="scroll-area" id="presetScroll"></div>
  </aside>

  <!-- Center: Canvas + Filmstrip -->
  <div class="center-col">
    <main class="stage" id="stage">
      <div class="empty-drop" id="emptyDrop">
        <div class="ico">⚽</div>
        <h3 data-i18n="dropTitle">ဘောလုံးပွဲ / မင်္ဂလာဆောင် ပုံများ ဆွဲချပါ</h3>
        <p data-i18n="dropSub">Wheel နဲ့ Zoom ချဲ့ကြည့်နိုင်ပြီး Preset / Makeup / Color ချနိုင်ပါသည်။</p>
      </div>

      <div class="canvas-wrap" id="canvasWrap">
        <canvas id="canvas"></canvas>
        <div class="crop-overlay" id="cropOverlay">
          <div class="crop-box" id="cropBox">
            <div class="handle nw" data-handle="nw"></div>
            <div class="handle ne" data-handle="ne"></div>
            <div class="handle sw" data-handle="sw"></div>
            <div class="handle se" data-handle="se"></div>
            <div class="handle n"  data-handle="n"></div>
            <div class="handle s"  data-handle="s"></div>
            <div class="handle w"  data-handle="w"></div>
            <div class="handle e"  data-handle="e"></div>
          </div>
        </div>
      </div>

      <div class="stage-float" id="stageFloat">
        <button class="pill" id="zoomOutBtn">−</button>
        <span class="zoom-readout" id="zoomVal">100%</span>
        <button class="pill" id="zoomInBtn">+</button>
        <button class="pill" id="zoomResetBtn">Fit</button>
        <button class="pill" id="panToggleBtn">✋ Pan</button>
        <button class="pill" id="compareHold" data-i18n="compareHold">👁 မူရင်းကြည့်</button>
        <button class="pill" id="toggleCropFloat" data-i18n="freeCrop">✂️ Crop</button>
      </div>
    </main>

    <section class="filmstrip">
      <div class="film-head">
        <span id="batchCount">Batch: 0</span>
        <span data-i18n="filmHint">ပုံတစ်ပုံချင်းနှိပ်ပြီး စစ်ဆေး/ပြန်ချိန်နိုင်ပါသည်</span>
      </div>
      <div class="film-list" id="filmList"></div>
    </section>
  </div>

  <!-- Right Inspector -->
  <aside class="inspector">
    <nav class="tab-bar">
      <button class="tab-btn active" data-pane="light" data-i18n="tabLight">Light</button>
      <button class="tab-btn" data-pane="color" data-i18n="tabColor">Color</button>
      <button class="tab-btn" data-pane="skin" data-i18n="tabSkin">Skin</button>
      <button class="tab-btn" data-pane="makeup" data-i18n="tabMakeup">Makeup</button>
      <button class="tab-btn" data-pane="effects" data-i18n="tabEffects">Effects</button>
      <button class="tab-btn" data-pane="colors" data-i18n="tabColors">Colors</button>
      <button class="tab-btn" data-pane="crop" data-i18n="tabCrop">Crop</button>
    </nav>

    <div class="tab-pane active" id="pane-light"></div>
    <div class="tab-pane" id="pane-color"></div>
    <div class="tab-pane" id="pane-skin"></div>
    <div class="tab-pane" id="pane-makeup">
      <div class="note-box" data-i18n="lipNote">
        နှုတ်ခမ်းနီ (Lipstick) ကို AI mask မပါဘဲ တိုက်ရိုက်ဆိုးရင် နှုတ်ခမ်းပြင်ပကိုပါ ရောင်စွက်နိုင်တာကြောင့် ထည့်မထားပါ။ Blush / Rosy Tint ဖြင့်သာ နူးညံ့အောင် ချိန်ပါ။
      </div>
    </div>
    <div class="tab-pane" id="pane-effects"></div>
    <div class="tab-pane" id="pane-colors"></div>

    <div class="tab-pane" id="pane-crop">
      <div class="slider-card">
        <div class="slider-top">
          <span data-i18n="ratioLock">Aspect Ratio Lock</span>
          <span style="color:var(--muted);font-size:11px;">Mouse Drag</span>
        </div>
        <div class="ratio-grid" id="ratioGrid">
          <button class="ratio-btn active" data-ratio="free">Free</button>
          <button class="ratio-btn" data-ratio="1:1">1:1</button>
          <button class="ratio-btn" data-ratio="4:5">4:5</button>
          <button class="ratio-btn" data-ratio="3:4">3:4</button>
          <button class="ratio-btn" data-ratio="16:9">16:9</button>
          <button class="ratio-btn" data-ratio="9:16">9:16</button>
        </div>
        <div class="crop-actions">
          <button class="btn primary" id="applyCropBtn" disabled data-i18n="applyCrop">✓ Apply Crop</button>
          <button class="btn" id="clearCropBtn" disabled data-i18n="resetCrop">✕ Reset Crop</button>
        </div>
      </div>

      <div class="slider-card">
        <div class="slider-top"><span data-i18n="transform">Transform</span></div>
        <div class="transform-row">
          <button class="btn" id="rotateBtn" disabled>⟳ Rotate 90°</button>
          <button class="btn" id="flipBtn" disabled>⇋ Flip X</button>
        </div>
      </div>
    </div>
  </aside>
</div>

<!-- Save Preset Modal -->
<div class="modal" id="presetModal">
  <div class="dialog">
    <h3 data-i18n="savePresetTitle">💾 Preset အသစ်သိမ်းရန်</h3>
    <input type="text" id="presetNameInput" maxlength="24" placeholder="My Match Preset">
    <div class="dialog-actions">
      <button class="btn" id="cancelPresetBtn" data-i18n="cancel">Cancel</button>
      <button class="btn save" id="confirmPresetBtn" data-i18n="saveBtn">Save</button>
    </div>
  </div>
</div>

<!-- Settings & About Modal -->
<div class="modal" id="settingsModal">
  <div class="dialog">
    <h3>⚙️ <span data-i18n="settingsTitle">Settings & About</span> <button class="btn" style="height:28px;padding:0 9px;" id="closeSettingsBtn">✕</button></h3>
    <div class="setting-row">
      <label for="exportFormat" data-i18n="saveFormat">Save Format</label>
      <select id="exportFormat">
        <option value="image/jpeg">JPG</option>
        <option value="image/png">PNG</option>
      </select>
    </div>
    <div class="setting-row">
      <label for="exportQuality" data-i18n="jpgQuality">JPG Quality</label>
      <div style="display:flex;align-items:center;gap:8px;width:55%;">
        <input type="range" id="exportQuality" min="60" max="100" value="94">
        <b id="exportQualityVal" style="min-width:34px;text-align:right;">94%</b>
      </div>
    </div>
    <div class="setting-row">
      <label for="exportMax" data-i18n="maxSize">Max Export Size</label>
      <select id="exportMax">
        <option value="2400">2400 px</option>
        <option value="3600" selected>3600 px</option>
        <option value="0">Original</option>
      </select>
    </div>
    <div class="about-card">
      <strong style="color:#fff;">MGJEN-PHOTO STUDIO v8</strong><br>
      <span data-i18n="creatorLabel">ဖန်တီးသူ</span> - <b style="color:#f9a8d4;">MgJen</b><br>
      <span data-i18n="aboutDesc">Zoom/Pan, Makeup Effects, Football Action Presets, Wedding Presets, Color Channels နှင့် Batch Sync ပါဝင်ပါသည်။</span>
    </div>
    <a class="tg-link" href="https://t.me/MgJen" target="_blank" rel="noopener noreferrer">
      ✈️ <span data-i18n="tgFeedback">Telegram (Tg) သို့ အကြံပြုစာပို့ရန်</span>
    </a>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
(() => {
  const $ = id => document.getElementById(id);
  const canvas = $('canvas');
  const canvasWrap = $('canvasWrap');
  const stage = $('stage');

  let lang = 'my';
  const i18n = {
    my: {
      noPhoto: 'ပုံမရွေးရသေးပါ',
      addPhotos: '📂 ပုံများထည့်',
      syncAll: '⚡ Sync All',
      resetOne: '↺ Reset',
      resetAll: '⟲ All Reset',
      saveOne: '💾 Save',
      saveAll: '📦 Save All',
      presetsLib: 'Presets (ထပ်နှိပ်ရင်ဖြုတ်နိုင်)',
      dropTitle: 'ဘောလုံးပွဲ / မင်္ဂလာဆောင် ပုံများ ဆွဲချပါ',
      dropSub: 'Wheel နဲ့ Zoom ချဲ့ကြည့်နိုင်ပြီး Preset / Makeup / Color ချနိုင်ပါသည်။',
      compareHold: '👁 မူရင်းကြည့်',
      freeCrop: '✂️ Crop',
      filmHint: 'ပုံတစ်ပုံချင်းနှိပ်ပြီး စစ်ဆေး/ပြန်ချိန်နိုင်ပါသည်',
      tabLight: 'Light',
      tabColor: 'Color',
      tabSkin: 'Skin',
      tabMakeup: 'Makeup',
      tabEffects: 'Effects',
      tabColors: 'Colors',
      tabCrop: 'Crop',
      lipNote: 'နှုတ်ခမ်းနီ (Lipstick) ကို AI mask မပါဘဲ တိုက်ရိုက်ဆိုးရင် နှုတ်ခမ်းပြင်ပကိုပါ ရောင်စွက်နိုင်တာကြောင့် ထည့်မထားပါ။ Blush / Rosy Tint ဖြင့်သာ နူးညံ့အောင် ချိန်ပါ။',
      ratioLock: 'Aspect Ratio Lock',
      applyCrop: '✓ Apply Crop',
      resetCrop: '✕ Reset Crop',
      transform: 'Transform',
      savePresetTitle: '💾 Preset အသစ်သိမ်းရန်',
      cancel: 'Cancel',
      saveBtn: 'Save',
      settingsTitle: 'Settings & About',
      saveFormat: 'Save Format',
      jpgQuality: 'JPG Quality',
      maxSize: 'Max Export Size',
      creatorLabel: 'ဖန်တီးသူ',
      aboutDesc: 'Zoom/Pan, Makeup Effects, Football Action Presets, Wedding Presets, Color Channels နှင့် Batch Sync ပါဝင်ပါသည်။',
      tgFeedback: 'Telegram (Tg) သို့ အကြံပြုစာပို့ရန်',
      resLabel: 'Resolution',
      presetLabel: 'Preset',
      rotLabel: 'Rotation',
      dblReset: 'Double-click',
      customStr: 'Custom',
      toastPresetOff: 'Preset ဖြုတ်ပြီး မူရင်းပြန်ထားပါပြီ',
      toastAdded: n => `${n} ပုံ ထည့်ပြီးပါပြီ`,
      toastSynced: n => `ပုံ ${n} ပုံလုံးကို Preset / Color ချပြီးပါပြီ`,
      toastResetOne: 'ဒီပုံကို မူရင်းအတိုင်း ပြန်ထားပြီးပါပြီ',
      toastResetAll: 'ပုံအားလုံးကို မူရင်းအတိုင်း ပြန်ထားပြီးပါပြီ',
      toastPresetDel: 'Preset ဖျက်ပြီးပါပြီ',
      toastPresetSaved: 'Preset သိမ်းပြီးပါပြီ',
      toastCropDone: 'Crop ဖြတ်ပြီးပါပြီ',
      toastCropReset: 'Crop ပြန်ဖွင့်ပြီးပါပြီ',
      toastSavedOne: 'ပုံကို Save ပြီးပါပြီ',
      toastSavingAll: n => `${n} ပုံလုံးကို Save ချနေပါပြီ`
    },
    en: {
      noPhoto: 'No photo selected',
      addPhotos: '📂 Add Photos',
      syncAll: '⚡ Sync All',
      resetOne: '↺ Reset',
      resetAll: '⟲ All Reset',
      saveOne: '💾 Save',
      saveAll: '📦 Save All',
      presetsLib: 'Presets (Click again to remove)',
      dropTitle: 'Drop Football / Wedding photos here',
      dropSub: 'Use Mouse Wheel to zoom, drag to pan, and apply presets.',
      compareHold: '👁 Original',
      freeCrop: '✂️ Crop',
      filmHint: 'Click any thumbnail to inspect or fine-tune individually',
      tabLight: 'Light',
      tabColor: 'Color',
      tabSkin: 'Skin',
      tabMakeup: 'Makeup',
      tabEffects: 'Effects',
      tabColors: 'Colors',
      tabCrop: 'Crop',
      lipNote: 'Lipstick is omitted because without AI lip-masking it can bleed outside lips. Use Blush / Rosy Tint for soft tones.',
      ratioLock: 'Aspect Ratio Lock',
      applyCrop: '✓ Apply Crop',
      resetCrop: '✕ Reset Crop',
      transform: 'Transform',
      savePresetTitle: '💾 Save New Preset',
      cancel: 'Cancel',
      saveBtn: 'Save',
      settingsTitle: 'Settings & About',
      saveFormat: 'Save Format',
      jpgQuality: 'JPG Quality',
      maxSize: 'Max Export Size',
      creatorLabel: 'Creator',
      aboutDesc: 'Includes Zoom/Pan, Makeup Effects, Football Action Presets, Wedding Presets, Color Channels, and Batch Sync.',
      tgFeedback: 'Send Feedback on Telegram (Tg)',
      resLabel: 'Resolution',
      presetLabel: 'Preset',
      rotLabel: 'Rotation',
      dblReset: 'Double-click',
      customStr: 'Custom',
      toastPresetOff: 'Preset removed',
      toastAdded: n => `${n} photo(s) added`,
      toastSynced: n => `Synced settings to all ${n} photos`,
      toastResetOne: 'Current photo reset to original',
      toastResetAll: 'All photos reset to original',
      toastPresetDel: 'Preset deleted',
      toastPresetSaved: 'Preset saved',
      toastCropDone: 'Crop applied',
      toastCropReset: 'Crop reset',
      toastSavedOne: 'Photo saved',
      toastSavingAll: n => `Saving ${n} photos...`
    }
  };

  const defaults = {
    exposure: 0, brightness: 0, contrast: 0, highlights: 0, shadows: 0, whites: 0, blacks: 0,
    saturation: 0, vibrance: 0, temperature: 0, tint: 0, hue: 0,
    skinSmooth: 0, skinWarmth: 0, skinPeach: 0, skinRedness: 0, skinLuminance: 0, lipCheekTint: 0,
    mkFoundation: 0, mkPowder: 0, mkBlush: 0, mkContour: 0, mkHighlight: 0, mkEyePop: 0, mkBrow: 0,
    clarity: 0, dehaze: 0, sharpness: 0, glow: 0, grain: 0, vignette: 0, fade: 0, grayscale: 0, sepia: 0, blur: 0,
    colPink: 0, colRed: 0, colWhite: 0, colBlue: 0, colYellow: 0, colGreen: 0, colBrown: 0, colBlack: 0,
    colCoral: 0, colLavender: 0, colTeal: 0, colGold: 0
  };

  const tools = [
    // Light
    { key: 'exposure',      label: { my: 'Exposure (အလင်းထိတွေ့မှု)', en: 'Exposure' },               min: -100, max: 100, pane: 'light' },
    { key: 'brightness',    label: { my: 'Brightness (အလင်းအမှောင်)', en: 'Brightness' },           min: -100, max: 100, pane: 'light' },
    { key: 'contrast',      label: { my: 'Contrast (အပြတ်အသား)', en: 'Contrast' },               min: -100, max: 100, pane: 'light' },
    { key: 'highlights',    label: { my: 'Highlights (အလင်းဆုံးနေရာ)', en: 'Highlights' },           min: -100, max: 100, pane: 'light' },
    { key: 'shadows',       label: { my: 'Shadows (အရိပ်နေရာ)', en: 'Shadows' },                 min: -100, max: 100, pane: 'light' },
    { key: 'whites',        label: { my: 'Whites (အဖြူပိုင်း)', en: 'Whites' },                   min: -100, max: 100, pane: 'light' },
    { key: 'blacks',        label: { my: 'Blacks (အနက်ပိုင်း)', en: 'Blacks' },                   min: -100, max: 100, pane: 'light' },
    // Color
    { key: 'saturation',    label: { my: 'Saturation (ကာလာပြည့်ဝမှု)', en: 'Saturation' },           min: -100, max: 100, pane: 'color' },
    { key: 'vibrance',      label: { my: 'Vibrance (ကာလာစိုပြေမှု)', en: 'Vibrance' },               min: -100, max: 100, pane: 'color' },
    { key: 'temperature',   label: { my: 'Temperature (အပူ/အအေး)', en: 'Warmth / Temp' },         min: -100, max: 100, pane: 'color' },
    { key: 'tint',          label: { my: 'Tint (ခရမ်း/စိမ်း ချိန်ညှိ)', en: 'Tint' },                 min: -100, max: 100, pane: 'color' },
    { key: 'hue',           label: { my: 'Hue Shift (ကာလာလှည့်)', en: 'Hue Shift' },               min: -180, max: 180, pane: 'color' },
    // Skin
    { key: 'skinSmooth',    label: { my: 'Skin Smooth (အသားညှိ)', en: 'Skin Smooth' },              min: 0,    max: 100, pane: 'skin' },
    { key: 'skinLuminance', label: { my: 'Skin Glow (အသားကြည်)', en: 'Skin Luminance' },           min: -100, max: 100, pane: 'skin' },
    { key: 'skinWarmth',    label: { my: 'Skin Warmth (အသားနွေး)', en: 'Skin Warmth' },            min: -100, max: 100, pane: 'skin' },
    { key: 'skinPeach',     label: { my: 'Peach Tone (မက်မွန်)', en: 'Peach Tone' },              min: 0,    max: 100, pane: 'skin' },
    { key: 'skinRedness',   label: { my: 'Redness Fix (နီရဲမှုထိန်း)', en: 'Redness Control' },     min: -100, max: 100, pane: 'skin' },
    { key: 'lipCheekTint',  label: { my: 'Rosy Tint (ပါးနုရောင်)', en: 'Rosy Tint' },               min: 0,    max: 100, pane: 'skin' },
    // Makeup
    { key: 'mkFoundation',  label: { my: 'Foundation (ဖောင်ဒေးရှင်း)', en: 'Foundation' },         min: 0,    max: 100, pane: 'makeup' },
    { key: 'mkPowder',      label: { my: 'Powder Matte (ပေါင်ဒါမှိုင်း)', en: 'Powder Matte' },     min: 0,    max: 100, pane: 'makeup' },
    { key: 'mkBlush',       label: { my: 'Blush (ပါးနီဆိုး)', en: 'Blush' },                       min: -100, max: 100, pane: 'makeup' },
    { key: 'mkContour',     label: { my: 'Contour (မျက်နှာသွယ်/အရိပ်)', en: 'Contour' },          min: 0,    max: 100, pane: 'makeup' },
    { key: 'mkHighlight',   label: { my: 'Highlighter (မျက်နှာတောက်)', en: 'Highlighter' },       min: 0,    max: 100, pane: 'makeup' },
    { key: 'mkEyePop',      label: { my: 'Eye Pop (မျက်လုံးကြည်)', en: 'Eye Pop' },                 min: 0,    max: 100, pane: 'makeup' },
    { key: 'mkBrow',        label: { my: 'Brow Define (မျက်ခုံးထင်)', en: 'Brow Define' },          min: 0,    max: 100, pane: 'makeup' },
    // Effects
    { key: 'clarity',       label: { my: 'Clarity (ကြည်လင်ပြတ်သား)', en: 'Clarity' },               min: -100, max: 100, pane: 'effects' },
    { key: 'dehaze',        label: { my: 'Dehaze (မှုန်ဝါးမှုဖြုတ်)', en: 'Dehaze' },                 min: -100, max: 100, pane: 'effects' },
    { key: 'sharpness',     label: { my: 'Sharpen (ထက်မြက်မှု)', en: 'Sharpen' },                 min: 0,    max: 100, pane: 'effects' },
    { key: 'glow',          label: { my: 'Soft Glow (အလင်းဖြာမှု)', en: 'Soft Glow' },               min: 0,    max: 100, pane: 'effects' },
    { key: 'vignette',      label: { my: 'Vignette (ထောင့်မှောင်)', en: 'Vignette' },               min: 0,    max: 100, pane: 'effects' },
    { key: 'grain',         label: { my: 'Film Grain (ဖလင်အစက်)', en: 'Film Grain' },             min: 0,    max: 100, pane: 'effects' },
    { key: 'fade',          label: { my: 'Matte Fade (မှိုင်းဆွဲ)', en: 'Matte Fade' },             min: 0,    max: 100, pane: 'effects' },
    { key: 'grayscale',     label: { my: 'Black & White (ဖြူမည်း)', en: 'Black & White' },       min: 0,    max: 100, pane: 'effects' },
    { key: 'sepia',         label: { my: 'Sepia (ရှေးဟောင်းညို)', en: 'Sepia' },                   min: 0,    max: 100, pane: 'effects' },
    { key: 'blur',          label: { my: 'Gaussian Blur (ဝါးဆွဲ)', en: 'Gaussian Blur' },           min: 0,    max: 12,  pane: 'effects' },
    // Colors
    { key: 'colPink',       color: '#f472b6', label: { my: 'ပန်းရောင် (Pink)', en: 'Pink' },              min: -100, max: 100, pane: 'colors' },
    { key: 'colRed',        color: '#ef4444', label: { my: 'အနီ (Red)', en: 'Red' },                    min: -100, max: 100, pane: 'colors' },
    { key: 'colWhite',      color: '#f8fafc', label: { my: 'အဖြူ (White)', en: 'White' },                min: -100, max: 100, pane: 'colors' },
    { key: 'colBlue',       color: '#3b82f6', label: { my: 'အပြာ (Blue)', en: 'Blue' },                  min: -100, max: 100, pane: 'colors' },
    { key: 'colYellow',     color: '#facc15', label: { my: 'အဝါ (Yellow)', en: 'Yellow' },              min: -100, max: 100, pane: 'colors' },
    { key: 'colGreen',      color: '#22c55e', label: { my: 'အစိမ်း (Green)', en: 'Green' },              min: -100, max: 100, pane: 'colors' },
    { key: 'colBrown',      color: '#92400e', label: { my: 'အညို (Brown)', en: 'Brown' },                min: -100, max: 100, pane: 'colors' },
    { key: 'colBlack',      color: '#111827', label: { my: 'အမဲ (Black)', en: 'Black' },                min: -100, max: 100, pane: 'colors' },
    { key: 'colCoral',      color: '#fb7185', label: { my: 'သန္တာရောင် (Coral)', en: 'Coral' },          min: -100, max: 100, pane: 'colors' },
    { key: 'colLavender',   color: '#c084fc', label: { my: 'ခရမ်းနု (Lavender)', en: 'Lavender' },      min: -100, max: 100, pane: 'colors' },
    { key: 'colTeal',       color: '#2dd4bf', label: { my: 'စိမ်းပြာ (Teal)', en: 'Teal' },              min: -100, max: 100, pane: 'colors' },
    { key: 'colGold',       color: '#eab308', label: { my: 'ရွှေရောင် (Gold)', en: 'Gold' },              min: -100, max: 100, pane: 'colors' }
  ];

  const presetGroups = {
    '⚽ Football Action (ဘောလုံးအမြန်အလှ)': {
      'Stadium Crisp (ကွင်းလုံးပြတ်)':      { ...defaults, contrast: 24, clarity: 32, dehaze: 22, sharpness: 45, vibrance: 26, colGreen: 16 },
      'Floodlight Punch (မီးမောင်းထိုး)':   { ...defaults, exposure: 6, contrast: 28, highlights: -14, shadows: 16, clarity: 28, sharpness: 38, vibrance: 20 },
      'Pitch Turf Pop (မြက်ခင်းစိမ်းကြွ)':  { ...defaults, contrast: 20, vibrance: 34, colGreen: 38, sharpness: 32, dehaze: 14 },
      'Action Freeze (လှုပ်ရှားမှုပြတ်)':     { ...defaults, contrast: 26, clarity: 36, sharpness: 55, blacks: 12, vibrance: 18 },
      'Jersey Vivid (ဂျာစီကြွ)':           { ...defaults, saturation: 26, vibrance: 38, contrast: 18, sharpness: 30, colBlue: 12, colRed: 12 },
      'Night Match HDR (ညပွဲကြည်)':       { ...defaults, exposure: 8, contrast: 22, shadows: 30, highlights: -18, dehaze: 24, sharpness: 35 },
      'Rainy Derby (မိုးရေထဲပွဲ)':         { ...defaults, contrast: 22, dehaze: 26, temperature: -16, colTeal: 16, sharpness: 34, vignette: 18 }
    },
    '💍 Wedding & Pre-wedding (မင်္ဂလာဆောင်)': {
      'Portrait (ပုံတူအလှ)':               { ...defaults, exposure: 9, highlights: -16, shadows: 22, contrast: -5, skinSmooth: 28, skinLuminance: 16, mkFoundation: 22, mkBlush: 16, glow: 14 },
      'Bridal Ivory (သတို့သမီးဖြူနု)':       { ...defaults, exposure: 10, highlights: -22, shadows: 24, whites: 14, temperature: 16, tint: 8, skinSmooth: 32, mkFoundation: 28, mkHighlight: 20, glow: 22, fade: 10 },
      'Pre-Wedding Cream (ခရင်မ်နု)':       { ...defaults, exposure: 8, contrast: -6, highlights: -18, shadows: 20, saturation: -12, vibrance: 14, temperature: 26, tint: 10, skinSmooth: 30, skinPeach: 26, glow: 18 },
      'Garden Veil (ဥယျာဉ်စိမ်းနု)':         { ...defaults, exposure: 7, contrast: 6, highlights: -14, shadows: 18, vibrance: 22, temperature: 12, tint: -6, skinSmooth: 24, glow: 16, vignette: 10 },
      'Royal Golden (ရွှေရောင်ခမ်းနား)':     { ...defaults, exposure: 5, contrast: 14, highlights: -12, shadows: 12, saturation: 18, temperature: 46, tint: 8, skinWarmth: 24, colGold: 22, vignette: 22, glow: 12 },
      'Sunset Vows (ဆည်းဆာကြည်နူး)':        { ...defaults, exposure: 4, contrast: 12, saturation: 24, temperature: 58, tint: 14, skinPeach: 28, colCoral: 20, vignette: 26, fade: 8 },
      'Pastel Romance (ပန်းရောင်နု)':        { ...defaults, exposure: 11, contrast: -10, highlights: -20, shadows: 25, saturation: -8, vibrance: 18, temperature: 18, tint: 18, colPink: 22, mkBlush: 22, glow: 28, fade: 14 }
    },
    '✨ Beauty & Portrait (အသားအရည်အလှ)': {
      'Skin Glow (အသားကြည်လင်)':           { ...defaults, exposure: 9, highlights: -18, shadows: 22, vibrance: 12, skinSmooth: 40, mkFoundation: 30, mkHighlight: 24, glow: 24 },
      'Korean Matte (ကိုရီးယားမှိုင်း)':      { ...defaults, exposure: 12, contrast: -12, highlights: -24, shadows: 26, saturation: -14, skinSmooth: 35, mkPowder: 32, mkBlush: 16, fade: 22 },
      'Peach Airy (မက်မွန်နု)':             { ...defaults, exposure: 10, contrast: -8, vibrance: 16, temperature: 28, tint: 14, skinPeach: 42, mkBlush: 20, glow: 18, fade: 12 },
      'Clean Studio (စတူဒီယိုကြည်)':         { ...defaults, exposure: 6, contrast: 14, highlights: -10, shadows: 14, vibrance: 10, skinSmooth: 20, sharpness: 22, clarity: 10 },
      'Moody Film (ဖလင်မှိုင်း)':           { ...defaults, exposure: -4, contrast: 18, highlights: -22, shadows: 14, saturation: -16, temperature: -14, vignette: 34, grain: 18, fade: 14 },
      'B&W Editorial (ဖြူမည်းမဂ္ဂဇင်း)':     { ...defaults, contrast: 30, clarity: 18, sharpness: 16, grayscale: 100, vignette: 28 }
    }
  };

  const PRESET_STORAGE = 'mgjen_photo_studio_presets_v8';
  let customPresets = [];
  try { customPresets = JSON.parse(localStorage.getItem(PRESET_STORAGE) || '[]'); } catch {}

  let items = [];
  let activeIndex = -1;

  let comparing = false;
  let cropMode = false;
  let ratioLock = 'free';
  let draftCrop = { x: 0.08, y: 0.08, w: 0.84, h: 0.84 };

  // Zoom & Pan state
  let zoom = 1;
  let panX = 0;
  let panY = 0;
  let panToolActive = false;
  let panDrag = null;

  let exportFormat = 'image/jpeg';
  let exportQuality = 0.94;
  let exportMax = 3600;

  function t(key) { return i18n[lang][key] ?? key; }
  function currentItem() { return activeIndex >= 0 ? items[activeIndex] : null; }

  function toast(msg) {
    const el = $('toast');
    el.textContent = msg;
    el.classList.add('show');
    clearTimeout(toast._t);
    toast._t = setTimeout(() => el.classList.remove('show'), 2100);
  }

  function applyTransform() {
    canvasWrap.style.transform = `translate(${panX}px, ${panY}px) scale(${zoom})`;
    $('zoomVal').textContent = Math.round(zoom * 100) + '%';
  }

  function setZoom(next) {
    zoom = Math.max(0.5, Math.min(5, next));
    if (zoom <= 1) { panX = 0; panY = 0; }
    applyTransform();
  }

  $('zoomInBtn').onclick = () => setZoom(zoom + 0.25);
  $('zoomOutBtn').onclick = () => setZoom(zoom - 0.25);
  $('zoomResetBtn').onclick = () => { zoom = 1; panX = 0; panY = 0; applyTransform(); };
  $('panToggleBtn').onclick = () => {
    panToolActive = !panToolActive;
    $('panToggleBtn').classList.toggle('active', panToolActive);
    stage.classList.toggle('panning', panToolActive);
  };

  stage.addEventListener('wheel', e => {
    if (!currentItem() || cropMode) return;
    e.preventDefault();
    setZoom(zoom + (e.deltaY < 0 ? 0.15 : -0.15));
  }, { passive: false });

  stage.addEventListener('mousedown', e => {
    if (!currentItem() || cropMode) return;
    if (e.target.closest('.stage-float') || e.target.closest('.crop-overlay')) return;
    if (!panToolActive && !e.altKey && zoom <= 1.01) return;
    panDrag = { startX: e.clientX - panX, startY: e.clientY - panY };
    stage.classList.add('grabbing');
  });

  window.addEventListener('mousemove', e => {
    if (!panDrag) return;
    panX = e.clientX - panDrag.startX;
    panY = e.clientY - panDrag.startY;
    applyTransform();
  });

  window.addEventListener('mouseup', () => {
    if (panDrag) { panDrag = null; stage.classList.remove('grabbing'); }
  });

  function applyLanguage() {
    document.documentElement.lang = lang;
    document.querySelectorAll('[data-i18n]').forEach(el => {
      const k = el.dataset.i18n;
      if (typeof i18n[lang][k] === 'string') el.textContent = i18n[lang][k];
    });
    $('langBtn').textContent = lang === 'my' ? '🌐 EN' : '🌐 MY';
    buildSliders();
    syncSliders();
    renderPresets();
    updateBatchCountText();
    renderCanvas();
  }

  $('langBtn').onclick = () => { lang = lang === 'my' ? 'en' : 'my'; applyLanguage(); };

  function updateBatchCountText() { $('batchCount').textContent = `Batch: ${items.length}`; }

  function buildSliders() {
    ['light', 'color', 'skin', 'effects', 'colors'].forEach(p => $('pane-' + p).innerHTML = '');
    const makeupPane = $('pane-makeup');
    const noteBox = makeupPane.querySelector('.note-box');
    makeupPane.innerHTML = '';
    if (noteBox) makeupPane.appendChild(noteBox);

    const it = currentItem();
    const s = it ? it.settings : defaults;
    tools.forEach(tool => {
      const card = document.createElement('div');
      card.className = 'slider-card';
      const dot = tool.color ? `<span class="swatch" style="background:${tool.color}"></span>` : '';
      card.innerHTML = `
        <div class="slider-top">
          <span>${dot}${tool.label[lang]}</span>
          <span class="slider-val" id="val-${tool.key}" title="${t('dblReset')}">${s[tool.key]}</span>
        </div>
        <input type="range" id="rng-${tool.key}" min="${tool.min}" max="${tool.max}" value="${s[tool.key]}">
      `;
      $('pane-' + tool.pane).appendChild(card);

      const rng = card.querySelector('input');
      const val = card.querySelector('.slider-val');

      rng.addEventListener('input', () => {
        const cur = currentItem();
        if (!cur) return;
        cur.settings[tool.key] = Number(rng.value);
        cur.presetName = '';
        val.textContent = cur.settings[tool.key];
        renderPresets();
        renderCanvas();
        updateThumbPreview(activeIndex);
      });

      val.addEventListener('dblclick', () => {
        const cur = currentItem();
        if (!cur) return;
        cur.settings[tool.key] = 0;
        rng.value = 0;
        val.textContent = 0;
        renderCanvas();
        updateThumbPreview(activeIndex);
      });
    });
  }

  function syncSliders() {
    const it = currentItem();
    const s = it ? it.settings : defaults;
    tools.forEach(tool => {
      const rng = $('rng-' + tool.key);
      const val = $('val-' + tool.key);
      if (rng && val) { rng.value = s[tool.key]; val.textContent = s[tool.key]; }
    });
  }

  function togglePreset(name, obj) {
    const it = currentItem();
    if (!it) return;
    if (it.presetName === name) {
      it.settings = { ...defaults };
      it.presetName = '';
      syncSliders(); renderPresets(); renderCanvas(); updateThumbPreview(activeIndex);
      toast(t('toastPresetOff'));
      return;
    }
    it.settings = { ...defaults, ...obj };
    it.presetName = name;
    syncSliders(); renderPresets(); renderCanvas(); updateThumbPreview(activeIndex);
    toast(`${name} applied`);
  }

  function renderPresets() {
    const it = currentItem();
    const activeName = it ? it.presetName : '';
    const scroll = $('presetScroll');
    scroll.innerHTML = '';

    if (customPresets.length) {
      const gt = document.createElement('div');
      gt.className = 'group-title';
      gt.textContent = lang === 'my' ? '★ သိမ်းထားသော Preset များ' : '★ My Saved Presets';
      scroll.appendChild(gt);

      const grid = document.createElement('div');
      grid.className = 'preset-grid';
      customPresets.forEach((p, idx) => {
        const btn = document.createElement('button');
        btn.className = 'preset-card' + (activeName === p.name ? ' active' : '');
        const lbl = document.createElement('span');
        lbl.textContent = p.name;
        const del = document.createElement('span');
        del.className = 'preset-del';
        del.textContent = '×';
        del.onclick = e => {
          e.stopPropagation();
          customPresets.splice(idx, 1);
          localStorage.setItem(PRESET_STORAGE, JSON.stringify(customPresets));
          renderPresets();
          toast(t('toastPresetDel'));
        };
        btn.append(lbl, del);
        btn.onclick = () => togglePreset(p.name, p.settings);
        grid.appendChild(btn);
      });
      scroll.appendChild(grid);
    }

    Object.entries(presetGroups).forEach(([groupName, map]) => {
      const gt = document.createElement('div');
      gt.className = 'group-title';
      gt.textContent = groupName;
      scroll.appendChild(gt);

      const grid = document.createElement('div');
      grid.className = 'preset-grid';
      Object.entries(map).forEach(([name, obj]) => {
        const btn = document.createElement('button');
        btn.className = 'preset-card' + (activeName === name ? ' active' : '');
        btn.textContent = name;
        btn.onclick = () => togglePreset(name, obj);
        grid.appendChild(btn);
      });
      scroll.appendChild(grid);
    });

    const info = document.createElement('div');
    info.className = 'info-box';
    info.innerHTML = `
      <div class="info-row"><span>${t('resLabel')}</span><b id="metaRes">-</b></div>
      <div class="info-row"><span>${t('presetLabel')}</span><b id="metaPreset">${activeName || t('customStr')}</b></div>
      <div class="info-row"><span>${t('rotLabel')}</span><b id="metaRot">${it ? it.rotation : 0}°</b></div>
      <div class="info-row"><span>Reset</span><b>${t('dblReset')}</b></div>
    `;
    scroll.appendChild(info);
  }

  document.querySelectorAll('.tab-btn').forEach(btn => {
    btn.onclick = () => {
      document.querySelectorAll('.tab-btn').forEach(b => b.classList.toggle('active', b === btn));
      document.querySelectorAll('.tab-pane').forEach(p => p.classList.remove('active'));
      $('pane-' + btn.dataset.pane).classList.add('active');
      setCropMode(btn.dataset.pane === 'crop' && !!currentItem());
    };
  });

  $('openBtn').onclick = () => $('fileInput').click();
  $('emptyDrop').onclick = () => $('fileInput').click();

  stage.addEventListener('dragover', e => { e.preventDefault(); $('emptyDrop').classList.add('dragover'); });
  stage.addEventListener('dragleave', () => $('emptyDrop').classList.remove('dragover'));
  stage.addEventListener('drop', e => {
    e.preventDefault();
    $('emptyDrop').classList.remove('dragover');
    const files = Array.from(e.dataTransfer?.files || []).filter(f => f.type.startsWith('image/'));
    if (files.length) addFiles(files);
  });

  $('fileInput').onchange = e => {
    const files = Array.from(e.target.files || []).filter(f => f.type.startsWith('image/'));
    if (files.length) addFiles(files);
    e.target.value = '';
  };

  function addFiles(files) {
    let loaded = 0;
    files.forEach(file => {
      const url = URL.createObjectURL(file);
      const img = new Image();
      img.onload = () => {
        items.push({
          id: Date.now() + '_' + Math.random().toString(36).slice(2, 7),
          name: file.name.replace(/\.[^.]+$/, ''),
          img, thumbUrl: url,
          settings: { ...defaults },
          rotation: 0, flipX: false,
          crop: { x: 0, y: 0, w: 1, h: 1 },
          presetName: ''
        });
        loaded++;
        if (activeIndex === -1) activeIndex = 0;
        updateControlsState(); renderFilmstrip(); renderPresets(); syncSliders(); renderCanvas();
        if (loaded === files.length) toast(t('toastAdded')(files.length));
      };
      img.src = url;
    });
  }

  function updateControlsState() {
    const has = items.length > 0;
    $('emptyDrop').style.display = has ? 'none' : 'block';
    canvasWrap.style.display = has ? 'block' : 'none';
    $('stageFloat').style.display = has ? 'flex' : 'none';
    ['syncAllBtn', 'resetBtn', 'resetAllBtn', 'saveBtn', 'saveAllBtn', 'savePresetBtn', 'applyCropBtn', 'clearCropBtn', 'rotateBtn', 'flipBtn']
      .forEach(id => $(id).disabled = !has);
    updateBatchCountText();
  }

  function renderFilmstrip() {
    const list = $('filmList');
    list.innerHTML = '';
    items.forEach((it, idx) => {
      const el = document.createElement('div');
      el.className = 'thumb' + (idx === activeIndex ? ' active' : '');
      const img = document.createElement('img');
      img.src = it.thumbUrl;
      const badge = document.createElement('div');
      badge.className = 'thumb-badge';
      badge.textContent = it.presetName ? it.presetName.split(' ')[0] : `#${idx + 1}`;
      const rm = document.createElement('div');
      rm.className = 'thumb-rm';
      rm.textContent = '×';
      rm.onclick = e => {
        e.stopPropagation();
        items.splice(idx, 1);
        if (activeIndex >= items.length) activeIndex = items.length - 1;
        updateControlsState(); renderFilmstrip(); renderPresets(); syncSliders(); renderCanvas();
      };
      el.append(img, badge, rm);
      el.onclick = () => {
        activeIndex = idx;
        setCropMode(false);
        zoom = 1; panX = 0; panY = 0; applyTransform();
        renderFilmstrip(); renderPresets(); syncSliders(); renderCanvas();
      };
      list.appendChild(el);
    });
  }

  function updateThumbPreview(idx) {
    const it = items[idx];
    const thumb = $('filmList').children[idx];
    if (!it || !thumb) return;
    const badge = thumb.querySelector('.thumb-badge');
    if (badge) badge.textContent = it.presetName ? it.presetName.split(' ')[0] : `#${idx + 1}`;
  }

  $('syncAllBtn').onclick = () => {
    const src = currentItem();
    if (!src || items.length < 2) return toast(lang === 'my' ? 'Sync လုပ်ရန် ပုံ ၂ ပုံအထက် ရှိရပါမည်' : 'Add at least 2 photos to sync');
    items.forEach((it, idx) => {
      if (idx === activeIndex) return;
      it.settings = { ...src.settings };
      it.presetName = src.presetName;
      updateThumbPreview(idx);
    });
    toast(t('toastSynced')(items.length));
  };

  $('resetBtn').onclick = () => {
    const it = currentItem();
    if (!it) return;
    it.settings = { ...defaults };
    it.rotation = 0; it.flipX = false;
    it.crop = { x: 0, y: 0, w: 1, h: 1 };
    it.presetName = '';
    zoom = 1; panX = 0; panY = 0; applyTransform();
    setCropMode(false); syncSliders(); renderPresets(); renderCanvas(); updateThumbPreview(activeIndex);
    toast(t('toastResetOne'));
  };

  $('resetAllBtn').onclick = () => {
    if (!items.length) return;
    items.forEach((it, idx) => {
      it.settings = { ...defaults };
      it.rotation = 0; it.flipX = false;
      it.crop = { x: 0, y: 0, w: 1, h: 1 };
      it.presetName = '';
      updateThumbPreview(idx);
    });
    zoom = 1; panX = 0; panY = 0; applyTransform();
    setCropMode(false); syncSliders(); renderPresets(); renderCanvas();
    toast(t('toastResetAll'));
  };

  function getRotatedDims(it) {
    const rot = it.rotation % 180 !== 0;
    return { w: rot ? it.img.naturalHeight : it.img.naturalWidth, h: rot ? it.img.naturalWidth : it.img.naturalHeight };
  }

  function applyColorOverlay(tctx, w, h, amt, rgb) {
    if (!amt) return;
    tctx.save();
    tctx.globalCompositeOperation = amt > 0 ? 'soft-light' : 'color';
    const [r, g, b] = rgb;
    tctx.fillStyle = `rgba(${r},${g},${b},${Math.min(0.45, Math.abs(amt) / 100 * 0.36)})`;
    tctx.fillRect(0, 0, w, h);
    tctx.restore();
  }

  function renderItemToCanvas(it, target, exporting = false) {
    const dims = getRotatedDims(it);
    const sx = it.crop.x * dims.w, sy = it.crop.y * dims.h;
    const sw = Math.max(1, it.crop.w * dims.w), sh = Math.max(1, it.crop.h * dims.h);

    const maxSide = exporting ? (exportMax === 0 ? Math.max(sw, sh) : exportMax) : 1800;
    const scale = Math.min(1, maxSide / Math.max(sw, sh));
    const w = Math.max(1, Math.round(sw * scale)), h = Math.max(1, Math.round(sh * scale));

    target.width = w; target.height = h;
    const tctx = target.getContext('2d', { willReadFrequently: true });

    const base = document.createElement('canvas');
    base.width = dims.w; base.height = dims.h;
    const bctx = base.getContext('2d');
    bctx.save();
    bctx.translate(dims.w / 2, dims.h / 2);
    bctx.rotate(it.rotation * Math.PI / 180);
    bctx.scale(it.flipX ? -1 : 1, 1);
    bctx.drawImage(it.img, -it.img.naturalWidth / 2, -it.img.naturalHeight / 2);
    bctx.restore();
    tctx.drawImage(base, sx, sy, sw, sh, 0, 0, w, h);

    if (!comparing) {
      const s = it.settings;
      const b = Math.max(0, 100 + s.brightness + s.exposure * 0.65 + s.skinLuminance * 0.14 + s.mkFoundation * 0.1 + s.mkHighlight * 0.12 + s.colWhite * 0.12 - s.colBlack * 0.12);
      const c = Math.max(0, 100 + s.contrast + s.clarity * 0.16 + s.dehaze * 0.22 + s.mkContour * 0.18 + s.mkBrow * 0.12 - s.skinSmooth * 0.08 - s.mkPowder * 0.12);
      const sat = Math.max(0, 100 + s.saturation + s.vibrance * 0.65 + s.skinPeach * 0.08);

      const filtered = document.createElement('canvas');
      filtered.width = w; filtered.height = h;
      const fctx = filtered.getContext('2d');
      fctx.filter = `brightness(${b}%) contrast(${c}%) saturate(${sat}%) hue-rotate(${s.hue}deg) grayscale(${s.grayscale}%) sepia(${s.sepia}%) blur(${s.blur}px)`;
      fctx.drawImage(target, 0, 0);
      tctx.clearRect(0, 0, w, h);
      tctx.drawImage(filtered, 0, 0);

      const smoothAmt = Math.max(s.skinSmooth, s.mkFoundation * 0.7, s.mkPowder * 0.6);
      if (smoothAmt > 0) {
        tctx.save();
        tctx.globalAlpha = smoothAmt / 100 * 0.28;
        tctx.filter = 'blur(6px)';
        tctx.drawImage(target, 0, 0);
        tctx.restore();
      }

      if (s.glow > 0 || s.mkHighlight > 0) {
        tctx.save();
        tctx.globalAlpha = Math.max(s.glow, s.mkHighlight * 0.8) / 100 * 0.35;
        tctx.filter = 'blur(14px)';
        tctx.drawImage(target, 0, 0);
        tctx.restore();
      }

      applyColorOverlay(tctx, w, h, s.temperature, s.temperature > 0 ? [255,145,55] : [65,145,255]);
      applyColorOverlay(tctx, w, h, s.skinWarmth,  s.skinWarmth > 0  ? [255,175,110] : [120,175,235]);
      applyColorOverlay(tctx, w, h, s.skinPeach,   [255,180,145]);
      applyColorOverlay(tctx, w, h, s.skinRedness, s.skinRedness > 0 ? [235,95,95] : [120,210,185]);
      applyColorOverlay(tctx, w, h, s.lipCheekTint,[240,120,155]);
      applyColorOverlay(tctx, w, h, s.mkBlush,     [244,114,182]);
      applyColorOverlay(tctx, w, h, s.mkFoundation,[245,213,186]);
      applyColorOverlay(tctx, w, h, s.tint,        s.tint > 0        ? [220,70,150] : [70,190,120]);

      applyColorOverlay(tctx, w, h, s.colPink,     [244,114,182]);
      applyColorOverlay(tctx, w, h, s.colRed,      [239,68,68]);
      applyColorOverlay(tctx, w, h, s.colWhite,    [248,250,252]);
      applyColorOverlay(tctx, w, h, s.colBlue,     [59,130,246]);
      applyColorOverlay(tctx, w, h, s.colYellow,   [250,204,21]);
      applyColorOverlay(tctx, w, h, s.colGreen,    [34,197,94]);
      applyColorOverlay(tctx, w, h, s.colBrown,    [146,64,14]);
      applyColorOverlay(tctx, w, h, s.colBlack,    [17,24,39]);
      applyColorOverlay(tctx, w, h, s.colCoral,    [251,113,133]);
      applyColorOverlay(tctx, w, h, s.colLavender, [192,132,252]);
      applyColorOverlay(tctx, w, h, s.colTeal,     [45,212,191]);
      applyColorOverlay(tctx, w, h, s.colGold,     [234,179,8]);

      if (s.highlights || s.shadows || s.whites || s.blacks || s.fade || s.grain || s.dehaze) {
        const id = tctx.getImageData(0, 0, w, h), d = id.data;
        const shW0 = s.shadows / 100 * 0.65, hiW0 = s.highlights / 100 * 0.65;
        const whW0 = s.whites / 100 * 0.45, blW0 = s.blacks / 100 * 0.45;
        const fade = s.fade / 100, dh = s.dehaze / 100 * 0.25;
        let seed = 133742;
        for (let i = 0; i < d.length; i += 4) {
          const lum = (0.2126 * d[i] + 0.7152 * d[i + 1] + 0.0722 * d[i + 2]) / 255;
          const shW = (1 - lum) * (1 - lum), hiW = lum * lum;
          for (let k = 0; k < 3; k++) {
            let v = d[i + k];
            v += shW0 * shW * 105 + hiW0 * hiW * 105 + whW0 * hiW * 65 + blW0 * shW * 65;
            v = (v - 128) * (1 + dh) + 128;
            v = v * (1 - fade * 0.22) + fade * 28;
            if (s.grain) {
              seed = (seed * 1664525 + 1013904223) >>> 0;
              v += ((seed / 4294967296) - 0.5) * s.grain * 0.6;
            }
            d[i + k] = Math.max(0, Math.min(255, v));
          }
        }
        tctx.putImageData(id, 0, 0);
      }

      const sharpAmt = Math.max(s.sharpness, s.mkEyePop * 0.75);
      if (sharpAmt > 0) {
        const src = tctx.getImageData(0, 0, w, h), d = src.data, copy = new Uint8ClampedArray(d), amt = sharpAmt / 100 * 0.6;
        for (let y = 1; y < h - 1; y++) {
          for (let x = 1; x < w - 1; x++) {
            const i = (y * w + x) * 4;
            for (let k = 0; k < 3; k++) {
              const blur = (copy[i - 4 + k] + copy[i + 4 + k] + copy[i - w * 4 + k] + copy[i + w * 4 + k]) / 4;
              d[i + k] = Math.max(0, Math.min(255, copy[i + k] + (copy[i + k] - blur) * amt));
            }
          }
        }
        tctx.putImageData(src, 0, 0);
      }

      const vigAmt = Math.max(s.vignette, s.mkContour * 0.35);
      if (vigAmt > 0) {
        const r = Math.max(w, h) * 0.72;
        const g = tctx.createRadialGradient(w / 2, h / 2, r * 0.25, w / 2, h / 2, r);
        g.addColorStop(0, 'rgba(0,0,0,0)');
        g.addColorStop(1, `rgba(0,0,0,${vigAmt / 100 * 0.82})`);
        tctx.fillStyle = g;
        tctx.fillRect(0, 0, w, h);
      }
    }
    return { w, h };
  }

  function renderCanvas() {
    const it = currentItem();
    if (!it) { $('imgMeta').innerHTML = `<span>${t('noPhoto')}</span>`; return; }
    const { w, h } = renderItemToCanvas(it, canvas, false);
    const resEl = $('metaRes'); if (resEl) resEl.textContent = `${w} × ${h}`;
    const rotEl = $('metaRot'); if (rotEl) rotEl.textContent = `${it.rotation}°`;
    $('imgMeta').innerHTML = `<span>${it.name}</span><span>${w} × ${h} px</span>`;
  }

  const holdBtn = $('compareHold');
  const startCmp = () => { if (!currentItem()) return; comparing = true; holdBtn.classList.add('active'); renderCanvas(); };
  const stopCmp  = () => { if (!comparing) return; comparing = false; holdBtn.classList.remove('active'); renderCanvas(); };
  holdBtn.addEventListener('mousedown', startCmp);
  window.addEventListener('mouseup', stopCmp);

  function setCropMode(on) {
    cropMode = on;
    $('cropOverlay').classList.toggle('active', on);
    $('toggleCropFloat').classList.toggle('active', on);
    if (on) { zoom = 1; panX = 0; panY = 0; applyTransform(); draftCrop = { x: 0.08, y: 0.08, w: 0.84, h: 0.84 }; positionCropBox(); }
  }

  $('toggleCropFloat').onclick = () => { if (currentItem()) setCropMode(!cropMode); };

  function positionCropBox() {
    const box = $('cropBox');
    box.style.left = (draftCrop.x * 100) + '%'; box.style.top = (draftCrop.y * 100) + '%';
    box.style.width = (draftCrop.w * 100) + '%'; box.style.height = (draftCrop.h * 100) + '%';
  }

  document.querySelectorAll('.ratio-btn').forEach(btn => {
    btn.onclick = () => {
      document.querySelectorAll('.ratio-btn').forEach(b => b.classList.toggle('active', b === btn));
      ratioLock = btn.dataset.ratio;
      if (ratioLock === 'free') return;
      const [rw, rh] = ratioLock.split(':').map(Number);
      const rect = canvasWrap.getBoundingClientRect();
      const targetAspect = rw / rh, imgAspect = rect.width / Math.max(1, rect.height);
      let w = 0.8, h = (w * imgAspect) / targetAspect;
      if (h > 0.85) { h = 0.85; w = (h * targetAspect) / imgAspect; }
      draftCrop = { x: (1 - w) / 2, y: (1 - h) / 2, w, h };
      positionCropBox();
    };
  });

  let dragState = null;
  $('cropBox').addEventListener('mousedown', e => {
    e.stopPropagation();
    const handle = e.target.dataset.handle || 'move';
    const rect = canvasWrap.getBoundingClientRect();
    dragState = { handle, startX: e.clientX, startY: e.clientY, rect, orig: { ...draftCrop } };
  });

  window.addEventListener('mousemove', e => {
    if (!dragState) return;
    const dx = (e.clientX - dragState.startX) / dragState.rect.width;
    const dy = (e.clientY - dragState.startY) / dragState.rect.height;
    let { x, y, w, h } = dragState.orig;
    const hdl = dragState.handle;
    if (hdl === 'move') { x = Math.max(0, Math.min(1 - w, x + dx)); y = Math.max(0, Math.min(1 - h, y + dy)); }
    else {
      if (hdl.includes('e')) w = Math.max(0.1, Math.min(1 - x, w + dx));
      if (hdl.includes('s')) h = Math.max(0.1, Math.min(1 - y, h + dy));
      if (hdl.includes('w')) { const nx = Math.max(0, Math.min(x + w - 0.1, x + dx)); w += x - nx; x = nx; }
      if (hdl.includes('n')) { const ny = Math.max(0, Math.min(y + h - 0.1, y + dy)); h += y - ny; y = ny; }
      if (ratioLock !== 'free') {
        const [rw, rh] = ratioLock.split(':').map(Number);
        const asp = (rw / rh) / (dragState.rect.width / Math.max(1, dragState.rect.height));
        h = Math.min(1 - y, w / asp);
      }
    }
    draftCrop = { x, y, w, h };
    positionCropBox();
  });

  window.addEventListener('mouseup', () => { dragState = null; });

  $('applyCropBtn').onclick = () => {
    const it = currentItem(); if (!it) return;
    it.crop = { x: it.crop.x + draftCrop.x * it.crop.w, y: it.crop.y + draftCrop.y * it.crop.h, w: it.crop.w * draftCrop.w, h: it.crop.h * draftCrop.h };
    setCropMode(false); renderCanvas(); toast(t('toastCropDone'));
  };

  $('clearCropBtn').onclick = () => {
    const it = currentItem(); if (!it) return;
    it.crop = { x: 0, y: 0, w: 1, h: 1 };
    renderCanvas(); toast(t('toastCropReset'));
  };

  $('rotateBtn').onclick = () => { const it = currentItem(); if (!it) return; it.rotation = (it.rotation + 90) % 360; it.crop = { x: 0, y: 0, w: 1, h: 1 }; renderCanvas(); };
  $('flipBtn').onclick = () => { const it = currentItem(); if (!it) return; it.flipX = !it.flipX; renderCanvas(); };

  $('savePresetBtn').onclick = () => { $('presetNameInput').value = ''; $('presetModal').classList.add('open'); $('presetNameInput').focus(); };
  $('cancelPresetBtn').onclick = () => $('presetModal').classList.remove('open');
  $('confirmPresetBtn').onclick = () => {
    const it = currentItem(); const name = $('presetNameInput').value.trim();
    if (!it || !name) return;
    customPresets.unshift({ name, settings: { ...it.settings } });
    localStorage.setItem(PRESET_STORAGE, JSON.stringify(customPresets));
    it.presetName = name;
    renderPresets(); updateThumbPreview(activeIndex);
    $('presetModal').classList.remove('open'); toast(t('toastPresetSaved'));
  };

  $('settingsBtn').onclick = () => $('settingsModal').classList.add('open');
  $('closeSettingsBtn').onclick = () => $('settingsModal').classList.remove('open');
  $('settingsModal').onclick = e => { if (e.target === $('settingsModal')) $('settingsModal').classList.remove('open'); };
  $('exportFormat').onchange = e => { exportFormat = e.target.value; $('exportQuality').disabled = exportFormat === 'image/png'; };
  $('exportQuality').oninput = e => { exportQuality = Number(e.target.value) / 100; $('exportQualityVal').textContent = e.target.value + '%'; };
  $('exportMax').onchange = e => { exportMax = Number(e.target.value); };

  function downloadBlob(blob, filename) {
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url; a.download = filename;
    document.body.appendChild(a); a.click();
    setTimeout(() => { a.remove(); URL.revokeObjectURL(url); }, 1500);
  }

  $('saveBtn').onclick = () => {
    const it = currentItem(); if (!it) return;
    const out = document.createElement('canvas');
    renderItemToCanvas(it, out, true);
    const ext = exportFormat === 'image/png' ? '.png' : '.jpg';
    out.toBlob(blob => {
      if (!blob) return toast('Save Error');
      downloadBlob(blob, `${it.name}_MGJEN${ext}`);
      toast(t('toastSavedOne'));
    }, exportFormat, exportQuality);
  };

  $('saveAllBtn').onclick = () => {
    if (!items.length) return;
    const ext = exportFormat === 'image/png' ? '.png' : '.jpg';
    items.forEach((it, idx) => {
      setTimeout(() => {
        const out = document.createElement('canvas');
        renderItemToCanvas(it, out, true);
        out.toBlob(blob => { if (blob) downloadBlob(blob, `${String(idx + 1).padStart(2, '0')}_${it.name}_MGJEN${ext}`); }, exportFormat, exportQuality);
      }, idx * 260);
    });
    toast(t('toastSavingAll')(items.length));
  };

  applyLanguage();
})();
</script>
</body>
</html>
