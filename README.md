# Take-a-break
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>💙 Premium Blue · romantic adventure</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: system-ui, 'Segoe UI', Roboto, 'Helvetica Neue', sans-serif;
    }
    body {
      min-height: 100dvh;
      background: radial-gradient(circle at 20% 30%, #0b2b4a, #02101f);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 12px;
    }
    #app {
      width: 100%;
      max-width: 420px;
      height: 780px;
      background: rgba(10, 30, 50, 0.45);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border-radius: 48px;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.7), inset 0 0 0 1px rgba(120, 180, 255, 0.15);
      padding: 16px 16px 20px;
      position: relative;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      transition: all 0.2s;
      border: 1px solid rgba(70, 150, 255, 0.2);
    }
    .screen {
      flex: 1;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 8px 4px;
      gap: 12px;
      position: relative;
      overflow-y: auto;
      scrollbar-width: thin;
      scrollbar-color: #3b82f6 transparent;
    }
    .screen::-webkit-scrollbar { width: 4px; }
    .screen::-webkit-scrollbar-thumb { background: #3b82f6; border-radius: 12px; }

    .hidden { display: none !important; }

    .glass-card {
      background: rgba(20, 50, 80, 0.35);
      backdrop-filter: blur(6px);
      -webkit-backdrop-filter: blur(6px);
      border-radius: 32px;
      padding: 24px 20px;
      border: 1px solid rgba(100, 180, 255, 0.2);
      box-shadow: 0 12px 32px -8px rgba(0, 0, 0, 0.6);
      width: 100%;
      text-align: center;
    }

    .btn-glow {
      background: rgba(30, 100, 200, 0.3);
      backdrop-filter: blur(4px);
      border: 1px solid rgba(80, 180, 255, 0.5);
      color: #d6ecff;
      padding: 14px 28px;
      border-radius: 60px;
      font-weight: 600;
      font-size: 1.1rem;
      letter-spacing: 0.5px;
      box-shadow: 0 0 16px rgba(50, 150, 255, 0.3);
      transition: all 0.2s;
      cursor: pointer;
      width: fit-content;
      min-width: 140px;
      margin: 6px auto;
      text-shadow: 0 0 8px rgba(0, 100, 255, 0.4);
    }
    .btn-glow:active { transform: scale(0.96); }
    .btn-glow:hover { background: rgba(40, 130, 255, 0.5); box-shadow: 0 0 30px #3b82f6; }
    .btn-glow:disabled { opacity: 0.5; cursor: not-allowed; }

    .btn-soft {
      background: rgba(255, 255, 255, 0.03);
      backdrop-filter: blur(4px);
      border: 1px solid rgba(255, 255, 255, 0.1);
      color: #b8d6ff;
      padding: 12px 24px;
      border-radius: 60px;
      font-weight: 500;
      transition: 0.2s;
      cursor: pointer;
      min-width: 100px;
    }
    .btn-soft:active { transform: scale(0.94); background: rgba(255,255,255,0.08); }

    .title {
      font-size: 2.2rem;
      font-weight: 700;
      background: linear-gradient(135deg, #a0d0ff, #4a8eff);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      text-shadow: 0 0 30px rgba(40, 120, 255, 0.3);
      letter-spacing: -0.5px;
    }
    .sub {
      color: #9bbde2;
      font-size: 1rem;
      opacity: 0.9;
    }
    .heart-icon { color: #ff5f7a; display: inline-block; animation: pulseHeart 1.4s infinite; }
    @keyframes pulseHeart { 0% { transform: scale(1); } 50% { transform: scale(1.2); } }

    .floating-hearts {
      position: absolute;
      inset: 0;
      pointer-events: none;
      overflow: hidden;
    }
    .floating-hearts span {
      position: absolute;
      font-size: 1.6rem;
      animation: floatUp 10s infinite linear;
      opacity: 0.2;
      color: #ff8a9c;
    }
    @keyframes floatUp {
      0% { transform: translateY(120%) rotate(0deg); opacity: 0.1; }
      50% { opacity: 0.3; }
      100% { transform: translateY(-20vh) rotate(720deg); opacity: 0; }
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 14px;
      width: 100%;
      margin: 6px 0;
    }
    .grid-4 {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
      width: 100%;
      margin: 6px 0;
    }
    .box-gift {
      background: rgba(20, 60, 120, 0.4);
      backdrop-filter: blur(4px);
      aspect-ratio: 1/1;
      border-radius: 24px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 2.2rem;
      border: 1px solid rgba(80, 160, 255, 0.2);
      box-shadow: 0 4px 12px rgba(0,0,0,0.3);
      transition: 0.15s;
      cursor: pointer;
      color: #b0d0ff;
      font-weight: 300;
    }
    .box-gift:active { transform: scale(0.92); background: rgba(30, 90, 180, 0.6); }

    .memory-card {
      background: rgba(0, 40, 80, 0.5);
      backdrop-filter: blur(4px);
      aspect-ratio: 1/1;
      border-radius: 20px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 2.4rem;
      border: 1px solid rgba(60, 150, 255, 0.3);
      transition: 0.2s;
      cursor: pointer;
      box-shadow: 0 4px 12px rgba(0,0,0,0.3);
    }
    .memory-card.flipped { background: rgba(20, 80, 180, 0.5); border-color: #5aa9ff; }

    .progress-bar {
      width: 100%;
      height: 8px;
      background: rgba(255,255,255,0.1);
      border-radius: 20px;
      overflow: hidden;
      margin: 8px 0;
    }
    .progress-fill {
      height: 100%;
      background: linear-gradient(90deg, #3b82f6, #8ab4ff);
      width: 0%;
      border-radius: 20px;
      transition: width 0.3s;
    }

    .love-meter-fill {
      height: 100%;
      background: linear-gradient(90deg, #ff4d6d, #ff8caa);
      border-radius: 20px;
      transition: width 3s ease-out;
    }

    .wheel-container {
      position: relative;
      width: 200px;
      height: 200px;
      margin: 8px auto;
    }
    #wheelCanvas {
      width: 100%;
      height: 100%;
      border-radius: 50%;
      box-shadow: 0 0 30px rgba(50, 150, 255, 0.3);
      border: 3px solid rgba(255,255,255,0.15);
    }

    .letter-box {
      background: rgba(0, 30, 60, 0.4);
      backdrop-filter: blur(4px);
      padding: 20px 16px;
      border-radius: 28px;
      border-left: 3px solid #3b82f6;
      color: #c7defa;
      font-size: 0.95rem;
      line-height: 1.6;
      max-height: 300px;
      overflow-y: auto;
      width: 100%;
      text-align: left;
      scrollbar-width: thin;
    }

    .final-big {
      font-size: 2.8rem;
      font-weight: 700;
      background: linear-gradient(135deg, #ffb3c6, #ff5f7a);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .confetti-container {
      position: absolute;
      inset: 0;
      pointer-events: none;
      overflow: hidden;
    }
    .confetti-piece {
      position: absolute;
      width: 10px;
      height: 10px;
      border-radius: 2px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(-20px) rotate(0deg); opacity: 1; }
      100% { transform: translateY(800px) rotate(720deg); opacity: 0; }
    }

    @media (max-width: 450px) {
      #app { height: 96dvh; border-radius: 32px; padding: 12px; }
    }
  </style>
</head>
<body>
<div id="app">

  <div class="floating-hearts" id="floatingHearts"></div>
  <div class="confetti-container" id="confettiContainer"></div>

  <!-- 1. WELCOME -->
  <div id="screenWelcome" class="screen">
    <div class="glass-card" style="padding: 32px 16px;">
      <span style="font-size: 4rem;">💙</span>
      <div class="title" style="margin-top: 6px;">Premium Blue</div>
      <div class="sub" style="margin: 8px 0 16px;">a romantic journey</div>
      <button class="btn-glow" onclick="goTo('screenStory')">✨ Begin</button>
    </div>
  </div>

  <!-- 2. STORY INTRO -->
  <div id="screenStory" class="screen hidden">
    <div class="glass-card">
      <span style="font-size: 2.8rem;">📖</span>
      <div class="title" style="font-size: 1.6rem;">Once upon a time...</div>
      <div class="sub" style="margin: 12px 0;">In a world of stars, two souls were meant to collide.</div>
      <button class="btn-glow" onclick="goTo('screenFindHeart')">💘 Find my heart</button>
    </div>
  </div>

  <!-- 3. FIND MY HEART -->
  <div id="screenFindHeart" class="screen hidden">
    <div class="sub" style="font-size: 1.2rem; font-weight: 500;">Find the ❤️ among 12 boxes</div>
    <div class="grid-3" id="heartGrid"></div>
    <div id="heartMessage" class="sub" style="min-height: 2rem;">✨ tap a box</div>
    <button class="btn-soft" onclick="resetHeartGame()">🔄 Retry</button>
  </div>

  <!-- 4. CUTE DIALOGUE -->
  <div id="screenDialogue" class="screen hidden">
    <div class="glass-card">
      <span style="font-size: 3rem;">🥰</span>
      <div class="title" style="font-size: 1.8rem;">You found it!</div>
      <div class="sub" style="margin: 12px 0;">"You have my whole heart, always."</div>
      <button class="btn-glow" onclick="goTo('screenMemory')">🧠 Memory Match</button>
    </div>
  </div>

  <!-- 5. MEMORY MATCH -->
  <div id="screenMemory" class="screen hidden">
    <div class="sub" style="font-size: 1.1rem;">match the pairs</div>
    <div class="grid-4" id="memoryGrid"></div>
    <div id="memoryStatus" class="sub" style="min-height: 1.8rem;">👀 find pairs</div>
    <button class="btn-soft" onclick="resetMemory()">🔄 New game</button>
  </div>

  <!-- 6. BRIGHTEST STAR STORY -->
  <div id="screenStarStory" class="screen hidden">
    <div class="glass-card">
      <span style="font-size: 2.6rem;">⭐</span>
      <div class="title" style="font-size: 1.6rem;">Brightest Star</div>
      <div class="sub" style="margin: 10px 0;">"Among a million stars, you shine the brightest."</div>
      <button class="btn-glow" onclick="goTo('screenCatchStars')">🌟 Catch the stars</button>
    </div>
  </div>

  <!-- 7. CATCH THE STARS -->
  <div id="screenCatchStars" class="screen hidden">
    <div class="sub" style="font-size: 1.2rem;">⭐ Catch 15 stars</div>
    <div style="display: flex; gap: 20px; font-size: 1.2rem; color: #b0d0ff;">
      <span>⭐ <span id="starCount">0</span>/15</span>
    </div>
    <div class="progress-bar"><div class="progress-fill" id="starProgress" style="width:0%"></div></div>
    <div class="grid-3" id="starGrid"></div>
    <div id="starMessage" class="sub" style="min-height: 2rem;">tap the stars!</div>
    <button class="btn-soft" onclick="resetStars()">🔄 Reset</button>
  </div>

  <!-- 8. LUCKY GIFT BOX -->
  <div id="screenLuckyBox" class="screen hidden">
    <div class="sub" style="font-size: 1.2rem;">🎁 choose a gift</div>
    <div class="grid-3" id="luckyGrid"></div>
    <div id="luckyMessage" class="sub" style="min-height: 2.8rem;">pick one</div>
    <button class="btn-soft" onclick="resetLucky()">🔄 Try again</button>
  </div>

  <!-- 9. PASSWORD -->
  <div id="screenPassword" class="screen hidden">
    <div class="glass-card">
      <span style="font-size: 2.6rem;">🔐</span>
      <div class="title" style="font-size: 1.5rem;">Enter password</div>
      <input id="passwordInput" type="password" placeholder="Madam Jii" style="background: rgba(0,30,60,0.6); border: 1px solid #3b82f6; border-radius: 40px; padding: 14px 20px; width: 100%; color: white; font-size: 1rem; margin: 10px 0; outline: none;" />
      <button class="btn-glow" onclick="checkPassword()">🔓 Unlock</button>
      <div id="passwordError" class="sub" style="color: #ff7a7a; min-height: 1.6rem;"></div>
    </div>
  </div>

  <!-- 10. SPIN THE WHEEL -->
  <div id="screenSpin" class="screen hidden">
    <div class="sub" style="font-size: 1.2rem;">🎡 Spin & win</div>
    <div class="wheel-container"><canvas id="wheelCanvas" width="400" height="400"></canvas></div>
    <button class="btn-glow" id="spinButton" onclick="spinWheel()">🌀 SPIN</button>
    <div id="spinResult" class="sub" style="min-height: 2.8rem;"></div>
  </div>

  <!-- 11. LOVE METER -->
  <div id="screenLoveMeter" class="screen hidden">
    <div class="glass-card">
      <span style="font-size: 2.8rem;">💖</span>
      <div class="title" style="font-size: 1.6rem;">Love Meter</div>
      <div class="progress-bar" style="height: 24px; margin: 18px 0;"><div class="love-meter-fill" id="loveFill" style="width:0%;"></div></div>
      <div class="sub" id="lovePercent" style="font-size: 1.8rem; font-weight: 600;">0%</div>
      <button class="btn-glow" onclick="startLoveMeter()">💓 Measure</button>
    </div>
  </div>

  <!-- 12. LONG EMOTIONAL HINGLISH LETTER -->
  <div id="screenLetter" class="screen hidden">
    <div class="glass-card" style="padding: 12px;">
      <div class="title" style="font-size: 1.3rem;">💌 Ek khat</div>
      <div class="letter-box" id="letterContent">
        <p>Meri jaan,</p>
        <p>Jab se tum aayi ho, har subah chamakti hai. Tumhari muskaan jaise chaand ki kirnein, mere andhere mein roshni bhar deti hain. Main tumse pyar karta hoon, is kadar ki shayad lafz kam pad jaayein. Tum ho meri duniya, meri manzil, mera sukoon.</p>
        <p>Har din tumhe dekhna, tumhari baatein sunna, tumhare saath rehna — yehi meri khwahish hai. Tumse milke mujhe ehsaas hua ki pyaar asli hota hai, gehra hota hai, aur hamesha rehta hai.</p>
        <p>Tumhare bina yeh dil suna suna hai, jaise koi geet bina sur ke. Tum ho toh sab kuch hai. Hamesha saath rehna, bas yahi dua hai rabb se.</p>
        <p style="margin-top: 12px;">— Tumhara apna, hamesha ❤️</p>
      </div>
      <button class="btn-glow" onclick="goTo('screenFinalQuestion')" style="margin-top: 8px;">💬 Aage badhein</button>
    </div>
  </div>

  <!-- 13. FINAL QUESTION -->
  <div id="screenFinalQuestion" class="screen hidden">
    <div class="glass-card">
      <span style="font-size: 2.8rem;">🌹</span>
      <div class="title" style="font-size: 1.6rem;">Kya tum meri ho?</div>
      <div style="display: flex; gap: 20px; margin: 16px 0; flex-wrap: wrap; justify-content: center;">
        <button class="btn-glow" onclick="finalAnswer(true)" style="background: rgba(40,200,100,0.3);">💚 YES</button>
        <button class="btn-glow" id="noButton" onclick="finalNo()" style="background: rgba(200,60,60,0.2);">💔 NO</button>
      </div>
      <div id="finalMessage" class="sub" style="min-height: 3rem;"></div>
    </div>
  </div>

  <!-- 14. FINAL SCREEN -->
  <div id="screenFinal" class="screen hidden">
    <div class="glass-card" style="padding: 32px 12px;">
      <span style="font-size: 4.2rem;">💖</span>
      <div class="final-big" style="margin: 8px 0;">You made my day ❤️</div>
      <div class="sub" style="font-size: 1.2rem;">I love you, forever.</div>
      <div style="display: flex; gap: 8px; justify-content: center; font-size: 2rem; margin-top: 12px;">💙✨💙</div>
      <button class="btn-soft" onclick="resetAll()" style="margin-top: 16px;">🔄 Start over</button>
    </div>
  </div>

</div>

<script>
(function(){
  // ----- FLOATING HEARTS -----
  const heartContainer = document.getElementById('floatingHearts');
  for (let i=0; i<18; i++) {
    const span = document.createElement('span');
    span.textContent = ['❤️','💙','💜','💗','💖','✨'][Math.floor(Math.random()*6)];
    span.style.left = Math.random()*100 + '%';
    span.style.fontSize = (1.2 + Math.random()*2) + 'rem';
    span.style.animationDuration = (8 + Math.random()*14) + 's';
    span.style.animationDelay = (Math.random()*12) + 's';
    heartContainer.appendChild(span);
  }

  // ----- UTILITY -----
  window.goTo = function(id) {
    document.querySelectorAll('.screen').forEach(s => s.classList.add('hidden'));
    const el = document.getElementById(id);
    if (el) el.classList.remove('hidden');
  }

  // ----- CONFETTI -----
  window.fireConfetti = function(count=60) {
    const container = document.getElementById('confettiContainer');
    const colors = ['#ff6b8a','#ffb3c6','#3b82f6','#8ab4ff','#f8e16c','#a8e06c'];
    for (let i=0;i<count;i++) {
      const piece = document.createElement('div');
      piece.className = 'confetti-piece';
      piece.style.left = Math.random()*100 + '%';
      piece.style.top = '-10px';
      piece.style.background = colors[Math.floor(Math.random()*colors.length)];
      piece.style.width = (6+Math.random()*8)+'px';
      piece.style.height = (6+Math.random()*8)+'px';
      piece.style.animationDuration = (1.2+Math.random()*2)+'s';
      piece.style.borderRadius = Math.random()>0.5 ? '50%' : '2px';
      container.appendChild(piece);
      setTimeout(() => piece.remove(), 3500);
    }
  }

  // ----- 3. FIND MY HEART -----
  let heartFound = false;
  window.renderHeartGame = function() {
    const grid = document.getElementById('heartGrid');
    grid.innerHTML = '';
    const items = Array(12).fill('🎁');
    const heartIdx = Math.floor(Math.random()*12);
    items[heartIdx] = '❤️';
    heartFound = false;
    document.getElementById('heartMessage').innerText = '✨ tap a box';
    items.forEach((val, idx) => {
      const div = document.createElement('div');
      div.className = 'box-gift';
      div.textContent = '🎁';
      div.dataset.index = idx;
      div.dataset.value = val;
      div.onclick = function() {
        if (heartFound) return;
        if (this.dataset.value === '❤️') {
          this.textContent = '❤️';
          this.style.background = 'rgba(255,80,120,0.4)';
          document.getElementById('heartMessage').innerHTML = '💖 You found it! 💖';
          heartFound = true;
          window.fireConfetti(70);
          setTimeout(() => window.goTo('screenDialogue'), 900);
        } else {
          const msgs = ['😅 thoda aur try karo', '🧐 kya kar rahe ho?', '🙈 galat hai', '🤭 nope', '😘 almost!'];
          document.getElementById('heartMessage').innerText = msgs[Math.floor(Math.random()*msgs.length)];
          this.textContent = '❌';
          this.style.background = 'rgba(200,60,60,0.2)';
          setTimeout(() => { if (!heartFound) { this.textContent = '🎁'; this.style.background = ''; } }, 500);
        }
      };
      grid.appendChild(div);
    });
  }
  window.resetHeartGame = function() { window.renderHeartGame(); }

  // ----- 5. MEMORY MATCH -----
  const memoryEmojis = ['🌸','🌺','🌻','🌹'];
  let memoryCards = [];
  let flipped = [];
  let matched = 0;
  let lockBoard = false;
  window.renderMemory = function() {
    const grid = document.getElementById('memoryGrid');
    grid.innerHTML = '';
    const deck = [...memoryEmojis, ...memoryEmojis];
    for (let i=deck.length-1;i>0;i--) { const j=Math.floor(Math.random()*(i+1)); [deck[i],deck[j]]=[deck[j],deck[i]]; }
    memoryCards = deck;
    flipped = [];
    matched = 0;
    lockBoard = false;
    document.getElementById('memoryStatus').innerText = '👀 find pairs';
    deck.forEach((emoji, idx) => {
      const div = document.createElement('div');
      div.className = 'memory-card';
      div.dataset.index = idx;
      div.dataset.emoji = emoji;
      div.textContent = '❓';
      div.onclick = function() {
        if (lockBoard || this.classList.contains('flipped') || matched === 4) return;
        this.textContent = this.dataset.emoji;
        this.classList.add('flipped');
        flipped.push(this);
        if (flipped.length === 2) {
          lockBoard = true;
          const [a,b] = flipped;
          if (a.dataset.emoji === b.dataset.emoji && a.dataset.index !== b.dataset.index) {
            matched++;
            document.getElementById('memoryStatus').innerText = `✅ matched ${matched}/4`;
            flipped = [];
            lockBoard = false;
            if (matched === 4) {
              document.getElementById('memoryStatus').innerText = '🎉 You win!';
              window.fireConfetti(50);
              setTimeout(() => window.goTo('screenStarStory'), 700);
            }
          } else {
            document.getElementById('memoryStatus').innerText = '❌ try again';
            setTimeout(() => {
              a.textContent = '❓'; a.classList.remove('flipped');
              b.textContent = '❓'; b.classList.remove('flipped');
              flipped = [];
              lockBoard = false;
            }, 600);
          }
        }
      };
      grid.appendChild(div);
    });
  }
  window.resetMemory = function() { window.renderMemory(); }

  // ----- 7. CATCH THE STARS -----
  let starsCaught = 0;
  let starActive = true;
  window.renderStars = function() {
    const grid = document.getElementById('starGrid');
    grid.innerHTML = '';
    starsCaught = 0;
    starActive = true;
    document.getElementById('starCount').innerText = '0';
    document.getElementById('starProgress').style.width = '0%';
    document.getElementById('starMessage').innerText = '🌟 tap stars!';
    const starPos = Array(9).fill(false);
    for (let i=0;i<5;i++) { let idx; do { idx=Math.floor(Math.random()*9); } while(starPos[idx]); starPos[idx]=true; }
    starPos.forEach((isStar, idx) => {
      const div = document.createElement('div');
      div.className = 'box-gift';
      div.textContent = isStar ? '⭐' : '🫧';
      div.dataset.star = isStar ? 'true' : 'false';
      div.style.fontSize = '2rem';
      div.onclick = function() {
        if (!starActive) return;
        if (this.dataset.star === 'true') {
          this.textContent = '✨';
          this.style.background = 'rgba(255,215,0,0.2)';
          starsCaught++;
          document.getElementById('starCount').innerText = starsCaught;
          document.getElementById('starProgress').style.width = Math.min(100, (starsCaught/15)*100) + '%';
          if (starsCaught >= 15) {
            starActive = false;
            document.getElementById('starMessage').innerText = '🎉 All stars caught!';
            window.fireConfetti(60);
            setTimeout(() => window.goTo('screenLuckyBox'), 700);
          } else {
            document.getElementById('starMessage').innerText = `⭐ ${starsCaught}/15`;
            setTimeout(() => { if (starActive) window.renderStars(); }, 300);
          }
        } else {
          document.getElementById('starMessage').innerText = '😅 that\'s not a star!';
        }
      };
      grid.appendChild(div);
    });
  }
  window.resetStars = function() { window.renderStars(); }

  // ----- 8. LUCKY BOX -----
  let luckyUsed = false;
  window.renderLucky = function() {
    const grid = document.getElementById('luckyGrid');
    grid.innerHTML = '';
    luckyUsed = false;
    const rewards = ['💎','🌈','🎈','🌹','🍫','🎁'];
    const shuffled = rewards.sort(()=>Math.random()-0.5).slice(0,6);
    shuffled.forEach((val) => {
      const div = document.createElement('div');
      div.className = 'box-gift';
      div.textContent = '🎁';
      div.dataset.value = val;
      div.onclick = function() {
        if (luckyUsed) return;
        luckyUsed = true;
        const msg = document.getElementById('luckyMessage');
        if (this.dataset.value === '🌹') {
          msg.innerHTML = '🌹 A beautiful rose for you! 💖';
          window.fireConfetti(40);
        } else {
          const msgs = ['😆 haha, funny reward!', '🤩 waah!', '😎 cool gift!', '🍫 chocolate?', '🎈 balloon!', '💎 amazing!'];
          msg.innerHTML = `🎁 ${this.dataset.value} — ${msgs[Math.floor(Math.random()*msgs.length)]}`;
        }
        this.textContent = this.dataset.value;
        this.style.background = 'rgba(100,200,255,0.2)';
        setTimeout(() => window.goTo('screenPassword'), 1200);
      };
      grid.appendChild(div);
    });
  }
  window.resetLucky = function() { window.renderLucky(); }

  // ----- 9. PASSWORD -----
  window.checkPassword = function() {
    const input = document.getElementById('passwordInput');
    const err = document.getElementById('passwordError');
    if (input.value.trim() === 'Madam Jii') {
      err.innerText = '✅ Correct!';
      setTimeout(() => window.goTo('screenSpin'), 400);
    } else {
      err.innerText = '❌ Try again (Madam Jii)';
    }
  }

  // ----- 10. SPIN THE WHEEL -----
  let wheelSegments = ['💖 Love', '🌸 Flower', '⭐ Star', '🌈 Rainbow', '💎 Gem', '🍫 Choco', '🌹 Rose', '💋 Kiss'];
  let wheelColors = ['#2b5f8a','#3b7db0','#4a8fc9','#5aa0df','#6ab1f5','#7ac2ff','#8ad3ff','#9ae4ff'];
  let wheelAngle = 0;
  
  function drawWheel() {
    const canvas = document.getElementById('wheelCanvas');
    const ctx = canvas.getContext('2d');
    const w = canvas.width, h = canvas.height, cx = w/2, cy = h/2, r = Math.min(w,h)*0.42;
    ctx.clearRect(0,0,w,h);
    const n = wheelSegments.length;
    const arc = (2*Math.PI)/n;
    for (let i=0;i<n;i++) {
      const start = i*arc + wheelAngle;
      const end = start + arc;
      ctx.beginPath();
      ctx.moveTo(cx,cy);
      ctx.arc(cx,cy,r,start,end);
      ctx.closePath();
      ctx.fillStyle = wheelColors[i%wheelColors.length];
      ctx.fill();
      ctx.strokeStyle = 'rgba(255,255,255,0.2)';
      ctx.lineWidth = 1.5;
      ctx.stroke();
      ctx.save();
      ctx.translate(cx,cy);
      ctx.rotate(start + arc/2);
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.fillStyle = 'white';
      ctx.font = 'bold 14px system-ui';
      ctx.shadowColor = 'rgba(0,0,0,0.3)';
      ctx.shadowBlur = 6;
      ctx.fillText(wheelSegments[i], r*0.65, 0);
      ctx.restore();
    }
    ctx.beginPath();
    ctx.arc(cx,cy,14,0,2*Math.PI);
    ctx.fillStyle = '#d6ecff';
    ctx.shadowBlur = 20; ctx.shadowColor = '#3b82f6';
    ctx.fill();
    ctx.shadowBlur = 0;
  }

  window.spinWheel = function() {
    const spinBtn = document.getElementById('spinButton');
    if (spinBtn.disabled) return;
    spinBtn.disabled = true;
    const spin = Math.random() * 2*Math.PI * 3 + 2*Math.PI;
    const target = wheelAngle + spin;
    const resultIdx = Math.floor(((target % (2*Math.PI)) / (2*Math.PI)) * wheelSegments.length) % wheelSegments.length;
    wheelAngle = target;
    drawWheel();
    const resultText = wheelSegments[resultIdx];
    document.getElementById('spinResult').innerHTML = `🎉 ${resultText} !`;
    window.fireConfetti(20
