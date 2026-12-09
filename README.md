# social-class-1

    }

    .section-tag {
      display: inline-block;
      background: var(--jade-light);
      color: var(--jade-dark);
      font-weight: 800;
      font-size: 0.9rem;
      padding: 4px 12px;
      border-radius: 99px;
      margin-bottom: 4px;
    }

    .section-title {
      font-size: 1.75rem;
      font-weight: 900;
      color: var(--ocean-deep);
      letter-spacing: 0.5px;
    }

    /* 探究問題橫幅 */
    .inquiry-banner {
      background: linear-gradient(135deg, #FFFBEB 0%, var(--amber-light) 100%);
      border: 2px solid #F59E0B;
      border-radius: var(--radius-md);
      padding: 14px 20px;
      margin-bottom: 20px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      box-shadow: var(--shadow-sm);
    }

    .inquiry-text {
      font-size: 1.32rem;
      font-weight: 800;
      color: #78350F;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    /* 教學步驟分頁標籤 (1.5分 / 2.5分 / 1分) */
    .step-pills {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 18px;
    }

    .step-pill {
      background: var(--bg-card);
      border: 2px solid var(--border-soft);
      color: var(--ink-muted);
      padding: 10px 18px;
      border-radius: 12px;
      font-size: 1.05rem;
      font-weight: 800;
      cursor: pointer;
      transition: all 0.2s;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .step-pill:hover {
      border-color: var(--ocean-mid);
      color: var(--ocean-deep);
    }

    .step-pill.active {
      background: var(--ocean-deep);
      border-color: var(--ocean-deep);
      color: #FFFFFF;
      box-shadow: var(--shadow-sm);
    }

    .step-pill .time-chip {
      background: rgba(255,255,255,0.2);
      padding: 2px 8px;
      border-radius: 6px;
      font-size: 0.85rem;
    }

    .step-pill:not(.active) .time-chip {
      background: #F1F5F9;
      color: var(--ink-muted);
    }

    /* 網格佈局 */
    .grid-2 {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 20px;
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 20px;
    }

    @media (max-width: 960px) {
      .grid-2, .grid-3 {
        grid-template-columns: 1fr;
      }
    }

    .card {
      background: var(--bg-card);
      border-radius: var(--radius-lg);
      padding: 22px;
      box-shadow: var(--shadow-sm);
      border: 1px solid #E2E8F0;
    }

    .card-title {
      font-size: 1.3rem;
      font-weight: 800;
      color: var(--ocean-deep);
      margin-bottom: 12px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    /* 單元小結卡片 */
    .summary-box {
      background: linear-gradient(135deg, var(--jade-dark) 0%, var(--jade-primary) 100%);
      color: #FFFFFF;
      border-radius: var(--radius-lg);
      padding: 24px 28px;
      box-shadow: var(--shadow-md);
      position: relative;
      overflow: hidden;
    }

    .summary-box h3 {
      font-size: 1.45rem;
      margin-bottom: 10px;
      color: #A7F3D0;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .summary-box p {
      font-size: 1.25rem;
      line-height: 1.7;
      font-weight: 600;
    }

    /* 隱藏答案 / 留白揭曉卡片 */
    .reveal-wrapper {
      margin-top: 14px;
    }

    .reveal-btn {
      background: var(--jade-primary);
      color: #FFFFFF;
      border: none;
      padding: 10px 18px;
      border-radius: 10px;
      font-size: 1.05rem;
      font-weight: 700;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      box-shadow: var(--shadow-sm);
      transition: transform 0.15s, background 0.2s;
    }

    .reveal-btn:hover {
      background: var(--jade-dark);
      transform: translateY(-1px);
    }

    .reveal-content {
      display: none;
      margin-top: 12px;
      background: var(--jade-light);
      border-left: 5px solid var(--jade-primary);
      padding: 14px 18px;
      border-radius: 10px;
      color: var(--jade-dark);
      font-size: 1.12rem;
      font-weight: 700;
      animation: fadeSlideIn 0.25s ease;
    }

    .reveal-content.shown {
      display: block;
    }

    /* ==========================================================================
       4. 封面頁專屬樣式 (Slide 0: Overview)
       ========================================================================== */
    .hero-banner {
      background: linear-gradient(135deg, var(--ocean-deep) 0%, #163E63 55%, var(--jade-dark) 100%);
      color: #FFFFFF;
      border-radius: 24px;
      padding: 40px 36px;
      box-shadow: var(--shadow-lg);
      position: relative;
      overflow: hidden;
      margin-bottom: 24px;
    }

    .hero-badge {
      display: inline-block;
      background: rgba(255, 255, 255, 0.16);
      border: 1px solid rgba(255, 255, 255, 0.35);
      padding: 6px 16px;
      border-radius: 99px;
      font-size: 0.98rem;
      font-weight: 700;
      color: #A7F3D0;
      margin-bottom: 14px;
    }

    .hero-title {
      font-size: 2.5rem;
      font-weight: 900;
      line-height: 1.25;
      margin-bottom: 12px;
      letter-spacing: 0.5px;
    }

    .hero-subtitle {
      font-size: 1.25rem;
      color: #E2E8F0;
      max-width: 780px;
      margin-bottom: 26px;
    }

    .start-btn {
      background: linear-gradient(135deg, #F59E0B 0%, #D97706 100%);
      color: #FFFFFF;
      border: none;
      padding: 16px 32px;
      border-radius: 14px;
      font-size: 1.3rem;
      font-weight: 900;
      cursor: pointer;
      box-shadow: 0 8px 20px rgba(217, 119, 6, 0.45);
      transition: all 0.2s;
      display: inline-flex;
      align-items: center;
      gap: 10px;
    }

    .start-btn:hover {
      transform: translateY(-2px) scale(1.02);
      filter: brightness(1.06);
    }

    .timeline-card {
      background: var(--bg-card);
      border-radius: 18px;
      padding: 22px;
      border-top: 6px solid var(--jade-primary);
      box-shadow: var(--shadow-sm);
      cursor: pointer;
      transition: all 0.2s;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .timeline-card:hover {
      transform: translateY(-4px);
      box-shadow: var(--shadow-md);
    }

    .timeline-card.act-2 { border-top-color: var(--ocean-mid); }
    .timeline-card.act-3 { border-top-color: var(--amber-gold); }

    /* ==========================================================================
       5. 活動一：海上玉路地圖與航行動畫
       ========================================================================== */
    .map-container {
      background: #0B253A;
      border-radius: 18px;
      padding: 16px;
      position: relative;
      overflow: hidden;
      border: 2px solid var(--ocean-mid);
    }

    .monsoon-controls {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 12px;
    }

    .monsoon-btn {
      padding: 10px 16px;
      border-radius: 10px;
      border: 2px solid rgba(255,255,255,0.25);
      background: rgba(255,255,255,0.1);
      color: #FFFFFF;
      font-size: 1rem;
      font-weight: 800;
      cursor: pointer;
      transition: all 0.2s;
    }

    .monsoon-btn.active-ne {
      background: #0284C7;
      border-color: #7DD3FC;
      box-shadow: 0 0 12px rgba(56, 189, 248, 0.5);
    }

    .monsoon-btn.active-sw {
      background: #D97706;
      border-color: #FDE68A;
      box-shadow: 0 0 12px rgba(251, 191, 36, 0.5);
    }

    /* SVG 航線虛線流動動畫 */
    .route-flow-outbound {
      stroke-dasharray: 12 8;
      animation: dashFlow 1.6s linear infinite;
    }

    .route-flow-return {
      stroke-dasharray: 12 8;
      animation: dashFlowReverse 1.6s linear infinite;
    }

    @keyframes dashFlow {
      to { stroke-dashoffset: -40; }
    }

    @keyframes dashFlowReverse {
      to { stroke-dashoffset: 40; }
    }

    /* 船隻互動熱點 */
    .boat-hotspot {
      cursor: pointer;
      transition: transform 0.2s;
    }
    .boat-hotspot:hover circle {
      fill: #F59E0B;
      r: 15;
    }

    /* ==========================================================================
       6. 活動二：考古 C.S.I. 化學指紋光譜掃描儀
       ========================================================================== */
    .csi-lab-panel {
      background: #0F172A;
      color: #F8FAFC;
      border-radius: 18px;
      padding: 22px;
      border: 2px solid #334155;
      box-shadow: var(--shadow-md);
    }

    .instrument-tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 16px;
    }

    .inst-btn {
      background: #1E293B;
      color: #CBD5E1;
      border: 1px solid #475569;
      padding: 10px 14px;
      border-radius: 10px;
      font-size: 0.96rem;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.2s;
    }

    .inst-btn.active {
      background: #0D9488;
      color: #FFFFFF;
      border-color: #5EEAD4;
      box-shadow: 0 0 12px rgba(20, 184, 166, 0.45);
    }

    .scan-stage {
      position: relative;
      background: #020617;
      border: 1px solid #1E293B;
      border-radius: 14px;
      padding: 16px;
      min-height: 230px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      overflow: hidden;
    }

    .laser-beam {
      position: absolute;
      top: 0;
      bottom: 0;
      width: 4px;
      background: #10B981;
      box-shadow: 0 0 15px 4px rgba(16, 185, 129, 0.85);
      left: -10%;
      pointer-events: none;
    }

    .laser-beam.scanning {
      animation: laserSweep 1.6s ease-in-out forwards;
    }

    @keyframes laserSweep {
      0% { left: 0%; }
      50% { left: 98%; }
      100% { left: 0%; opacity: 0; }
    }

    .scan-trigger-btn {
      background: linear-gradient(135deg, #10B981 0%, #059669 100%);
      color: #FFFFFF;
      border: none;
      padding: 12px 22px;
      border-radius: 10px;
      font-size: 1.08rem;
      font-weight: 800;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      box-shadow: 0 4px 14px rgba(16, 185, 129, 0.4);
    }

    .scan-trigger-btn:hover {
      filter: brightness(1.08);
    }

    /* ==========================================================================
       7. 活動三：古代工藝實驗室與比較優勢貿易盤
       ========================================================================== */
    .barrier-card {
      background: #FFFBEB;
      border: 2px solid #FCD34D;
      border-radius: 16px;
      padding: 18px;
      cursor: pointer;
      transition: all 0.25s;
    }

    .barrier-card:hover {
      transform: translateY(-2px);
      box-shadow: var(--shadow-sm);
    }

    .barrier-card.unlocked {
      background: #FFFFFF;
      border-color: var(--amber-gold);
    }

    .trade-sim-box {
      background: linear-gradient(135deg, var(--ocean-deep) 0%, #1E3A5F 100%);
      color: #FFFFFF;
      border-radius: 18px;
      padding: 20px;
    }

    .trade-node {
      background: rgba(255,255,255,0.1);
      border: 2px solid rgba(255,255,255,0.25);
      border-radius: 14px;
      padding: 14px;
      text-align: center;
      cursor: pointer;
      transition: all 0.2s;
    }

    .trade-node:hover, .trade-node.selected {
      background: rgba(46, 125, 107, 0.55);
      border-color: #6EE7B7;
      transform: scale(1.02);
    }

    /* ==========================================================================
       8. 總結檢核小挑戰 (Quiz)
       ========================================================================== */
    .quiz-option {
      width: 100%;
      text-align: left;
      background: #F8FAFC;
      border: 2px solid #CBD5E1;
      border-radius: 12px;
      padding: 12px 16px;
      margin-bottom: 10px;
      font-size: 1.08rem;
      font-weight: 700;
      color: var(--ink-dark);
      cursor: pointer;
      transition: all 0.2s;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .quiz-option:hover {
      border-color: var(--ocean-mid);
      background: var(--ocean-light);
    }

    .quiz-option.correct {
      background: #DCFCE7;
      border-color: #16A34A;
      color: #14532D;
    }

    .quiz-option.wrong {
      background: #FEE2E2;
      border-color: #DC2626;
      color: #7F1D1D;
    }

    /* ==========================================================================
       9. 留白思考 10 秒全螢幕半透明覆蓋提示框 (Think-Time Overlay)
       ========================================================================== */
    .think-overlay {
      position: fixed;
      inset: 0;
      background: rgba(15, 41, 66, 0.88);
      backdrop-filter: blur(6px);
      z-index: 999;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 24px;
    }

    .think-overlay.active {
      display: flex;
      animation: fadeSlideIn 0.25s ease;
    }

    .think-modal {
      background: #FFFFFF;
      max-width: 680px;
      width: 100%;
      border-radius: 24px;
      padding: 36px;
      text-align: center;
      box-shadow: 0 24px 48px rgba(0, 0, 0, 0.4);
      border-top: 10px solid var(--amber-gold);
    }

    .think-circle {
      width: 130px;
      height: 130px;
      border-radius: 50%;
      background: var(--amber-light);
      border: 6px solid var(--amber-gold);
      margin: 18px auto;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 3.4rem;
      font-weight: 900;
      color: #B45309;
      font-family: ui-monospace, monospace;
    }

    /* 底部快捷翻頁浮動列 */
    .bottom-dock {
      position: fixed;
      bottom: 16px;
      right: 20px;
      z-index: 90;
      display: flex;
      gap: 8px;
      background: rgba(15, 41, 66, 0.9);
      padding: 8px 12px;
      border-radius: 14px;
      box-shadow: var(--shadow-md);
      backdrop-filter: blur(4px);
    }

    .dock-btn {
      background: rgba(255, 255, 255, 0.15);
      color: #FFFFFF;
      border: none;
      padding: 8px 14px;
      border-radius: 8px;
      font-size: 0.95rem;
      font-weight: 700;
      cursor: pointer;
    }

    .dock-btn:hover {
      background: var(--jade-primary);
    }

    /* 隱藏步驟內容區塊 */
    .sub-step-panel {
      display: none;
    }
    .sub-step-panel.active {
      display: block;
      animation: fadeSlideIn 0.3s ease;
    }
  </style>
</head>
<body>

  <!-- ========================================================================
       頂部教師導覽與計時控制列
       ======================================================================== -->
  <header class="topbar">
    <nav class="nav-tabs" aria-label="課程單元導覽">
      <button class="nav-btn active" onclick="goSlide(0)" id="nav-0">🏠 課程總覽</button>
      <button class="nav-btn" onclick="goSlide(1)" id="nav-1">⛵ 活動一：海上玉路</button>
      <button class="nav-btn" onclick="goSlide(2)" id="nav-2">🔬 活動二：考古 C.S.I.</button>
      <button class="nav-btn" onclick="goSlide(3)" id="nav-3">🏺 活動三：物產與技術</button>
      <button class="nav-btn" onclick="goSlide(4)" id="nav-4">🏆 隨堂快問快答</button>
    </nav>

    <div class="teacher-tools">
      <!-- 5分鐘活動分段計時器 -->
      <div class="timer-widget" title="每個活動標準時間 5 分鐘（1.5分情境 + 2.5分探究 + 1分小結）">
        <span class="phase-badge" id="timer-phase-label">準備就緒 (5:00)</span>
        <div class="phase-progress-wrap">
          <div class="phase-fill" id="timer-progress-bar"></div>
          <div class="phase-seg-1" title="1.5分 情境引導"></div>
          <div class="phase-seg-2" title="2.5分 核心探究"></div>
          <div class="phase-seg-3" title="1.0分 單元小結"></div>
        </div>
        <span class="timer-display" id="timer-display">05:00</span>
        <button class="tool-btn" onclick="toggleTimer()" id="timer-toggle-btn">▶ 開始</button>
        <button class="tool-btn" onclick="resetTimer()" title="重設為 5 分鐘">↺ 重設</button>
      </div>

      <!-- 10秒留白思考時間觸發按鈕 -->
      <button class="tool-btn think-trigger" onclick="startThinkTime()" title="全班安靜思考 10 秒鐘">
        ⏳ 留白思考 10秒
      </button>

      <!-- 投影字體大小切換 -->
      <button class="tool-btn" onclick="toggleFontSize()" id="font-btn" title="切換教室大螢幕字體">
        🔍 放大字體
      </button>
    </div>
  </header>

  <!-- ========================================================================
       主教學舞台
       ======================================================================== -->
  <main class="stage-container">

    <!-- ======================================================================
         SLIDE 0：課程總覽封面頁
         ====================================================================== -->
    <section class="slide active" id="slide-0">
      <div class="hero-banner">
        <div class="hero-badge">國小社會領域｜史前臺灣探究教學互動簡報（發展活動 15 分鐘）</div>
        <h1 class="hero-title">史前臺灣的海上貿易與交流：<br/>海上玉路與外來飾品</h1>
        <p class="hero-subtitle">
          三千年前沒有汽船與飛機，臺灣花蓮的玉石如何跨越黑潮抵達東南亞？考古學家又如何化身科學偵探，揭開史前跨海貿易的秘密？
        </p>
        <button class="start-btn" onclick="startClass()">
          🚀 開始上課（進入活動一並啟動 5 分鐘計時）
        </button>
      </div>

      <!-- 15分鐘三階段流程圖 -->
      <div class="grid-3">
        <div class="timeline-card" onclick="goSlide(1)">
          <div>
            <span class="section-tag">活動一｜5 分鐘</span>
            <h2 style="font-size:1.4rem; color:var(--ocean-deep); margin:8px 0;">⛵ 海上玉路：無車無機運玉石</h2>
            <p style="color:var(--ink-muted); font-size:1.05rem; margin-bottom:14px;">
              探究南島語族如何運用「舷外浮桿帆船」、季風與黑潮洋流，將花蓮豐田玉運往東南亞。
            </p>
          </div>
          <div style="background:var(--jade-light); padding:8px 12px; border-radius:8px; font-size:0.92rem; font-weight:700; color:var(--jade-dark);">
            ⏱️ 1.5分情境 ➔ 2.5分航海科技 ➔ 1分小結
          </div>
        </div>

        <div class="timeline-card act-2" onclick="goSlide(2)">
          <div>
            <span class="section-tag" style="background:var(--ocean-light); color:var(--ocean-deep);">活動二｜5 分鐘</span>
            <h2 style="font-size:1.4rem; color:var(--ocean-deep); margin:8px 0;">🔬 考古 C.S.I.：辨識外來物</h2>
            <p style="color:var(--ink-muted); font-size:1.05rem; margin-bottom:14px;">
              比對臺灣與菲律賓出土的「雙頭獸玉耳飾」，透過拉曼光譜與 XRF 檢測「化學指紋」。
            </p>
          </div>
          <div style="background:var(--ocean-light); padding:8px 12px; border-radius:8px; font-size:0.92rem; font-weight:700; color:var(--ocean-deep);">
            ⏱️ 1.5分對比 ➔ 2.5分光譜儀 ➔ 1分小結
          </div>
        </div>

        <div class="timeline-card act-3" onclick="goSlide(3)">
          <div>
            <span class="section-tag" style="background:var(--amber-light); color:#92400E;">活動三｜5 分鐘</span>
            <h2 style="font-size:1.4rem; color:var(--ocean-deep); margin:8px 0;">🏺 物產與技術：玻璃與瑪瑙</h2>
            <p style="color:var(--ink-muted); font-size:1.05rem; margin-bottom:14px;">
              探索鐵器時代臺灣為何無法自製玻璃與瑪瑙珠，認識跨國貿易的「比較優勢」。
            </p>
          </div>
          <div style="background:var(--amber-light); padding:8px 12px; border-radius:8px; font-size:0.92rem; font-weight:700; color:#92400E;">
            ⏱️ 1.5分時代 ➔ 2.5分兩大難關 ➔ 1分小結
          </div>
        </div>
      </div>

      <!-- 教師操作小提示 -->
      <div class="card" style="margin-top:20px; background:#F8FAFC; border-style:dashed;">
        <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:12px;">
          <div style="font-size:1.02rem; color:var(--ink-muted);">
            💡 <strong>教師操作提示：</strong>可使用鍵盤 <code>←</code> <code>→</code> 方向鍵快速切換單元；提問時點擊右上角<strong>「⏳ 留白思考 10秒」</strong>讓全班靜心思考。
          </div>
          <button class="reveal-btn" style="background:var(--ocean-mid);" onclick="goSlide(4)">
            前往隨堂快問快答 ➔
          </button>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         SLIDE 1：活動一：海上玉路——史前人類如何無車無機運玉石？（5 分鐘）
         ====================================================================== -->
    <section class="slide" id="slide-1">
      <div class="section-header">
        <div>
          <span class="section-tag">活動一｜5 分鐘</span>
          <h2 class="section-title">⛵ 海上玉路——史前人類如何無車無機運玉石？</h2>
        </div>
        <button class="tool-btn" style="background:var(--jade-primary); padding:10px 16px;" onclick="resetTimer(true)">
          ⏱️ 啟動本活動 5 分鐘倒數
        </button>
      </div>

      <!-- 探究問題 -->
      <div class="inquiry-banner">
        <div class="inquiry-text">
          <span>❓ 探究問題：</span>
          <span>「史前人類沒有現代交通工具，笨重的臺灣玉石怎麼運到東南亞？」</span>
        </div>
        <button class="tool-btn think-trigger" onclick="startThinkTime('史前人類沒有汽船與飛機，玉石怎麼跨越巴士海峽運到東南亞？')">
          ⏳ 全班思考 10 秒
        </button>
      </div>

      <!-- 步驟分頁切換 -->
      <div class="step-pills">
        <button class="step-pill active" onclick="switchSubStep(1, 1)" id="s1-tab-1">
          1. 情境引導：海上玉路航線圖 <span class="time-chip">1.5 分鐘</span>
        </button>
        <button class="step-pill" onclick="switchSubStep(1, 2)" id="s1-tab-2">
          2. 航海科技揭密：載具與自然動力 <span class="time-chip">2.5 分鐘</span>
        </button>
        <button class="step-pill" onclick="switchSubStep(1, 3)" id="s1-tab-3">
          3. 單元小結 <span class="time-chip">1 分鐘</span>
        </button>
      </div>

      <!-- 步驟 1-1：情境引導與互動航線圖 -->
      <div class="sub-step-panel active" id="s1-panel-1">
        <div class="grid-2" style="grid-template-columns: 1.35fr 1fr;">
          <div class="map-container">
            <div class="monsoon-controls">
              <button class="monsoon-btn active-ne" id="btn-monsoon-ne" onclick="setMonsoon('ne')">
                ❄️ 冬季：東北季風（順風南下輸出玉料）
              </button>
              <button class="monsoon-btn" id="btn-monsoon-sw" onclick="setMonsoon('sw')">
                ☀️ 夏季：西南季風 + 黑潮（北上返航）
              </button>
            </div>

            <!-- 互動式海上玉路 SVG 地圖 -->
            <svg viewBox="0 0 620 430" style="width:100%; height:auto; border-radius:12px; background:#071929;">
              <defs>
                <marker id="arrow-jade" viewBox="0 0 10 10" refX="6" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
                  <path d="M 0 1 L 10 5 L 0 9 z" fill="#34D399" />
                </marker>
                <marker id="arrow-wind-ne" viewBox="0 0 10 10" refX="6" refY="5" markerWidth="6" markerHeight="6" orient="auto">
                  <path d="M 0 1 L 10 5 L 0 9 z" fill="#38BDF8" />
                </marker>
                <marker id="arrow-wind-sw" viewBox="0 0 10 10" refX="6" refY="5" markerWidth="6" markerHeight="6" orient="auto">
                  <path d="M 0 1 L 10 5 L 0 9 z" fill="#FBBF24" />
                </marker>
              </defs>

              <!-- 經緯網格線 -->
              <g stroke="rgba(255,255,255,0.07)" stroke-width="1">
                <line x1="0" y1="100" x2="620" y2="100" />
                <line x1="0" y1="200" x2="620" y2="200" />
                <line x1="0" y1="300" x2="620" y2="300" />
                <line x1="150" y1="0" x2="150" y2="430" />
                <line x1="310" y1="0" x2="310" y2="430" />
                <line x1="470" y1="0" x2="470" y2="430" />
              </g>

              <!-- 陸地板塊簡圖（中南半島、臺灣、菲律賓、婆羅洲） -->
              <!-- 中南半島（越南、泰國） -->
              <path d="M 30,40 L 180,40 L 210,130 L 245,210 L 215,280 L 155,295 L 130,245 L 95,250 L 85,180 L 30,150 Z" fill="#1E3A2F" stroke="#4ADE80" stroke-width="1.5" />
              <text x="115" y="160" fill="#CBD5E1" font-size="15" font-weight="bold">泰國</text>
              <text x="195" y="215" fill="#CBD5E1" font-size="15" font-weight="bold">越南</text>

              <!-- 臺灣本島 -->
              <path d="M 465,45 Q 485,42 490,75 Q 486,115 470,125 Q 456,110 458,75 Z" fill="#2E7D6B" stroke="#A7F3D0" stroke-width="2" />
              <text x="498" y="65" fill="#A7F3D0" font-size="16" font-weight="900">臺灣</text>

              <!-- 菲律賓群島（呂宋、巴拉望、民答那峨） -->
              <path d="M 455,185 L 485,180 L 495,235 L 470,250 L 452,225 Z" fill="#1E3A2F" stroke="#4ADE80" stroke-width="1.5" />
              <path d="M 365,275 L 420,245 L 428,255 L 375,288 Z" fill="#1E3A2F" stroke="#4ADE80" stroke-width="1.5" />
              <path d="M 475,285 L 525,280 L 530,325 L 480,320 Z" fill="#1E3A2F" stroke="#4ADE80" stroke-width="1.5" />
              <text x="502" y="220" fill="#CBD5E1" font-size="15" font-weight="bold">菲律賓</text>
              <text x="345" y="305" fill="#94A3B8" font-size="13">巴拉望</text>

              <!-- 婆羅洲北部 -->
              <path d="M 285,335 L 385,325 L 415,395 L 265,405 Z" fill="#1E3A2F" stroke="#4ADE80" stroke-width="1.5" />
              <text x="325" y="375" fill="#94A3B8" font-size="14">婆羅洲</text>

              <!-- 季風風向箭頭群組：東北季風 (NE) -->
              <g id="wind-layer-ne">
                <line x1="575" y1="45" x2="515" y2="105" stroke="#38BDF8" stroke-width="3" marker-end="url(#arrow-wind-ne)" />
                <line x1="585" y1="125" x2="525" y2="185" stroke="#38BDF8" stroke-width="3" marker-end="url(#arrow-wind-ne)" />
                <line x1="360" y1="90" x2="290" y2="160" stroke="#38BDF8" stroke-width="3" marker-end="url(#arrow-wind-ne)" />
                <text x="515" y="32" fill="#38BDF8" font-size="14" font-weight="bold">東北季風吹拂 ↙</text>
              </g>

              <!-- 季風風向箭頭群組：西南季風 + 黑潮 (SW) -->
              <g id="wind-layer-sw" style="display:none;">
                <line x1="270" y1="270" x2="345" y2="195" stroke="#FBBF24" stroke-width="3" marker-end="url(#arrow-wind-sw)" />
                <line x1="490" y1="265" x2="525" y2="135" stroke="#FBBF24" stroke-width="3.5" marker-end="url(#arrow-wind-sw)" />
                <text x="505" y="165" fill="#FBBF24" font-size="14" font-weight="bold">黑潮 + 西南季風 ↗</text>
              </g>

              <!-- 海上玉路貿易航線 -->
              <!-- 1. 花蓮豐田 -> 臺東卑南 -> 菲律賓呂宋 -->
              <path id="route-1" d="M 482,82 Q 492,135 475,188" fill="none" stroke="#34D399" stroke-width="4" class="route-flow-outbound" marker-end="url(#arrow-jade)" />
              <!-- 2. 菲律賓呂宋 -> 巴拉望 -> 越南/泰國 -->
              <path id="route-2" d="M 465,205 Q 415,245 385,268 Q 305,270 232,242" fill="none" stroke="#34D399" stroke-width="3.5" class="route-flow-outbound" marker-end="url(#arrow-jade)" />
              <!-- 3. 菲律賓 -> 泰國南部 -->
              <path id="route-3" d="M 225,248 Q 170,275 135,248" fill="none" stroke="#34D399" stroke-width="3" class="route-flow-outbound" marker-end="url(#arrow-jade)" />

              <!-- 重要遺址與礦區標記 -->
              <!-- 花蓮豐田玉礦 -->
              <circle cx="482" cy="80" r="8" fill="#10B981" stroke="#FFFFFF" stroke-width="2" />
              <text x="494" y="88" fill="#6EE7B7" font-size="14" font-weight="900">💎 花蓮豐田玉礦</text>

              <!-- 臺東卑南遺址 -->
              <circle cx="476" cy="105" r="6" fill="#FBBF24" stroke="#FFFFFF" stroke-width="1.5" />
              <text x="492" y="112" fill="#FDE68A" font-size="13" font-weight="bold">📍 卑南遺址</text>

              <!-- 菲律賓出土點 -->
              <circle cx="473" cy="195" r="7" fill="#34D399" stroke="#FFFFFF" stroke-width="2" />
              <!-- 越南出土點 -->
              <circle cx="226" cy="242" r="7" fill="#34D399" stroke="#FFFFFF" stroke-width="2" />
              <!-- 泰國出土點 -->
              <circle cx="132" cy="245" r="7" fill="#34D399" stroke="#FFFFFF" stroke-width="2" />

              <!-- 海域標示 -->
              <text x="275" y="195" fill="rgba(148,163,184,0.6)" font-size="18" font-weight="bold" letter-spacing="4">南 海</text>
              <text x="405" y="152" fill="#7DD3FC" font-size="13" font-weight="bold">巴士海峽</text>
            </svg>
          </div>

          <div class="card" style="display:flex; flex-direction:column; justify-content:space-between;">
            <div>
              <h3 class="card-title">🗺️ 情境觀察：跨越巴士海峽的挑戰</h3>
              <p style="font-size:1.12rem; color:var(--ink-dark); margin-bottom:14px;">
                考古學家在<strong>菲律賓、越南、泰國</strong>等地，陸續挖掘出距今約 3000 年前的玉耳飾與玉料。
              </p>
              <div style="background:var(--ocean-light); padding:14px; border-radius:12px; margin-bottom:14px;">
                <p style="font-weight:800; color:var(--ocean-deep); margin-bottom:6px;">🌊 地理難題：</p>
                <ul style="padding-left:20px; color:var(--ink-dark); font-size:1.05rem;">
                  <li>臺灣與菲律賓之間隔著風浪湍急的<strong>巴士海峽</strong>（超過 300 公里）。</li>
                  <li>玉石原礦非常沉重，史前沒有引擎、指南針與現代貨輪。</li>
                </ul>
              </div>
              <p id="monsoon-desc" style="background:#E0F2FE; border-left:4px solid #0284C7; padding:12px; border-radius:8px; font-weight:700; color:#0369A1;">
                ❄️ 目前顯示【冬季東北季風】：史前航海家趁著東北季風吹拂，從臺灣東部順風向南航行，將玉石運往菲律賓與中南半島！
              </p>
            </div>

            <div class="reveal-wrapper">
              <button class="reveal-btn" onclick="toggleReveal('rev-1-1')">
                💡 點擊切換至「2.5分 航海科技揭密」 ➔
              </button>
              <div id="rev-1-1" class="reveal-content">
                他們靠的是南島語族獨步全球的「造船工藝」與「自然導航術」！點擊上方「2. 航海科技揭密」查看船體構造。
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- 步驟 1-2：航海科技揭密（載具智慧 + 自然動力） -->
      <div class="sub-step-panel" id="s1-panel-2">
        <div class="grid-2">
          <!-- 卡牌 A：載具智慧 -->
          <div class="card">
            <h3 class="card-title">🛶 載具智慧：舷外浮桿帆船（Outrigger Canoe）</h3>
            <p style="color:var(--ink-muted); font-size:1.02rem; margin-bottom:12px;">
              點擊圖中的<strong>數字熱點 ① ② ③</strong>，查看南島語族抗浪濤的造船智慧：
            </p>

            <!-- 舷外浮桿帆船 SVG 構造示意圖 -->
            <svg viewBox="0 0 460 230" style="width:100%; height:auto; background:linear-gradient(180deg, #E0F2FE 0%, #BAE6FD 65%, #0284C7 65%, #0369A1 100%); border-radius:14px; border:1px solid #93C5FD;">
              <!-- 海浪線條 -->
              <path d="M 0,150 Q 60,142 120,150 T 240,150 T 360,150 T 460,150" fill="none" stroke="#FFFFFF" stroke-width="2.5" opacity="0.7" />
              <path d="M 20,185 Q 90,178 160,185 T 300,185 T 440,185" fill="none" stroke="#7DD3FC" stroke-width="2" opacity="0.6" />

              <!-- 船帆（蟹爪帆） -->
              <path d="M 225,25 Q 315,55 305,125 Q 250,115 225,125 Z" fill="#FEF3C7" stroke="#D97706" stroke-width="2.5" />
              <line x1="225" y1="20" x2="225" y2="145" stroke="#78350F" stroke-width="5" stroke-linecap="round" />

              <!-- 主船身（獨木舟） -->
              <path d="M 110,140 Q 225,152 345,140 L 325,168 Q 225,176 130,168 Z" fill="#92400E" stroke="#451A03" stroke-width="2.5" />
              <!-- 船艙內的玉石貨物 -->
              <polygon points="185,142 200,130 218,142" fill="#10B981" stroke="#064E3B" stroke-width="1.5" />
              <polygon points="240,142 256,128 272,142" fill="#34D399" stroke="#064E3B" stroke-width="1.5" />

              <!-- 連接橫桿與舷外浮桿 -->
              <path d="M 165,145 Q 115,152 85,172" fill="none" stroke="#78350F" stroke-width="4" />
              <path d="M 285,145 Q 335,152 365,172" fill="none" stroke="#78350F" stroke-width="4" />
              <!-- 左側浮桿 -->
              <ellipse cx="82" cy="175" rx="34" ry="8" fill="#D97706" stroke="#451A03" stroke-width="2" />
              <!-- 右側浮桿 -->
              <ellipse cx="368" cy="175" rx="34" ry="8" fill="#D97706" stroke="#451A03" stroke-width="2" />

              <!-- 互動熱點 1：船帆 -->
              <g class="boat-hotspot" onclick="showBoatDetail(1)">
                <circle cx="275" cy="78" r="13" fill="#0F2942" stroke="#FFFFFF" stroke-width="2" />
                <text x="275" y="83" fill="#FFFFFF" font-size="14" font-weight="bold" text-anchor="middle">1</text>
              </g>

              <!-- 互動熱點 2：窄長主船身 -->
              <g class="boat-hotspot" onclick="showBoatDetail(2)">
                <circle cx="225" cy="156" r="13" fill="#0F2942" stroke="#FFFFFF" stroke-width="2" />
                <text x="225" y="161" fill="#FFFFFF" font-size="14" font-weight="bold" text-anchor="middle">2</text>
              </g>

              <!-- 互動熱點 3：兩側舷外浮桿 -->
              <g class="boat-hotspot" onclick="showBoatDetail(3)">
                <circle cx="82" cy="175" r="13" fill="#0F2942" stroke="#FFFFFF" stroke-width="2" />
                <text x="82" y="180" fill="#FFFFFF" font-size="14" font-weight="bold" text-anchor="middle">3</text>
              </g>
            </svg>

            <div id="boat-detail-box" style="margin-top:12px; background:var(--jade-light); border-left:5px solid var(--jade-primary); padding:14px; border-radius:10px;">
              <strong style="color:var(--jade-dark); font-size:1.1rem;">③ 舷外浮桿（平衡穩定器）：</strong>
              <p style="color:var(--ink-dark); margin-top:4px; font-size:1.05rem;">
                在主船身兩側綁上輕木浮桿，就像腳踏車的「輔助輪」，能大幅增加浮力與穩定度，面對巴士海峽的大浪也不易翻覆！
              </p>
            </div>
          </div>

          <!-- 卡牌 B：自然動力 -->
          <div class="card">
            <h3 class="card-title">🧭 自然動力：大自然的免費高速公路</h3>
            <div style="display:flex; flex-direction:column; gap:14px; margin-top:10px;">
              <div style="background:#F0F9FF; border:1px solid #BAE6FD; border-radius:12px; padding:14px;">
                <div style="font-size:1.15rem; font-weight:800; color:#0369A1; margin-bottom:4px;">
                  🌬️ 1. 季風規律（去程與回程的風帆動力）
                </div>
                <p style="font-size:1.05rem; color:var(--ink-dark);">
                  <strong>秋冬吹東北季風</strong>：順風向南航行，將臺灣玉料送往菲律賓與中南半島。<br/>
                  <strong>春夏吹西南季風</strong>：順風向北航行，滿載東南亞特產平安返回臺灣。
                </p>
              </div>

              <div style="background:#ECFDF5; border:1px solid #A7F3D0; border-radius:12px; padding:14px;">
                <div style="font-size:1.15rem; font-weight:800; color:#047857; margin-bottom:4px;">
                  🌊 2. 黑潮洋流（北上的海上輸送帶）
                </div>
                <p style="font-size:1.05rem; color:var(--ink-dark);">
                  黑潮終年由菲律賓東方海域向北流經臺灣東岸，速度強勁，是船隻北返時最強大的自然推力。
                </p>
              </div>

              <div style="background:#FFFBEB; border:1px solid #FDE68A; border-radius:12px; padding:14px;">
                <div style="font-size:1.15rem; font-weight:800; color:#B45309; margin-bottom:4px;">
                  ✨ 3. 星象與海浪導航（史前 GPS）
                </div>
                <p style="font-size:1.05rem; color:var(--ink-dark);">
                  夜間觀察星辰方位（星象羅盤），白天觀察海浪波紋、雲層顏色與海鳥飛行方向，精準定位島嶼！
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- 步驟 1-3：單元小結 -->
      <div class="sub-step-panel" id="s1-panel-3">
        <div class="summary-box">
          <h3>📌 活動一單元小結（1 分鐘）</h3>
          <p>
            史前南島語族具備成熟的海事知識與造船智慧，運用<strong>「舷外浮桿帆船」</strong>克服風浪，並精準掌握<strong>季風、黑潮洋流與星象導航</strong>，成功將花蓮豐田玉料經由<strong>「海上玉路」</strong>輸往南海周邊的菲律賓、越南與泰國！
          </p>
          <div style="margin-top:20px;">
            <button class="start-btn" style="padding:12px 24px; font-size:1.1rem;" onclick="goSlide(2)">
              進入活動二：考古 C.S.I. ➔
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         SLIDE 2：活動二：考古 C.S.I.——考古學家如何知道這是外來物？（5 分鐘）
         ====================================================================== -->
    <section class="slide" id="slide-2">
      <div class="section-header" style="border-left-color:var(--ocean-mid);">
        <div>
          <span class="section-tag" style="background:var(--ocean-light); color:var(--ocean-deep);">活動二｜5 分鐘</span>
          <h2 class="section-title">🔬 考古 C.S.I.——考古學家如何知道這是外來物？</h2>
        </div>
        <button class="tool-btn" style="background:var(--ocean-mid); padding:10px 16px;" onclick="resetTimer(true)">
          ⏱️ 啟動本活動 5 分鐘倒數
        </button>
      </div>

      <!-- 探究問題 -->
      <div class="inquiry-banner">
        <div class="inquiry-text">
          <span>❓ 探究問題：</span>
          <span>「兩地相隔幾百公里、外觀長得很像，考古學家憑什麼確定東南亞玉器原料來自臺灣？」</span>
        </div>
        <button class="tool-btn think-trigger" onclick="startThinkTime('玉器上面沒有寫「Made in Taiwan」，考古學家怎麼證明它來自花蓮？')">
          ⏳ 全班思考 10 秒
        </button>
      </div>

      <!-- 步驟分頁切換 -->
      <div class="step-pills">
        <button class="step-pill active" onclick="switchSubStep(2, 1)" id="s2-tab-1">
          1. 問題與思考：跨海雙胞胎文物 <span class="time-chip">1.5 分鐘</span>
        </button>
        <button class="step-pill" onclick="switchSubStep(2, 2)" id="s2-tab-2">
          2. C.S.I. 化學指紋光譜檢測儀 <span class="time-chip">2.5 分鐘</span>
        </button>
        <button class="step-pill" onclick="switchSubStep(2, 3)" id="s2-tab-3">
          3. 單元小結 <span class="time-chip">1 分鐘</span>
        </button>
      </div>

      <!-- 步驟 2-1：雙頭獸玉耳飾並排對比 -->
      <div class="sub-step-panel active" id="s2-panel-1">
        <div class="grid-2">
          <!-- 左側證物：臺灣卑南遺址 -->
          <div class="card" style="text-align:center; border-top:6px solid var(--jade-primary);">
            <span class="section-tag">證物 A｜臺灣臺東・卑南遺址</span>
            <h3 style="font-size:1.35rem; color:var(--ocean-deep); margin:6px 0 12px;">雙頭獸玉耳飾（Lingling-o）</h3>
            <!-- 精緻雙頭獸玉耳飾 SVG -->
            <svg viewBox="0 0 260 200" style="width:240px; height:auto; margin:0 auto; display:block; background:#F1F5F9; border-radius:16px; padding:10px;">
              <defs>
                <radialGradient id="jade-grad-a" cx="45%" cy="40%" r="60%">
                  <stop offset="0%" stop-color="#6EE7B7" />
                  <stop offset="55%" stop-color="#2E7D6B" />
                  <stop offset="100%" stop-color="#134E4A" />
                </radialGradient>
              </defs>
              <!-- 玉環主體（上方有缺口） -->
              <path d="M 118,45 A 48,48 0 1,0 142,45" fill="none" stroke="url(#jade-grad-a)" stroke-width="22" stroke-linecap="round" />
              <!-- 左側獸首造型 -->
              <path d="M 82,115 L 42,102 L 32,118 L 48,132 L 36,144 L 58,150 L 86,136 Z" fill="url(#jade-grad-a)" stroke="#0F3D33" stroke-width="1.5" />
              <circle cx="52" cy="116" r="3" fill="#064E3B" />
              <!-- 右側獸首造型 -->
              <path d="M 178,115 L 218,102 L 228,118 L 212,132 L 224,144 L 202,150 L 174,136 Z" fill="url(#jade-grad-a)" stroke="#0F3D33" stroke-width="1.5" />
              <circle cx="208" cy="116" r="3" fill="#064E3B" />
              <!-- 葉理紋路細節 -->
              <path d="M 92,135 Q 130,152 168,135" fill="none" stroke="#A7F3D0" stroke-width="1.5" opacity="0.6" />
            </svg>
            <p style="margin-top:12px; color:var(--ink-muted); font-size:1.05rem;">
              溫潤半透明的翠綠色閃玉，兩側雕刻對稱的動物頭部造型，上方留有配戴缺口。
            </p>
          </div>

          <!-- 右側證物：菲律賓巴拉望遺址 -->
          <div class="card" style="text-align:center; border-top:6px solid var(--amber-gold);">
            <span class="section-tag" style="background:var(--amber-light); color:#92400E;">證物 B｜菲律賓・巴拉望洞穴遺址</span>
            <h3 style="font-size:1.35rem; color:var(--ocean-deep); margin:6px 0 12px;">雙頭獸玉耳飾（海外出土）</h3>
            <svg viewBox="0 0 260 200" style="width:240px; height:auto; margin:0 auto; display:block; background:#F1F5F9; border-radius:16px; padding:10px;">
              <defs>
                <radialGradient id="jade-grad-b" cx="45%" cy="40%" r="60%">
                  <stop offset="0%" stop-color="#A7F3D0" />
                  <stop offset="55%" stop-color="#348573" />
                  <stop offset="100%" stop-color="#1B4D42" />
                </radialGradient>
              </defs>
              <path d="M 118,45 A 48,48 0 1,0 142,45" fill="none" stroke="url(#jade-grad-b)" stroke-width="22" stroke-linecap="round" />
              <path d="M 82,115 L 42,102 L 32,118 L 48,132 L 36,144 L 58,150 L 86,136 Z" fill="url(#jade-grad-b)" stroke="#0F3D33" stroke-width="1.5" />
              <circle cx="52" cy="116" r="3" fill="#064E3B" />
              <path d="M 178,115 L 218,102 L 228,118 L 212,132 L 224,144 L 202,150 L 174,136 Z" fill="url(#jade-grad-b)" stroke="#0F3D33" stroke-width="1.5" />
              <circle cx="208" cy="116" r="3" fill="#064E3B" />
              <path d="M 92,135 Q 130,152 168,135" fill="none" stroke="#D1FAE5" stroke-width="1.5" opacity="0.6" />
            </svg>
            <p style="margin-top:12px; color:var(--ink-muted); font-size:1.05rem;">
              造型、比例與色澤幾乎一模一樣！但菲律賓當地並不產這種閃玉礦石。
            </p>
          </div>
        </div>

        <div class="card" style="margin-top:18px; background:#FFFBEB; border:1px solid #FDE68A;">
          <div style="display:flex; flex-wrap:wrap; align-items:center; justify-content:space-between; gap:12px;">
            <p style="font-size:1.15rem; font-weight:800; color:#78350F;">
              🕵️‍♂️ 考古偵探任務：古文物非常珍貴，<strong>不能敲碎拿去化驗</strong>！考古學家該怎麼辦？
            </p>
            <button class="reveal-btn" onclick="switchSubStep(2, 2)">
              啟動 C.S.I. 非破壞性光譜儀 ➔
            </button>
          </div>
        </div>
      </div>

      <!-- 步驟 2-2：互動式 C.S.I. 化學指紋光譜檢測儀 -->
      <div class="sub-step-panel" id="s2-panel-2">
        <div class="csi-lab-panel">
          <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:12px; margin-bottom:14px;">
            <div>
              <h3 style="font-size:1.35rem; color:#5EEAD4;">🔬 考古科學實驗室：非破壞性「化學指紋」比對儀</h3>
              <p style="color:#94A3B8; font-size:0.98rem;">
                每座玉礦在地球形成時，都會留下獨一無二的微量元素比例，就像人類的「指紋」一樣！
              </p>
            </div>
            <button class="scan-trigger-btn" onclick="runCsiScan()">
              ⚡ 進行非破壞性雷射掃描
            </button>
          </div>

          <!-- 科學儀器切換按鈕 -->
          <div class="instrument-tabs">
            <button class="inst-btn active" id="inst-raman" onclick="selectInstrument('raman')">
              1️⃣ 拉曼光譜儀 (Raman)
            </button>
            <button class="inst-btn" id="inst-xrf" onclick="selectInstrument('xrf')">
              2️⃣ X光螢光光譜儀 (XRF)
            </button>
            <button class="inst-btn" id="inst-icpms" onclick="selectInstrument('icpms')">
              3️⃣ 感應偶合電漿質譜儀 (ICP-MS)
            </button>
          </div>

          <div class="grid-2" style="grid-template-columns: 1fr 1.25fr;">
            <!-- 左側：掃描樣本區 -->
            <div class="scan-stage">
              <div class="laser-beam" id="csi-laser"></div>
              <div style="display:flex; justify-content:space-between; font-size:0.88rem; color:#64748B;">
                <span>SAMPLE: PH-PALAWAN-01</span>
                <span id="scan-status-text" style="color:#34D399; font-weight:bold;">● 儀器待機中</span>
              </div>

              <!-- 掃描中的玉耳飾與微觀包裹體放大鏡 -->
              <svg viewBox="0 0 320 150" style="width:100%; height:auto;">
                <!-- 雙頭獸玉耳飾 -->
                <path d="M 88,35 A 36,36 0 1,0 108,35" fill="none" stroke="#2E7D6B" stroke-width="16" stroke-linecap="round" />
                <path d="M 62,88 L 32,78 L 26,90 L 38,100 L 30,110 L 46,114 L 66,104 Z" fill="#2E7D6B" />
                <path d="M 134,88 L 164,78 L 170,90 L 158,100 L 166,110 L 150,114 L 130,104 Z" fill="#2E7D6B" />
                <!-- 雷射光點 -->
                <circle cx="98" cy="108" r="5" fill="#10B981" opacity="0.85" />
                <line x1="103" y1="108" x2="185" y2="75" stroke="#10B981" stroke-dasharray="4 3" stroke-width="1.5" />

                <!-- 右側顯微結構放大圈 -->
                <circle cx="240" cy="75" r="52" fill="#064E3B" stroke="#34D399" stroke-width="2.5" />
                <!-- 葉理構造線條 -->
                <path d="M 196,60 Q 240,52 284,62" fill="none" stroke="#6EE7B7" stroke-width="1.5" opacity="0.5" />
                <path d="M 192,78 Q 240,70 288,80" fill="none" stroke="#6EE7B7" stroke-width="1.5" opacity="0.5" />
                <path d="M 198,95 Q 240,88 282,96" fill="none" stroke="#6EE7B7" stroke-width="1.5" opacity="0.5" />
                <!-- 特殊的黑色「鉻鐵礦」微量包裹體 -->
                <polygon points="232,68 242,64 246,74 236,78" fill="#020617" stroke="#FBBF24" stroke-width="1.2" />
                <polygon points="254,84 261,81 263,89 256,91" fill="#020617" stroke="#FBBF24" stroke-width="1.2" />
                <text x="240" y="140" fill="#A7F3D0" font-size="11" font-weight="bold" text-anchor="middle">微觀構造：葉理 + 鉻鐵礦包裹體</text>
              </svg>

              <p id="inst-desc" style="font-size:0.95rem; color:#CBD5E1; background:rgba(255,255,255,0.06); padding:8px 12px; border-radius:8px;">
                <strong>拉曼光譜儀原理：</strong>用雷射光照射玉器表面，完全不損傷文物，即可測出「透閃石」晶體結構與特殊的<strong>鉻鐵礦</strong>包裹體。
              </p>
            </div>

            <!-- 右側：光譜波形圖與成分比對結果 -->
            <div style="background:#020617; border:1px solid #1E293B; border-radius:14px; padding:16px; display:flex; flex-direction:column; justify-content:space-between;">
              <div>
                <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:8px;">
                  <span style="font-weight:800; color:#38BDF8; font-size:1rem;" id="spectrum-title">📊 拉曼光譜特徵波峰比對</span>
                  <span style="font-size:0.82rem; color:#94A3B8;">綠色實線：東南亞玉器｜黃色虛線：花蓮豐田玉</span>
                </div>

                <!-- 光譜波形 SVG -->
                <svg viewBox="0 0 380 115" style="width:100%; height:auto; background:#091122; border-radius:8px; border:1px solid #1E293B;">
                  <!-- 座標軸 -->
                  <line x1="25" y1="95" x2="365" y2="95" stroke="#475569" stroke-width="1.5" />
                  <line x1="25" y1="15" x2="25" y2="95" stroke="#475569" stroke-width="1.5" />
                  <!-- 東南亞出土玉器波形（實線） -->
                  <polyline points="30,90 75,88 95,42 110,89 155,87 180,22 195,88 245,86 270,35 288,89 355,88"
                            fill="none" stroke="#10B981" stroke-width="3" />
                  <!-- 花蓮豐田玉資料庫標準波形（虛線重疊） -->
                  <polyline points="30,90 75,88 95,42 110,89 155,87 180,22 195,88 245,86 270,35 288,89 355,88"
                            fill="none" stroke="#FBBF24" stroke-width="2" stroke-dasharray="5 4" />
                  <text x="180" y="14" fill="#FBBF24" font-size="11" font-weight="bold" text-anchor="middle">透閃石 + 鉻鐵礦特徵峰</text>
                  <text x="270" y="27" fill="#38BDF8" font-size="11" font-weight="bold" text-anchor="middle">鋅(Zn)/錳(Mn)比例</text>
                </svg>
              </div>

              <!-- 鑑定結論看板 -->
              <div id="csi-result-banner" style="margin-top:12px; background:rgba(16, 185, 129, 0.16); border:1.5px solid #10B981; border-radius:10px; padding:12px;">
                <div style="font-size:1.12rem; font-weight:900; color:#34D399;">
                  ✅ 鑑定結果：100% 吻合「臺灣花蓮豐田玉」！
                </div>
                <p style="font-size:0.95rem; color:#E2E8F0; margin-top:4px;">
                  同時具備花蓮豐田玉獨有的<strong>「鉻鐵礦」微量包裹體</strong>、獨特的<strong>鋅（Zn）與錳（Mn）元素比例</strong>及<strong>葉理構造</strong>，鐵證如山！
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- 步驟 2-3：單元小結 -->
      <div class="sub-step-panel" id="s2-panel-3">
        <div class="summary-box" style="background:linear-gradient(135deg, var(--ocean-deep) 0%, var(--ocean-mid) 100%);">
          <h3 style="color:#7DD3FC;">📌 活動二單元小結（1 分鐘）</h3>
          <p>
            <strong>「物件會說話！」</strong>考古學家運用<strong>非破壞性檢測儀器</strong>（拉曼光譜儀、XRF、ICP-MS），分析玉石內部的<strong>鉻鐵礦包裹體與微量元素比例</strong>，不需要破壞國寶，就能精準還原數千年前的跨國貿易路線！
          </p>
          <div style="margin-top:20px;">
            <button class="start-btn" style="padding:12px 24px; font-size:1.1rem;" onclick="goSlide(3)">
              進入活動三：物產與技術 ➔
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         SLIDE 3：活動三：物產與技術——臺灣為什麼無法自製玻璃與瑪瑙飾品？（5 分鐘）
         ====================================================================== -->
    <section class="slide" id="slide-3">
      <div class="section-header" style="border-left-color:var(--amber-gold);">
        <div>
          <span class="section-tag" style="background:var(--amber-light); color:#92400E;">活動三｜5 分鐘</span>
          <h2 class="section-title">🏺 物產與技術——臺灣為什麼無法自製玻璃與瑪瑙飾品？</h2>
        </div>
        <button class="tool-btn" style="background:var(--amber-gold); padding:10px 16px;" onclick="resetTimer(true)">
          ⏱️ 啟動本活動 5 分鐘倒數
        </button>
      </div>

      <!-- 探究問題 -->
      <div class="inquiry-banner">
        <div class="inquiry-text">
          <span>❓ 探究問題：</span>
          <span>「進入鐵器時代後，臺灣為什麼沒有辦法自己製作玻璃、瑪瑙飾品？」</span>
        </div>
        <button class="tool-btn think-trigger" onclick="startThinkTime('為什麼史前臺灣人會做精緻玉器，卻沒辦法自己做玻璃珠與瑪瑙珠？')">
          ⏳ 全班思考 10 秒
        </button>
      </div>

      <!-- 步驟分頁切換 -->
      <div class="step-pills">
        <button class="step-pill active" onclick="switchSubStep(3, 1)" id="s3-tab-1">
          1. 時代轉折：鐵器時代的新時尚 <span class="time-chip">1.5 分鐘</span>
        </button>
        <button class="step-pill" onclick="switchSubStep(3, 2)" id="s3-tab-2">
          2. 原料與技術限制（比較優勢貿易） <span class="time-chip">2.5 分鐘</span>
        </button>
        <button class="step-pill" onclick="switchSubStep(3, 3)" id="s3-tab-3">
          3. 單元小結 <span class="time-chip">1 分鐘</span>
        </button>
      </div>

      <!-- 步驟 3-1：時代轉折展示區 -->
      <div class="sub-step-panel active" id="s3-panel-1">
        <div class="grid-2">
          <div class="card">
            <h3 class="card-title">✨ 距今約 2000 年前：從「玉器時代」走向「琉璃瑪瑙時尚」</h3>
            <p style="font-size:1.1rem; color:var(--ink-dark); margin-bottom:14px;">
              到了鐵器時代，臺灣北部的<strong>「十三行遺址」</strong>與東部的<strong>「舊香蘭遺址」</strong>出土了大量色彩繽紛的玻璃珠與紅橙色瑪瑙珠。
            </p>
            <div style="background:#FFFBEB; border-left:5px solid var(--amber-gold); padding:14px; border-radius:10px; margin-bottom:14px;">
              <p style="font-weight:800; color:#92400E; font-size:1.08rem;">
                👑 當時最熱門的「時尚奢華飾品」：
              </p>
              <p style="color:var(--ink-dark); margin-top:4px; font-size:1.04rem;">
                玉器風潮漸漸退去，色澤鮮豔、閃閃發亮的玻璃珠與瑪瑙珠，成為部落貴族與重要人物身分地位的象徵！
              </p>
            </div>
            <button class="reveal-btn" style="background:var(--amber-gold);" onclick="switchSubStep(3, 2)">
              探索本土自製兩大難關 ➔
            </button>
          </div>

          <!-- 十三行 & 舊香蘭出土玻璃珠與瑪瑙珠 SVG 插畫 -->
          <div class="card" style="background:#1E293B; color:#FFFFFF; text-align:center;">
            <h4 style="color:#FDE68A; font-size:1.15rem; margin-bottom:10px;">
              📿 十三行遺址 & 舊香蘭遺址出土飾品示意
            </h4>
            <svg viewBox="0 0 420 220" style="width:100%; height:auto; background:#0F172A; border-radius:14px; border:1px solid #334155;">
              <!-- 串珠項鍊弧線 -->
              <path d="M 40,55 Q 210,185 380,55" fill="none" stroke="#94A3B8" stroke-width="2.5" stroke-dasharray="4 3" />

              <!-- 紅橙色瑪瑙珠（多面體與橢圓形） -->
              <ellipse cx="95" cy="96" rx="22" ry="14" transform="rotate(28 95 96)" fill="#EA580C" stroke="#FDBA74" stroke-width="2" />
              <ellipse cx="325" cy="96" rx="22" ry="14" transform="rotate(-28 325 96)" fill="#DC2626" stroke="#FCA5A5" stroke-width="2" />

              <!-- 藍色單色玻璃珠 -->
              <circle cx="145" cy="118" r="14" fill="#0284C7" stroke="#7DD3FC" stroke-width="2" />
              <circle cx="275" cy="118" r="14" fill="#0D9488" stroke="#5EEAD4" stroke-width="2" />

              <!-- 中央華麗「蜻蜓眼」玻璃珠 -->
              <circle cx="210" cy="128" r="24" fill="#1D4ED8" stroke="#FBBF24" stroke-width="3" />
              <circle cx="201" cy="122" r="6" fill="#FFFFFF" />
              <circle cx="201" cy="122" r="3" fill="#0F172A" />
              <circle cx="219" cy="122" r="6" fill="#FFFFFF" />
              <circle cx="219" cy="122" r="3" fill="#0F172A" />
              <circle cx="210" cy="136" r="6" fill="#FBBF24" />
              <circle cx="210" cy="136" r="3" fill="#B45309" />

              <!-- 標籤說明 -->
              <text x="95" y="145" fill="#FDBA74" font-size="13" font-weight="bold" text-anchor="middle">紅橙色瑪瑙珠</text>
              <text x="210" y="176" fill="#FDE68A" font-size="14" font-weight="bold" text-anchor="middle">進口彩色玻璃珠（蜻蜓眼）</text>
              <text x="325" y="145" fill="#7DD3FC" font-size="13" font-weight="bold" text-anchor="middle">印度-太平洋玻璃珠</text>
            </svg>
          </div>
        </div>
      </div>

      <!-- 步驟 3-2：本土自製兩大難關 + 比較優勢互動配對 -->
      <div class="sub-step-panel" id="s3-panel-2">
        <div class="grid-2" style="margin-bottom:18px;">
          <!-- 難關一：天然資源限制 -->
          <div class="barrier-card" onclick="this.classList.toggle('unlocked')">
            <div style="display:flex; justify-content:space-between; align-items:center;">
              <span class="section-tag" style="background:#FEE2E2; color:#991B1B;">難關 ① 天然資源限制</span>
              <span style="font-size:0.9rem; color:#B45309; font-weight:bold;">（點擊展開/收合細節）</span>
            </div>
            <h3 style="font-size:1.28rem; color:var(--ocean-deep); margin:8px 0;">
              ⛰️ 缺乏「天然瑪瑙礦」與「高純度矽砂／助熔劑」
            </h3>
            <ul style="padding-left:20px; color:var(--ink-dark); font-size:1.05rem;">
              <li><strong>無天然瑪瑙礦石：</strong>臺灣地質構造年輕，並無產出製作飾品所需的天然瑪瑙礦。</li>
              <li><strong>玻璃原料匱乏：</strong>煉製玻璃需要高純度矽砂，以及特殊的化學「助熔劑」（如礦物鈉、特殊植物灰配方），臺灣本土極為缺乏。</li>
            </ul>
          </div>

          <!-- 難關二：高溫工藝門檻 -->
          <div class="barrier-card" onclick="this.classList.toggle('unlocked')">
            <div style="display:flex; justify-content:space-between; align-items:center;">
              <span class="section-tag" style="background:#FEF3C7; color:#92400E;">難關 ② 高溫工藝門檻</span>
              <span style="font-size:0.9rem; color:#B45309; font-weight:bold;">（點擊展開/收合細節）</span>
            </div>
            <h3 style="font-size:1.28rem; color:var(--ocean-deep); margin:8px 0;">
              🔥 缺乏「千度高溫窯爐」與「核心化學配方」
            </h3>
            <ul style="padding-left:20px; color:var(--ink-dark); font-size:1.05rem;">
              <li><strong>高溫燒製技術：</strong>從砂石煉製原始玻璃需要超過 1000°C 的高溫窯爐與精密化學配料技術，核心技術掌握在<strong>南亞（印度）與西亞</strong>工匠手中。</li>
              <li><strong>舊香蘭遺址的發現：</strong>雖然臺東舊香蘭遺址出土過玻璃重熔的模具（二次加工），但「原始玻璃料」仍必須仰賴海上貿易進口！</li>
            </ul>
          </div>
        </div>

        <!-- 互動「跨海貿易比較優勢交換模擬」 -->
        <div class="trade-sim-box">
          <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:10px; margin-bottom:12px;">
            <h3 style="font-size:1.25rem; color:#FDE68A;">
              ⚖️ 互動模擬：古代跨海貿易的「比較優勢」交換網
            </h3>
            <button class="tool-btn" style="background:var(--jade-primary); padding:8px 14px;" onclick="triggerTradeExchange()">
              🔄 點擊啟動跨海貿易交換動畫
            </button>
          </div>

          <div class="grid-3" style="align-items:center;">
            <div class="trade-node" id="trade-tw" onclick="triggerTradeExchange()">
              <div style="font-size:2rem;">🏝️</div>
              <div style="font-weight:900; font-size:1.15rem; color:#6EE7B7;">史前臺灣</div>
              <div style="font-size:0.95rem; color:#E2E8F0; margin-top:4px;">
                <strong>優勢出口：</strong>花蓮豐田玉料、精緻玉器<br/>
                <strong>本土缺乏：</strong>瑪瑙礦、玻璃原料與技術
              </div>
            </div>

            <div style="text-align:center; padding:10px;">
              <div id="trade-flow-visual" style="font-size:1.1rem; font-weight:800; color:#FBBF24; background:rgba(0,0,0,0.3); padding:12px; border-radius:12px;">
                ⛵ 點擊兩側區域，查看「各取所需」的貿易交換！
              </div>
            </div>

            <div class="trade-node" id="trade-sea" onclick="triggerTradeExchange()">
              <div style="font-size:2rem;">🌏</div>
              <div style="font-weight:900; font-size:1.15rem; color:#FDBA74;">東南亞 / 南亞印度 / 西亞</div>
              <div style="font-size:0.95rem; color:#E2E8F0; margin-top:4px;">
                <strong>優勢出口：</strong>彩色玻璃珠、紅瑪瑙珠、金屬器<br/>
                <strong>需求進口：</strong>優質臺灣閃玉飾品
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- 步驟 3-3：單元小結 -->
      <div class="sub-step-panel" id="s3-panel-3">
        <div class="summary-box" style="background:linear-gradient(135deg, #92400E 0%, #D97706 100%);">
          <h3 style="color:#FEF3C7;">📌 活動三單元小結（1 分鐘）</h3>
          <p>
            貿易源於<strong>「比較優勢」</strong>！因為臺灣缺乏天然瑪瑙礦與高溫煉製玻璃的原料與技術，史前先民便透過海上貿易網絡，<strong>出口臺灣優質的玉料，換回本土無法生產的玻璃與瑪瑙飾品</strong>，展現了古代區域貿易的高度互動與互惠！
          </p>
          <div style="margin-top:20px;">
            <button class="start-btn" style="background:var(--ocean-deep); padding:12px 24px; font-size:1.1rem;" onclick="goSlide(4)">
              進入隨堂快問快答檢核 ➔
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         SLIDE 4：總結檢核小挑戰（隨堂快問快答）
         ====================================================================== -->
    <section class="slide" id="slide-4">
      <div class="section-header" style="border-left-color:#16A34A;">
        <div>
          <span class="section-tag" style="background:#DCFCE7; color:#166534;">學習檢核｜全班搶答挑戰</span>
          <h2 class="section-title">🏆 隨堂快問快答：史前海上貿易小偵探</h2>
        </div>
        <button class="tool-btn" style="background:var(--ocean-mid); padding:10px 16px;" onclick="resetQuiz()">
          ↺ 重新作答
        </button>
      </div>

      <div class="grid-3">
        <!-- 第 1 題（對應活動一） -->
        <div class="card">
          <span class="section-tag">第 1 題｜海上玉路航行</span>
          <h3 style="font-size:1.18rem; color:var(--ocean-deep); margin:10px 0 14px;">
            史前南島語族能將沉重的臺灣玉石跨越巴士海峽運到東南亞，主要仰賴哪項造船與航海智慧？
          </h3>
          <button class="quiz-option" onclick="checkQuiz(1, this, false)">A. 裝設蒸汽引擎與羅盤指南針</button>
          <button class="quiz-option" onclick="checkQuiz(1, this, true)">B. 舷外浮桿帆船搭配季風與洋流導航</button>
          <button class="quiz-option" onclick="checkQuiz(1, this, false)">C. 沿著陸橋步行搬運到菲律賓</button>
          <div id="quiz-fb-1" style="margin-top:10px; font-weight:700; font-size:0.98rem;"></div>
        </div>

        <!-- 第 2 題（對應活動二） -->
        <div class="card">
          <span class="section-tag" style="background:var(--ocean-light); color:var(--ocean-deep);">第 2 題｜考古 C.S.I.</span>
          <h3 style="font-size:1.18rem; color:var(--ocean-deep); margin:10px 0 14px;">
            考古學家不破壞珍貴文物，就能證實東南亞雙頭獸玉耳飾來自花蓮豐田，是檢測出哪種獨特「化學指紋」？
          </h3>
          <button class="quiz-option" onclick="checkQuiz(2, this, true)">A. 鉻鐵礦微量包裹體與特定鋅/錳比例</button>
          <button class="quiz-option" onclick="checkQuiz(2, this, false)">B. 玉器背面刻有漢字產地印章</button>
          <button class="quiz-option" onclick="checkQuiz(2, this, false)">C. 玉石內含有大量黃金與鑽石結晶</button>
          <div id="quiz-fb-2" style="margin-top:10px; font-weight:700; font-size:0.98rem;"></div>
        </div>

        <!-- 第 3 題（對應活動三） -->
        <div class="card">
          <span class="section-tag" style="background:var(--amber-light); color:#92400E;">第 3 題｜物產與比較優勢</span>
          <h3 style="font-size:1.18rem; color:var(--ocean-deep); margin:10px 0 14px;">
            進入鐵器時代後，臺灣先民無法從零開始自製玻璃與瑪瑙飾品，最主要的原因是什麼？
          </h3>
          <button class="quiz-option" onclick="checkQuiz(3, this, false)">A. 史前臺灣人不喜歡鮮豔的飾品</button>
          <button class="quiz-option" onclick="checkQuiz(3, this, false)">B. 當時海上完全沒有船隻往來</button>
          <button class="quiz-option" onclick="checkQuiz(3, this, true)">C. 缺乏天然瑪瑙礦、玻璃原料與高溫煉製技術</button>
          <div id="quiz-fb-3" style="margin-top:10px; font-weight:700; font-size:0.98rem;"></div>
        </div>
      </div>
    </section>

  </main>

  <!-- ========================================================================
       留白思考 10 秒鐘覆蓋層 (Think-Time Overlay)
       ======================================================================== -->
  <div class="think-overlay" id="think-overlay" onclick="closeThinkTime()">
    <div class="think-modal" onclick="event.stopPropagation()">
      <span class="section-tag" style="background:var(--amber-light); color:#92400E; font-size:1rem;">
        🤫 全班留白思考時間（請安靜想一想，先不要舉手）
      </span>
      <h2 id="think-question-text" style="font-size:1.65rem; color:var(--ocean-deep); margin-top:14px;">
        請思考老師剛剛提出的探究問題！
      </h2>
      <div class="think-circle" id="think-countdown">10</div>
      <p id="think-status-msg" style="font-size:1.15rem; color:var(--ink-muted); font-weight:700; margin-bottom:20px;">
        腦力激盪中⋯⋯ 時間到後請舉手分享你的想法！
      </p>
      <button class="reveal-btn" style="background:var(--ocean-deep); font-size:1.1rem; padding:12px 26px;" onclick="closeThinkTime()">
        結束思考・回到課堂畫面
      </button>
    </div>
  </div>

  <!-- ========================================================================
       右下角快捷翻頁控制列
       ======================================================================== -->
  <div class="bottom-dock">
    <button class="dock-btn" onclick="prevSlide()" title="上一頁 (鍵盤 ←)">◀ 上一單元</button>
    <button class="dock-btn" onclick="nextSlide()" title="下一頁 (鍵盤 →)">下一單元 ▶</button>
  </div>

  <!-- ========================================================================
       完整內嵌互動 JavaScript 邏輯
       ======================================================================== -->
  <script>
    /* ------------------------------------------------------------------------
       1. 投影片切換與鍵盤方向鍵支援
       ------------------------------------------------------------------------ */
    let currentSlide = 0;
    const totalSlides = 5;

    function goSlide(index) {
      if (index < 0 || index >= totalSlides) return;
      currentSlide = index;

      // 更新投影片顯示
      document.querySelectorAll('.slide').forEach((el, idx) => {
        el.classList.toggle('active', idx === currentSlide);
      });

      // 更新頂部導覽按鈕高亮
      document.querySelectorAll('.nav-btn').forEach((btn, idx) => {
        btn.classList.toggle('active', idx === currentSlide);
      });

      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function nextSlide() {
      if (currentSlide < totalSlides - 1) goSlide(currentSlide + 1);
    }

    function prevSlide() {
      if (currentSlide > 0) goSlide(currentSlide - 1);
    }

    function startClass() {
      goSlide(1);
      resetTimer(true);
    }

    // 鍵盤左右方向鍵快捷切換
    document.addEventListener('keydown', (e) => {
      if (document.getElementById('think-overlay').classList.contains('active')) {
        if (e.key === 'Escape') closeThinkTime();
        return;
      }
      if (e.key === 'ArrowRight') nextSlide();
      if (e.key === 'ArrowLeft') prevSlide();
    });

    /* ------------------------------------------------------------------------
       2. 活動內步驟切換 (1.5分 / 2.5分 / 1分)
       ------------------------------------------------------------------------ */
    function switchSubStep(actNum, stepNum) {
      for (let i = 1; i <= 3; i++) {
        const tab = document.getElementById(`s${actNum}-tab-${i}`);
        const panel = document.getElementById(`s${actNum}-panel-${i}`);
        if (tab) tab.classList.toggle('active', i === stepNum);
        if (panel) panel.classList.toggle('active', i === stepNum);
      }
    }

    function toggleReveal(id) {
      const el = document.getElementById(id);
      if (el) el.classList.toggle('shown');
    }

    /* ------------------------------------------------------------------------
       3. 內建 5 分鐘活動分段倒數計時器
       ------------------------------------------------------------------------ */
    const TOTAL_SECONDS = 300; // 5 分鐘 = 300 秒
    let remainingSeconds = TOTAL_SECONDS;
    let timerInterval = null;
    let isTimerRunning = false;

    function updateTimerUI() {
      const mins = Math.floor(remainingSeconds / 60);
      const secs = remainingSeconds % 60;
      const display = document.getElementById('timer-display');
      const phaseLabel = document.getElementById('timer-phase-label');
      const progressBar = document.getElementById('timer-progress-bar');

      display.textContent = `${String(mins).padStart(2, '0')}:${String(secs).padStart(2, '0')}`;

      // 進度條比例
      const pct = (remainingSeconds / TOTAL_SECONDS) * 100;
      progressBar.style.width = `${pct}%`;

      // 分段階段提示：
      // 300s ~ 211s (前 1.5 分鐘)：情境引導
      // 210s ~ 61s  (中 2.5 分鐘)：核心探究
      // 60s  ~ 1s   (後 1.0 分鐘)：單元小結
      display.classList.remove('warning', 'danger');
      if (remainingSeconds === 0) {
        phaseLabel.textContent = '⏰ 本活動時間到！';
        display.classList.add('danger');
      } else if (remainingSeconds > 210) {
        phaseLabel.textContent = '① 情境引導 (1.5分)';
      } else if (remainingSeconds > 60) {
        phaseLabel.textContent = '② 核心探究 (2.5分)';
        display.classList.add('warning');
      } else {
        phaseLabel.textContent = '③ 單元小結 (1.0分)';
        display.classList.add('danger');
      }
    }

    function toggleTimer() {
      const btn = document.getElementById('timer-toggle-btn');
      if (isTimerRunning) {
        clearInterval(timerInterval);
        isTimerRunning = false;
        btn.textContent = '▶ 繼續';
      } else {
        if (remainingSeconds <= 0) remainingSeconds = TOTAL_SECONDS;
        isTimerRunning = true;
        btn.textContent = '⏸ 暫停';
        timerInterval = setInterval(() => {
          if (remainingSeconds > 0) {
            remainingSeconds--;
            updateTimerUI();
          } else {
            clearInterval(timerInterval);
            isTimerRunning = false;
            btn.textContent = '▶ 開始';
          }
        }, 1000);
      }
    }

    function resetTimer(autoStart = false) {
      clearInterval(timerInterval);
      isTimerRunning = false;
      remainingSeconds = TOTAL_SECONDS;
      document.getElementById('timer-toggle-btn').textContent = '▶ 開始';
      updateTimerUI();
      if (autoStart) toggleTimer();
    }

    /* ------------------------------------------------------------------------
       4. 留白思考時間 10 秒倒數覆蓋層
       ------------------------------------------------------------------------ */
    let thinkInterval = null;

    function startThinkTime(customQuestion) {
      clearInterval(thinkInterval);
      const overlay = document.getElementById('think-overlay');
      const countEl = document.getElementById('think-countdown');
      const msgEl = document.getElementById('think-status-msg');
      const qEl = document.getElementById('think-question-text');

      if (customQuestion) {
        qEl.textContent = `「${customQuestion}」`;
      } else {
        // 依據目前所在投影片自動抓取對應探究問題
        const defaultQs = [
          '史前臺灣如何與海外世界進行跨海交流？',
          '史前人類沒有現代交通工具，玉石怎麼運到東南亞？',
          '考古學家怎麼知道東南亞出土的玉石或臺灣飾品是外來的？',
          '進入鐵器時代後，臺灣為什麼沒有辦法自己製作玻璃、瑪瑙飾品？',
          '回顧今天的三個探究活動，你學到了哪些史前貿易的秘密？'
        ];
        qEl.textContent = `「${defaultQs[currentSlide]}」`;
      }

      let sec = 10;
      countEl.textContent = sec;
      countEl.style.borderColor = '#D97706';
      countEl.style.color = '#B45309';
      msgEl.textContent = '腦力激盪中⋯⋯ 時間到後請舉手分享你的想法！';
      overlay.classList.add('active');

      thinkInterval = setInterval(() => {
        sec--;
        if (sec > 0) {
          countEl.textContent = sec;
        } else {
          clearInterval(thinkInterval);
          countEl.textContent = '0';
          countEl.style.borderColor = '#16A34A';
          countEl.style.color = '#15803D';
          msgEl.textContent = '🔔 時間到！請邀請同學舉手發表看法！';
        }
      }, 1000);
    }

    function closeThinkTime() {
      clearInterval(thinkInterval);
      document.getElementById('think-overlay').classList.remove('active');
    }

    /* ------------------------------------------------------------------------
       5. 活動一互動：季風切換 & 舷外浮桿帆船熱點解析
       ------------------------------------------------------------------------ */
    function setMonsoon(season) {
      const btnNe = document.getElementById('btn-monsoon-ne');
      const btnSw = document.getElementById('btn-monsoon-sw');
      const layerNe = document.getElementById('wind-layer-ne');
      const layerSw = document.getElementById('wind-layer-sw');
      const desc = document.getElementById('monsoon-desc');
      const routes = ['route-1', 'route-2', 'route-3'];

      if (season === 'ne') {
        btnNe.classList.add('active-ne');
        btnSw.classList.remove('active-sw');
        layerNe.style.display = 'block';
        layerSw.style.display = 'none';
        routes.forEach(id => {
          const r = document.getElementById(id);
          r.classList.remove('route-flow-return');
          r.classList.add('route-flow-outbound');
        });
        desc.style.background = '#E0F2FE';
        desc.style.borderLeftColor = '#0284C7';
        desc.style.color = '#0369A1';
        desc.innerHTML = '❄️ <strong>冬季【東北季風】順風南下：</strong>每年秋冬東北季風吹起，史前航海家順風跨越巴士海峽，將花蓮豐田玉輸往菲律賓、越南與泰國！';
      } else {
        btnSw.classList.add('active-sw');
        btnNe.classList.remove('active-ne');
        layerNe.style.display = 'none';
        layerSw.style.display = 'block';
        routes.forEach(id => {
          const r = document.getElementById(id);
          r.classList.remove('route-flow-outbound');
          r.classList.add('route-flow-return');
        });
        desc.style.background = '#FEF3C7';
        desc.style.borderLeftColor = '#D97706';
        desc.style.color = '#92400E';
        desc.innerHTML = '☀️ <strong>夏季【西南季風 + 黑潮】北上返航：</strong>春夏吹起西南季風，配合強勁向北流的「黑潮洋流」，船隊滿載東南亞特產順利返回臺灣！';
      }
    }

    function showBoatDetail(part) {
      const box = document.getElementById('boat-detail-box');
      const details = {
        1: {
          title: '① 編織植物纖維風帆（蟹爪帆）：',
          text: '利用林投葉或樹皮纖維編織成輕巧堅韌的風帆，能靈活調整角度捕捉季風推力，即使逆風也能「之字形」前進！'
        },
        2: {
          title: '② 流線型窄長主船身（獨木舟）：',
          text: '以整棵巨木挖空製成，船身窄長阻力小、航行速度快，船艙內部可安全擺放沉重的玉石原礦與交易貨物。'
        },
        3: {
          title: '③ 舷外浮桿（平衡穩定器）：',
          text: '在主船身兩側綁上輕木浮桿，就像腳踏車的「輔助輪」，能大幅增加浮力與穩定度，面對巴士海峽的大浪也不易翻覆！'
        }
      };
      const item = details[part];
      box.innerHTML = `<strong style="color:var(--jade-dark); font-size:1.1rem;">${item.title}</strong>
                       <p style="color:var(--ink-dark); margin-top:4px; font-size:1.05rem;">${item.text}</p>`;
    }

    /* ------------------------------------------------------------------------
       6. 活動二互動：考古 C.S.I. 光譜儀切換與掃描動畫
       ------------------------------------------------------------------------ */
    function selectInstrument(type) {
      ['raman', 'xrf', 'icpms'].forEach(k => {
        document.getElementById(`inst-${k}`).classList.toggle('active', k === type);
      });

      const desc = document.getElementById('inst-desc');
      const specTitle = document.getElementById('spectrum-title');

      if (type === 'raman') {
        desc.innerHTML = '<strong>拉曼光譜儀 (Raman)：</strong>用低功率雷射光照射玉器，完全不傷文物，即可精準測出「透閃石」晶體結構與<strong>鉻鐵礦</strong>包裹體。';
        specTitle.textContent = '📊 拉曼光譜：透閃石與鉻鐵礦特徵波峰';
      } else if (type === 'xrf') {
        desc.innerHTML = '<strong>X光螢光光譜儀 (XRF)：</strong>以 X 光激發玉器元素，快速測出鐵、鎂、鈣以及關鍵的<strong>鋅（Zn）與錳（Mn）</strong>含量比例。';
        specTitle.textContent = '📊 XRF 元素分析：鋅(Zn)與錳(Mn)指紋比對';
      } else {
        desc.innerHTML = '<strong>感應偶合電漿質譜儀 (ICP-MS)：</strong>具備極高靈敏度，能偵測百萬分之一級別的超微量稀土元素，精準鎖定花蓮豐田礦脈。';
        specTitle.textContent = '📊 ICP-MS 超微量元素指紋圖譜';
      }
      runCsiScan();
    }

    function runCsiScan() {
      const laser = document.getElementById('csi-laser');
      const status = document.getElementById('scan-status-text');
      const banner = document.getElementById('csi-result-banner');

      laser.classList.remove('scanning');
      void laser.offsetWidth; // 觸發重繪以重啟動畫
      laser.classList.add('scanning');

      status.textContent = '⚡ 雷射非破壞掃描進行中...';
      status.style.color = '#FBBF24';
      banner.style.opacity = '0.5';

      setTimeout(() => {
        status.textContent = '✅ 掃描完成・指紋完全吻合';
        status.style.color = '#34D399';
        banner.style.opacity = '1';
      }, 1500);
    }

    /* ------------------------------------------------------------------------
       7. 活動三互動：比較優勢跨海貿易交換模擬
       ------------------------------------------------------------------------ */
    let tradeStep = 0;
    function triggerTradeExchange() {
      const tw = document.getElementById('trade-tw');
      const sea = document.getElementById('trade-sea');
      const visual = document.getElementById('trade-flow-visual');

      tw.classList.add('selected');
      sea.classList.add('selected');

      tradeStep = (tradeStep + 1) % 2;
      if (tradeStep === 1) {
        visual.innerHTML = `
          <div style="color:#6EE7B7; margin-bottom:6px;">臺灣輸出 ➔ 💎 花蓮豐田玉料、雙頭獸玉飾</div>
          <div style="color:#FDBA74;">海外輸入 ➔ 📿 印度/西亞彩色玻璃珠、紅瑪瑙珠</div>
          <div style="font-size:0.88rem; color:#CBD5E1; margin-top:6px;">✨ 雙方各展所長（比較優勢），創造雙贏貿易網絡！</div>
        `;
      } else {
        visual.innerHTML = `
          <div style="color:#FDE68A; margin-bottom:4px;">⚖️ 為什麼要交換？</div>
          <div style="font-size:0.95rem; color:#FFFFFF;">臺灣有世界級優質閃玉，但無天然瑪瑙礦與高溫煉玻璃技術；透過貿易互補有無！</div>
        `;
      }
    }

    /* ------------------------------------------------------------------------
       8. 隨堂快問快答互動邏輯
       ------------------------------------------------------------------------ */
    function checkQuiz(qNum, btnEl, isCorrect) {
      const card = btnEl.parentElement;
      const options = card.querySelectorAll('.quiz-option');
      const fb = document.getElementById(`quiz-fb-${qNum}`);

      options.forEach(opt => opt.classList.remove('correct', 'wrong'));

      if (isCorrect) {
        btnEl.classList.add('correct');
        fb.style.color = '#15803D';
        fb.textContent = '🎉 答對了！完全掌握本單元的探究重點！';
      } else {
        btnEl.classList.add('wrong');
        fb.style.color = '#B91C1C';
        fb.textContent = '🤔 再想一想喔！可以點擊其他選項試試看。';
      }
    }

    function resetQuiz() {
      document.querySelectorAll('.quiz-option').forEach(opt => opt.classList.remove('correct', 'wrong'));
      [1, 2, 3].forEach(n => {
        document.getElementById(`quiz-fb-${n}`).textContent = '';
      });
    }

    /* ------------------------------------------------------------------------
       9. 大螢幕投影字體放大切換
       ------------------------------------------------------------------------ */
    function toggleFontSize() {
      document.body.classList.toggle('large-projection');
      const btn = document.getElementById('font-btn');
      btn.textContent = document.body.classList.contains('large-projection') ? '🔍 標準字體' : '🔍 放大字體';
    }

    // 初始化計時器畫面
    updateTimerUI();
  </script>
</body>
</html>
