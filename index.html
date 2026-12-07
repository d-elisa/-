<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>天命组织 · 神圣序章</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Cinzel', 'Times New Roman', serif;
    }

    body {
      background: #0a1f2e;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      overflow: hidden;
      position: relative;
    }

    /* 梵蒂冈国徽背景图案 (装饰性重复) */
    .vatican-bg {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 1;
      opacity: 0.15;
      background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100" width="100" height="100"><g fill="%23c9a84c" opacity="0.5"><path d="M50 10 L60 40 L90 40 L65 58 L75 88 L50 70 L25 88 L35 58 L10 40 L40 40 Z"/><circle cx="50" cy="50" r="8" fill="none" stroke="%23c9a84c" stroke-width="2"/></g></svg>');
      background-repeat: repeat;
      background-size: 180px 180px;
      background-position: 0 0;
      animation: slowDrift 90s linear infinite;
    }

    @keyframes slowDrift {
      0% { background-position: 0 0; }
      100% { background-position: 200px 200px; }
    }

    /* 主容器 */
    .app {
      position: relative;
      width: 100%;
      max-width: 1200px;
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      z-index: 10;
      padding: 1rem;
    }

    /* 第一幕：圣经结局文字 */
    .intro-screen {
      position: absolute;
      inset: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      background: radial-gradient(circle at center, #0e2b3d 0%, #05131f 100%);
      transition: opacity 1.2s ease, visibility 1.2s;
      z-index: 100;
      padding: 1.5rem;
    }

    .intro-screen.hidden {
      opacity: 0;
      visibility: hidden;
      pointer-events: none;
    }

    .bible-verse {
      color: #d9c28b;
      font-size: clamp(1.1rem, 5vw, 2rem);
      letter-spacing: 0.12em;
      text-shadow: 0 0 18px rgba(200, 170, 80, 0.6);
      font-weight: 400;
      line-height: 2.2;
      max-width: 900px;
      border-top: 1px solid #a48c4b;
      border-bottom: 1px solid #a48c4b;
      padding: 2rem 1rem;
      background: rgba(0, 0, 0, 0.25);
      backdrop-filter: blur(2px);
    }

    .bible-verse span {
      display: block;
      font-size: 0.8em;
      color: #b8a87c;
      margin-top: 1rem;
      letter-spacing: 0.2em;
    }

    /* 指纹区域 */
    .fingerprint-area {
      position: absolute;
      inset: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      background: transparent;
      opacity: 0;
      visibility: hidden;
      transition: opacity 1s ease 0.3s, visibility 1s;
      z-index: 110;
      pointer-events: none;
    }

    .fingerprint-area.active {
      opacity: 1;
      visibility: visible;
      pointer-events: auto;
    }

    .fingerprint {
      width: 160px;
      height: 160px;
      border-radius: 50%;
      border: 2px solid #c9a84c;
      display: flex;
      align-items: center;
      justify-content: center;
      background: rgba(10, 40, 60, 0.6);
      box-shadow: 0 0 40px #c9a84c88, inset 0 0 30px #1e4a66;
      transition: all 0.3s;
      cursor: pointer;
      touch-action: none;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }

    .fingerprint svg {
      width: 95px;
      height: 95px;
      fill: none;
      stroke: #e6d5a8;
      stroke-width: 2.5;
      stroke-linecap: round;
      stroke-linejoin: round;
      filter: drop-shadow(0 0 8px #d4af37);
      opacity: 0.9;
    }

    .fingerprint .hold-hint {
      color: #bea66b;
      font-size: 0.9rem;
      letter-spacing: 0.3em;
      margin-top: 1.8rem;
      text-transform: uppercase;
      font-weight: 300;
      border-bottom: 1px dashed #a48c4b;
      padding-bottom: 0.5rem;
    }

    .fingerprint.pressed {
      transform: scale(0.95);
      box-shadow: 0 0 60px #f5e7b0, inset 0 0 40px #4f7b93;
      border-color: #f5e7b0;
    }

    /* 主内容 (长按成功后显示) */
    .main-content {
      width: 100%;
      height: 100%;
      opacity: 0;
      visibility: hidden;
      transition: opacity 1.2s ease 0.3s, visibility 1.2s;
      display: flex;
      flex-direction: column;
      background: transparent;
      position: relative;
      z-index: 50;
      overflow-y: auto;
      padding: 1rem 0.8rem 2rem;
      scrollbar-width: thin;
      scrollbar-color: #a48c4b #0a1f2e;
    }

    .main-content.visible {
      opacity: 1;
      visibility: visible;
    }

    .main-content::-webkit-scrollbar {
      width: 6px;
    }
    .main-content::-webkit-scrollbar-track {
      background: #0a1f2e;
    }
    .main-content::-webkit-scrollbar-thumb {
      background: #a48c4b;
      border-radius: 4px;
    }

    /* 标题区域 */
    .header-title {
      text-align: center;
      margin-top: 0.5rem;
      margin-bottom: 1.8rem;
    }

    .header-title h1 {
      font-size: clamp(1.9rem, 7vw, 3.2rem);
      color: #f0e6cf;
      letter-spacing: 0.4em;
      text-shadow: 0 0 20px #d4af37, 0 0 40px #1d4b66;
      font-weight: 500;
      text-transform: uppercase;
    }

    .header-title p {
      color: #c9b87c;
      letter-spacing: 0.5em;
      font-size: 0.85rem;
      margin-top: 0.5rem;
      opacity: 0.9;
    }

    /* 卡片网格 */
    .cards-grid {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 1.5rem;
      max-width: 1100px;
      margin: 0 auto;
      width: 100%;
      padding: 0.5rem;
    }

    .card {
      flex: 1 1 280px;
      max-width: 350px;
      background: rgba(8, 28, 42, 0.75);
      backdrop-filter: blur(6px);
      border: 1px solid #7c6a3a;
      border-radius: 2px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.6), 0 0 20px rgba(200, 170, 70, 0.2);
      padding: 1.5rem 1.2rem 1.8rem;
      color: #d8cfb0;
      transition: transform 0.25s, box-shadow 0.3s;
      display: flex;
      flex-direction: column;
      position: relative;
    }

    .card:hover {
      transform: translateY(-8px);
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.8), 0 0 30px #c9a84c88;
      border-color: #c9a84c;
    }

    .card::before {
      content: '';
      position: absolute;
      top: 6px;
      left: 6px;
      right: 6px;
      bottom: 6px;
      border: 1px solid #a48c4b44;
      pointer-events: none;
    }

    .card h2 {
      color: #f0e2b0;
      font-size: 1.5rem;
      letter-spacing: 0.08em;
      margin-bottom: 1rem;
      border-bottom: 1px solid #a48c4b;
      padding-bottom: 0.5rem;
      display: flex;
      align-items: center;
      gap: 0.6rem;
      font-weight: 500;
    }

    .card h2 svg {
      width: 1.6rem;
      height: 1.6rem;
      fill: #c9a84c;
    }

    .card p {
      font-size: 0.95rem;
      line-height: 1.7;
      margin-bottom: 0.8rem;
      font-family: 'Georgia', 'Times New Roman', serif;
    }

    .card .sub-section {
      margin-top: 0.6rem;
      border-left: 2px solid #c9a84c;
      padding-left: 0.9rem;
    }

    .card .sub-section strong {
      color: #e6d5a8;
      font-weight: 600;
      letter-spacing: 0.04em;
      display: block;
      margin-top: 0.6rem;
      font-size: 0.98rem;
    }

    .card .sub-section span {
      color: #c2b590;
      font-size: 0.9rem;
      font-style: italic;
    }

    .card .highlight {
      color: #f5e7b0;
      font-weight: 500;
      border-bottom: 1px dotted #b89f5c;
    }

    /* 装饰性国徽 (卡片内) */
    .card-emblem {
      text-align: center;
      font-size: 2rem;
      line-height: 1;
      margin-bottom: 0.5rem;
      opacity: 0.7;
      color: #b8a45c;
    }

    /* 隐藏状态 */
    .hidden {
      display: none !important;
    }

    /* 响应式微调 */
    @media (max-width: 600px) {
      .bible-verse {
        font-size: 1rem;
        padding: 1.2rem 0.8rem;
        letter-spacing: 0.08em;
      }
      .fingerprint {
        width: 130px;
        height: 130px;
      }
      .fingerprint svg {
        width: 70px;
        height: 70px;
      }
      .card {
        padding: 1.2rem 1rem;
      }
      .card h2 {
        font-size: 1.3rem;
      }
    }
  </style>
</head>
<body>
  <!-- 梵蒂冈国徽背景层 -->
  <div class="vatican-bg"></div>

  <div class="app">
    <!-- 1. 圣经结局文字 -->
    <div class="intro-screen" id="introScreen">
      <div class="bible-verse">
        “我又看见一个新天新地，<br>
        因为先前的天地已经过去了，<br>
        海也不再有了。”<br>
        <span>—— 启示录 21:1</span>
      </div>
    </div>

    <!-- 2. 指纹长按进入 -->
    <div class="fingerprint-area" id="fingerprintArea">
      <div class="fingerprint" id="fingerprint">
        <!-- 指纹SVG图标 -->
        <svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
          <path d="M50 10 C25 10 10 30 10 50 C10 70 25 90 50 90 C75 90 90 70 90 50 C90 30 75 10 50 10 Z" stroke="currentColor" fill="none" stroke-width="2.5"/>
          <path d="M50 22 C35 22 22 35 22 50 C22 65 35 78 50 78 C65 78 78 65 78 50 C78 35 65 22 50 22 Z" stroke="currentColor" fill="none" stroke-width="2.5"/>
          <path d="M50 34 C40 34 32 42 32 50 C32 58 40 66 50 66 C60 66 68 58 68 50 C68 42 60 34 50 34 Z" stroke="currentColor" fill="none" stroke-width="2.5"/>
          <path d="M50 45 C45 45 40 49 40 54 C40 59 45 63 50 63 C55 63 60 59 60 54 C60 49 55 45 50 45 Z" stroke="currentColor" fill="none" stroke-width="2"/>
          <circle cx="50" cy="54" r="3" fill="#c9a84c"/>
        </svg>
      </div>
      <div class="hold-hint">长按指纹 · 进入天命</div>
    </div>

    <!-- 3. 主内容 (三个资料框) -->
    <div class="main-content" id="mainContent">
      <div class="header-title">
        <h1>天命</h1>
        <p>PROVIDENCE · 梵蒂冈 · 普世圣座</p>
      </div>

      <div class="cards-grid">
        <!-- 卡片1: 天命介绍与历史 -->
        <div class="card">
          <div class="card-emblem">✠</div>
          <h2>
            <svg viewBox="0 0 24 24" width="24" height="24"><path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5"/></svg>
            使命与历史
          </h2>
          <p><span class="highlight">天命</span>是一个为将主的福音传道世界，同时保护兄弟姊妹而建立的宗教组织。</p>
          <p>我们以信仰为盾，以慈悲为剑，在动荡的时代中守护灵魂与秩序。</p>
          <div class="sub-section">
            <strong>历史溯源</strong>
            <span>公元5世纪，天命重建。经过数个世纪的发展，成为整个地球首屈一指的普世宗教主义组织。</span>
          </div>
        </div>

        <!-- 卡片2: 武装力量 -->
        <div class="card">
          <div class="card-emblem">⚔️</div>
          <h2>
            <svg viewBox="0 0 24 24" width="24" height="24"><path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5"/></svg>
            武装力量
          </h2>
          <p><span class="highlight">常规部队</span>是天命的武装力量，负责日常防御与维和任务。</p>
          <div class="sub-section">
            <strong>女武神部队</strong>
            <span>对抗丝构体的重要力量。由信仰坚定的女性战士组成，以圣光与利刃守护战线。</span>
            <strong>骑士部队</strong>
            <span>对抗丝构体的核心精锐。传承古老誓约，身着圣铠，冲锋于最危险的深渊。</span>
          </div>
          <p style="margin-top:0.8rem; font-size:0.9rem; color:#b8a87c;">—— 他们是天命对抗丝构体的重要力量。</p>
        </div>

        <!-- 卡片3: 主教与教皇 -->
        <div class="card">
          <div class="card-emblem">🕊️</div>
          <h2>
            <svg viewBox="0 0 24 24" width="24" height="24"><path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5"/></svg>
            圣座主教
          </h2>
          <p><span class="highlight">卡莲·卡斯兰娜</span> 为天命主教，同时亦是梵蒂冈教皇。</p>
          <p>她是一位富有善良与任性之人，以慈悲之心引领信众，以坚定之手守护真理。</p>
          <div class="sub-section">
            <strong>格言</strong>
            <span>“只要还有一人需要救赎，天命便不会停下脚步。”</span>
          </div>
        </div>
      </div>
    </div>
  </div>

  <script>
    (function() {
      const introScreen = document.getElementById('introScreen');
      const fingerprintArea = document.getElementById('fingerprintArea');
      const fingerprint = document.getElementById('fingerprint');
      const mainContent = document.getElementById('mainContent');

      // 指纹长按相关变量
      let pressTimer = null;
      let longPressDuration = 800; // 毫秒
      let isPressed = false;
      let isActivated = false; // 防止重复触发

      // 1. 显示圣经文字，2.5秒后过渡到指纹区
      setTimeout(() => {
        introScreen.classList.add('hidden');
        // 短暂延迟后显示指纹区域
        setTimeout(() => {
          fingerprintArea.classList.add('active');
        }, 150);
      }, 2800);

      // 2. 指纹长按逻辑 (鼠标 / 触摸)
      function startPress(e) {
        e.preventDefault(); // 防止触摸时页面滚动或菜单弹出
        if (isActivated) return;
        isPressed = true;
        fingerprint.classList.add('pressed');

        // 清除可能存在的旧定时器
        if (pressTimer) clearTimeout(pressTimer);

        pressTimer = setTimeout(() => {
          // 长按成功
          if (isPressed && !isActivated) {
            isActivated = true;
            fingerprint.classList.remove('pressed');
            // 隐藏指纹区域，显示主内容
            fingerprintArea.classList.remove('active');
            fingerprintArea.style.opacity = '0';
            fingerprintArea.style.visibility = 'hidden';
            mainContent.classList.add('visible');
            // 可选：从DOM隐藏指纹区，但保留过渡效果
            setTimeout(() => {
              fingerprintArea.style.display = 'none';
            }, 800);
          }
        }, longPressDuration);
      }

      function cancelPress() {
        isPressed = false;
        fingerprint.classList.remove('pressed');
        if (pressTimer) {
          clearTimeout(pressTimer);
          pressTimer = null;
        }
      }

      // 鼠标事件
      fingerprint.addEventListener('mousedown', startPress);
      fingerprint.addEventListener('mouseup', cancelPress);
      fingerprint.addEventListener('mouseleave', cancelPress);

      // 触摸事件
      fingerprint.addEventListener('touchstart', startPress, { passive: false });
      fingerprint.addEventListener('touchend', cancelPress);
      fingerprint.addEventListener('touchcancel', cancelPress);

      // 阻止长按弹出上下文菜单 (针对移动端)
      fingerprint.addEventListener('contextmenu', (e) => e.preventDefault());

      // 如果用户长按期间移出指纹区域，取消 (mouseleave已处理，touch通过cancel)
      // 额外安全：如果用户在别处释放鼠标/手指
      document.addEventListener('mouseup', () => {
        if (isPressed) cancelPress();
      });
      document.addEventListener('touchend', () => {
        if (isPressed) cancelPress();
      });

      // 防止在指纹区域外误触取消 (触摸时手指滑动到外面，通过touchcancel处理)
      fingerprint.addEventListener('touchmove', (e) => {
        // 如果触摸移动到指纹外，我们可以取消，但为了体验简单，保持原样，多数手机会触发touchcancel
        // 但也可以不做额外处理
      }, { passive: true });

      // 确保激活后不再响应
    })();
  </script>
</body>
</html># -
