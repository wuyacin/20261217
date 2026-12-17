---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://wuyacin.github.io/20261217/
📦 **程式碼壓縮檔下載**：https://wuyacin.github.io/20261217/%E7%B9%B3%E4%BA%A4/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/wuyacin/20261217
📝 **HackMD 筆記**：https://hackmd.io/@wyccc/ryGPGfWW7e
:::

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/17 14:29:19

:::success
```tex!
【角色】你是熟悉 three.js 和網頁遊戲的程式老師，請用大一同學聽得懂的話說明你做了什麼
【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。
【目標】依照本專案需求書，做出一個 3D 小鎮網頁：主角可以走進電玩店玩 p5.js 遊戲，闖關完成後從店裡跑出來
【使用對象】大一同學與老師，用電腦（鍵盤）和手機（觸控）試玩
【內容】40×40 草地、十字道路、4 棟顏色不同的房子（方塊加四角錐屋頂，多邊形方塊與圓形屋頂）、8 棵樹；電玩店是深紫色大房子，屋頂招牌用 CanvasTexture 寫「GAME 電玩店」（霓虹粉紅字）；主角用方塊身體、球形頭、圓柱手腳組成，戴紅色帽子，帶一隻狗；遊戲在 game/index.html，數學題目內容寫在math/index.html
【版面】網頁全螢幕；相機在主角後上方跟隨；提示文字在畫面下方中央；遊戲用全螢幕 iframe 蓋在 3D 畫面上；過關橫幅在畫面上方中央；手機時左下角放 ↑↓←→ 按鈕、右下角放圓形「E」按鈕，提示文字改放畫面上方
【互動】滑鼠按到哪，主角就會走到哪裡，方向鍵或 WASD 走路和轉彎，碰到房子停住；走到電玩店門口 2 公尺內顯示「按 E 開門」；
按 E：門繞著門邊轉開 → 主角自動走進門裡、畫面變黑 → 顯示 game/index.html（載入後讓遊戲取得鍵盤焦點）；
遊戲走到出口時會送出 postMessage 訊息 { type: "game-cleared", score }：收到後關掉遊戲，主角從門裡往外跑、跳一下舉起雙手，上方跳出「闖關完成！得分 n / 3」，然後門關上、可以繼續走
【限制】three.js 用 lib/three.module.js（在 index.html 用 importmap 設定 "three"），不要用 CDN，也不要載入外部模型、圖片或字型；3D 物件全部用 three.js 內建幾何組合；game 資料夾不要修改；請給我完整的檔案內容並註明檔名，每一段程式都加中文註解
【驗收條件】
1. 當我開啟網頁，應該看到小鎮、電玩店招牌和主角
2. 當我按住 ↑，應該看到主角往前走、手腳擺動，撞到房子會停住
3. 當我走到電玩店門口按 E，應該看到門轉開、主角走進去，接著出現 p5.js 遊戲
4. 當我在遊戲裡答完題、走到出口，應該看到回到小鎮、主角從門裡跑出來，上方顯示得分
5. 當我用 F12 切換成手機模式，應該看到方向按鈕和 E 按鈕可以用

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
**index.html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>小鎮電玩店</title>

  <!-- 設定 importmap，讓程式可以直接 import 'three' 並載入本機 lib/three.module.js（不使用 CDN） -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>

  <style>
    /* 全螢幕設定，隱藏捲軸 */
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #87ceeb;
      font-family: "Microsoft JhengHei", "PingFang TC", system-ui, sans-serif;
    }

    /* 3D 畫布容器 */
    #canvas-container {
      width: 100%;
      height: 100%;
      position: fixed;
      inset: 0;
    }

    /* 若發生錯誤，在畫面左上角顯示原因，避免只看到黑頻 */
    #error-box {
      position: fixed;
      top: 12px;
      left: 12px;
      background: rgba(180, 20, 40, 0.92);
      color: #fff;
      padding: 10px 14px;
      border-radius: 8px;
      font-size: 13px;
      max-width: 90vw;
      display: none;
      z-index: 99;
      white-space: pre-wrap;
    }

    /* 提示文字（電腦版在畫面下方中央） */
    #prompt-text {
      position: fixed;
      bottom: 28px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(15, 10, 30, 0.85);
      color: #fff;
      padding: 10px 22px;
      border-radius: 999px;
      border: 2px solid #ff4db8;
      font-size: 18px;
      font-weight: bold;
      letter-spacing: 1px;
      box-shadow: 0 0 14px rgba(255, 77, 184, 0.55);
      pointer-events: none;
      display: none;
      z-index: 20;
      white-space: nowrap;
    }

    /* 闖關完成橫幅（畫面上方中央） */
    #clear-banner {
      position: fixed;
      top: 24px;
      left: 50%;
      transform: translateX(-50%);
      background: linear-gradient(135deg, #2b1055, #7597de);
      color: #ffe866;
      padding: 14px 32px;
      border-radius: 16px;
      border: 3px solid #ffe866;
      font-size: 24px;
      font-weight: bold;
      box-shadow: 0 8px 28px rgba(0, 0, 0, 0.5);
      pointer-events: none;
      display: none;
      z-index: 25;
      white-space: nowrap;
    }

    /* 過場黑幕（預設透明，不要擋住畫面） */
    #fade-overlay {
      position: fixed;
      inset: 0;
      background: #000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.6s ease;
      z-index: 30;
    }

    /* 全螢幕 p5.js 遊戲 iframe */
    #game-frame {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      border: none;
      display: none;
      z-index: 40;
      background: #000;
    }

    /* 手機虛擬按鍵容器 */
    #mobile-controls {
      display: none;
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 22;
    }

    #dpad {
      position: fixed;
      left: 20px;
      bottom: 24px;
      width: 150px;
      height: 150px;
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      grid-template-rows: repeat(3, 1fr);
      gap: 6px;
      pointer-events: auto;
    }

    .pad-btn {
      background: rgba(255, 255, 255, 0.28);
      border: 2px solid rgba(255, 255, 255, 0.7);
      border-radius: 12px;
      color: #fff;
      font-size: 22px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      touch-action: none;
    }

    .pad-btn:active,
    .pad-btn.active {
      background: rgba(255, 77, 184, 0.7);
    }

    #btn-up    { grid-column: 2; grid-row: 1; }
    #btn-left  { grid-column: 1; grid-row: 2; }
    #btn-right { grid-column: 3; grid-row: 2; }
    #btn-down  { grid-column: 2; grid-row: 3; }

    #btn-action {
      position: fixed;
      right: 26px;
      bottom: 44px;
      width: 76px;
      height: 76px;
      border-radius: 50%;
      background: rgba(255, 77, 184, 0.8);
      border: 3px solid #fff;
      color: #fff;
      font-size: 28px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 4px 16px rgba(255, 77, 184, 0.55);
      pointer-events: auto;
      touch-action: none;
    }

    #btn-action:active {
      transform: scale(0.92);
      background: rgba(255, 77, 184, 1);
    }

    @media (max-width: 768px), (pointer: coarse) {
      #mobile-controls {
        display: block;
      }
      #prompt-text {
        bottom: auto;
        top: 18px;
        font-size: 16px;
        padding: 8px 18px;
      }
      #clear-banner {
        top: 66px;
        font-size: 18px;
        padding: 10px 20px;
      }
    }
  </style>
</head>
<body>
  <div id="canvas-container"></div>
  <div id="error-box"></div>
  <div id="prompt-text">按 E 開門</div>
  <div id="clear-banner">闖關完成！得分 0 / 3</div>
  <div id="fade-overlay"></div>
  <iframe id="game-frame" title="電玩店遊戲"></iframe>

  <div id="mobile-controls">
    <div id="dpad">
      <button class="pad-btn" id="btn-up" aria-label="前進">↑</button>
      <button class="pad-btn" id="btn-left" aria-label="左轉">←</button>
      <button class="pad-btn" id="btn-right" aria-label="右轉">→</button>
      <button class="pad-btn" id="btn-down" aria-label="後退">↓</button>
    </div>
    <button id="btn-action" aria-label="開門">E</button>
  </div>

  <script>
    // 捕捉全域錯誤，避免發生例外時只看到黑頻
    window.addEventListener('error', (event) => {
      const box = document.getElementById('error-box');
      if (box) {
        box.style.display = 'block';
        box.textContent = '發生錯誤：' + (event.message || '未知錯誤') +
          (location.protocol === 'file:' ? '\n請用 Live Server（http://...）開啟，不要直接雙擊檔案！' : '');
      }
    });
  </script>

  <script type="module">
    // ==================== 1. 引入 Three.js ====================
    import * as THREE from 'three';

    // ==================== 2. 取得畫面元件與初始化場景、相機、渲染器 ====================
    const container = document.getElementById('canvas-container');
    const promptEl = document.getElementById('prompt-text');
    const clearBannerEl = document.getElementById('clear-banner');
    const fadeOverlay = document.getElementById('fade-overlay');
    const gameFrame = document.getElementById('game-frame');

    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87ceeb); // 小鎮天空藍背景
    scene.fog = new THREE.Fog(0x87ceeb, 32, 78);   // 遠方霧氣增加空間深度

    const camera = new THREE.PerspectiveCamera(
      60,
      Math.max(1, window.innerWidth) / Math.max(1, window.innerHeight),
      0.1,
      200
    );

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.BasicShadowMap;
    container.appendChild(renderer.domElement);

    // 環境光與平行光（太陽光），讓 3D 建築與角色有立體陰影
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.8);
    scene.add(ambientLight);

    const dirLight = new THREE.DirectionalLight(0xfff6e5, 0.9);
    dirLight.position.set(18, 28, 16);
    dirLight.castShadow = true;
    dirLight.shadow.mapSize.width = 1024;
    dirLight.shadow.mapSize.height = 1024;
    const shadowBound = 24;
    dirLight.shadow.camera.left = -shadowBound;
    dirLight.shadow.camera.right = shadowBound;
    dirLight.shadow.camera.top = shadowBound;
    dirLight.shadow.camera.bottom = -shadowBound;
    scene.add(dirLight);

    // ==================== 3. 地面、十字道路與碰撞盒管理 ====================
    const TOWN_HALF_SIZE = 20; // 40×40 草地邊界一半為 20
    const colliders = [];      // 儲存房子、樹木與路人碰撞範圍，防止主角穿模

    function addCollider(cx, cz, halfW, halfD) {
      colliders.push({
        minX: cx - halfW,
        maxX: cx + halfW,
        minZ: cz - halfD,
        maxZ: cz + halfD
      });
    }

    // 40×40 草地
    const ground = new THREE.Mesh(
      new THREE.PlaneGeometry(40, 40),
      new THREE.MeshStandardMaterial({ color: 0x5ca94f, roughness: 0.9 })
    );
    ground.rotation.x = -Math.PI / 2;
    ground.receiveShadow = true;
    scene.add(ground);

    // 十字道路（南北向與東西向）
    const roadMat = new THREE.MeshStandardMaterial({ color: 0x4b4e54, roughness: 0.95 });
    const roadNS = new THREE.Mesh(new THREE.BoxGeometry(5, 0.04, 40), roadMat);
    roadNS.position.set(0, 0.02, 0);
    roadNS.receiveShadow = true;
    scene.add(roadNS);

    const roadEW = new THREE.Mesh(new THREE.BoxGeometry(40, 0.04, 5), roadMat);
    roadEW.position.set(0, 0.02, 0);
    roadEW.receiveShadow = true;
    scene.add(roadEW);

    // 道路中央黃色虛線標記
    const dashMat = new THREE.MeshBasicMaterial({ color: 0xf4d03f });
    for (let pos = -16; pos <= 16; pos += 4) {
      const dashNS = new THREE.Mesh(new THREE.BoxGeometry(0.18, 0.05, 1.8), dashMat);
      dashNS.position.set(0, 0.025, pos);
      scene.add(dashNS);

      const dashEW = new THREE.Mesh(new THREE.BoxGeometry(1.8, 0.05, 0.18), dashMat);
      dashEW.position.set(pos, 0.025, 0);
      scene.add(dashEW);
    }

    // ==================== 4. 建立 4 棟顏色與造型不同的房子 ====================
    function createPyramidHouse(x, z, w, h, d, wallColor, roofColor) {
      const house = new THREE.Group();
      house.position.set(x, 0, z);

      const body = new THREE.Mesh(
        new THREE.BoxGeometry(w, h, d),
        new THREE.MeshStandardMaterial({ color: wallColor })
      );
      body.position.y = h / 2;
      body.castShadow = true;
      body.receiveShadow = true;
      house.add(body);

      const roof = new THREE.Mesh(
        new THREE.ConeGeometry(Math.max(w, d) * 0.78, 2.4, 4),
        new THREE.MeshStandardMaterial({ color: roofColor })
      );
      roof.position.y = h + 1.2;
      roof.rotation.y = Math.PI / 4;
      roof.castShadow = true;
      house.add(roof);

      scene.add(house);
      addCollider(x, z, w / 2 + 0.45, d / 2 + 0.45);
    }

    function createPolygonHouse(x, z, radius, h, sides, wallColor, roofColor) {
      const house = new THREE.Group();
      house.position.set(x, 0, z);

      const body = new THREE.Mesh(
        new THREE.CylinderGeometry(radius, radius, h, sides),
        new THREE.MeshStandardMaterial({ color: wallColor })
      );
      body.position.y = h / 2;
      body.castShadow = true;
      body.receiveShadow = true;
      house.add(body);

      const roof = new THREE.Mesh(
        new THREE.ConeGeometry(radius + 0.6, 2.2, 24),
        new THREE.MeshStandardMaterial({ color: roofColor })
      );
      roof.position.y = h + 1.1;
      roof.castShadow = true;
      house.add(roof);

      scene.add(house);
      addCollider(x, z, radius + 0.45, radius + 0.45);
    }

    createPyramidHouse(-11, -11, 5.2, 3.6, 5.0, 0xf5cba7, 0xc0392b); // 暖橘房 + 紅屋頂
    createPolygonHouse(-11, 10, 3.0, 3.8, 6, 0x85c1e9, 0x2e86c1);    // 六角藍房 + 圓形深藍屋頂
    createPyramidHouse(11, 11, 5.0, 4.0, 4.8, 0xf9e79f, 0xd35400);   // 鵝黃房 + 橘屋頂
    createPolygonHouse(12, -4.5, 2.6, 3.4, 8, 0xa9dfbf, 0x1e8449);   // 八角綠房 + 圓形深綠屋頂

    // ==================== 5. 建立深紫色「電玩店」與可轉動門軸 ====================
    const arcadePos = { x: 9.5, z: -12.5 };
    const arcadeW = 7.4;
    const arcadeH = 5.4;
    const arcadeD = 6.2;

    const arcadeGroup = new THREE.Group();
    arcadeGroup.position.set(arcadePos.x, 0, arcadePos.z);

    const arcadeBody = new THREE.Mesh(
      new THREE.BoxGeometry(arcadeW, arcadeH, arcadeD),
      new THREE.MeshStandardMaterial({ color: 0x3b1f5e, roughness: 0.6 })
    );
    arcadeBody.position.y = arcadeH / 2;
    arcadeBody.castShadow = true;
    arcadeBody.receiveShadow = true;
    arcadeGroup.add(arcadeBody);

    const trimMat = new THREE.MeshStandardMaterial({
      color: 0xff4db8,
      emissive: 0xff1e9c,
      emissiveIntensity: 0.7
    });
    const roofTrim = new THREE.Mesh(new THREE.BoxGeometry(arcadeW + 0.3, 0.25, arcadeD + 0.3), trimMat);
    roofTrim.position.y = arcadeH + 0.12;
    arcadeGroup.add(roofTrim);

    const doorwayZ = arcadeD / 2 + 0.02;
    const doorwayW = 1.6;
    const doorwayH = 2.6;

    const doorwayBacking = new THREE.Mesh(
      new THREE.PlaneGeometry(doorwayW, doorwayH),
      new THREE.MeshBasicMaterial({ color: 0x0b0614 })
    );
    doorwayBacking.position.set(0, doorwayH / 2, doorwayZ);
    arcadeGroup.add(doorwayBacking);

    const doorPivot = new THREE.Group();
    doorPivot.position.set(-doorwayW / 2, 0, doorwayZ + 0.03);

    const doorMesh = new THREE.Mesh(
      new THREE.BoxGeometry(doorwayW, doorwayH, 0.14),
      new THREE.MeshStandardMaterial({ color: 0x6c3483, metalness: 0.25, roughness: 0.5 })
    );
    doorMesh.position.set(doorwayW / 2, doorwayH / 2, 0);
    doorMesh.castShadow = true;
    doorPivot.add(doorMesh);

    const doorKnob = new THREE.Mesh(
      new THREE.SphereGeometry(0.11, 12, 12),
      new THREE.MeshStandardMaterial({ color: 0xffd700, metalness: 0.8, roughness: 0.2 })
    );
    doorKnob.position.set(doorwayW - 0.25, 1.25, 0.12);
    doorPivot.add(doorKnob);
    arcadeGroup.add(doorPivot);

    // 霓虹粉紅字招牌「GAME 電玩店」
    const signCanvas = document.createElement('canvas');
    signCanvas.width = 512;
    signCanvas.height = 160;
    const signCtx = signCanvas.getContext('2d');
    signCtx.fillStyle = '#1b0b2e';
    signCtx.fillRect(0, 0, signCanvas.width, signCanvas.height);
    signCtx.strokeStyle = '#ff4db8';
    signCtx.lineWidth = 10;
    signCtx.strokeRect(10, 10, signCanvas.width - 20, signCanvas.height - 20);
    signCtx.fillStyle = '#ff4db8';
    signCtx.font = 'bold 64px "Microsoft JhengHei", sans-serif';
    signCtx.textAlign = 'center';
    signCtx.textBaseline = 'middle';
    signCtx.shadowColor = '#ff1e9c';
    signCtx.shadowBlur = 18;
    signCtx.fillText('GAME 電玩店', signCanvas.width / 2, signCanvas.height / 2);

    const signTexture = new THREE.CanvasTexture(signCanvas);
    const signMesh = new THREE.Mesh(
      new THREE.BoxGeometry(5.6, 1.7, 0.35),
      new THREE.MeshStandardMaterial({
        map: signTexture,
        emissive: 0xff4db8,
        emissiveMap: signTexture,
        emissiveIntensity: 0.65
      })
    );
    signMesh.position.set(0, arcadeH + 1.25, arcadeD / 2 - 0.4);
    arcadeGroup.add(signMesh);

    scene.add(arcadeGroup);
    addCollider(arcadePos.x, arcadePos.z, arcadeW / 2 + 0.45, arcadeD / 2 + 0.45);

    const doorFrontWorld = new THREE.Vector3(arcadePos.x, 0, arcadePos.z + arcadeD / 2 + 1.2);
    const doorInsideWorld = new THREE.Vector3(arcadePos.x, 0, arcadePos.z + arcadeD / 2 - 0.6);

    // ==================== 6. 建立小鎮樹木（原本 8 棵 + 路邊加種 6 棵 = 共 14 棵） ====================
    function createTree(x, z, scale = 1.0) {
      const tree = new THREE.Group();
      tree.position.set(x, 0, z);
      tree.scale.set(scale, scale, scale);

      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.28, 0.38, 1.8, 10),
        new THREE.MeshStandardMaterial({ color: 0x7b4f24 })
      );
      trunk.position.y = 0.9;
      trunk.castShadow = true;
      tree.add(trunk);

      const crown = new THREE.Mesh(
        new THREE.ConeGeometry(1.45, 3.0, 10),
        new THREE.MeshStandardMaterial({ color: 0x2e7d32 })
      );
      crown.position.y = 3.0;
      crown.castShadow = true;
      tree.add(crown);

      scene.add(tree);
      addCollider(x, z, 0.65 * scale, 0.65 * scale);
    }

    const treeCoords = [
      // 原有 8 棵樹
      [-5.5, -16], [-16.5, -4], [-16.5, 4], [-5.5, 16],
      [4.5, 15.5], [16.5, 6], [16.5, -14], [4.0, -7.0],
      // 路邊新增 6 棵行道樹（避開 5 寬十字道路與房子）
      [-3.4, 11.5], [3.4, 11.5], [-3.4, -11.5],
      [3.4, -2.8], [-11.5, 3.4], [11.5, 3.4]
    ];
    treeCoords.forEach(([x, z], idx) => createTree(x, z, idx >= 8 ? 0.92 : 1.0));

    // ==================== 7. 建立主角（穿上粉紅公主蓬裙、金色皇冠與飾邊）與跟隨小狗 ====================
    const player = new THREE.Group();
    player.position.set(0, 0, 8);
    player.rotation.y = Math.PI; // 初始朝北看向前方道路與電玩店

    // 公主服裝材質（粉紅公主裙、淡粉上衣、金色皇冠與腰帶、珍珠白飾邊）
    const princessPinkMat = new THREE.MeshStandardMaterial({
      color: 0xff7eb6,
      roughness: 0.38,
      metalness: 0.08
    });
    const princessLightMat = new THREE.MeshStandardMaterial({
      color: 0xffb3d9,
      roughness: 0.42
    });
    const goldMat = new THREE.MeshStandardMaterial({
      color: 0xffd54f,
      roughness: 0.25,
      metalness: 0.75
    });
    const pearlMat = new THREE.MeshStandardMaterial({
      color: 0xfff8fa,
      roughness: 0.3
    });

    // 公主上身（方塊束腰馬甲造型）
    const torso = new THREE.Mesh(
      new THREE.BoxGeometry(0.68, 0.56, 0.44),
      princessLightMat
    );
    torso.position.y = 1.24;
    torso.castShadow = true;
    player.add(torso);

    // 金色腰封與蝴蝶結裝飾
    const waistBand = new THREE.Mesh(
      new THREE.BoxGeometry(0.72, 0.1, 0.48),
      goldMat
    );
    waistBand.position.y = 0.96;
    player.add(waistBand);

    const backBow = new THREE.Mesh(
      new THREE.BoxGeometry(0.46, 0.22, 0.14),
      princessPinkMat
    );
    backBow.position.set(0, 1.12, -0.28);
    player.add(backBow);

    // 公主蓬裙（圓錐裙擺 + 底部金色蕾絲滾邊）
    const skirt = new THREE.Mesh(
      new THREE.ConeGeometry(0.64, 0.66, 20),
      princessPinkMat
    );
    skirt.position.y = 0.64;
    skirt.castShadow = true;
    skirt.receiveShadow = true;
    player.add(skirt);

    const skirtHemRing = new THREE.Mesh(
      new THREE.TorusGeometry(0.62, 0.035, 10, 24),
      goldMat
    );
    skirtHemRing.position.y = 0.33;
    skirtHemRing.rotation.x = Math.PI / 2;
    player.add(skirtHemRing);

    // 球形頭部與眼睛
    const head = new THREE.Mesh(
      new THREE.SphereGeometry(0.32, 16, 16),
      new THREE.MeshStandardMaterial({ color: 0xfad7a0 })
    );
    head.position.y = 1.82;
    head.castShadow = true;
    player.add(head);

    const eyeMat = new THREE.MeshBasicMaterial({ color: 0x111111 });
    const leftEye = new THREE.Mesh(new THREE.SphereGeometry(0.045, 8, 8), eyeMat);
    leftEye.position.set(-0.1, 1.85, 0.28);
    const rightEye = leftEye.clone();
    rightEye.position.x = 0.1;
    player.add(leftEye, rightEye);

    // 紅色帽子 + 金色小皇冠（保留紅帽元素並加上公主皇冠）
    const hatMat = new THREE.MeshStandardMaterial({ color: 0xe74c3c });
    const hatCrown = new THREE.Mesh(new THREE.CylinderGeometry(0.31, 0.34, 0.24, 16), hatMat);
    hatCrown.position.y = 2.07;
    const hatBrim = new THREE.Mesh(new THREE.CylinderGeometry(0.42, 0.42, 0.06, 16), hatMat);
    hatBrim.position.set(0, 1.98, 0.06);
    const tiara = new THREE.Mesh(new THREE.ConeGeometry(0.16, 0.18, 6), goldMat);
    tiara.position.set(0, 2.26, 0.06);
    player.add(hatCrown, hatBrim, tiara);

    // 圓柱手臂樞紐（公主蓬袖 + 珍珠白袖口，走路擺動與過關舉手）
    const armGeo = new THREE.CylinderGeometry(0.1, 0.1, 0.62, 10);
    const puffGeo = new THREE.SphereGeometry(0.15, 12, 12);

    const leftArmPivot = new THREE.Group();
    leftArmPivot.position.set(-0.46, 1.4, 0);
    const leftPuff = new THREE.Mesh(puffGeo, pearlMat);
    leftPuff.position.y = -0.06;
    const leftArm = new THREE.Mesh(armGeo, princessLightMat);
    leftArm.position.y = -0.32;
    leftArm.castShadow = true;
    leftArmPivot.add(leftPuff, leftArm);
    player.add(leftArmPivot);

    const rightArmPivot = new THREE.Group();
    rightArmPivot.position.set(0.46, 1.4, 0);
    const rightPuff = new THREE.Mesh(puffGeo, pearlMat);
    rightPuff.position.y = -0.06;
    const rightArm = new THREE.Mesh(armGeo, princessLightMat);
    rightArm.position.y = -0.32;
    rightArm.castShadow = true;
    rightArmPivot.add(rightPuff, rightArm);
    player.add(rightArmPivot);

    // 圓柱腿部樞紐（裙擺下露出的雙腿與粉紅公主鞋，走路擺動）
    const legGeo = new THREE.CylinderGeometry(0.1, 0.1, 0.48, 10);
    const legMat = new THREE.MeshStandardMaterial({ color: 0xfad7a0 });
    const shoeGeo = new THREE.BoxGeometry(0.16, 0.1, 0.24);

    const leftLegPivot = new THREE.Group();
    leftLegPivot.position.set(-0.16, 0.42, 0);
    const leftLeg = new THREE.Mesh(legGeo, legMat);
    leftLeg.position.y = -0.2;
    leftLeg.castShadow = true;
    const leftShoe = new THREE.Mesh(shoeGeo, princessPinkMat);
    leftShoe.position.set(0, -0.38, 0.04);
    leftLegPivot.add(leftLeg, leftShoe);
    player.add(leftLegPivot);

    const rightLegPivot = new THREE.Group();
    rightLegPivot.position.set(0.16, 0.42, 0);
    const rightLeg = new THREE.Mesh(legGeo, legMat);
    rightLeg.position.y = -0.2;
    rightLeg.castShadow = true;
    const rightShoe = new THREE.Mesh(shoeGeo, princessPinkMat);
    rightShoe.position.set(0, -0.38, 0.04);
    rightLegPivot.add(rightLeg, rightShoe);
    player.add(rightLegPivot);

    scene.add(player);

    // 跟隨主角的小狗
    const dog = new THREE.Group();
    dog.position.set(1.2, 0, 8.8);
    const dogMat = new THREE.MeshStandardMaterial({ color: 0xd4a373 });

    const dogTorso = new THREE.Mesh(new THREE.BoxGeometry(0.42, 0.32, 0.72), dogMat);
    dogTorso.position.y = 0.36;
    dogTorso.castShadow = true;
    dog.add(dogTorso);

    const dogHead = new THREE.Mesh(new THREE.BoxGeometry(0.32, 0.28, 0.32), dogMat);
    dogHead.position.set(0, 0.56, 0.42);
    dogHead.castShadow = true;
    dog.add(dogHead);

    const dogTail = new THREE.Mesh(new THREE.CylinderGeometry(0.04, 0.04, 0.28, 8), dogMat);
    dogTail.position.set(0, 0.52, -0.4);
    dogTail.rotation.x = -0.5;
    dog.add(dogTail);

    const dogLegGeo = new THREE.CylinderGeometry(0.055, 0.055, 0.24, 8);
    [[-0.14, 0.22], [0.14, 0.22], [-0.14, -0.22], [0.14, -0.22]].forEach(([lx, lz]) => {
      const dLeg = new THREE.Mesh(dogLegGeo, dogMat);
      dLeg.position.set(lx, 0.12, lz);
      dog.add(dLeg);
    });
    scene.add(dog);

    // ==================== 8. 小動物：鸚鵡、貓、兔子 ====================
    // 鸚鵡（停在主角左肩上方，拍動翅膀與點頭）
    const parrot = new THREE.Group();
    parrot.position.set(-0.56, 1.64, 0.08);
    parrot.scale.set(1.5, 1.5, 1.5);

    const parrotBody = new THREE.Mesh(
      new THREE.SphereGeometry(0.15, 12, 12),
      new THREE.MeshStandardMaterial({ color: 0x00e676, emissive: 0x004d25, emissiveIntensity: 0.3 })
    );
    parrotBody.scale.set(0.85, 1.25, 0.9);
    parrot.add(parrotBody);

    const parrotHead = new THREE.Mesh(
      new THREE.SphereGeometry(0.12, 12, 12),
      new THREE.MeshStandardMaterial({ color: 0xffea00 })
    );
    parrotHead.position.set(0, 0.2, 0.04);
    parrot.add(parrotHead);

    const parrotBeak = new THREE.Mesh(
      new THREE.ConeGeometry(0.05, 0.13, 8),
      new THREE.MeshStandardMaterial({ color: 0xff6d00 })
    );
    parrotBeak.position.set(0, 0.19, 0.16);
    parrotBeak.rotation.x = Math.PI / 2.2;
    parrot.add(parrotBeak);

    const parrotWingPivot = new THREE.Group();
    parrotWingPivot.position.set(-0.12, 0.04, 0);
    const parrotWing = new THREE.Mesh(
      new THREE.BoxGeometry(0.05, 0.2, 0.14),
      new THREE.MeshStandardMaterial({ color: 0xff1744 })
    );
    parrotWing.position.set(-0.02, -0.05, 0);
    parrotWingPivot.add(parrotWing);
    parrot.add(parrotWingPivot);
    player.add(parrot);

    // 貓咪（主角左前方巡邏並擺動尾巴）
    const cat = new THREE.Group();
    cat.position.set(-1.8, 0, 4.2);
    cat.scale.set(1.4, 1.4, 1.4);
    const catMat = new THREE.MeshStandardMaterial({ color: 0x90a4ae });

    const catBody = new THREE.Mesh(new THREE.BoxGeometry(0.36, 0.3, 0.65), catMat);
    catBody.position.y = 0.28;
    catBody.castShadow = true;
    cat.add(catBody);

    const catHead = new THREE.Mesh(new THREE.SphereGeometry(0.22, 14, 14), catMat);
    catHead.position.set(0, 0.5, 0.35);
    catHead.castShadow = true;
    cat.add(catHead);

    const earGeo = new THREE.ConeGeometry(0.08, 0.18, 4);
    const catLeftEar = new THREE.Mesh(earGeo, catMat);
    catLeftEar.position.set(-0.12, 0.72, 0.35);
    catLeftEar.rotation.z = 0.2;
    const catRightEar = new THREE.Mesh(earGeo, catMat);
    catRightEar.position.set(0.12, 0.72, 0.35);
    catRightEar.rotation.z = -0.2;
    cat.add(catLeftEar, catRightEar);

    const catTailPivot = new THREE.Group();
    catTailPivot.position.set(0, 0.38, -0.32);
    const catTail = new THREE.Mesh(new THREE.CylinderGeometry(0.04, 0.04, 0.46, 8), catMat);
    catTail.position.set(0, 0.2, -0.08);
    catTail.rotation.x = -0.45;
    catTailPivot.add(catTail);
    cat.add(catTailPivot);

    const catLegs = [];
    const catLegGeo = new THREE.CylinderGeometry(0.05, 0.05, 0.2, 8);
    [[-0.12, 0.2], [0.12, 0.2], [-0.12, -0.2], [0.12, -0.2]].forEach(([lx, lz]) => {
      const legMesh = new THREE.Mesh(catLegGeo, catMat);
      legMesh.position.set(lx, 0.1, lz);
      legMesh.castShadow = true;
      cat.add(legMesh);
      catLegs.push(legMesh);
    });
    scene.add(cat);

    const catWaypoints = [
      new THREE.Vector3(-1.8, 0, 4.2),
      new THREE.Vector3(-4.5, 0, 2.5),
      new THREE.Vector3(-5.0, 0, -3.5),
      new THREE.Vector3(-2.0, 0, -5.0)
    ];
    let catWaypointIndex = 1;

    // 兔子（主角右前方跳躍巡邏）
    const rabbit = new THREE.Group();
    rabbit.position.set(1.8, 0, 4.2);
    rabbit.scale.set(1.4, 1.4, 1.4);
    const rabbitMat = new THREE.MeshStandardMaterial({ color: 0xffffff });
    const rabbitEarPinkMat = new THREE.MeshStandardMaterial({ color: 0xff8a80 });

    const rabbitBody = new THREE.Mesh(new THREE.SphereGeometry(0.25, 14, 14), rabbitMat);
    rabbitBody.scale.set(0.9, 0.85, 1.25);
    rabbitBody.position.y = 0.26;
    rabbitBody.castShadow = true;
    rabbit.add(rabbitBody);

    const rabbitHead = new THREE.Mesh(new THREE.SphereGeometry(0.18, 14, 14), rabbitMat);
    rabbitHead.position.set(0, 0.45, 0.25);
    rabbitHead.castShadow = true;
    rabbit.add(rabbitHead);

    const rabbitEarGeo = new THREE.CylinderGeometry(0.04, 0.05, 0.36, 8);
    const rabbitLeftEar = new THREE.Mesh(rabbitEarGeo, rabbitMat);
    rabbitLeftEar.position.set(-0.075, 0.74, 0.23);
    rabbitLeftEar.rotation.x = -0.15;
    const rabbitRightEar = new THREE.Mesh(rabbitEarGeo, rabbitMat);
    rabbitRightEar.position.set(0.075, 0.74, 0.23);
    rabbitRightEar.rotation.x = -0.15;
    rabbit.add(rabbitLeftEar, rabbitRightEar);

    const rabbitTail = new THREE.Mesh(new THREE.SphereGeometry(0.08, 10, 10), rabbitEarPinkMat);
    rabbitTail.position.set(0, 0.28, -0.32);
    rabbit.add(rabbitTail);
    scene.add(rabbit);

    const rabbitWaypoints = [
      new THREE.Vector3(1.8, 0, 4.2),
      new THREE.Vector3(4.5, 0, 2.5),
      new THREE.Vector3(4.8, 0, -3.5),
      new THREE.Vector3(2.0, 0, -5.0)
    ];
    let rabbitWaypointIndex = 1;
    let rabbitHopTime = 0;

    // ==================== 9. 新增小鎮路人（3 位在街邊散步/晃動的路人） ====================
    function createPedestrian(shirtColor, pantsColor, hatColor, x, z) {
      const npc = new THREE.Group();
      npc.position.set(x, 0, z);

      const npcTorso = new THREE.Mesh(
        new THREE.BoxGeometry(0.62, 0.82, 0.4),
        new THREE.MeshStandardMaterial({ color: shirtColor })
      );
      npcTorso.position.y = 0.96;
      npcTorso.castShadow = true;
      npc.add(npcTorso);

      const npcHead = new THREE.Mesh(
        new THREE.SphereGeometry(0.28, 14, 14),
        new THREE.MeshStandardMaterial({ color: 0xfad7a0 })
      );
      npcHead.position.y = 1.66;
      npcHead.castShadow = true;
      npc.add(npcHead);

      const npcHat = new THREE.Mesh(
        new THREE.CylinderGeometry(0.28, 0.3, 0.18, 14),
        new THREE.MeshStandardMaterial({ color: hatColor })
      );
      npcHat.position.y = 1.9;
      npc.add(npcHat);

      const npcArmGeo = new THREE.CylinderGeometry(0.09, 0.09, 0.56, 8);
      const npcArmMat = new THREE.MeshStandardMaterial({ color: shirtColor });

      const lArmPivot = new THREE.Group();
      lArmPivot.position.set(-0.42, 1.3, 0);
      const lArm = new THREE.Mesh(npcArmGeo, npcArmMat);
      lArm.position.y = -0.26;
      lArmPivot.add(lArm);
      npc.add(lArmPivot);

      const rArmPivot = new THREE.Group();
      rArmPivot.position.set(0.42, 1.3, 0);
      const rArm = new THREE.Mesh(npcArmGeo, npcArmMat);
      rArm.position.y = -0.26;
      rArmPivot.add(rArm);
      npc.add(rArmPivot);

      const npcLegGeo = new THREE.CylinderGeometry(0.1, 0.1, 0.56, 8);
      const npcLegMat = new THREE.MeshStandardMaterial({ color: pantsColor });

      const lLegPivot = new THREE.Group();
      lLegPivot.position.set(-0.16, 0.55, 0);
      const lLeg = new THREE.Mesh(npcLegGeo, npcLegMat);
      lLeg.position.y = -0.26;
      lLegPivot.add(lLeg);
      npc.add(lLegPivot);

      const rLegPivot = new THREE.Group();
      rLegPivot.position.set(0.16, 0.55, 0);
      const rLeg = new THREE.Mesh(npcLegGeo, npcLegMat);
      rLeg.position.y = -0.26;
      rLegPivot.add(rLeg);
      npc.add(rLegPivot);

      scene.add(npc);
      return { npc, lArmPivot, rArmPivot, lLegPivot, rLegPivot };
    }

    const pedestrians = [
      {
        ...createPedestrian(0xf39c12, 0x2c3e50, 0x16a085, -3.2, 1.2),
        waypoints: [
          new THREE.Vector3(-3.2, 0, 1.2),
          new THREE.Vector3(-3.2, 0, -8.0),
          new THREE.Vector3(-8.5, 0, -8.0),
          new THREE.Vector3(-8.5, 0, 1.2)
        ],
        wpIndex: 1,
        speed: 1.7
      },
      {
        ...createPedestrian(0x9b59b6, 0x34495e, 0xf1c40f, 3.2, -1.5),
        waypoints: [
          new THREE.Vector3(3.2, 0, -1.5),
          new THREE.Vector3(3.2, 0, 8.5),
          new THREE.Vector3(7.5, 0, 8.5),
          new THREE.Vector3(7.5, 0, -1.5)
        ],
        wpIndex: 1,
        speed: 1.5
      },
      {
        ...createPedestrian(0x1abc9c, 0x2c3e50, 0xe74c3c, 1.2, 13.5),
        waypoints: [
          new THREE.Vector3(1.2, 0, 13.5),
          new THREE.Vector3(-7.5, 0, 13.5),
          new THREE.Vector3(-7.5, 0, 16.5),
          new THREE.Vector3(1.2, 0, 16.5)
        ],
        wpIndex: 1,
        speed: 1.4
      }
    ];

    // ==================== 10. 輸入控制與流程狀態 ====================
    const keys = { forward: false, backward: false, left: false, right: false };
    let moveTarget = null;
    let state = 'roam';
    let doorAngleTarget = 0;
    let walkCycle = 0;
    let exitElapsed = 0;

    window.addEventListener('keydown', (e) => {
      const code = e.code;
      if (code === 'ArrowUp' || code === 'KeyW') { keys.forward = true; moveTarget = null; }
      if (code === 'ArrowDown' || code === 'KeyS') { keys.backward = true; moveTarget = null; }
      if (code === 'ArrowLeft' || code === 'KeyA') { keys.left = true; moveTarget = null; }
      if (code === 'ArrowRight' || code === 'KeyD') { keys.right = true; moveTarget = null; }
      if (code === 'KeyE') tryOpenDoor();
    });

    window.addEventListener('keyup', (e) => {
      const code = e.code;
      if (code === 'ArrowUp' || code === 'KeyW') keys.forward = false;
      if (code === 'ArrowDown' || code === 'KeyS') keys.backward = false;
      if (code === 'ArrowLeft' || code === 'KeyA') keys.left = false;
      if (code === 'ArrowRight' || code === 'KeyD') keys.right = false;
    });

    // 滑鼠點擊地面導航
    const raycaster = new THREE.Raycaster();
    const pointerNDC = new THREE.Vector2();
    renderer.domElement.addEventListener('pointerdown', (e) => {
      if (state !== 'roam') return;
      pointerNDC.x = (e.clientX / window.innerWidth) * 2 - 1;
      pointerNDC.y = -(e.clientY / window.innerHeight) * 2 + 1;
      raycaster.setFromCamera(pointerNDC, camera);
      const hits = raycaster.intersectObject(ground);
      if (hits.length > 0) moveTarget = hits[0].point.clone();
    });

    // 手機虛擬方向與開門按鈕綁定
    function bindHoldBtn(elementId, keyName) {
      const btn = document.getElementById(elementId);
      if (!btn) return;
      const press = (e) => {
        e.preventDefault();
        keys[keyName] = true;
        moveTarget = null;
        btn.classList.add('active');
      };
      const release = (e) => {
        e.preventDefault();
        keys[keyName] = false;
        btn.classList.remove('active');
      };
      btn.addEventListener('pointerdown', press);
      btn.addEventListener('pointerup', release);
      btn.addEventListener('pointercancel', release);
      btn.addEventListener('pointerleave', release);
    }

    bindHoldBtn('btn-up', 'forward');
    bindHoldBtn('btn-down', 'backward');
    bindHoldBtn('btn-left', 'left');
    bindHoldBtn('btn-right', 'right');

    const actionBtn = document.getElementById('btn-action');
    if (actionBtn) {
      actionBtn.addEventListener('pointerdown', (e) => {
        e.preventDefault();
        tryOpenDoor();
      });
    }

    // ==================== 11. 碰撞檢查、進店切換與過關返回 ====================
    function isBlocked(x, z) {
      if (Math.abs(x) > TOWN_HALF_SIZE - 0.8 || Math.abs(z) > TOWN_HALF_SIZE - 0.8) {
        return true;
      }
      for (const box of colliders) {
        if (x > box.minX && x < box.maxX && z > box.minZ && z < box.maxZ) {
          return true;
        }
      }
      return false;
    }

    function tryOpenDoor() {
      if (state !== 'roam') return;
      if (player.position.distanceTo(doorFrontWorld) <= 2.4) {
        state = 'entering';
        moveTarget = null;
        if (promptEl) promptEl.style.display = 'none';
        doorAngleTarget = -Math.PI / 1.8;
      }
    }

    function launchArcadeGame() {
      state = 'in-game';
      if (!gameFrame) return;
      gameFrame.src = './game/index.html';
      gameFrame.style.display = 'block';
      gameFrame.onload = () => {
        gameFrame.focus();
        if (gameFrame.contentWindow) gameFrame.contentWindow.focus();
      };
    }

    // 接收 p5.js 遊戲通關訊息：{ type: 'game-cleared', score }
    window.addEventListener('message', (event) => {
      const payload = event.data;
      if (payload && payload.type === 'game-cleared') {
        const score = typeof payload.score === 'number' ? payload.score : 0;

        if (gameFrame) {
          gameFrame.style.display = 'none';
          gameFrame.src = 'about:blank';
        }
        if (fadeOverlay) fadeOverlay.style.opacity = '0';

        if (clearBannerEl) {
          clearBannerEl.textContent = `闖關完成！得分 ${score} / 3`;
          clearBannerEl.style.display = 'block';
        }

        player.position.copy(doorInsideWorld);
        player.rotation.y = 0;
        doorAngleTarget = -Math.PI / 1.8;
        exitElapsed = 0;
        state = 'exiting';
      }
    });

    window.addEventListener('resize', () => {
      camera.aspect = Math.max(1, window.innerWidth) / Math.max(1, window.innerHeight);
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    // ==================== 12. 主渲染與動畫迴圈 ====================
    const clock = new THREE.Clock();

    // 先讓相機在第一幀就放在主角後上方，避免初始位置在原點
    camera.position.set(0, 4.6, 15.5);
    camera.lookAt(player.position.x, 1.5, player.position.z);

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);
      const elapsed = clock.elapsedTime;

      doorPivot.rotation.y = THREE.MathUtils.lerp(doorPivot.rotation.y, doorAngleTarget, dt * 5);

      let isMoving = false;

      if (state === 'roam') {
        const moveSpeed = 5.5;
        const turnSpeed = 2.6;

        if (keys.left) player.rotation.y += turnSpeed * dt;
        if (keys.right) player.rotation.y -= turnSpeed * dt;

        let stepDir = 0;
        if (keys.forward) stepDir += 1;
        if (keys.backward) stepDir -= 1;

        if (stepDir !== 0) {
          isMoving = true;
          const nextX = player.position.x + Math.sin(player.rotation.y) * stepDir * moveSpeed * dt;
          const nextZ = player.position.z + Math.cos(player.rotation.y) * stepDir * moveSpeed * dt;
          if (!isBlocked(nextX, player.position.z)) player.position.x = nextX;
          if (!isBlocked(player.position.x, nextZ)) player.position.z = nextZ;
        } else if (moveTarget) {
          const dx = moveTarget.x - player.position.x;
          const dz = moveTarget.z - player.position.z;
          const dist = Math.hypot(dx, dz);
          if (dist > 0.25) {
            isMoving = true;
            player.rotation.y = Math.atan2(dx, dz);
            const nextX = player.position.x + (dx / dist) * moveSpeed * dt;
            const nextZ = player.position.z + (dz / dist) * moveSpeed * dt;
            if (!isBlocked(nextX, player.position.z)) player.position.x = nextX;
            if (!isBlocked(player.position.x, nextZ)) player.position.z = nextZ;
          } else {
            moveTarget = null;
          }
        }

        if (promptEl) {
          promptEl.style.display = player.position.distanceTo(doorFrontWorld) <= 2.4 ? 'block' : 'none';
        }

      } else if (state === 'entering') {
        isMoving = true;
        const dx = doorInsideWorld.x - player.position.x;
        const dz = doorInsideWorld.z - player.position.z;
        const dist = Math.hypot(dx, dz);
        player.rotation.y = Math.PI;
        if (dist > 0.15) {
          player.position.x += (dx / dist) * 3.8 * dt;
          player.position.z += (dz / dist) * 3.8 * dt;
        }
        if (dist < 1.1 && fadeOverlay) fadeOverlay.style.opacity = '1';
        if (dist <= 0.2) launchArcadeGame();

      } else if (state === 'exiting') {
        exitElapsed += dt;
        if (exitElapsed < 0.75) {
          isMoving = true;
          player.position.z += 4.2 * dt;
        } else if (exitElapsed < 1.75) {
          const t = (exitElapsed - 0.75) / 1.0;
          player.position.y = Math.sin(t * Math.PI) * 1.4;
          leftArmPivot.rotation.x = -Math.PI * 0.9;
          rightArmPivot.rotation.x = -Math.PI * 0.9;
        } else {
          player.position.y = 0;
          leftArmPivot.rotation.x = 0;
          rightArmPivot.rotation.x = 0;
          doorAngleTarget = 0;
          state = 'roam';
        }
      }

      // 公主裙擺隨走路輕微晃動
      skirt.rotation.z = isMoving ? Math.sin(walkCycle * 2) * 0.04 : 0;

      if (state !== 'exiting' || exitElapsed < 0.75) {
        if (isMoving) {
          walkCycle += dt * 10;
          const swing = Math.sin(walkCycle) * 0.65;
          leftArmPivot.rotation.x = swing;
          rightArmPivot.rotation.x = -swing;
          leftLegPivot.rotation.x = -swing;
          rightLegPivot.rotation.x = swing;
        } else {
          leftArmPivot.rotation.x = THREE.MathUtils.lerp(leftArmPivot.rotation.x, 0, dt * 10);
          rightArmPivot.rotation.x = THREE.MathUtils.lerp(rightArmPivot.rotation.x, 0, dt * 10);
          leftLegPivot.rotation.x = THREE.MathUtils.lerp(leftLegPivot.rotation.x, 0, dt * 10);
          rightLegPivot.rotation.x = THREE.MathUtils.lerp(rightLegPivot.rotation.x, 0, dt * 10);
        }
      }

      // 鸚鵡翅膀拍動與點頭
      parrotWingPivot.rotation.z = Math.sin(elapsed * 14) * 0.45;
      parrotHead.rotation.x = Math.sin(elapsed * 5) * 0.12;

      // 小狗跟隨主角
      const dogOffset = new THREE.Vector3(
        -Math.sin(player.rotation.y) * 1.5 + Math.cos(player.rotation.y) * 0.9,
        0,
        -Math.cos(player.rotation.y) * 1.5 - Math.sin(player.rotation.y) * 0.9
      );
      const dogGoal = player.position.clone().add(dogOffset);
      if (dog.position.distanceTo(dogGoal) > 0.2 && state !== 'in-game') {
        dog.position.lerp(dogGoal, dt * 3.5);
        dog.lookAt(player.position.x, 0, player.position.z);
        dogTail.rotation.z = Math.sin(elapsed * 15) * 0.4;
      }

      // 貓咪沿著路徑點巡邏並擺動尾巴
      if (state !== 'in-game') {
        const catTarget = catWaypoints[catWaypointIndex];
        const cdx = catTarget.x - cat.position.x;
        const cdz = catTarget.z - cat.position.z;
        const cDist = Math.hypot(cdx, cdz);
        if (cDist < 0.35) {
          catWaypointIndex = (catWaypointIndex + 1) % catWaypoints.length;
        } else {
          const catSpeed = 1.9;
          const nextCatX = cat.position.x + (cdx / cDist) * catSpeed * dt;
          const nextCatZ = cat.position.z + (cdz / cDist) * catSpeed * dt;
          if (!isBlocked(nextCatX, nextCatZ)) {
            cat.position.x = nextCatX;
            cat.position.z = nextCatZ;
          }
          cat.rotation.y = Math.atan2(cdx, cdz);
        }
        catTailPivot.rotation.z = Math.sin(elapsed * 6) * 0.35;
        catLegs.forEach((leg, idx) => {
          leg.position.y = 0.1 + Math.abs(Math.sin(elapsed * 9 + idx * Math.PI * 0.5)) * 0.04;
        });
      }

      // 兔子沿著路徑點跳躍巡邏
      if (state !== 'in-game') {
        const rabbitTarget = rabbitWaypoints[rabbitWaypointIndex];
        const rdx = rabbitTarget.x - rabbit.position.x;
        const rdz = rabbitTarget.z - rabbit.position.z;
        const rDist = Math.hypot(rdx, rdz);
        rabbitHopTime += dt * 7;
        rabbit.position.y = Math.abs(Math.sin(rabbitHopTime)) * 0.42;

        if (rDist < 0.35) {
          rabbitWaypointIndex = (rabbitWaypointIndex + 1) % rabbitWaypoints.length;
        } else {
          const rabbitSpeed = 2.3;
          const nextRabX = rabbit.position.x + (rdx / rDist) * rabbitSpeed * dt;
          const nextRabZ = rabbit.position.z + (rdz / rDist) * rabbitSpeed * dt;
          if (!isBlocked(nextRabX, nextRabZ)) {
            rabbit.position.x = nextRabX;
            rabbit.position.z = nextRabZ;
          }
          rabbit.rotation.y = Math.atan2(rdx, rdz);
        }
      }

      // 路人在小鎮街邊散步並擺動手腳
      if (state !== 'in-game') {
        pedestrians.forEach((p, i) => {
          const target = p.waypoints[p.wpIndex];
          const dx = target.x - p.npc.position.x;
          const dz = target.z - p.npc.position.z;
          const dist = Math.hypot(dx, dz);

          if (dist < 0.35) {
            p.wpIndex = (p.wpIndex + 1) % p.waypoints.length;
          } else {
            const nx = p.npc.position.x + (dx / dist) * p.speed * dt;
            const nz = p.npc.position.z + (dz / dist) * p.speed * dt;
            if (!isBlocked(nx, nz)) {
              p.npc.position.x = nx;
              p.npc.position.z = nz;
            }
            p.npc.rotation.y = Math.atan2(dx, dz);
          }

          const swing = Math.sin(elapsed * 7 + i * 1.7) * 0.5;
          p.lArmPivot.rotation.x = swing;
          p.rArmPivot.rotation.x = -swing;
          p.lLegPivot.rotation.x = -swing;
          p.rLegPivot.rotation.x = swing;
        });
      }

      // 相機跟隨在主角後上方
      const camOffset = new THREE.Vector3(
        -Math.sin(player.rotation.y) * 7.5,
        4.6,
        -Math.cos(player.rotation.y) * 7.5
      );
      const camGoal = player.position.clone().add(camOffset);
      camera.position.lerp(camGoal, dt * 5);
      camera.lookAt(player.position.x, player.position.y + 1.5, player.position.z);

      renderer.render(scene, camera);
    }

    animate();
  </script>
</body>
</html>
```
:::
:::info
**main.js**
```javascript=
// ==================== 1. 引入 Three.js ====================
// 搭配 index.html 的 importmap 載入本機 ./lib/three.module.js（不使用 CDN）
import * as THREE from 'three';

// ==================== 2. 取得畫面元件與初始化場景、相機、渲染器 ====================
const container = document.getElementById('canvas-container');
const promptEl = document.getElementById('prompt-text');
const clearBannerEl = document.getElementById('clear-banner');
const fadeOverlay = document.getElementById('fade-overlay');
const gameFrame = document.getElementById('game-frame');

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x87ceeb); // 小鎮天空藍背景
scene.fog = new THREE.Fog(0x87ceeb, 32, 78);   // 遠方霧氣增加空間深度

const camera = new THREE.PerspectiveCamera(
  60,
  Math.max(1, window.innerWidth) / Math.max(1, window.innerHeight),
  0.1,
  200
);

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.BasicShadowMap;
container.appendChild(renderer.domElement);

// 環境光與平行光（太陽光），讓 3D 建築與角色有立體陰影
const ambientLight = new THREE.AmbientLight(0xffffff, 0.8);
scene.add(ambientLight);

const dirLight = new THREE.DirectionalLight(0xfff6e5, 0.9);
dirLight.position.set(18, 28, 16);
dirLight.castShadow = true;
dirLight.shadow.mapSize.width = 1024;
dirLight.shadow.mapSize.height = 1024;
const shadowBound = 24;
dirLight.shadow.camera.left = -shadowBound;
dirLight.shadow.camera.right = shadowBound;
dirLight.shadow.camera.top = shadowBound;
dirLight.shadow.camera.bottom = -shadowBound;
scene.add(dirLight);

// ==================== 3. 地面、十字道路與碰撞盒管理 ====================
const TOWN_HALF_SIZE = 20; // 40×40 草地邊界一半為 20
const colliders = [];      // 儲存房子與樹木的碰撞範圍，防止主角穿模

function addCollider(cx, cz, halfW, halfD) {
  colliders.push({
    minX: cx - halfW,
    maxX: cx + halfW,
    minZ: cz - halfD,
    maxZ: cz + halfD
  });
}

// 40×40 草地
const ground = new THREE.Mesh(
  new THREE.PlaneGeometry(40, 40),
  new THREE.MeshStandardMaterial({ color: 0x5ca94f, roughness: 0.9 })
);
ground.rotation.x = -Math.PI / 2;
ground.receiveShadow = true;
scene.add(ground);

// 十字道路（南北向與東西向）
const roadMat = new THREE.MeshStandardMaterial({ color: 0x4b4e54, roughness: 0.95 });
const roadNS = new THREE.Mesh(new THREE.BoxGeometry(5, 0.04, 40), roadMat);
roadNS.position.set(0, 0.02, 0);
roadNS.receiveShadow = true;
scene.add(roadNS);

const roadEW = new THREE.Mesh(new THREE.BoxGeometry(40, 0.04, 5), roadMat);
roadEW.position.set(0, 0.02, 0);
roadEW.receiveShadow = true;
scene.add(roadEW);

// 道路中央黃色虛線標記
const dashMat = new THREE.MeshBasicMaterial({ color: 0xf4d03f });
for (let pos = -16; pos <= 16; pos += 4) {
  const dashNS = new THREE.Mesh(new THREE.BoxGeometry(0.18, 0.05, 1.8), dashMat);
  dashNS.position.set(0, 0.025, pos);
  scene.add(dashNS);

  const dashEW = new THREE.Mesh(new THREE.BoxGeometry(1.8, 0.05, 0.18), dashMat);
  dashEW.position.set(pos, 0.025, 0);
  scene.add(dashEW);
}

// ==================== 4. 建立 4 棟顏色與造型不同的房子 ====================
// 方塊牆身 + 四角錐屋頂
function createPyramidHouse(x, z, w, h, d, wallColor, roofColor) {
  const house = new THREE.Group();
  house.position.set(x, 0, z);

  const body = new THREE.Mesh(
    new THREE.BoxGeometry(w, h, d),
    new THREE.MeshStandardMaterial({ color: wallColor })
  );
  body.position.y = h / 2;
  body.castShadow = true;
  body.receiveShadow = true;
  house.add(body);

  const roof = new THREE.Mesh(
    new THREE.ConeGeometry(Math.max(w, d) * 0.78, 2.4, 4),
    new THREE.MeshStandardMaterial({ color: roofColor })
  );
  roof.position.y = h + 1.2;
  roof.rotation.y = Math.PI / 4;
  roof.castShadow = true;
  house.add(roof);

  scene.add(house);
  addCollider(x, z, w / 2 + 0.45, d / 2 + 0.45);
}

// 多邊形柱體牆身 + 圓形錐狀屋頂
function createPolygonHouse(x, z, radius, h, sides, wallColor, roofColor) {
  const house = new THREE.Group();
  house.position.set(x, 0, z);

  const body = new THREE.Mesh(
    new THREE.CylinderGeometry(radius, radius, h, sides),
    new THREE.MeshStandardMaterial({ color: wallColor })
  );
  body.position.y = h / 2;
  body.castShadow = true;
  body.receiveShadow = true;
  house.add(body);

  const roof = new THREE.Mesh(
    new THREE.ConeGeometry(radius + 0.6, 2.2, 24),
    new THREE.MeshStandardMaterial({ color: roofColor })
  );
  roof.position.y = h + 1.1;
  roof.castShadow = true;
  house.add(roof);

  scene.add(house);
  addCollider(x, z, radius + 0.45, radius + 0.45);
}

createPyramidHouse(-11, -11, 5.2, 3.6, 5.0, 0xf5cba7, 0xc0392b); // 暖橘房 + 紅屋頂
createPolygonHouse(-11, 10, 3.0, 3.8, 6, 0x85c1e9, 0x2e86c1);    // 六角藍房 + 圓形深藍屋頂
createPyramidHouse(11, 11, 5.0, 4.0, 4.8, 0xf9e79f, 0xd35400);   // 鵝黃房 + 橘屋頂
createPolygonHouse(12, -4.5, 2.6, 3.4, 8, 0xa9dfbf, 0x1e8449);   // 八角綠房 + 圓形深綠屋頂

// ==================== 5. 建立深紫色「電玩店」與可轉動門軸 ====================
const arcadePos = { x: 9.5, z: -12.5 };
const arcadeW = 7.4;
const arcadeH = 5.4;
const arcadeD = 6.2;

const arcadeGroup = new THREE.Group();
arcadeGroup.position.set(arcadePos.x, 0, arcadePos.z);

const arcadeBody = new THREE.Mesh(
  new THREE.BoxGeometry(arcadeW, arcadeH, arcadeD),
  new THREE.MeshStandardMaterial({ color: 0x3b1f5e, roughness: 0.6 })
);
arcadeBody.position.y = arcadeH / 2;
arcadeBody.castShadow = true;
arcadeBody.receiveShadow = true;
arcadeGroup.add(arcadeBody);

const trimMat = new THREE.MeshStandardMaterial({
  color: 0xff4db8,
  emissive: 0xff1e9c,
  emissiveIntensity: 0.7
});
const roofTrim = new THREE.Mesh(new THREE.BoxGeometry(arcadeW + 0.3, 0.25, arcadeD + 0.3), trimMat);
roofTrim.position.y = arcadeH + 0.12;
arcadeGroup.add(roofTrim);

// 門洞與轉軸門片（轉軸在門左側邊緣，開門時繞著門邊旋轉）
const doorwayZ = arcadeD / 2 + 0.02;
const doorwayW = 1.6;
const doorwayH = 2.6;

const doorwayBacking = new THREE.Mesh(
  new THREE.PlaneGeometry(doorwayW, doorwayH),
  new THREE.MeshBasicMaterial({ color: 0x0b0614 })
);
doorwayBacking.position.set(0, doorwayH / 2, doorwayZ);
arcadeGroup.add(doorwayBacking);

const doorPivot = new THREE.Group();
doorPivot.position.set(-doorwayW / 2, 0, doorwayZ + 0.03);

const doorMesh = new THREE.Mesh(
  new THREE.BoxGeometry(doorwayW, doorwayH, 0.14),
  new THREE.MeshStandardMaterial({ color: 0x6c3483, metalness: 0.25, roughness: 0.5 })
);
doorMesh.position.set(doorwayW / 2, doorwayH / 2, 0);
doorMesh.castShadow = true;
doorPivot.add(doorMesh);

const doorKnob = new THREE.Mesh(
  new THREE.SphereGeometry(0.11, 12, 12),
  new THREE.MeshStandardMaterial({ color: 0xffd700, metalness: 0.8, roughness: 0.2 })
);
doorKnob.position.set(doorwayW - 0.25, 1.25, 0.12);
doorPivot.add(doorKnob);
arcadeGroup.add(doorPivot);

// 使用 CanvasTexture 繪製霓虹粉紅字「GAME 電玩店」招牌
const signCanvas = document.createElement('canvas');
signCanvas.width = 512;
signCanvas.height = 160;
const signCtx = signCanvas.getContext('2d');
signCtx.fillStyle = '#1b0b2e';
signCtx.fillRect(0, 0, signCanvas.width, signCanvas.height);
signCtx.strokeStyle = '#ff4db8';
signCtx.lineWidth = 10;
signCtx.strokeRect(10, 10, signCanvas.width - 20, signCanvas.height - 20);
signCtx.fillStyle = '#ff4db8';
signCtx.font = 'bold 64px "Microsoft JhengHei", sans-serif';
signCtx.textAlign = 'center';
signCtx.textBaseline = 'middle';
signCtx.shadowColor = '#ff1e9c';
signCtx.shadowBlur = 18;
signCtx.fillText('GAME 電玩店', signCanvas.width / 2, signCanvas.height / 2);

const signTexture = new THREE.CanvasTexture(signCanvas);
const signMesh = new THREE.Mesh(
  new THREE.BoxGeometry(5.6, 1.7, 0.35),
  new THREE.MeshStandardMaterial({
    map: signTexture,
    emissive: 0xff4db8,
    emissiveMap: signTexture,
    emissiveIntensity: 0.65
  })
);
signMesh.position.set(0, arcadeH + 1.25, arcadeD / 2 - 0.4);
arcadeGroup.add(signMesh);

scene.add(arcadeGroup);
addCollider(arcadePos.x, arcadePos.z, arcadeW / 2 + 0.45, arcadeD / 2 + 0.45);

const doorFrontWorld = new THREE.Vector3(arcadePos.x, 0, arcadePos.z + arcadeD / 2 + 1.2);
const doorInsideWorld = new THREE.Vector3(arcadePos.x, 0, arcadePos.z + arcadeD / 2 - 0.6);

// ==================== 6. 建立 8 棵樹 ====================
function createTree(x, z) {
  const tree = new THREE.Group();
  tree.position.set(x, 0, z);

  const trunk = new THREE.Mesh(
    new THREE.CylinderGeometry(0.28, 0.38, 1.8, 10),
    new THREE.MeshStandardMaterial({ color: 0x7b4f24 })
  );
  trunk.position.y = 0.9;
  trunk.castShadow = true;
  tree.add(trunk);

  const crown = new THREE.Mesh(
    new THREE.ConeGeometry(1.45, 3.0, 10),
    new THREE.MeshStandardMaterial({ color: 0x2e7d32 })
  );
  crown.position.y = 3.0;
  crown.castShadow = true;
  tree.add(crown);

  scene.add(tree);
  addCollider(x, z, 0.65, 0.65);
}

const treeCoords = [
  [-5.5, -16], [-16.5, -4], [-16.5, 4], [-5.5, 16],
  [4.5, 15.5], [16.5, 6], [16.5, -14], [4.0, -7.0]
];
treeCoords.forEach(([x, z]) => createTree(x, z));

// ==================== 7. 建立主角（亮青色外套 + 桃紅披風 + 金色飾邊）與跟隨小狗 ====================
const player = new THREE.Group();
player.position.set(0, 0, 8);
player.rotation.y = Math.PI;

const outfitMainMat = new THREE.MeshStandardMaterial({ color: 0x00bcd4, roughness: 0.35, metalness: 0.15 });
const capeMat = new THREE.MeshStandardMaterial({ color: 0xff4081, roughness: 0.45, metalness: 0.1 });
const goldMat = new THREE.MeshStandardMaterial({ color: 0xffd54f, roughness: 0.25, metalness: 0.75 });

// 外套主體
const torso = new THREE.Mesh(new THREE.BoxGeometry(0.76, 0.94, 0.5), outfitMainMat);
torso.position.y = 1.05;
torso.castShadow = true;
player.add(torso);

// 背後桃紅披風與金色肩扣
const cape = new THREE.Mesh(new THREE.BoxGeometry(0.84, 0.88, 0.1), capeMat);
cape.position.set(0, 1.04, -0.28);
cape.rotation.x = 0.16;
cape.castShadow = true;
player.add(cape);

const capeClasp = new THREE.Mesh(new THREE.BoxGeometry(0.82, 0.12, 0.16), goldMat);
capeClasp.position.set(0, 1.44, -0.24);
player.add(capeClasp);

// 金色腰帶與扣環
const belt = new THREE.Mesh(new THREE.BoxGeometry(0.8, 0.14, 0.54), goldMat);
belt.position.y = 0.9;
player.add(belt);

const beltBuckle = new THREE.Mesh(
  new THREE.BoxGeometry(0.22, 0.18, 0.58),
  new THREE.MeshStandardMaterial({ color: 0xfff59d, metalness: 0.9, roughness: 0.15 })
);
beltBuckle.position.y = 0.9;
player.add(beltBuckle);

// 球形頭部與眼睛
const head = new THREE.Mesh(
  new THREE.SphereGeometry(0.32, 16, 16),
  new THREE.MeshStandardMaterial({ color: 0xfad7a0 })
);
head.position.y = 1.82;
head.castShadow = true;
player.add(head);

const eyeMat = new THREE.MeshBasicMaterial({ color: 0x111111 });
const leftEye = new THREE.Mesh(new THREE.SphereGeometry(0.045, 8, 8), eyeMat);
leftEye.position.set(-0.1, 1.85, 0.28);
const rightEye = leftEye.clone();
rightEye.position.x = 0.1;
player.add(leftEye, rightEye);

// 紅色帽子 + 金色帽帶
const hatMat = new THREE.MeshStandardMaterial({ color: 0xe74c3c });
const hatCrown = new THREE.Mesh(new THREE.CylinderGeometry(0.31, 0.34, 0.26, 16), hatMat);
hatCrown.position.y = 2.08;
const hatBand = new THREE.Mesh(new THREE.CylinderGeometry(0.335, 0.345, 0.06, 16), goldMat);
hatBand.position.y = 1.99;
const hatBrim = new THREE.Mesh(new THREE.CylinderGeometry(0.42, 0.42, 0.06, 16), hatMat);
hatBrim.position.set(0, 1.98, 0.06);
player.add(hatCrown, hatBand, hatBrim);

// 手臂樞紐（桃紅袖子 + 金色袖口）
const armGeo = new THREE.CylinderGeometry(0.11, 0.11, 0.65, 10);
const cuffGeo = new THREE.CylinderGeometry(0.125, 0.125, 0.12, 10);

const leftArmPivot = new THREE.Group();
leftArmPivot.position.set(-0.5, 1.4, 0);
const leftArm = new THREE.Mesh(armGeo, capeMat);
leftArm.position.y = -0.32;
leftArm.castShadow = true;
const leftCuff = new THREE.Mesh(cuffGeo, goldMat);
leftCuff.position.y = -0.6;
leftArmPivot.add(leftArm, leftCuff);
player.add(leftArmPivot);

const rightArmPivot = new THREE.Group();
rightArmPivot.position.set(0.5, 1.4, 0);
const rightArm = new THREE.Mesh(armGeo, capeMat);
rightArm.position.y = -0.32;
rightArm.castShadow = true;
const rightCuff = new THREE.Mesh(cuffGeo, goldMat);
rightCuff.position.y = -0.6;
rightArmPivot.add(rightArm, rightCuff);
player.add(rightArmPivot);

// 腿部樞紐（深藍褲子 + 桃紅長靴）
const legGeo = new THREE.CylinderGeometry(0.12, 0.12, 0.65, 10);
const legMat = new THREE.MeshStandardMaterial({ color: 0x1a237e });
const bootGeo = new THREE.CylinderGeometry(0.14, 0.145, 0.24, 10);

const leftLegPivot = new THREE.Group();
leftLegPivot.position.set(-0.18, 0.62, 0);
const leftLeg = new THREE.Mesh(legGeo, legMat);
leftLeg.position.y = -0.31;
leftLeg.castShadow = true;
const leftBoot = new THREE.Mesh(bootGeo, capeMat);
leftBoot.position.set(0, -0.51, 0.03);
leftBoot.castShadow = true;
leftLegPivot.add(leftLeg, leftBoot);
player.add(leftLegPivot);

const rightLegPivot = new THREE.Group();
rightLegPivot.position.set(0.18, 0.62, 0);
const rightLeg = new THREE.Mesh(legGeo, legMat);
rightLeg.position.y = -0.31;
rightLeg.castShadow = true;
const rightBoot = new THREE.Mesh(bootGeo, capeMat);
rightBoot.position.set(0, -0.51, 0.03);
rightBoot.castShadow = true;
rightLegPivot.add(rightLeg, rightBoot);
player.add(rightLegPivot);

scene.add(player);

// 跟隨主角的小狗
const dog = new THREE.Group();
dog.position.set(1.2, 0, 8.8);
const dogMat = new THREE.MeshStandardMaterial({ color: 0xd4a373 });

const dogTorso = new THREE.Mesh(new THREE.BoxGeometry(0.42, 0.32, 0.72), dogMat);
dogTorso.position.y = 0.36;
dogTorso.castShadow = true;
dog.add(dogTorso);

const dogHead = new THREE.Mesh(new THREE.BoxGeometry(0.32, 0.28, 0.32), dogMat);
dogHead.position.set(0, 0.56, 0.42);
dogHead.castShadow = true;
dog.add(dogHead);

const dogTail = new THREE.Mesh(new THREE.CylinderGeometry(0.04, 0.04, 0.28, 8), dogMat);
dogTail.position.set(0, 0.52, -0.4);
dogTail.rotation.x = -0.5;
dog.add(dogTail);

const dogLegGeo = new THREE.CylinderGeometry(0.055, 0.055, 0.24, 8);
[[-0.14, 0.22], [0.14, 0.22], [-0.14, -0.22], [0.14, -0.22]].forEach(([lx, lz]) => {
  const dLeg = new THREE.Mesh(dogLegGeo, dogMat);
  dLeg.position.set(lx, 0.12, lz);
  dog.add(dLeg);
});
scene.add(dog);

// ==================== 8. 新增小動物：鸚鵡、貓、兔子 ====================
// 鸚鵡（停在主角左肩上方，拍動翅膀與點頭）
const parrot = new THREE.Group();
parrot.position.set(-0.56, 1.64, 0.08);
parrot.scale.set(1.5, 1.5, 1.5);

const parrotBody = new THREE.Mesh(
  new THREE.SphereGeometry(0.15, 12, 12),
  new THREE.MeshStandardMaterial({ color: 0x00e676, emissive: 0x004d25, emissiveIntensity: 0.3 })
);
parrotBody.scale.set(0.85, 1.25, 0.9);
parrot.add(parrotBody);

const parrotHead = new THREE.Mesh(
  new THREE.SphereGeometry(0.12, 12, 12),
  new THREE.MeshStandardMaterial({ color: 0xffea00 })
);
parrotHead.position.set(0, 0.2, 0.04);
parrot.add(parrotHead);

const parrotBeak = new THREE.Mesh(
  new THREE.ConeGeometry(0.05, 0.13, 8),
  new THREE.MeshStandardMaterial({ color: 0xff6d00 })
);
parrotBeak.position.set(0, 0.19, 0.16);
parrotBeak.rotation.x = Math.PI / 2.2;
parrot.add(parrotBeak);

const parrotWingPivot = new THREE.Group();
parrotWingPivot.position.set(-0.12, 0.04, 0);
const parrotWing = new THREE.Mesh(
  new THREE.BoxGeometry(0.05, 0.2, 0.14),
  new THREE.MeshStandardMaterial({ color: 0xff1744 })
);
parrotWing.position.set(-0.02, -0.05, 0);
parrotWingPivot.add(parrotWing);
parrot.add(parrotWingPivot);
player.add(parrot);

// 貓咪（主角左前方巡邏並擺動尾巴）
const cat = new THREE.Group();
cat.position.set(-1.8, 0, 4.2);
cat.scale.set(1.4, 1.4, 1.4);
const catMat = new THREE.MeshStandardMaterial({ color: 0x90a4ae });

const catBody = new THREE.Mesh(new THREE.BoxGeometry(0.36, 0.3, 0.65), catMat);
catBody.position.y = 0.28;
catBody.castShadow = true;
cat.add(catBody);

const catHead = new THREE.Mesh(new THREE.SphereGeometry(0.22, 14, 14), catMat);
catHead.position.set(0, 0.5, 0.35);
catHead.castShadow = true;
cat.add(catHead);

const earGeo = new THREE.ConeGeometry(0.08, 0.18, 4);
const catLeftEar = new THREE.Mesh(earGeo, catMat);
catLeftEar.position.set(-0.12, 0.72, 0.35);
catLeftEar.rotation.z = 0.2;
const catRightEar = new THREE.Mesh(earGeo, catMat);
catRightEar.position.set(0.12, 0.72, 0.35);
catRightEar.rotation.z = -0.2;
cat.add(catLeftEar, catRightEar);

const catTailPivot = new THREE.Group();
catTailPivot.position.set(0, 0.38, -0.32);
const catTail = new THREE.Mesh(new THREE.CylinderGeometry(0.04, 0.04, 0.46, 8), catMat);
catTail.position.set(0, 0.2, -0.08);
catTail.rotation.x = -0.45;
catTailPivot.add(catTail);
cat.add(catTailPivot);

const catLegs = [];
const catLegGeo = new THREE.CylinderGeometry(0.05, 0.05, 0.2, 8);
[[-0.12, 0.2], [0.12, 0.2], [-0.12, -0.2], [0.12, -0.2]].forEach(([lx, lz]) => {
  const legMesh = new THREE.Mesh(catLegGeo, catMat);
  legMesh.position.set(lx, 0.1, lz);
  legMesh.castShadow = true;
  cat.add(legMesh);
  catLegs.push(legMesh);
});
scene.add(cat);

const catWaypoints = [
  new THREE.Vector3(-1.8, 0, 4.2),
  new THREE.Vector3(-4.5, 0, 2.5),
  new THREE.Vector3(-5.0, 0, -3.5),
  new THREE.Vector3(-2.0, 0, -5.0)
];
let catWaypointIndex = 1;

// 兔子（主角右前方跳躍巡邏）
const rabbit = new THREE.Group();
rabbit.position.set(1.8, 0, 4.2);
rabbit.scale.set(1.4, 1.4, 1.4);
const rabbitMat = new THREE.MeshStandardMaterial({ color: 0xffffff });
const rabbitEarPinkMat = new THREE.MeshStandardMaterial({ color: 0xff8a80 });

const rabbitBody = new THREE.Mesh(new THREE.SphereGeometry(0.25, 14, 14), rabbitMat);
rabbitBody.scale.set(0.9, 0.85, 1.25);
rabbitBody.position.y = 0.26;
rabbitBody.castShadow = true;
rabbit.add(rabbitBody);

const rabbitHead = new THREE.Mesh(new THREE.SphereGeometry(0.18, 14, 14), rabbitMat);
rabbitHead.position.set(0, 0.45, 0.25);
rabbitHead.castShadow = true;
rabbit.add(rabbitHead);

const rabbitEarGeo = new THREE.CylinderGeometry(0.04, 0.05, 0.36, 8);
const rabbitLeftEar = new THREE.Mesh(rabbitEarGeo, rabbitMat);
rabbitLeftEar.position.set(-0.075, 0.74, 0.23);
rabbitLeftEar.rotation.x = -0.15;
const rabbitRightEar = new THREE.Mesh(rabbitEarGeo, rabbitMat);
rabbitRightEar.position.set(0.075, 0.74, 0.23);
rabbitRightEar.rotation.x = -0.15;
rabbit.add(rabbitLeftEar, rabbitRightEar);

const rabbitTail = new THREE.Mesh(new THREE.SphereGeometry(0.08, 10, 10), rabbitEarPinkMat);
rabbitTail.position.set(0, 0.28, -0.32);
rabbit.add(rabbitTail);
scene.add(rabbit);

const rabbitWaypoints = [
  new THREE.Vector3(1.8, 0, 4.2),
  new THREE.Vector3(4.5, 0, 2.5),
  new THREE.Vector3(4.8, 0, -3.5),
  new THREE.Vector3(2.0, 0, -5.0)
];
let rabbitWaypointIndex = 1;
let rabbitHopTime = 0;

// ==================== 9. 輸入控制與流程狀態 ====================
const keys = { forward: false, backward: false, left: false, right: false };
let moveTarget = null;
let state = 'roam';
let doorAngleTarget = 0;
let walkCycle = 0;
let exitElapsed = 0;

window.addEventListener('keydown', (e) => {
  const code = e.code;
  if (code === 'ArrowUp' || code === 'KeyW') { keys.forward = true; moveTarget = null; }
  if (code === 'ArrowDown' || code === 'KeyS') { keys.backward = true; moveTarget = null; }
  if (code === 'ArrowLeft' || code === 'KeyA') { keys.left = true; moveTarget = null; }
  if (code === 'ArrowRight' || code === 'KeyD') { keys.right = true; moveTarget = null; }
  if (code === 'KeyE') tryOpenDoor();
});

window.addEventListener('keyup', (e) => {
  const code = e.code;
  if (code === 'ArrowUp' || code === 'KeyW') keys.forward = false;
  if (code === 'ArrowDown' || code === 'KeyS') keys.backward = false;
  if (code === 'ArrowLeft' || code === 'KeyA') keys.left = false;
  if (code === 'ArrowRight' || code === 'KeyD') keys.right = false;
});

const raycaster = new THREE.Raycaster();
const pointerNDC = new THREE.Vector2();
renderer.domElement.addEventListener('pointerdown', (e) => {
  if (state !== 'roam') return;
  pointerNDC.x = (e.clientX / window.innerWidth) * 2 - 1;
  pointerNDC.y = -(e.clientY / window.innerHeight) * 2 + 1;
  raycaster.setFromCamera(pointerNDC, camera);
  const hits = raycaster.intersectObject(ground);
  if (hits.length > 0) moveTarget = hits[0].point.clone();
});

function bindHoldBtn(elementId, keyName) {
  const btn = document.getElementById(elementId);
  if (!btn) return;
  const press = (e) => {
    e.preventDefault();
    keys[keyName] = true;
    moveTarget = null;
    btn.classList.add('active');
  };
  const release = (e) => {
    e.preventDefault();
    keys[keyName] = false;
    btn.classList.remove('active');
  };
  btn.addEventListener('pointerdown', press);
  btn.addEventListener('pointerup', release);
  btn.addEventListener('pointercancel', release);
  btn.addEventListener('pointerleave', release);
}

bindHoldBtn('btn-up', 'forward');
bindHoldBtn('btn-down', 'backward');
bindHoldBtn('btn-left', 'left');
bindHoldBtn('btn-right', 'right');

const actionBtn = document.getElementById('btn-action');
if (actionBtn) {
  actionBtn.addEventListener('pointerdown', (e) => {
    e.preventDefault();
    tryOpenDoor();
  });
}

// ==================== 10. 碰撞檢查、進店切換與過關返回 ====================
function isBlocked(x, z) {
  if (Math.abs(x) > TOWN_HALF_SIZE - 0.8 || Math.abs(z) > TOWN_HALF_SIZE - 0.8) {
    return true;
  }
  for (const box of colliders) {
    if (x > box.minX && x < box.maxX && z > box.minZ && z < box.maxZ) {
      return true;
    }
  }
  return false;
}

function tryOpenDoor() {
  if (state !== 'roam') return;
  if (player.position.distanceTo(doorFrontWorld) <= 2.4) {
    state = 'entering';
    moveTarget = null;
    if (promptEl) promptEl.style.display = 'none';
    doorAngleTarget = -Math.PI / 1.8;
  }
}

function launchArcadeGame() {
  state = 'in-game';
  if (!gameFrame) return;
  gameFrame.src = './game/index.html';
  gameFrame.style.display = 'block';
  gameFrame.onload = () => {
    gameFrame.focus();
    if (gameFrame.contentWindow) gameFrame.contentWindow.focus();
  };
}

// 接收 p5.js 遊戲通關訊息：{ type: 'game-cleared', score }
window.addEventListener('message', (event) => {
  const payload = event.data;
  if (payload && payload.type === 'game-cleared') {
    const score = typeof payload.score === 'number' ? payload.score : 0;

    if (gameFrame) {
      gameFrame.style.display = 'none';
      gameFrame.src = 'about:blank';
    }
    if (fadeOverlay) fadeOverlay.style.opacity = '0';

    if (clearBannerEl) {
      clearBannerEl.textContent = `闖關完成！得分 ${score} / 3`;
      clearBannerEl.style.display = 'block';
    }

    player.position.copy(doorInsideWorld);
    player.rotation.y = 0;
    doorAngleTarget = -Math.PI / 1.8;
    exitElapsed = 0;
    state = 'exiting';
  }
});

window.addEventListener('resize', () => {
  camera.aspect = Math.max(1, window.innerWidth) / Math.max(1, window.innerHeight);
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
});

// ==================== 11. 主渲染與動畫迴圈 ====================
const clock = new THREE.Clock();

// 先讓相機在第一幀就放在主角後上方，避免初始位置在原點
camera.position.set(0, 4.6, 15.5);
camera.lookAt(player.position.x, 1.5, player.position.z);

function animate() {
  requestAnimationFrame(animate);
  const dt = Math.min(clock.getDelta(), 0.05);
  const elapsed = clock.elapsedTime;

  doorPivot.rotation.y = THREE.MathUtils.lerp(doorPivot.rotation.y, doorAngleTarget, dt * 5);

  let isMoving = false;

  if (state === 'roam') {
    const moveSpeed = 5.5;
    const turnSpeed = 2.6;

    if (keys.left) player.rotation.y += turnSpeed * dt;
    if (keys.right) player.rotation.y -= turnSpeed * dt;

    let stepDir = 0;
    if (keys.forward) stepDir += 1;
    if (keys.backward) stepDir -= 1;

    if (stepDir !== 0) {
      isMoving = true;
      const nextX = player.position.x + Math.sin(player.rotation.y) * stepDir * moveSpeed * dt;
      const nextZ = player.position.z + Math.cos(player.rotation.y) * stepDir * moveSpeed * dt;
      if (!isBlocked(nextX, player.position.z)) player.position.x = nextX;
      if (!isBlocked(player.position.x, nextZ)) player.position.z = nextZ;
    } else if (moveTarget) {
      const dx = moveTarget.x - player.position.x;
      const dz = moveTarget.z - player.position.z;
      const dist = Math.hypot(dx, dz);
      if (dist > 0.25) {
        isMoving = true;
        player.rotation.y = Math.atan2(dx, dz);
        const nextX = player.position.x + (dx / dist) * moveSpeed * dt;
        const nextZ = player.position.z + (dz / dist) * moveSpeed * dt;
        if (!isBlocked(nextX, player.position.z)) player.position.x = nextX;
        if (!isBlocked(player.position.x, nextZ)) player.position.z = nextZ;
      } else {
        moveTarget = null;
      }
    }

    if (promptEl) {
      promptEl.style.display = player.position.distanceTo(doorFrontWorld) <= 2.4 ? 'block' : 'none';
    }

  } else if (state === 'entering') {
    isMoving = true;
    const dx = doorInsideWorld.x - player.position.x;
    const dz = doorInsideWorld.z - player.position.z;
    const dist = Math.hypot(dx, dz);
    player.rotation.y = Math.PI;
    if (dist > 0.15) {
      player.position.x += (dx / dist) * 3.8 * dt;
      player.position.z += (dz / dist) * 3.8 * dt;
    }
    if (dist < 1.1 && fadeOverlay) fadeOverlay.style.opacity = '1';
    if (dist <= 0.2) launchArcadeGame();

  } else if (state === 'exiting') {
    exitElapsed += dt;
    if (exitElapsed < 0.75) {
      isMoving = true;
      player.position.z += 4.2 * dt;
    } else if (exitElapsed < 1.75) {
      const t = (exitElapsed - 0.75) / 1.0;
      player.position.y = Math.sin(t * Math.PI) * 1.4;
      leftArmPivot.rotation.x = -Math.PI * 0.9;
      rightArmPivot.rotation.x = -Math.PI * 0.9;
    } else {
      player.position.y = 0;
      leftArmPivot.rotation.x = 0;
      rightArmPivot.rotation.x = 0;
      doorAngleTarget = 0;
      state = 'roam';
    }
  }

  cape.rotation.x = 0.16 + (isMoving ? Math.sin(walkCycle * 2) * 0.08 : Math.sin(elapsed * 3) * 0.02);

  if (state !== 'exiting' || exitElapsed < 0.75) {
    if (isMoving) {
      walkCycle += dt * 10;
      const swing = Math.sin(walkCycle) * 0.65;
      leftArmPivot.rotation.x = swing;
      rightArmPivot.rotation.x = -swing;
      leftLegPivot.rotation.x = -swing;
      rightLegPivot.rotation.x = swing;
    } else {
      leftArmPivot.rotation.x = THREE.MathUtils.lerp(leftArmPivot.rotation.x, 0, dt * 10);
      rightArmPivot.rotation.x = THREE.MathUtils.lerp(rightArmPivot.rotation.x, 0, dt * 10);
      leftLegPivot.rotation.x = THREE.MathUtils.lerp(leftLegPivot.rotation.x, 0, dt * 10);
      rightLegPivot.rotation.x = THREE.MathUtils.lerp(rightLegPivot.rotation.x, 0, dt * 10);
    }
  }

  parrotWingPivot.rotation.z = Math.sin(elapsed * 14) * 0.45;
  parrotHead.rotation.x = Math.sin(elapsed * 5) * 0.12;

  const dogOffset = new THREE.Vector3(
    -Math.sin(player.rotation.y) * 1.5 + Math.cos(player.rotation.y) * 0.9,
    0,
    -Math.cos(player.rotation.y) * 1.5 - Math.sin(player.rotation.y) * 0.9
  );
  const dogGoal = player.position.clone().add(dogOffset);
  if (dog.position.distanceTo(dogGoal) > 0.2 && state !== 'in-game') {
    dog.position.lerp(dogGoal, dt * 3.5);
    dog.lookAt(player.position.x, 0, player.position.z);
    dogTail.rotation.z = Math.sin(elapsed * 15) * 0.4;
  }

  if (state !== 'in-game') {
    const catTarget = catWaypoints[catWaypointIndex];
    const cdx = catTarget.x - cat.position.x;
    const cdz = catTarget.z - cat.position.z;
    const cDist = Math.hypot(cdx, cdz);
    if (cDist < 0.35) {
      catWaypointIndex = (catWaypointIndex + 1) % catWaypoints.length;
    } else {
      const catSpeed = 1.9;
      const nextCatX = cat.position.x + (cdx / cDist) * catSpeed * dt;
      const nextCatZ = cat.position.z + (cdz / cDist) * catSpeed * dt;
      if (!isBlocked(nextCatX, nextCatZ)) {
        cat.position.x = nextCatX;
        cat.position.z = nextCatZ;
      }
      cat.rotation.y = Math.atan2(cdx, cdz);
    }
    catTailPivot.rotation.z = Math.sin(elapsed * 6) * 0.35;
    catLegs.forEach((leg, idx) => {
      leg.position.y = 0.1 + Math.abs(Math.sin(elapsed * 9 + idx * Math.PI * 0.5)) * 0.04;
    });
  }

  if (state !== 'in-game') {
    const rabbitTarget = rabbitWaypoints[rabbitWaypointIndex];
    const rdx = rabbitTarget.x - rabbit.position.x;
    const rdz = rabbitTarget.z - rabbit.position.z;
    const rDist = Math.hypot(rdx, rdz);
    rabbitHopTime += dt * 7;
    rabbit.position.y = Math.abs(Math.sin(rabbitHopTime)) * 0.42;

    if (rDist < 0.35) {
      rabbitWaypointIndex = (rabbitWaypointIndex + 1) % rabbitWaypoints.length;
    } else {
      const rabbitSpeed = 2.3;
      const nextRabX = rabbit.position.x + (rdx / rDist) * rabbitSpeed * dt;
      const nextRabZ = rabbit.position.z + (rdz / rDist) * rabbitSpeed * dt;
      if (!isBlocked(nextRabX, nextRabZ)) {
        rabbit.position.x = nextRabX;
        rabbit.position.z = nextRabZ;
      }
      rabbit.rotation.y = Math.atan2(rdx, rdz);
    }
  }

  const camOffset = new THREE.Vector3(
    -Math.sin(player.rotation.y) * 7.5,
    4.6,
    -Math.cos(player.rotation.y) * 7.5
  );
  const camGoal = player.position.clone().add(camOffset);
  camera.position.lerp(camGoal, dt * 5);
  camera.lookAt(player.position.x, player.position.y + 1.5, player.position.z);

  renderer.render(scene, camera);
}

animate();
```
:::
::::

![貼圖_1]()

---


## 作業檢核清單

> 完成 6 / 8 項（打包時間：2026/12/17 15:42:17）

- [x] 有詢問 AI 的筆記紀錄（1 段）
- [ ] 驗收條件全部通過（0 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [x] 反思三題都寫了（3 / 3）
- [x] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [x] 程式每一段都有中文註解　*自行勾選*
- [x] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [x] 繳交資料夾已上傳到學校作業區　*自行勾選*
