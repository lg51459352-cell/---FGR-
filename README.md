# ---FGR-
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SURVEILLANCE ARCHIVE // TACTICAL DOSSIER</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Black+Han+Sans&family=Noto+Sans+JP:wght@400;700;900&family=Noto+Sans+KR:wght@400;700;900&family=Orbitron:wght@600;800;900&family=Share+Tech+Mono&display=swap" rel="stylesheet">

  <style>
    :root {
      --bg-void: #0a0a0b;
      --bg-surface: #111113;
      --bg-card: #151518;
      --bg-paper: #18181c;
      --ink-pink: #f21b5c;
      --ink-pink-dim: rgba(242, 27, 92, 0.22);
      --ink-pink-glow: rgba(242, 27, 92, 0.45);
      --ink-white: #f3f3f5;
      --ink-gray: #8a8a93;
      --line-hair: rgba(255, 255, 255, 0.11);
      --line-strong: rgba(242, 27, 92, 0.55);
      --warn-amber: #ffaa1d;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      background-color: var(--bg-void);
      color: var(--ink-white);
      font-family: 'Noto Sans KR', 'Noto Sans JP', sans-serif;
      font-size: 16px;
      line-height: 1.75;
      overflow-x: hidden;
      min-height: 100vh;
    }

    /* 미세 도트/그레인 + 감시 스캔라인 */
    body::before {
      content: "";
      position: fixed;
      inset: 0;
      background-image:
        radial-gradient(rgba(255, 255, 255, 0.045) 1px, transparent 0),
        repeating-linear-gradient(
          0deg,
          rgba(0, 0, 0, 0.22) 0px,
          rgba(0, 0, 0, 0.22) 1px,
          transparent 1px,
          transparent 3px
        );
      background-size: 4px 4px, 100% 3px;
      pointer-events: none;
      z-index: 980;
    }

    @media (pointer: fine) {
      body, a, button, label, input, .redacted, .envelope-box, .tab-btn, .sheet-btn, .nav-arrow {
        cursor: none !important;
      }
    }

    /* 빈 공간 치지직 노이즈 */
    .ambient-static {
      position: fixed;
      inset: -40%;
      width: 180%;
      height: 180%;
      background-image: repeating-radial-gradient(circle at 50% 50%, rgba(255, 255, 255, 0.025) 0, rgba(0, 0, 0, 0) 2px);
      background-size: 5px 5px;
      animation: staticDrift 0.28s steps(4) infinite;
      pointer-events: none;
      z-index: 1;
    }

    @keyframes staticDrift {
      0% { transform: translate(0, 0); }
      25% { transform: translate(-1.5%, 1%); }
      50% { transform: translate(1%, -1.5%); }
      75% { transform: translate(-1%, -0.8%); }
      100% { transform: translate(1.5%, 1.5%); }
    }

    /* ================= 지지직(글리치) 전환 오버레이 ================= */
    #glitch-overlay {
      position: fixed;
      inset: 0;
      z-index: 5000;
      pointer-events: none;
      opacity: 0;
      background:
        repeating-linear-gradient(
          0deg,
          rgba(242, 27, 92, 0.28) 0px,
          rgba(255, 255, 255, 0.14) 2px,
          rgba(0, 0, 0, 0.9) 4px,
          transparent 6px
        );
      mix-blend-mode: hard-light;
    }

    #glitch-overlay.active {
      animation: screenStaticBurst 0.36s steps(3) forwards;
    }

    body.glitch-shake .layout-wrapper {
      animation: rgbGlitchShake 0.34s steps(3);
    }

    @keyframes screenStaticBurst {
      0% { opacity: 0.95; transform: scaleY(1.04) skewX(5deg); }
      35% { opacity: 0.85; transform: scaleY(0.97) skewX(-7deg); }
      70% { opacity: 0.7; transform: translateX(10px) skewX(3deg); }
      100% { opacity: 0; transform: none; }
    }

    @keyframes rgbGlitchShake {
      0% { transform: translate(-4px, 2px); }
      33% { transform: translate(4px, -2px); }
      66% { transform: translate(-3px, -1px); }
      100% { transform: translate(0, 0); }
    }

    /* ================= 감시망 붉은 십자 조준경 ================= */
    #crosshair-cursor {
      position: fixed;
      top: 0; left: 0;
      width: 44px; height: 44px;
      pointer-events: none;
      z-index: 9999;
      transform: translate(-50%, -50%);
      display: none;
    }

    @media (pointer: fine) {
      #crosshair-cursor { display: block; }
    }

    .ch-ring {
      position: absolute;
      inset: 7px;
      border: 1px solid rgba(242, 27, 92, 0.85);
      border-radius: 50%;
      transition: all 0.14s ease;
    }

    .ch-line-h, .ch-line-v {
      position: absolute;
      background: rgba(242, 27, 92, 0.85);
      transition: all 0.14s ease;
    }

    .ch-line-h { top: 50%; left: 0; width: 100%; height: 1px; }
    .ch-line-v { left: 50%; top: 0; width: 1px; height: 100%; }

    .ch-coords {
      position: absolute;
      top: 38px; left: 36px;
      font-family: 'Share Tech Mono', monospace;
      font-size: 0.7rem;
      color: var(--ink-pink);
      white-space: nowrap;
      text-shadow: 0 0 6px #000;
    }

    #crosshair-cursor.lock-on .ch-ring {
      inset: 2px;
      border-radius: 0;
      border-width: 2px;
      box-shadow: 0 0 12px var(--ink-pink-glow);
    }

    /* ================= 초반 타자기 + 중앙 로고 + ID/PW 로그인 ================= */
    #auth-gate {
      position: fixed;
      inset: 0;
      background: var(--bg-void);
      z-index: 3000;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 24px;
      overflow-y: auto;
    }

    .auth-card {
      width: 100%;
      max-width: 520px;
      background: var(--bg-surface);
      border: 1px solid var(--line-hair);
      border-top: 3px solid var(--ink-pink);
      padding: 32px 26px;
      text-align: center;
      position: relative;
      box-shadow: 0 20px 60px rgba(0, 0, 0, 0.85);
    }

    .auth-card::before {
      content: "SURVEILLANCE NODE // GATEWAY";
      position: absolute;
      top: -11px;
      left: 16px;
      background: var(--bg-void);
      color: var(--ink-pink);
      font-family: 'Share Tech Mono', monospace;
      font-size: 0.74rem;
      letter-spacing: 1.5px;
      padding: 0 8px;
    }

    .typewriter-box {
      min-height: 54px;
      font-family: 'Share Tech Mono', 'Noto Sans KR', sans-serif;
      color: var(--ink-white);
      font-size: 0.92rem;
      margin-bottom: 20px;
      text-align: left;
      border-left: 3px solid var(--ink-pink);
      padding-left: 12px;
      white-space: pre-line;
    }

    .type-cursor {
      display: inline-block;
      width: 8px;
      height: 1em;
      background: var(--ink-pink);
      vertical-align: text-bottom;
      animation: blinkCursor 0.75s infinite;
    }

    @keyframes blinkCursor {
      0%, 49% { opacity: 1; }
      50%, 100% { opacity: 0; }
    }

    .center-logo-wrap {
      width: 136px;
      height: 136px;
      margin: 0 auto 22px;
      border: 1px solid var(--line-strong);
      background: var(--bg-void);
      position: relative;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .center-logo-wrap img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .login-form-group {
      display: flex;
      flex-direction: column;
      gap: 11px;
    }

    .login-input {
      width: 100%;
      background: var(--bg-void);
      border: 1px solid var(--line-hair);
      color: var(--ink-white);
      font-family: 'Share Tech Mono', 'Noto Sans KR', sans-serif;
      font-size: 0.96rem;
      padding: 12px 14px;
      outline: none;
      transition: border-color 0.2s;
    }

    .login-input:focus {
      border-color: var(--ink-pink);
    }

    .login-submit-btn {
      width: 100%;
      background: var(--ink-pink);
      color: #fff;
      border: none;
      font-family: 'Orbitron', 'Noto Sans KR', sans-serif;
      font-weight: 800;
      font-size: 0.98rem;
      padding: 13px;
      letter-spacing: 1.5px;
      margin-top: 4px;
      transition: filter 0.2s;
    }

    .login-submit-btn:hover {
      filter: brightness(1.12);
    }

    .login-hint {
      margin-top: 12px;
      font-family: 'Share Tech Mono', sans-serif;
      font-size: 0.76rem;
      color: var(--ink-gray);
    }

    .login-error {
      color: var(--ink-pink);
      font-family: 'Share Tech Mono', sans-serif;
      font-size: 0.84rem;
      margin-top: 10px;
      min-height: 20px;
    }

    /* 로그인 직후 사원증 인식 오버레이 */
    #id-scan-overlay {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(10, 10, 11, 0.97);
      z-index: 3500;
      align-items: center;
      justify-content: center;
      padding: 24px;
    }

    .id-scan-card {
      width: 100%;
      max-width: 450px;
      border: 1px solid var(--ink-pink);
      background: var(--bg-surface);
      padding: 32px 24px;
      text-align: center;
      position: relative;
      overflow: hidden;
    }

    .laser-beam {
      position: absolute;
      left: 0;
      width: 100%;
      height: 3px;
      background: var(--ink-pink);
      box-shadow: 0 0 16px var(--ink-pink);
      animation: laserSweep 1.15s ease-in-out infinite alternate;
    }

    @keyframes laserSweep {
      0% { top: 10%; }
      100% { top: 90%; }
    }

    .id-scan-title {
      font-family: 'Orbitron', 'Noto Sans KR', sans-serif;
      font-size: 1.3rem;
      color: var(--ink-pink);
      margin: 12px 0 8px;
      letter-spacing: 1.5px;
    }

    .id-scan-sub {
      font-family: 'Share Tech Mono', 'Noto Sans KR', sans-serif;
      font-size: 0.85rem;
      color: var(--ink-gray);
    }

    /* ================= 예시 사이트형 전체 레이아웃(상단 바 + 좌측 레일 + 메인 + 우측 세로 레일) ================= */
    .layout-wrapper {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      position: relative;
      z-index: 10;
    }

    /* 상단 감시망 바 */
    .hud-topbar {
      height: 44px;
      background: var(--bg-void);
      border-bottom: 1px solid var(--line-hair);
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 18px;
      font-family: 'Share Tech Mono', monospace;
      font-size: 0.78rem;
      letter-spacing: 1px;
      position: sticky;
      top: 0;
      z-index: 900;
      gap: 12px;
    }

    .hud-top-left {
      display: flex;
      align-items: center;
      gap: 12px;
      min-width: 0;
    }

    .live-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--ink-pink);
      box-shadow: 0 0 10px var(--ink-pink);
      flex-shrink: 0;
    }

    .hud-brand {
      color: var(--ink-white);
      font-weight: 700;
      white-space: nowrap;
    }

    .hud-barcode {
      color: var(--ink-gray);
      letter-spacing: 2px;
      white-space: nowrap;
      overflow: hidden;
    }

    .hud-top-right {
      display: flex;
      align-items: center;
      gap: 14px;
      flex-shrink: 0;
    }

    .hud-clock {
      color: var(--ink-gray);
      font-size: 0.76rem;
    }

    .lang-switcher {
      display: flex;
      align-items: center;
      gap: 4px;
    }

    .lang-btn {
      background: transparent;
      border: 1px solid transparent;
      color: var(--ink-gray);
      font-family: 'Share Tech Mono', monospace;
      font-size: 0.76rem;
      padding: 2px 7px;
      transition: 0.15s;
    }

    .lang-btn:hover { color: var(--ink-white); }
    .lang-btn.active {
      color: var(--ink-pink);
      border-color: var(--ink-pink);
      font-weight: 700;
    }

    .hud-log-pill {
      color: var(--ink-pink);
      border-left: 1px solid var(--line-hair);
      padding-left: 12px;
      white-space: nowrap;
    }

    /* 중앙 3단 본체 (좌측 챕터 레일 | 메인 콘텐츠 | 우측 세로 워터마크) */
    .hud-body {
      display: flex;
      flex: 1;
      min-height: calc(100vh - 44px);
    }

    /* 좌측 세로 챕터 레일 (01 ~ 05 + 핑크 사선 취소선) */
    .left-chapter-rail {
      width: 88px;
      flex-shrink: 0;
      background: var(--bg-void);
      border-right: 1px solid var(--line-hair);
      padding: 28px 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 18px;
      position: sticky;
      top: 44px;
      height: calc(100vh - 44px);
    }

    .tab-btn {
      width: 68px;
      background: transparent;
      border: none;
      color: var(--ink-gray);
      padding: 6px 4px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 3px;
      position: relative;
      transition: color 0.2s;
    }

    .tab-btn .ch-num {
      font-family: 'Share Tech Mono', monospace;
      font-size: 1.05rem;
      font-weight: 700;
      letter-spacing: 1px;
    }

    .tab-btn .ch-sub {
      font-family: 'Noto Sans KR', 'Noto Sans JP', sans-serif;
      font-size: 0.72rem;
      line-height: 1.2;
      text-align: center;
    }

    .tab-btn:hover {
      color: var(--ink-white);
    }

    .tab-btn.active {
      color: var(--ink-white);
    }

    /* 선택된 챕터 위에 붉은 브러시 사선 */
    .tab-btn.active::after {
      content: "";
      position: absolute;
      top: 15px;
      left: 6px;
      right: 6px;
      height: 3px;
      background: var(--ink-pink);
      transform: rotate(-11deg);
      box-shadow: 0 0 8px var(--ink-pink-glow);
      pointer-events: none;
    }

    .tab-btn.locked-tab .ch-num {
      color: var(--ink-pink);
    }

    /* 메인 작업 영역 */
    .main-workspace {
      flex: 1;
      max-width: 1120px;
      margin: 0 auto;
      padding: 36px 36px 90px;
      min-width: 0;
    }

    /* 우측 세로 워터마크 레일 */
    .right-vertical-rail {
      width: 34px;
      flex-shrink: 0;
      border-left: 1px solid var(--line-hair);
      display: flex;
      align-items: center;
      justify-content: center;
      writing-mode: vertical-rl;
      font-family: 'Share Tech Mono', monospace;
      font-size: 0.68rem;
      letter-spacing: 3px;
      color: rgba(255, 255, 255, 0.22);
      user-select: none;
    }

    /* 타이틀 헤더 */
    .dossier-header {
      display: flex;
      align-items: center;
      gap: 24px;
      padding-bottom: 24px;
      margin-bottom: 32px;
      border-bottom: 1px solid var(--line-hair);
    }

    .org-logo-box {
      width: 112px;
      height: 112px;
      flex-shrink: 0;
      border: 1px solid var(--line-strong);
      background: var(--bg-surface);
      position: relative;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .org-logo-box img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .header-kicker {
      font-family: 'Share Tech Mono', monospace;
      font-size: 0.78rem;
      color: var(--ink-pink);
      letter-spacing: 2px;
      margin-bottom: 4px;
    }

    .main-title {
      font-family: 'Orbitron', 'Noto Sans KR', sans-serif;
      font-size: 2.35rem;
      font-weight: 900;
      color: var(--ink-white);
      letter-spacing: 2px;
      line-height: 1.15;
      margin-bottom: 8px;
    }

    .sub-desc {
      color: var(--ink-gray);
      font-size: 0.96rem;
    }

    /* 공통 사진 선택 버튼 */
    .upload-photo-btn {
      position: absolute;
      bottom: 6px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(10, 10, 11, 0.92);
      border: 1px solid var(--ink-pink);
      color: var(--ink-pink);
      font-family: 'Noto Sans KR', sans-serif;
      font-size: 0.72rem;
      padding: 3px 9px;
      white-space: nowrap;
      z-index: 25;
      transition: 0.18s;
    }

    .upload-photo-btn:hover {
      background: var(--ink-pink);
      color: #fff;
      font-weight: 700;
    }

    /* ================= 챕터 영역 ================= */
    .chapter-content { display: none; }
    .chapter-content.active { display: block; }

    .section-header {
      font-family: 'Orbitron', 'Noto Sans KR', sans-serif;
      font-size: 1.25rem;
      color: var(--ink-white);
      border-left: 3px solid var(--ink-pink);
      padding-left: 14px;
      margin-bottom: 22px;
      letter-spacing: 1.5px;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .section-header span.tag-pink {
      color: var(--ink-pink);
      font-family: 'Share Tech Mono', monospace;
      font-size: 0.85rem;
    }

    /* ================= 서류봉투(ENVELOPE) & 찢기 연출 ================= */
    .envelope-box {
      background: var(--bg-card);
      border: 1px solid var(--line-hair);
      border-top: 2px solid var(--ink-pink);
      padding: 38px 24px;
      text-align: center;
      margin: 14px 0 24px;
      position: relative;
      transition: transform 0.25s ease, border-color 0.25s ease, box-shadow 0.25s ease;
      overflow: hidden;
    }

    .envelope-box::before,
    .envelope-box::after {
      content: "";
      position: absolute;
      width: 14px;
      height: 14px;
      border-color: var(--ink-pink);
      pointer-events: none;
    }

    .envelope-box::before {
      top: 8px;
      left: 8px;
      border-top: 2px solid var(--ink-pink);
      border-left: 2px solid var(--ink-pink);
    }

    .envelope-box::after {
      bottom: 8px;
      right: 8px;
      border-bottom: 2px solid var(--ink-pink);
      border-right: 2px solid var(--ink-pink);
    }

    .envelope-box:hover:not(.ripping) {
      transform: translateY(-3px);
      border-color: var(--ink-pink);
      box-shadow: 0 12px 30px rgba(242, 27, 92, 0.16);
    }

    .envelope-stamp {
      display: inline-block;
      border: 1px solid var(--ink-pink);
      color: var(--ink-pink);
      font-family: 'Share Tech Mono', monospace;
      font-size: 0.74rem;
      padding: 2px 10px;
      margin-bottom: 12px;
      letter-spacing: 2px;
    }

    .envelope-title {
      font-family: 'Orbitron', 'Noto Sans KR', sans-serif;
      font-size: 1.35rem;
      color: var(--ink-white);
      margin-bottom: 8px;
    }

    .envelope-cta {
      display: inline-block;
      margin-top: 16px;
      background: var(--ink-pink);
      color: #fff;
      font-family: 'Share Tech Mono', 'Noto Sans KR', sans-serif;
      font-weight: 700;
      font-size: 0.88rem;
      padding: 8px 20px;
      letter-spacing: 1px;
    }

    .envelope-box.ripping {
      animation: envelopeTearApart 0.65s cubic-bezier(0.22, 1, 0.36, 1) forwards;
      pointer-events: none;
    }

    @keyframes envelopeTearApart {
      0% { transform: scale(1) rotate(0deg); opacity: 1; }
      35% { transform: scale(1.03, 0.95) rotate(-1.5deg); border-color: #fff; }
      100% { transform: scale(1.12, 0.12) rotate(2.5deg) translateY(-18px); opacity: 0; }
    }

    /* ================= 서류 종이 스택 & 순차 넘기기 ================= */
    .dossier-stack {
      display: none;
      animation: dossierReveal 0.4s ease;
    }

    .dossier-stack.active { display: block; }

    @keyframes dossierReveal {
      from { opacity: 0; transform: translateY(16px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .dossier-progress-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 14px;
      font-family: 'Share Tech Mono', 'Noto Sans KR', sans-serif;
      font-size: 0.84rem;
      color: var(--ink-pink);
    }

    .dossier-sheet {
      display: none;
      background: var(--bg-paper);
      border: 1px solid var(--line-hair);
      border-top: 2px solid var(--ink-pink);
      padding: 24px;
      position: relative;
      animation: sheetFlipIn 0.28s ease;
    }

    .dossier-sheet.active { display: block; }

    @keyframes sheetFlipIn {
      from { opacity: 0; transform: translateX(14px); }
      to { opacity: 1; transform: translateX(0); }
    }

    .dossier-sheet::before {
      content: attr(data-sheet-tag);
      position: absolute;
      top: -10px;
      right: 16px;
      background: var(--bg-void);
      border: 1px solid var(--line-strong);
      color: var(--ink-pink);
      font-family: 'Share Tech Mono', monospace;
      font-size: 0.72rem;
      padding: 0 8px;
    }

    .sheet-text-slot {
      background: var(--bg-void);
      border-left: 3px solid var(--ink-pink);
      padding: 16px 18px;
      white-space: pre-line;
      font-size: 0.98rem;
      color: var(--ink-white);
    }

    .sheet-controls {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-top: 18px;
      padding-top: 14px;
      border-top: 1px dashed var(--line-hair);
    }

    .sheet-btn {
      background: transparent;
      border: 1px solid var(--line-strong);
      color: var(--ink-white);
      font-family: 'Share Tech Mono', 'Noto Sans KR', sans-serif;
      font-size: 0.86rem;
      padding: 8px 18px;
      transition: 0.2s;
    }

    .sheet-btn:hover:not(:disabled) {
      background: var(--ink-pink);
      border-color: var(--ink-pink);
      color: #fff;
    }

    .sheet-btn:disabled { opacity: 0.28; }

    /* ================= 클릭 해독(모자이크/검열 해제) ================= */
    .redacted {
      display: inline-block;
      background: repeating-linear-gradient(
        -45deg,
        #231218,
        #231218 5px,
        #3a1623 5px,
        #3a1623 10px
      );
      color: transparent;
      border: 1px dashed var(--ink-pink);
      padding: 1px 12px;
      margin: 0 2px;
      border-radius: 2px;
      user-select: none;
      position: relative;
      transition: all 0.3s ease;
    }

    .redacted::after {
      content: "CLICK TO DECRYPT";
      position: absolute;
      inset: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: 'Share Tech Mono', monospace;
      font-size: 0.68rem;
      color: var(--ink-pink);
      white-space: nowrap;
    }

    .redacted.revealed {
      background: rgba(242, 27, 92, 0.16);
      color: var(--ink-white);
      border: 1px solid var(--ink-pink);
      user-select: text;
      animation: decryptFlash 0.4s ease;
    }

    .redacted.revealed::after { display: none; }

    @keyframes decryptFlash {
      0% { background: var(--ink-pink); color: #fff; transform: scale(1.03); }
      100% { background: rgba(242, 27, 92, 0.16); color: var(--ink-white); transform: scale(1); }
    }

    /* ================= 사원증 & 기업 카드 (감시 프로필 레이아웃 스타일) ================= */
    .id-card {
      background: var(--bg-card);
      border: 1px solid var(--line-hair);
      margin-bottom: 8px;
      overflow: hidden;
    }

    .id-card-header {
      background: rgba(242, 27, 92, 0.1);
      border-bottom: 1px solid var(--line-hair);
      padding: 10px 18px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-family: 'Share Tech Mono', monospace;
      font-size: 0.84rem;
    }

    .corp-badge { color: var(--ink-pink); font-weight: 700; letter-spacing: 1.5px; }
    .clearance-badge {
      background: var(--ink-pink);
      color: #fff;
      padding: 2px 10px;
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 1px;
    }

    .id-card-body {
      display: flex;
      flex-direction: row;
      padding: 20px;
      gap: 24px;
    }

    .id-photo-box {
      width: 210px;
      height: 255px;
      flex-shrink: 0;
      border: 1px solid var(--line-hair);
      background: var(--bg-void);
      position: relative;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    /* 좌상단·우하단 감시 코너 브래킷 */
    .id-photo-box::before,
    .id-photo-box::after {
      content: "";
      position: absolute;
      width: 14px;
      height: 14px;
      z-index: 10;
      pointer-events: none;
    }

    .id-photo-box::before {
      top: 8px;
      left: 8px;
      border-top: 2px solid var(--ink-pink);
      border-left: 2px solid var(--ink-pink);
    }

    .id-photo-box::after {
      bottom: 8px;
      right: 8px;
      border-bottom: 2px solid var(--ink-pink);
      border-right: 2px solid var(--ink-pink);
    }

    .id-photo-box img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .id-details {
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .id-row {
      display: grid;
      grid-template-columns: 130px 1fr;
      padding: 8px 0;
      border-bottom: 1px solid var(--line-hair);
      font-size: 0.94rem;
    }

    .id-label {
      font-family: 'Share Tech Mono', monospace;
      color: var(--ink-gray);
      font-size: 0.8rem;
    }

    .id-val { color: var(--ink-white); }

    .id-note {
      margin-top: 12px;
      padding: 12px 14px;
      background: rgba(242, 27, 92, 0.06);
      border-left: 3px solid var(--ink-pink);
      font-size: 0.9rem;
      color: #d5d5dc;
      white-space: pre-line;
    }

    .barcode {
      margin-top: 10px;
      font-family: 'Share Tech Mono', monospace;
      font-size: 0.72rem;
      color: var(--ink-gray);
      letter-spacing: 3px;
      text-align: right;
    }

    /* ================= CH.05 기밀문서 2단계 인증 ================= */
    .lock-panel {
      background: var(--bg-card);
      border: 1px solid var(--line-strong);
      padding: 38px 22px;
      text-align: center;
      margin: 14px 0;
    }

    .lock-icon {
      font-family: 'Share Tech Mono', monospace;
      font-size: 1.35rem;
      color: var(--ink-pink);
      margin-bottom: 10px;
    }

    .pass-input {
      background: var(--bg-void);
      border: 1px solid var(--line-strong);
      color: var(--ink-white);
      font-family: 'Share Tech Mono', monospace;
      font-size: 1.2rem;
      padding: 10px 16px;
      width: 190px;
      text-align: center;
      letter-spacing: 5px;
      margin: 14px 8px;
      outline: none;
    }

    .pass-input:focus {
      border-color: var(--ink-pink);
    }

    .unlock-btn {
      background: var(--ink-pink);
      border: none;
      color: #fff;
      font-family: 'Share Tech Mono', 'Noto Sans KR', sans-serif;
      font-size: 0.92rem;
      font-weight: 700;
      padding: 11px 22px;
      letter-spacing: 1px;
    }

    .scanning-panel {
      display: none;
      background: var(--bg-card);
      border: 1px solid var(--ink-pink);
      padding: 40px 22px;
      text-align: center;
      margin: 14px 0;
    }

    .scan-text {
      font-family: 'Orbitron', 'Noto Sans KR', sans-serif;
      font-size: 1.25rem;
      color: var(--ink-pink);
      letter-spacing: 2px;
      animation: pulseBlink 0.7s infinite alternate;
    }

    @keyframes pulseBlink {
      from { opacity: 0.45; }
      to { opacity: 1; }
    }

    .scan-bar-track {
      width: 100%;
      max-width: 400px;
      height: 8px;
      background: var(--bg-void);
      border: 1px solid var(--line-hair);
      margin: 18px auto 10px;
      overflow: hidden;
    }

    .scan-bar-fill {
      width: 0%;
      height: 100%;
      background: var(--ink-pink);
      transition: width 1.6s ease-in-out;
    }

    .confirm-modal-box {
      display: none;
      background: var(--bg-card);
      border: 1px solid var(--warn-amber);
      border-top: 3px solid var(--warn-amber);
      padding: 34px 22px;
      text-align: center;
      margin: 14px 0;
    }

    .confirm-title {
      font-size: 1.32rem;
      font-weight: 700;
      color: var(--warn-amber);
      margin-bottom: 10px;
    }

    .confirm-btn-group {
      display: flex;
      justify-content: center;
      gap: 14px;
      margin-top: 20px;
      flex-wrap: wrap;
    }

    .btn-confirm-yes {
      background: var(--ink-pink);
      color: #fff;
      border: none;
      font-weight: 700;
      padding: 10px 24px;
      font-family: 'Share Tech Mono', 'Noto Sans KR', sans-serif;
    }

    .btn-confirm-no {
      background: transparent;
      color: var(--ink-gray);
      border: 1px solid var(--line-hair);
      padding: 10px 24px;
      font-family: 'Share Tech Mono', 'Noto Sans KR', sans-serif;
    }

    /* 하단 챕터 이동 */
    .chapter-footer {
      display: flex;
      justify-content: space-between;
      margin-top: 32px;
      padding-top: 18px;
      border-top: 1px solid var(--line-hair);
    }

    .nav-arrow {
      background: transparent;
      border: 1px solid var(--line-hair);
      color: var(--ink-white);
      padding: 10px 20px;
      font-family: 'Share Tech Mono', 'Noto Sans KR', sans-serif;
      font-size: 0.88rem;
      transition: 0.2s;
    }

    .nav-arrow:hover {
      border-color: var(--ink-pink);
      background: var(--ink-pink);
      color: #fff;
    }

    .img-fallback {
      width: 100%;
      height: 100%;
      min-height: 105px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      background: repeating-linear-gradient(45deg, #0d0d0f, #0d0d0f 8px, #151519 8px, #151519 16px);
      color: var(--ink-gray);
      font-family: 'Share Tech Mono', monospace;
      font-size: 0.74rem;
      text-align: center;
      padding: 8px;
    }

    /* 언어별 표시 제어 */
    [data-lang] { display: none; }
    body.lang-ko [data-lang="ko"] { display: block; }
    body.lang-en [data-lang="en"] { display: block; }
    body.lang-ja [data-lang="ja"] { display: block; }

    body.lang-ko span[data-lang="ko"],
    body.lang-en span[data-lang="en"],
    body.lang-ja span[data-lang="ja"] {
      display: inline;
    }

    @media (max-width: 820px) {
      .hud-barcode, .right-vertical-rail { display: none; }
      .left-chapter-rail {
        width: 66px;
        padding: 18px 0;
      }
      .main-workspace {
        padding: 24px 18px 80px;
      }
      .dossier-header {
        flex-direction: column;
        text-align: center;
      }
      .main-title { font-size: 1.65rem; }
      .id-card-body { flex-direction: column; align-items: center; }
      .id-photo-box { width: 195px; height: 235px; }
      .id-details { width: 100%; }
    }
  </style>
</head>
<body class="lang-ko">

  <!-- 빈 공간 치지직 노이즈 & 지지직 전환 오버레이 -->
  <div class="ambient-static"></div>
  <div id="glitch-overlay"></div>

  <!-- 감시망 붉은 십자 조준경 -->
  <div id="crosshair-cursor">
    <div class="ch-ring"></div>
    <div class="ch-line-h"></div>
    <div class="ch-line-v"></div>
    <div class="ch-coords" id="cursor-coords">X:0000 Y:0000</div>
  </div>

  <!-- ================= 초반 타자기 글자 + 중앙 회사 로고 + ID/PW 로그인 ================= -->
  <div id="auth-gate">
    <div class="auth-card">
      <div class="typewriter-box" id="typewriter-target"></div>

      <div class="center-logo-wrap">
        <img id="gate-logo-img" src="company_logo.png" alt="CENTER COMPANY LOGO" onerror="handleImgError(this, 'company_logo.png')">
        <label class="upload-photo-btn">
          📁 사진 선택
          <input type="file" accept="image/*" style="display:none;" onchange="loadLocalPhoto(this, 'gate-logo-img', 'org-logo-img')">
        </label>
      </div>

      <div class="login-form-group">
        <input type="text" id="login-id" class="login-input" placeholder="AGENT ID (예: admin)" onkeydown="if(event.key==='Enter') submitLogin()">
        <input type="password" id="login-pw" class="login-input" placeholder="PASSWORD (예: 2099)" onkeydown="if(event.key==='Enter') submitLogin()">
        <button class="login-submit-btn" onclick="submitLogin()">확인 // CONNECT</button>
      </div>

      <div class="login-error" id="login-error"></div>
      <div class="login-hint">TEST ACCESS -> ID: admin / PW: 2099</div>
    </div>
  </div>

  <!-- 로그인 직후 사원증 인식 애니메이션 -->
  <div id="id-scan-overlay">
    <div class="id-scan-card">
      <div class="laser-beam"></div>
      <div style="font-family:'Share Tech Mono',monospace; color:var(--ink-pink); font-size:0.8rem; letter-spacing:2px;">SURVEILLANCE AUTHENTICATION</div>
      <div class="id-scan-title">사원증 인식중....</div>
      <div class="id-scan-sub" id="scan-agent-label">AGENT ID VERIFYING...</div>
    </div>
  </div>

  <!-- ================= 메인 아카이브 ================= -->
  <div class="layout-wrapper">
    <!-- 상단 감시 HUD 바 -->
    <div class="hud-topbar">
      <div class="hud-top-left">
        <span class="live-dot"></span>
        <span class="hud-brand">ARCHIVE // SURVEILLANCE NET</span>
        <span class="hud-barcode">|||| | ||| || |||| | |||</span>
      </div>
      <div class="hud-top-right">
        <span class="hud-clock" id="hud-clock">2026.12.15</span>
        <div class="lang-switcher">
          <button class="lang-btn active" onclick="setLang('ko', this)">KR</button>
          <button class="lang-btn" onclick="setLang('en', this)">EN</button>
          <button class="lang-btn" onclick="setLang('ja', this)">JP</button>
        </div>
        <span class="hud-log-pill" id="status-toast">LOG: READY</span>
      </div>
    </div>

    <div class="hud-body">
      <!-- 좌측 세로 챕터 레일 (01 ~ 05) -->
      <nav class="left-chapter-rail">
        <button class="tab-btn active" onclick="openChapter(0)">
          <span class="ch-num">01</span>
          <span class="ch-sub">
            <span data-lang="ko">세계관</span>
            <span data-lang="en">WORLD</span>
            <span data-lang="ja">世界観</span>
          </span>
        </button>
        <button class="tab-btn" onclick="openChapter(1)">
          <span class="ch-num">02</span>
          <span class="ch-sub">
            <span data-lang="ko">기업</span>
            <span data-lang="en">CORP</span>
            <span data-lang="ja">企業</span>
          </span>
        </button>
        <button class="tab-btn" onclick="openChapter(2)">
          <span class="ch-num">03</span>
          <span class="ch-sub">
            <span data-lang="ko">사원증</span>
            <span data-lang="en">ID</span>
            <span data-lang="ja">社員証</span>
          </span>
        </button>
        <button class="tab-btn" onclick="openChapter(3)">
          <span class="ch-num">04</span>
          <span class="ch-sub">
            <span data-lang="ko">규칙</span>
            <span data-lang="en">RULES</span>
            <span data-lang="ja">規則</span>
          </span>
        </button>
        <button class="tab-btn locked-tab" onclick="openChapter(4)">
          <span class="ch-num">05</span>
          <span class="ch-sub">
            <span data-lang="ko">기밀사항</span>
            <span data-lang="en">CLASSIFIED</span>
            <span data-lang="ja">機密事項</span>
          </span>
        </button>
      </nav>

      <!-- 메인 콘텐츠 영역 -->
      <main class="main-workspace">
        <header class="dossier-header">
          <div class="org-logo-box">
            <img id="org-logo-img" src="company_logo.png" alt="COMPANY LOGO" onerror="handleImgError(this, 'company_logo.png')">
            <label class="upload-photo-btn">
              📁 사진 선택
              <input type="file" accept="image/*" style="display:none;" onchange="loadLocalPhoto(this, 'org-logo-img', 'gate-logo-img')">
            </label>
          </div>
          <div>
            <div class="header-kicker">SUBJECT ARCHIVE // DISPATCH SCHEDULED</div>
            <h1 class="main-title">세온그룹 이사회</h1>
            <p class="sub-desc">
              <span data-lang="ko">(대사없음)</span>
              <span data-lang="en">(대사없음)</span>
              <span data-lang="ja">(대사없음)</span>
            </p>
          </div>
        </header>


        <!-- =========================================================
             [CHAPTER 01] 세계관 단계별 서술 (글자칸 위 사진칸 없음 / 봉투 찢기 -> 서류 5장)
             ========================================================= -->
        <section class="chapter-content active" id="ch-0">
          <h2 class="section-header"><span class="tag-pink">CH.01 //</span> WORLD STAGES DOSSIER</h2>

          <div class="envelope-box" id="env-ch0" onclick="ripEnvelope('ch0')">
            <div class="envelope-stamp">SEALED DOSSIER // CH.01 (5 SHEETS)</div>
            <div class="envelope-title">
              <span data-lang="ko">세계관 단계 서류봉투</span>
              <span data-lang="en">WORLD STAGES ENVELOPE</span>
              <span data-lang="ja">世界観段階の封筒</span>
            </div>
            <p style="color:var(--ink-gray); font-size:0.9rem;">
              <span data-lang="ko">클릭하여 봉투를 찢고 1단계~5단계 서류를 꺼냅니다.</span>
              <span data-lang="en">Click to tear open the envelope and pull out sheets 1 to 5.</span>
              <span data-lang="ja">クリックして封筒を破り、第1〜第5段階の書類を取り出します。</span>
            </p>
            <div class="envelope-cta">TEAR OPEN // 봉투 찢기</div>
          </div>

          <div class="dossier-stack" id="stack-ch0">
            <div class="dossier-progress-bar">
              <span id="prog-ch0">SHEET 1 / 5</span>
              <span style="color:var(--ink-gray); font-size:0.78rem;">※ 서류를 다 읽으면 아래 '다음 서류' 버튼으로 넘기세요.</span>
            </div>

            <div class="dossier-sheet active" data-sheet-tag="STAGE 01 // SHEET 1 OF 5">
              <div class="sheet-text-slot">
                <div data-lang="ko">(대사없음)</div>
                <div data-lang="en">(대사없음)</div>
                <div data-lang="ja">(대사없음)</div>
              </div>
            </div>

            <div class="dossier-sheet" data-sheet-tag="STAGE 02 // SHEET 2 OF 5">
              <div class="sheet-text-slot">
                <div data-lang="ko">(대사없음)</div>
                <div data-lang="en">(대사없음)</div>
                <div data-lang="ja">(대사없음)</div>
              </div>
            </div>

            <div class="dossier-sheet" data-sheet-tag="STAGE 03 // SHEET 3 OF 5">
              <div class="sheet-text-slot">
                <div data-lang="ko">(대사없음)</div>
                <div data-lang="en">(대사없음)</div>
                <div data-lang="ja">(대사없음)</div>
              </div>
            </div>

            <div class="dossier-sheet" data-sheet-tag="STAGE 04 // SHEET 4 OF 5">
              <div class="sheet-text-slot">
                <div data-lang="ko">(대사없음)</div>
                <div data-lang="en">(대사없음)</div>
                <div data-lang="ja">(대사없음)</div>
              </div>
            </div>

            <div class="dossier-sheet" data-sheet-tag="STAGE 05 // SHEET 5 OF 5">
              <div class="sheet-text-slot">
                <div data-lang="ko">(대사없음)</div>
                <div data-lang="en">(대사없음)</div>
                <div data-lang="ja">(대사없음)</div>
              </div>
            </div>

            <div class="sheet-controls">
              <button class="sheet-btn" id="prev-ch0" onclick="turnSheet('ch0', -1)">&lt; 이전 서류</button>
              <button class="sheet-btn" id="next-ch0" onclick="turnSheet('ch0', 1)">다음 서류 &gt;</button>
            </div>
          </div>

          <div class="chapter-footer">
            <span></span>
            <button class="nav-arrow" onclick="openChapter(1)">NEXT: CH.02 &gt;</button>
          </div>
        </section>


        <!-- =========================================================
             [CHAPTER 02] 기업/세력 (봉투 찢기 -> 기업 카드 서류 3장)
             ========================================================= -->
        <section class="chapter-content" id="ch-1">
          <h2 class="section-header"><span class="tag-pink">CH.02 //</span> CORPORATIONS DOSSIER</h2>

          <div class="envelope-box" id="env-ch1" onclick="ripEnvelope('ch1')">
            <div class="envelope-stamp">SEALED DOSSIER // CH.02 (3 SHEETS)</div>
            <div class="envelope-title">
              <span data-lang="ko">기업 및 세력 서류봉투</span>
              <span data-lang="en">CORPORATIONS ENVELOPE</span>
              <span data-lang="ja">企業・勢力ファイルの封筒</span>
            </div>
            <p style="color:var(--ink-gray); font-size:0.9rem;">
              <span data-lang="ko">클릭하여 봉투를 찢고 각 기업 서류를 한 장씩 확인합니다.</span>
              <span data-lang="en">Click to tear open and flip through each corporation sheet.</span>
              <span data-lang="ja">クリックして封筒を破り、各企業の書類をめくります。</span>
            </p>
            <div class="envelope-cta">TEAR OPEN // 봉투 찢기</div>
          </div>

          <div class="dossier-stack" id="stack-ch1">
            <div class="dossier-progress-bar">
              <span id="prog-ch1">SHEET 1 / 3</span>
              <span style="color:var(--ink-gray); font-size:0.78rem;">※ 서류를 확인한 뒤 다음 장으로 넘기세요.</span>
            </div>

            <div class="dossier-sheet active" data-sheet-tag="CORP DOSSIER // 01 / 03">
              <div class="id-card">
                <div class="id-card-header">
                  <span class="corp-badge">CORPORATION // CORP-01</span>
                  <span class="clearance-badge">TIER-1</span>
                </div>
                <div class="id-card-body">
                  <div class="id-photo-box">
                    <img id="corp-photo-1" src="corp_01.png" alt="CORP 1" onerror="handleImgError(this, 'corp_01.png')">
                    <label class="upload-photo-btn">
                      📁 사진 선택
                      <input type="file" accept="image/*" style="display:none;" onchange="loadLocalPhoto(this, 'corp-photo-1')">
                    </label>
                  </div>
                  <div class="id-details">
                    <div>
                      <div class="id-row"><span class="id-label">CORP NAME</span><span class="id-val">(대사없음)</span></div>
                      <div class="id-row"><span class="id-label">HEADQUARTERS</span><span class="id-val">(대사없음)</span></div>
                      <div class="id-row"><span class="id-label">FIELD</span><span class="id-val">(대사없음)</span></div>
                      <div class="id-row"><span class="id-label">CLASSIFIED</span><span class="id-val"><span class="redacted" onclick="decryptText(this)">(대사없음)</span></span></div>
                    </div>
                    <div class="id-note">
                      <div data-lang="ko">(대사없음)</div>
                      <div data-lang="en">(대사없음)</div>
                      <div data-lang="ja">(대사없음)</div>
                    </div>
                    <div class="barcode">|||| | ||| || |||| | CORP-01</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="dossier-sheet" data-sheet-tag="CORP DOSSIER // 02 / 03">
              <div class="id-card">
                <div class="id-card-header">
                  <span class="corp-badge">CORPORATION // CORP-02</span>
                  <span class="clearance-badge">TIER-2</span>
                </div>
                <div class="id-card-body">
                  <div class="id-photo-box">
                    <img id="corp-photo-2" src="corp_02.png" alt="CORP 2" onerror="handleImgError(this, 'corp_02.png')">
                    <label class="upload-photo-btn">
                      📁 사진 선택
                      <input type="file" accept="image/*" style="display:none;" onchange="loadLocalPhoto(this, 'corp-photo-2')">
                    </label>
                  </div>
                  <div class="id-details">
                    <div>
                      <div class="id-row"><span class="id-label">CORP NAME</span><span class="id-val">(대사없음)</span></div>
                      <div class="id-row"><span class="id-label">HEADQUARTERS</span><span class="id-val">(대사없음)</span></div>
                      <div class="id-row"><span class="id-label">FIELD</span><span class="id-val">(대사없음)</span></div>
                      <div class="id-row"><span class="id-label">CLASSIFIED</span><span class="id-val"><span class="redacted" onclick="decryptText(this)">(대사없음)</span></span></div>
                    </div>
                    <div class="id-note">
                      <div data-lang="ko">(대사없음)</div>
                      <div data-lang="en">(대사없음)</div>
                      <div data-lang="ja">(대사없음)</div>
                    </div>
                    <div class="barcode">|| |||| | || ||| |||| | CORP-02</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="dossier-sheet" data-sheet-tag="CORP DOSSIER // 03 / 03">
              <div class="id-card">
                <div class="id-card-header">
                  <span class="corp-badge">CORPORATION // CORP-03</span>
                  <span class="clearance-badge">TIER-3</span>
                </div>
                <div class="id-card-body">
                  <div class="id-photo-box">
                    <img id="corp-photo-3" src="corp_03.png" alt="CORP 3" onerror="handleImgError(this, 'corp_03.png')">
                    <label class="upload-photo-btn">
                      📁 사진 선택
                      <input type="file" accept="image/*" style="display:none;" onchange="loadLocalPhoto(this, 'corp-photo-3')">
                    </label>
                  </div>
                  <div class="id-details">
                    <div>
                      <div class="id-row"><span class="id-label">CORP NAME</span><span class="id-val">(대사없음)</span></div>
                      <div class="id-row"><span class="id-label">HEADQUARTERS</span><span class="id-val">(대사없음)</span></div>
                      <div class="id-row"><span class="id-label">FIELD</span><span class="id-val">(대사없음)</span></div>
                      <div class="id-row"><span class="id-label">CLASSIFIED</span><span class="id-val"><span class="redacted" onclick="decryptText(this)">(대사없음)</span></span></div>
                    </div>
                    <div class="id-note">
                      <div data-lang="ko">(대사없음)</div>
                      <div data-lang="en">(대사없음)</div>
                      <div data-lang="ja">(대사없음)</div>
                    </div>
                    <div class="barcode">||| | || |||| || | CORP-03</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="sheet-controls">
              <button class="sheet-btn" id="prev-ch1" onclick="turnSheet('ch1', -1)">&lt; 이전 서류</button>
              <button class="sheet-btn" id="next-ch1" onclick="turnSheet('ch1', 1)">다음 서류 &gt;</button>
            </div>
          </div>

          <div class="chapter-footer">
            <button class="nav-arrow" onclick="openChapter(0)">&lt; PREV: CH.01</button>
            <button class="nav-arrow" onclick="openChapter(2)">NEXT: CH.03 &gt;</button>
          </div>
        </section>


        <!-- =========================================================
             [CHAPTER 03] 인물 사원증 (봉투 찢기 -> 사원증 서류 3장)
             ========================================================= -->
        <section class="chapter-content" id="ch-2">
          <h2 class="section-header"><span class="tag-pink">CH.03 //</span> PERSONNEL ID DOSSIER</h2>

          <div class="envelope-box" id="env-ch2" onclick="ripEnvelope('ch2')">
            <div class="envelope-stamp">SEALED DOSSIER // CH.03 (3 SHEETS)</div>
            <div class="envelope-title">
              <span data-lang="ko">인물 사원증 서류봉투</span>
              <span data-lang="en">PERSONNEL ID ENVELOPE</span>
              <span data-lang="ja">人物社員証の封筒</span>
            </div>
            <p style="color:var(--ink-gray); font-size:0.9rem;">
              <span data-lang="ko">클릭하여 봉투를 찢고 등장인물 사원증 3장을 차례로 넘겨보세요.</span>
              <span data-lang="en">Click to tear open and flip through the 3 personnel ID sheets.</span>
              <span data-lang="ja">クリックして封筒を破り、3枚の社員証書類をめくります。</span>
            </p>
            <div class="envelope-cta">TEAR OPEN // 봉투 찢기</div>
          </div>

          <div class="dossier-stack" id="stack-ch2">
            <div class="dossier-progress-bar">
              <span id="prog-ch2">SHEET 1 / 3</span>
              <span style="color:var(--ink-gray); font-size:0.78rem;">※ 검열 칸은 클릭해 해독할 수 있습니다.</span>
            </div>

            <div class="dossier-sheet active" data-sheet-tag="ID CARD // 01 / 03">
              <div class="id-card">
                <div class="id-card-header">
                  <span class="corp-badge">PERSONNEL // ID-001</span>
                  <span class="clearance-badge">ACTIVE</span>
                </div>
                <div class="id-card-body">
                  <div class="id-photo-box">
                    <img id="photo-1" src="emp_photo1.png" alt="ID 1" onerror="handleImgError(this, 'emp_photo1.png')">
                    <label class="upload-photo-btn">
                      📁 사진 선택
                      <input type="file" accept="image/*" style="display:none;" onchange="loadLocalPhoto(this, 'photo-1')">
                    </label>
                  </div>
                  <div class="id-details">
                    <div>
                      <div class="id-row"><span class="id-label">NAME</span><span class="id-val">(대사없음)</span></div>
                      <div class="id-row"><span class="id-label">CODE</span><span class="id-val">(대사없음)</span></div>
                      <div class="id-row"><span class="id-label">DIVISION</span><span class="id-val">(대사없음)</span></div>
                      <div class="id-row"><span class="id-label">CLASSIFIED 1</span><span class="id-val"><span class="redacted" onclick="decryptText(this)">(대사없음)</span></span></div>
                      <div class="id-row"><span class="id-label">CLASSIFIED 2</span><span class="id-val"><span class="redacted" onclick="decryptText(this)">(대사없음)</span></span></div>
                    </div>
                    <div class="id-note">
                      <div data-lang="ko">(대사없음)</div>
                      <div data-lang="en">(대사없음)</div>
                      <div data-lang="ja">(대사없음)</div>
                    </div>
                    <div class="barcode">|||| | ||| || |||| | ID-001</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="dossier-sheet" data-sheet-tag="ID CARD // 02 / 03">
              <div class="id-card">
                <div class="id-card-header">
                  <span class="corp-badge">PERSONNEL // ID-002</span>
                  <span class="clearance-badge">ACTIVE</span>
                </div>
                <div class="id-card-body">
                  <div class="id-photo-box">
                    <img id="photo-2" src="emp_photo2.png" alt="ID 2" onerror="handleImgError(this, 'emp_photo2.png')">
                    <label class="upload-photo-btn">
                      📁 사진 선택
                      <input type="file" accept="image/*" style="display:none;" onchange="loadLocalPhoto(this, 'photo-2')">
                    </label>
                  </div>
                  <div class="id-details">
                    <div>
                      <div class="id-row"><span class="id-label">NAME</span><span class="id-val">(대사없음)</span></div>
                      <div class="id-row"><span class="id-label">CODE</span><span class="id-val">(대사없음)</span></div>
                      <div class="id-row"><span class="id-label">DIVISION</span><span class="id-val">(대사없음)</span></div>
                      <div class="id-row"><span class="id-label">CLASSIFIED 1</span><span class="id-val"><span class="redacted" onclick="decryptText(this)">(대사없음)</span></span></div>
                      <div class="id-row"><span class="id-label">CLASSIFIED 2</span><span class="id-val"><span class="redacted" onclick="decryptText(this)">(대사없음)</span></span></div>
                    </div>
                    <div class="id-note">
                      <div data-lang="ko">(대사없음)</div>
                      <div data-lang="en">(대사없음)</div>
                      <div data-lang="ja">(대사없음)</div>
                    </div>
                    <div class="barcode">|| |||| | || ||| |||| | ID-002</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="dossier-sheet" data-sheet-tag="ID CARD // 03 / 03">
              <div class="id-card">
                <div class="id-card-header">
                  <span class="corp-badge">PERSONNEL // ID-003</span>
                  <span class="clearance-badge">ACTIVE</span>
                </div>
                <div class="id-card-body">
                  <div class="id-photo-box">
                    <img id="photo-3" src="emp_photo3.png" alt="ID 3" onerror="handleImgError(this, 'emp_photo3.png')">
                    <label class="upload-photo-btn">
                      📁 사진 선택
                      <input type="file" accept="image/*" style="display:none;" onchange="loadLocalPhoto(this, 'photo-3')">
                    </label>
                  </div>
                  <div class="id-details">
                    <div>
                      <div class="id-row"><span class="id-label">NAME</span><span class="id-val">(대사없음)</span></div>
                      <div class="id-row"><span class="id-label">CODE</span><span class="id-val">(대사없음)</span></div>
                      <div class="id-row"><span class="id-label">DIVISION</span><span class="id-val">(대사없음)</span></div>
                      <div class="id-row"><span class="id-label">CLASSIFIED 1</span><span class="id-val"><span class="redacted" onclick="decryptText(this)">(대사없음)</span></span></div>
                      <div class="id-row"><span class="id-label">CLASSIFIED 2</span><span class="id-val"><span class="redacted" onclick="decryptText(this)">(대사없음)</span></span></div>
                    </div>
                    <div class="id-note">
                      <div data-lang="ko">(대사없음)</div>
                      <div data-lang="en">(대사없음)</div>
                      <div data-lang="ja">(대사없음)</div>
                    </div>
                    <div class="barcode">||| || | |||| | ||| ID-003</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="sheet-controls">
              <button class="sheet-btn" id="prev-ch2" onclick="turnSheet('ch2', -1)">&lt; 이전 서류</button>
              <button class="sheet-btn" id="next-ch2" onclick="turnSheet('ch2', 1)">다음 서류 &gt;</button>
            </div>
          </div>

          <div class="chapter-footer">
            <button class="nav-arrow" onclick="openChapter(1)">&lt; PREV: CH.02</button>
            <button class="nav-arrow" onclick="openChapter(3)">NEXT: CH.04 &gt;</button>
          </div>
        </section>


        <!-- =========================================================
             [CHAPTER 04] 용어/규칙 (봉투 찢기 -> 서류 4장)
             ========================================================= -->
        <section class="chapter-content" id="ch-3">
          <h2 class="section-header"><span class="tag-pink">CH.04 //</span> SYSTEM & RULES DOSSIER</h2>

          <div class="envelope-box" id="env-ch3" onclick="ripEnvelope('ch3')">
            <div class="envelope-stamp">SEALED DOSSIER // CH.04 (4 SHEETS)</div>
            <div class="envelope-title">
              <span data-lang="ko">용어 및 규칙 서류봉투</span>
              <span data-lang="en">TERMINOLOGY & RULES ENVELOPE</span>
              <span data-lang="ja">用語・規則ファイルの封筒</span>
            </div>
            <p style="color:var(--ink-gray); font-size:0.9rem;">
              <span data-lang="ko">클릭하여 봉투를 찢고 4장의 시스템 서류를 넘겨보세요.</span>
              <span data-lang="en">Click to tear open and flip through the 4 system sheets.</span>
              <span data-lang="ja">クリックして封筒を破り、4枚のシステム書類をめくります。</span>
            </p>
            <div class="envelope-cta">TEAR OPEN // 봉투 찢기</div>
          </div>

          <div class="dossier-stack" id="stack-ch3">
            <div class="dossier-progress-bar">
              <span id="prog-ch3">SHEET 1 / 4</span>
              <span style="color:var(--ink-gray); font-size:0.78rem;">※ 서류 1~4장을 순차적으로 확인하세요.</span>
            </div>

            <div class="dossier-sheet active" data-sheet-tag="RULE SHEET // 01 OF 4">
              <div class="sheet-text-slot">
                <div data-lang="ko">(대사없음)</div>
                <div data-lang="en">(대사없음)</div>
                <div data-lang="ja">(대사없음)</div>
              </div>
            </div>

            <div class="dossier-sheet" data-sheet-tag="RULE SHEET // 02 OF 4">
              <div class="sheet-text-slot">
                <div data-lang="ko">(대사없음)</div>
                <div data-lang="en">(대사없음)</div>
                <div data-lang="ja">(대사없음)</div>
              </div>
            </div>

            <div class="dossier-sheet" data-sheet-tag="RULE SHEET // 03 OF 4">
              <div class="sheet-text-slot">
                <div data-lang="ko">(대사없음)</div>
                <div data-lang="en">(대사없음)</div>
                <div data-lang="ja">(대사없음)</div>
              </div>
            </div>

            <div class="dossier-sheet" data-sheet-tag="RULE SHEET // 04 OF 4">
              <div class="sheet-text-slot">
                <div data-lang="ko">(대사없음)</div>
                <div data-lang="en">(대사없음)</div>
                <div data-lang="ja">(대사없음)</div>
              </div>
            </div>

            <div class="sheet-controls">
              <button class="sheet-btn" id="prev-ch3" onclick="turnSheet('ch3', -1)">&lt; 이전 서류</button>
              <button class="sheet-btn" id="next-ch3" onclick="turnSheet('ch3', 1)">다음 서류 &gt;</button>
            </div>
          </div>

          <div class="chapter-footer">
            <button class="nav-arrow" onclick="openChapter(2)">&lt; PREV: CH.03</button>
            <button class="nav-arrow" onclick="openChapter(4)">NEXT: CH.05 &gt;</button>
          </div>
        </section>


        <!-- =========================================================
             [CHAPTER 05] 기밀문서 (사원증 인식중 -> 정말 열람하시겠습니까? -> 봉투 찢기 -> 기밀 서류 5장)
             ========================================================= -->
        <section class="chapter-content" id="ch-4">
          <h2 class="section-header"><span class="tag-pink">CH.05 //</span> TOP SECRET CLASSIFIED</h2>

          <div class="lock-panel" id="lock-screen">
            <div class="lock-icon">[ ACCESS DENIED // PASSCODE: 2099 ]</div>
            <p style="color:var(--ink-gray); font-size:0.95rem;">
              <span data-lang="ko">기밀 보안 코드를 입력하세요. (기본 코드: 2099)</span>
              <span data-lang="en">Enter classified passcode. (Default: 2099)</span>
              <span data-lang="ja">機密パスコードを入力してください。(初期コード: 2099)</span>
            </p>
            <div>
              <input type="password" id="secret-pass" class="pass-input" maxlength="4" placeholder="****" onkeydown="if(event.key==='Enter') startSecretScan()">
              <button class="unlock-btn" onclick="startSecretScan()">VERIFY</button>
            </div>
            <p id="pass-msg" style="color:var(--ink-pink); font-family:'Share Tech Mono',monospace; font-size:0.86rem; margin-top:10px;"></p>
          </div>

          <div class="scanning-panel" id="scanning-screen">
            <div class="scan-text">
              <span data-lang="ko">사원증 인식중....</span>
              <span data-lang="en">SCANNING ID CARD....</span>
              <span data-lang="ja">社員証を認識中....</span>
            </div>
            <div class="scan-bar-track">
              <div class="scan-bar-fill" id="scan-bar-fill"></div>
            </div>
            <p style="font-family:'Share Tech Mono',monospace; color:var(--ink-gray); font-size:0.82rem;">CHECKING LEVEL-5 CLEARANCE...</p>
          </div>

          <div class="confirm-modal-box" id="confirm-screen">
            <div class="confirm-title">
              <span data-lang="ko">⚠ 정말 열람하시겠습니까?</span>
              <span data-lang="en">⚠ DO YOU REALLY WANT TO VIEW THIS FILE?</span>
              <span data-lang="ja">⚠ 本当に閲覧しますか？</span>
            </div>
            <div class="confirm-btn-group">
              <button class="btn-confirm-yes" onclick="openSecretEnvelopeStage()">
                <span data-lang="ko">예 (YES)</span>
                <span data-lang="en">YES</span>
                <span data-lang="ja">はい (YES)</span>
              </button>
              <button class="btn-confirm-no" onclick="cancelSecretDoc()">
                <span data-lang="ko">아니오 (NO)</span>
                <span data-lang="en">NO</span>
                <span data-lang="ja">いいえ (NO)</span>
              </button>
            </div>
          </div>

          <div id="secret-envelope-stage" style="display:none;">
            <div class="envelope-box" id="env-ch4" onclick="ripEnvelope('ch4')">
              <div class="envelope-stamp">TOP SECRET ENVELOPE // 5 WORDS</div>
              <div class="envelope-title">
                <span data-lang="ko">1급 기밀 서류봉투</span>
                <span data-lang="en">TOP SECRET ENVELOPE</span>
                <span data-lang="ja">極秘書類の封筒</span>
              </div>
              <p style="color:var(--ink-gray); font-size:0.9rem;">
                <span data-lang="ko">클릭하여 기밀 봉투를 찢고 5개 기밀 서류를 차례로 넘깁니다.</span>
                <span data-lang="en">Click to tear open and flip through the 5 classified sheets.</span>
                <span data-lang="ja">クリックして極秘封筒を破り、5枚の機密書類をめくります。</span>
              </p>
              <div class="envelope-cta">TEAR OPEN // 봉투 찢기</div>
            </div>

            <div class="dossier-stack" id="stack-ch4">
              <div class="dossier-progress-bar">
                <span id="prog-ch4">SHEET 1 / 5</span>
                <span style="color:var(--ink-pink); font-size:0.78rem;">TOP SECRET // 5 CLASSIFIED SLOTS</span>
              </div>

              <div class="dossier-sheet active" data-sheet-tag="CLASSIFIED WORD // 01 OF 5">
                <div class="sheet-text-slot">
                  <div data-lang="ko">(대사없음) <span class="redacted" onclick="decryptText(this)">(대사없음)</span></div>
                  <div data-lang="en">(대사없음) <span class="redacted" onclick="decryptText(this)">(대사없음)</span></div>
                  <div data-lang="ja">(대사없음) <span class="redacted" onclick="decryptText(this)">(대사없음)</span></div>
                </div>
              </div>

              <div class="dossier-sheet" data-sheet-tag="CLASSIFIED WORD // 02 OF 5">
                <div class="sheet-text-slot">
                  <div data-lang="ko">(대사없음) <span class="redacted" onclick="decryptText(this)">(대사없음)</span></div>
                  <div data-lang="en">(대사없음) <span class="redacted" onclick="decryptText(this)">(대사없음)</span></div>
                  <div data-lang="ja">(대사없음) <span class="redacted" onclick="decryptText(this)">(대사없음)</span></div>
                </div>
              </div>

              <div class="dossier-sheet" data-sheet-tag="CLASSIFIED WORD // 03 OF 5">
                <div class="sheet-text-slot">
                  <div data-lang="ko">(대사없음) <span class="redacted" onclick="decryptText(this)">(대사없음)</span></div>
                  <div data-lang="en">(대사없음) <span class="redacted" onclick="decryptText(this)">(대사없음)</span></div>
                  <div data-lang="ja">(대사없음) <span class="redacted" onclick="decryptText(this)">(대사없음)</span></div>
                </div>
              </div>

              <div class="dossier-sheet" data-sheet-tag="CLASSIFIED WORD // 04 OF 5">
                <div class="sheet-text-slot">
                  <div data-lang="ko">(대사없음) <span class="redacted" onclick="decryptText(this)">(대사없음)</span></div>
                  <div data-lang="en">(대사없음) <span class="redacted" onclick="decryptText(this)">(대사없음)</span></div>
                  <div data-lang="ja">(대사없음) <span class="redacted" onclick="decryptText(this)">(대사없음)</span></div>
                </div>
              </div>

              <div class="dossier-sheet" data-sheet-tag="CLASSIFIED WORD // 05 OF 5">
                <div class="sheet-text-slot">
                  <div data-lang="ko">(대사없음) <span class="redacted" onclick="decryptText(this)">(대사없음)</span></div>
                  <div data-lang="en">(대사없음) <span class="redacted" onclick="decryptText(this)">(대사없음)</span></div>
                  <div data-lang="ja">(대사없음) <span class="redacted" onclick="decryptText(this)">(대사없음)</span></div>
                </div>
              </div>

              <div class="sheet-controls">
                <button class="sheet-btn" id="prev-ch4" onclick="turnSheet('ch4', -1)">&lt; 이전 서류</button>
                <button class="sheet-btn" id="next-ch4" onclick="turnSheet('ch4', 1)">다음 서류 &gt;</button>
              </div>
            </div>
          </div>

          <div class="chapter-footer">
            <button class="nav-arrow" onclick="openChapter(3)">&lt; PREV: CH.04</button>
            <button class="nav-arrow" onclick="openChapter(0)">FIRST: CH.01 ↺</button>
          </div>
        </section>
      </main>

      <!-- 우측 세로 레일 -->
      <aside class="right-vertical-rail">SURVEILLANCE FEED // DO NOT RECOVER</aside>
    </div>
  </div>

  <script>
    /* 1. 초반 타자기 글자 출력 */
    const typeLines = [
      "> CONNECTING TO SURVEILLANCE ARCHIVE...",
      "> ENTER AGENT CREDENTIALS TO ACCESS DOSSIERS."
    ];
    const typeTarget = document.getElementById('typewriter-target');
    let lineIdx = 0;
    let charIdx = 0;
    let currentText = "";

    function runTypewriter() {
      if (lineIdx >= typeLines.length) {
        typeTarget.innerHTML = currentText + '<span class="type-cursor"></span>';
        return;
      }
      const fullLine = typeLines[lineIdx];
      if (charIdx < fullLine.length) {
        currentText += fullLine[charIdx];
        typeTarget.innerHTML = currentText + '<span class="type-cursor"></span>';
        charIdx++;
        setTimeout(runTypewriter, 32);
      } else {
        currentText += "\n";
        lineIdx++;
        charIdx = 0;
        setTimeout(runTypewriter, 180);
      }
    }
    runTypewriter();

    /* 상단 시계 갱신 */
    function updateClock() {
      const clockEl = document.getElementById('hud-clock');
      if (!clockEl) return;
      const now = new Date();
      const pad = (n) => String(n).padStart(2, '0');
      clockEl.textContent =
        `${now.getFullYear()}.${pad(now.getMonth() + 1)}.${pad(now.getDate())} ` +
        `${pad(now.getHours())}:${pad(now.getMinutes())}:${pad(now.getSeconds())}`;
    }
    updateClock();
    setInterval(updateClock, 1000);

    /* 2. 로그인 제출 -> 사원증 인식중 애니메이션 -> 메인 진입 */
    function submitLogin() {
      const idVal = document.getElementById('login-id').value.trim();
      const pwVal = document.getElementById('login-pw').value.trim();
      const errEl = document.getElementById('login-error');

      if (!idVal || !pwVal) {
        errEl.textContent = "[ERROR] ID와 비밀번호를 입력하세요.";
        return;
      }
      if (idVal !== 'admin' || pwVal !== '2099') {
        errEl.textContent = "[DENIED] ID 또는 비밀번호가 일치하지 않습니다. (테스트: admin / 2099)";
        return;
      }

      errEl.textContent = "";
      document.getElementById('auth-gate').style.display = 'none';

      const scanOverlay = document.getElementById('id-scan-overlay');
      document.getElementById('scan-agent-label').textContent = `AGENT [${idVal.toUpperCase()}] BADGE SCANNING...`;
      scanOverlay.style.display = 'flex';

      setTimeout(() => {
        triggerGlitch(`LOG: AGENT ${idVal.toUpperCase()} AUTHENTICATED`);
        scanOverlay.style.opacity = '0';
        scanOverlay.style.transition = 'opacity 0.35s ease';
        setTimeout(() => {
          scanOverlay.style.display = 'none';
        }, 360);
      }, 1750);
    }

    /* 3. 지지직(글리치) 전환 연출 */
    function triggerGlitch(msg) {
      const overlay = document.getElementById('glitch-overlay');
      const toast = document.getElementById('status-toast');
      if (msg && toast) toast.textContent = msg;

      overlay.classList.remove('active');
      document.body.classList.remove('glitch-shake');
      void overlay.offsetWidth;
      overlay.classList.add('active');
      document.body.classList.add('glitch-shake');

      setTimeout(() => {
        overlay.classList.remove('active');
        document.body.classList.remove('glitch-shake');
      }, 380);
    }

    /* 4. 마우스 포인터 감시 붉은 조준경 */
    const crosshair = document.getElementById('crosshair-cursor');
    const coordsText = document.getElementById('cursor-coords');

    document.addEventListener('mousemove', (e) => {
      crosshair.style.left = e.clientX + 'px';
      crosshair.style.top = e.clientY + 'px';
      const x = String(Math.round(e.clientX)).padStart(4, '0');
      const y = String(Math.round(e.clientY)).padStart(4, '0');
      coordsText.textContent = `X:${x} Y:${y}`;
    });

    document.addEventListener('mouseover', (e) => {
      if (e.target.closest('button, label, input, a, .redacted, .envelope-box')) {
        crosshair.classList.add('lock-on');
      } else {
        crosshair.classList.remove('lock-on');
      }
    });

    /* 5. 언어 전환 (지지직 연출) */
    function setLang(lang, btn) {
      triggerGlitch(`LOG: LANG -> [${lang.toUpperCase()}]`);
      setTimeout(() => {
        document.body.className = document.body.className.replace(/\blang-\w+/g, '').trim() + ' lang-' + lang;
        document.querySelectorAll('.lang-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
      }, 120);
    }

    /* 6. 챕터 전환 (지지직 연출) */
    function openChapter(index) {
      triggerGlitch(`LOG: CHAPTER 0${index + 1} OPENED`);
      setTimeout(() => {
        const tabs = document.querySelectorAll('.tab-btn');
        const contents = document.querySelectorAll('.chapter-content');
        tabs.forEach((t, i) => t.classList.toggle('active', i === index));
        contents.forEach((c, i) => c.classList.toggle('active', i === index));
        window.scrollTo({ top: 0, behavior: 'smooth' });
      }, 120);
    }

    /* 7. 서류봉투 찢기 & 서류 순차 넘기기 */
    const sheetState = {
      ch0: 0,
      ch1: 0,
      ch2: 0,
      ch3: 0,
      ch4: 0
    };

    function ripEnvelope(key) {
      const env = document.getElementById('env-' + key);
      const stack = document.getElementById('stack-' + key);
      if (!env || !stack || env.classList.contains('ripping')) return;

      triggerGlitch(`LOG: ENVELOPE TORN [${key.toUpperCase()}]`);
      env.classList.add('ripping');

      setTimeout(() => {
        env.style.display = 'none';
        stack.classList.add('active');
        sheetState[key] = 0;
        renderSheet(key);
      }, 620);
    }

    function turnSheet(key, delta) {
      const stack = document.getElementById('stack-' + key);
      const sheets = stack.querySelectorAll('.dossier-sheet');
      const nextIdx = sheetState[key] + delta;
      if (nextIdx < 0 || nextIdx >= sheets.length) return;

      triggerGlitch(`LOG: SHEET ${nextIdx + 1}/${sheets.length}`);
      sheetState[key] = nextIdx;
      renderSheet(key);
    }

    function renderSheet(key) {
      const stack = document.getElementById('stack-' + key);
      const sheets = stack.querySelectorAll('.dossier-sheet');
      const prog = document.getElementById('prog-' + key);
      const prevBtn = document.getElementById('prev-' + key);
      const nextBtn = document.getElementById('next-' + key);

      sheets.forEach((s, idx) => s.classList.toggle('active', idx === sheetState[key]));
      if (prog) prog.textContent = `SHEET ${sheetState[key] + 1} / ${sheets.length}`;
      if (prevBtn) prevBtn.disabled = sheetState[key] === 0;
      if (nextBtn) nextBtn.disabled = sheetState[key] === sheets.length - 1;
    }

    /* 8. 클릭 해독(검열 해제) */
    function decryptText(el) {
      if (el.classList.contains('revealed')) return;
      el.classList.add('revealed');
    }

    /* 9. 모든 사진 칸 공통 파일 불러오기 */
    function loadLocalPhoto(input, primaryId, syncId) {
      if (input.files && input.files[0]) {
        const reader = new FileReader();
        reader.onload = function(e) {
          [primaryId, syncId].forEach(id => {
            if (!id) return;
            const img = document.getElementById(id);
            if (!img) return;
            const fallback = img.parentElement.querySelector('.img-fallback');
            if (fallback) fallback.remove();
            img.src = e.target.result;
            img.style.display = 'block';
          });
          triggerGlitch('LOG: IMAGE LOADED');
        };
        reader.readAsDataURL(input.files[0]);
      }
    }

    /* 10. CH.05 기밀문서 인증 -> 사원증 인식중 -> 정말 열람하시겠습니까? -> 봉투 오픈 */
    function startSecretScan() {
      const pass = document.getElementById('secret-pass').value.trim();
      const msg = document.getElementById('pass-msg');

      if (pass !== '2099') {
        triggerGlitch('ERROR: WRONG PASSCODE');
        msg.textContent = "[ERROR] 보안 코드가 틀렸습니다. (기본: 2099)";
        return;
      }

      msg.textContent = "";
      triggerGlitch('LOG: SCANNING ID FOR CLASSIFIED...');
      document.getElementById('lock-screen').style.display = 'none';

      const scanScreen = document.getElementById('scanning-screen');
      const fill = document.getElementById('scan-bar-fill');
      scanScreen.style.display = 'block';
      fill.style.width = '0%';

      setTimeout(() => { fill.style.width = '100%'; }, 50);

      setTimeout(() => {
        triggerGlitch('WARNING: CONFIRM ACCESS');
        scanScreen.style.display = 'none';
        document.getElementById('confirm-screen').style.display = 'block';
      }, 1800);
    }

    function openSecretEnvelopeStage() {
      triggerGlitch('LOG: CLASSIFIED ENVELOPE READY');
      document.getElementById('confirm-screen').style.display = 'none';
      document.getElementById('secret-envelope-stage').style.display = 'block';
    }

    function cancelSecretDoc() {
      triggerGlitch('LOG: ABORTED');
      document.getElementById('confirm-screen').style.display = 'none';
      document.getElementById('lock-screen').style.display = 'block';
      document.getElementById('secret-pass').value = '';
    }

    /* 11. 이미지 미등록 대체 박스 */
    function handleImgError(imgElement, fileName) {
      const parent = imgElement.parentElement;
      if (parent.querySelector('.img-fallback')) return;
      const fallback = document.createElement('div');
      fallback.className = 'img-fallback';
      fallback.innerHTML = `[ NO IMAGE ]<br><span style="color:#f21b5c; margin-top:4px;">${fileName}</span>`;
      imgElement.style.display = 'none';
      parent.insertBefore(fallback, imgElement);
    }
  </script>
</body>
</html>
