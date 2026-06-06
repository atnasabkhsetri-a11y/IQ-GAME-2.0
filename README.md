

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>IQ Master — Intelligence Assessment</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,600;0,700;1,400&family=DM+Sans:wght@300;400;500;600&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
:root{
  --navy:#0d1b2a;--navy2:#162233;--navy3:#1e2f40;--navy4:#243447;
  --gold:#c9933a;--gold2:#e8b060;--gold3:#f5d08c;
  --cream:#f0e8d8;--cream2:#d8cbb8;
  --text:#ddd0bc;--text2:#a89880;--text3:#786858;
  --green:#27916a;--red:#b84040;--blue:#3a6eb8;--purple:#7848c0;--teal:#2898b8;
  --green-l:rgba(39,145,106,0.15);--red-l:rgba(184,64,64,0.13);
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{font-family:'DM Sans',sans-serif;background:var(--navy);min-height:100vh;color:var(--text);overflow-x:hidden}
body::before{content:'';position:fixed;inset:0;background:
  radial-gradient(ellipse 90% 60% at 50% -10%,rgba(201,147,58,.09) 0%,transparent 65%),
  radial-gradient(ellipse 50% 50% at 15% 90%,rgba(58,110,184,.07) 0%,transparent 55%),
  radial-gradient(ellipse 40% 40% at 85% 20%,rgba(120,72,192,.05) 0%,transparent 50%),
  repeating-linear-gradient(0deg,transparent,transparent 59px,rgba(255,255,255,.012) 60px),
  repeating-linear-gradient(90deg,transparent,transparent 59px,rgba(255,255,255,.012) 60px);
  pointer-events:none;z-index:0}
#app{position:relative;z-index:1}

/* ── SCREENS ── */
.screen{display:none;min-height:100vh}
.screen.active{display:flex}

/* ── SHARED ── */
.divider{height:1px;background:linear-gradient(90deg,transparent,rgba(201,147,58,.25),transparent);margin:2rem 0}
.tag{display:inline-flex;align-items:center;gap:5px;padding:4px 14px;border-radius:100px;font-size:.7rem;font-weight:500;letter-spacing:.07em;text-transform:uppercase}
.tag-logic{background:rgba(120,72,192,.15);color:#c0a0ff;border:1px solid rgba(120,72,192,.3)}
.tag-math{background:rgba(58,110,184,.15);color:#90b8ff;border:1px solid rgba(58,110,184,.3)}
.tag-verbal{background:rgba(39,145,106,.15);color:#70d0a8;border:1px solid rgba(39,145,106,.3)}
.tag-pattern{background:rgba(201,130,58,.15);color:#ffa870;border:1px solid rgba(201,130,58,.3)}
.tag-spatial{background:rgba(40,152,184,.15);color:#80d8f0;border:1px solid rgba(40,152,184,.3)}

/* ── LANDING ── */
#screen-landing{flex-direction:column;align-items:center;justify-content:center;padding:3rem 2rem;text-align:center}
.logo-ring{width:88px;height:88px;border:1.5px solid var(--gold);border-radius:50%;display:flex;align-items:center;justify-content:center;margin:0 auto 2.2rem;position:relative;animation:pulseRing 3s ease-in-out infinite}
.logo-ring::before{content:'';position:absolute;inset:7px;border:1px solid rgba(201,147,58,.28);border-radius:50%}
.logo-ring::after{content:'';position:absolute;inset:-8px;border:1px solid rgba(201,147,58,.1);border-radius:50%}
@keyframes pulseRing{0%,100%{box-shadow:0 0 0 0 rgba(201,147,58,.2)}50%{box-shadow:0 0 0 12px rgba(201,147,58,0)}}
.logo-text{font-family:'Playfair Display',serif;font-size:34px;font-weight:700;color:var(--gold)}
.landing-title{font-family:'Playfair Display',serif;font-size:clamp(2.2rem,5.5vw,3.8rem);font-weight:700;letter-spacing:-.02em;line-height:1.08;color:var(--cream);margin-bottom:.5rem}
.landing-sub{font-size:1rem;color:var(--text2);font-weight:300;letter-spacing:.1em;text-transform:uppercase;margin-bottom:2.8rem}
.cat-pills{display:flex;gap:.7rem;flex-wrap:wrap;justify-content:center;margin-bottom:2.5rem}
.cat-pill{padding:5px 16px;border:1px solid rgba(201,147,58,.2);border-radius:100px;font-size:.72rem;letter-spacing:.06em;text-transform:uppercase;color:var(--text2);font-weight:500}
.setup-card{width:100%;max-width:400px;background:var(--navy2);border:1px solid rgba(201,147,58,.14);border-radius:10px;padding:1.8rem 2rem;margin-bottom:1.5rem;position:relative;overflow:hidden}
.setup-card::before{content:'';position:absolute;top:0;left:0;right:0;height:1px;background:linear-gradient(90deg,transparent,rgba(201,147,58,.5),transparent)}
.setup-label{font-size:.7rem;letter-spacing:.1em;text-transform:uppercase;color:var(--text3);font-weight:500;margin-bottom:.7rem;display:block}
.name-input{width:100%;background:var(--navy3);border:1px solid rgba(201,147,58,.2);border-radius:6px;padding:12px 16px;font-family:'DM Sans',sans-serif;font-size:1rem;color:var(--cream);outline:none;transition:border-color .2s;margin-bottom:1.4rem}
.name-input::placeholder{color:var(--text3)}
.name-input:focus{border-color:rgba(201,147,58,.6)}
.diff-row{display:flex;gap:.6rem}
.diff-btn{flex:1;background:var(--navy3);border:1px solid rgba(255,255,255,.08);border-radius:6px;padding:10px 6px;cursor:pointer;transition:all .2s;text-align:center}
.diff-btn.active{background:rgba(201,147,58,.12);border-color:var(--gold);color:var(--gold2)}
.diff-btn:hover:not(.active){border-color:rgba(201,147,58,.3);background:rgba(201,147,58,.06)}
.diff-name{font-size:.8rem;font-weight:600;color:var(--cream);display:block;margin-bottom:2px}
.diff-time{font-size:.68rem;color:var(--text3);font-family:'DM Mono',monospace}
.stats-strip{display:flex;gap:2.5rem;margin-bottom:3rem;justify-content:center}
.stat-item{text-align:center}
.stat-num{font-family:'DM Mono',monospace;font-size:1.9rem;font-weight:500;color:var(--gold2);display:block}
.stat-lbl{font-size:.68rem;letter-spacing:.1em;text-transform:uppercase;color:var(--text3)}
.btn-start{background:var(--gold);color:var(--navy);border:none;padding:16px 56px;border-radius:5px;font-family:'DM Sans',sans-serif;font-size:1rem;font-weight:600;letter-spacing:.05em;cursor:pointer;transition:all .2s;text-transform:uppercase;position:relative;overflow:hidden}
.btn-start::after{content:'';position:absolute;inset:0;background:linear-gradient(135deg,rgba(255,255,255,.1),transparent)}
.btn-start:hover{background:var(--gold2);transform:translateY(-2px);box-shadow:0 8px 24px rgba(201,147,58,.3)}
.btn-start:active{transform:translateY(0)}
.landing-note{margin-top:1.8rem;font-size:.7rem;color:var(--text3);max-width:340px;line-height:1.8}

/* ── GAME SCREEN ── */
#screen-game{flex-direction:column;padding:2rem;max-width:780px;margin:0 auto;width:100%}
.game-topbar{display:flex;align-items:center;gap:1rem;margin-bottom:2rem}
.progress-wrap{flex:1}
.progress-meta{display:flex;justify-content:space-between;align-items:center;margin-bottom:8px}
.q-counter{font-size:.72rem;color:var(--text3);letter-spacing:.08em;text-transform:uppercase}
.score-badge{background:var(--navy3);border:1px solid rgba(201,147,58,.22);border-radius:100px;padding:4px 14px;font-family:'DM Mono',monospace;font-size:.8rem;color:var(--gold2)}
.streak-badge{display:inline-flex;align-items:center;gap:4px;background:rgba(201,147,58,.1);border:1px solid rgba(201,147,58,.3);border-radius:100px;padding:4px 12px;font-size:.75rem;color:var(--gold2);font-weight:500;transition:all .3s}
.streak-badge.active{background:rgba(201,147,58,.2);box-shadow:0 0 16px rgba(201,147,58,.2)}
.streak-badge.hidden{opacity:0;pointer-events:none}
.progress-track{height:3px;background:rgba(255,255,255,.07);border-radius:2px;overflow:hidden}
.progress-fill{height:100%;background:linear-gradient(90deg,var(--gold),var(--gold2));border-radius:2px;transition:width .6s cubic-bezier(.4,0,.2,1)}
.timer-wrap{position:relative;width:56px;height:56px;flex-shrink:0}
.timer-wrap svg{position:absolute;inset:0;transform:rotate(-90deg)}
.t-track{fill:none;stroke:rgba(255,255,255,.07);stroke-width:3}
.t-fill{fill:none;stroke:var(--gold);stroke-width:3;stroke-linecap:round;stroke-dasharray:144;stroke-dashoffset:0;transition:stroke-dashoffset 1s linear,stroke .4s}
.timer-num{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;font-family:'DM Mono',monospace;font-size:.95rem;font-weight:500;color:var(--text)}

/* Lifelines */
.lifelines{display:flex;gap:.6rem;margin-bottom:1.2rem;align-items:center}
.lifeline-btn{display:flex;align-items:center;gap:6px;background:var(--navy3);border:1px solid rgba(255,255,255,.1);border-radius:6px;padding:7px 14px;font-family:'DM Sans',sans-serif;font-size:.78rem;color:var(--text2);cursor:pointer;transition:all .2s;font-weight:500}
.lifeline-btn:hover:not(:disabled){border-color:rgba(201,147,58,.4);color:var(--gold2);background:rgba(201,147,58,.07)}
.lifeline-btn:disabled{opacity:.35;cursor:not-allowed}
.lifeline-btn .ll-icon{font-size:1rem}
.lifeline-sep{flex:1}
.diff-indicator{font-size:.68rem;color:var(--text3);letter-spacing:.08em;text-transform:uppercase}

/* Question card */
.q-card{background:var(--navy2);border:1px solid rgba(201,147,58,.13);border-radius:10px;padding:2rem 2.4rem;margin-bottom:1.2rem;position:relative;overflow:hidden;animation:slideUp .3s cubic-bezier(.4,0,.2,1)}
.q-card::before{content:'';position:absolute;top:0;left:0;right:0;height:1px;background:linear-gradient(90deg,transparent,rgba(201,147,58,.45),transparent)}
@keyframes slideUp{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:translateY(0)}}
.q-num-row{display:flex;align-items:center;justify-content:space-between;margin-bottom:1rem}
.q-num-tag{font-family:'DM Mono',monospace;font-size:.68rem;color:var(--text3);letter-spacing:.1em;text-transform:uppercase}
.q-text{font-family:'Playfair Display',serif;font-size:clamp(1rem,2.4vw,1.28rem);line-height:1.58;color:var(--cream)}
.seq-display{font-family:'DM Mono',monospace;font-size:1.3rem;letter-spacing:.22em;color:var(--gold2);margin:1.1rem 0 .4rem;text-align:center;background:rgba(0,0,0,.15);border-radius:6px;padding:.8rem;border:1px solid rgba(201,147,58,.12)}
.matrix-grid{display:grid;gap:6px;margin:1.1rem auto .4rem;width:fit-content}
.m-cell{width:54px;height:54px;background:var(--navy3);border:1px solid rgba(255,255,255,.08);border-radius:5px;display:flex;align-items:center;justify-content:center;font-family:'DM Mono',monospace;font-size:1rem;color:var(--cream)}
.m-cell.miss{border-color:var(--gold);color:var(--gold2);font-size:1.5rem}

/* Options */
.options-grid{display:grid;grid-template-columns:1fr 1fr;gap:.7rem;animation:slideUp .35s .08s cubic-bezier(.4,0,.2,1) both}
.opt-btn{background:var(--navy2);border:1px solid rgba(255,255,255,.09);border-radius:7px;padding:13px 16px;text-align:left;cursor:pointer;transition:all .18s;display:flex;align-items:center;gap:11px;color:var(--text);font-family:'DM Sans',sans-serif;font-size:.93rem;line-height:1.4;position:relative;overflow:hidden}
.opt-btn::after{content:'';position:absolute;inset:0;opacity:0;transition:opacity .2s;background:rgba(201,147,58,.06)}
.opt-btn:hover:not(.disabled)::after{opacity:1}
.opt-btn:hover:not(.disabled){border-color:rgba(201,147,58,.35);transform:translateX(2px);color:var(--cream)}
.opt-btn.correct{background:var(--green-l);border-color:var(--green);color:#70d0a8;animation:correctPop .3s}
.opt-btn.wrong{background:var(--red-l);border-color:var(--red);color:#e88080}
.opt-btn.faded{opacity:.35}
.opt-btn.disabled{pointer-events:none}
@keyframes correctPop{0%,100%{transform:scale(1)}50%{transform:scale(1.02)}}
.opt-lbl{width:26px;height:26px;border:1px solid currentColor;border-radius:3px;display:flex;align-items:center;justify-content:center;font-family:'DM Mono',monospace;font-size:.7rem;font-weight:500;flex-shrink:0;opacity:.55}

/* Feedback */
.feedback-strip{height:3px;border-radius:2px;margin:.9rem 0 0;overflow:hidden;display:none}
.feedback-strip.show{display:block;animation:scaleIn .3s}
@keyframes scaleIn{from{transform:scaleX(0);transform-origin:left}to{transform:scaleX(1)}}
.feedback-strip.ok{background:var(--green)}
.feedback-strip.bad{background:var(--red)}
.feedback-box{display:none;align-items:flex-start;gap:8px;font-size:.82rem;margin-top:.75rem;padding:10px 14px;border-radius:6px;line-height:1.55;animation:slideUp .25s}
.feedback-box.show{display:flex}
.feedback-box.ok{background:rgba(39,145,106,.1);color:#70d0a8;border:1px solid rgba(39,145,106,.22)}
.feedback-box.bad{background:rgba(184,64,64,.09);color:#e88080;border:1px solid rgba(184,64,64,.2)}
.fb-icon{flex-shrink:0;font-size:1rem;margin-top:1px}
.next-btn{display:none;width:100%;margin-top:.9rem;background:transparent;border:1px solid var(--gold);color:var(--gold);padding:12px;border-radius:6px;font-family:'DM Sans',sans-serif;font-size:.88rem;font-weight:500;letter-spacing:.05em;cursor:pointer;text-transform:uppercase;transition:all .2s;animation:slideUp .25s}
.next-btn.show{display:block}
.next-btn:hover{background:rgba(201,147,58,.1);transform:translateY(-1px)}

/* ── RESULTS ── */
#screen-results{flex-direction:column;align-items:center;padding:2.5rem 2rem 3rem;max-width:700px;margin:0 auto;width:100%}
.results-hero{text-align:center;margin-bottom:2.2rem;width:100%}
.iq-dial{position:relative;width:200px;height:200px;margin:0 auto 1.5rem}
.iq-dial svg{position:absolute;inset:0}
.iq-inner{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center}
.iq-val{font-family:'Playfair Display',serif;font-size:3.8rem;font-weight:700;color:var(--cream);line-height:1}
.iq-unit{font-size:.68rem;letter-spacing:.14em;text-transform:uppercase;color:var(--text3);margin-top:4px}
.iq-grade{font-family:'Playfair Display',serif;font-size:1.65rem;color:var(--cream);margin-bottom:.4rem}
.iq-pct{font-size:.82rem;color:var(--gold2);margin-bottom:.5rem;font-family:'DM Mono',monospace}
.iq-blurb{font-size:.88rem;color:var(--text2);line-height:1.7;max-width:340px;margin:0 auto}

/* Bell curve */
.bell-section{width:100%;background:var(--navy2);border:1px solid rgba(201,147,58,.12);border-radius:10px;padding:1.4rem 1.8rem;margin-bottom:1.2rem;position:relative;overflow:hidden}
.bell-section::before{content:'';position:absolute;top:0;left:0;right:0;height:1px;background:linear-gradient(90deg,transparent,rgba(201,147,58,.4),transparent)}
.section-title{font-size:.68rem;letter-spacing:.13em;text-transform:uppercase;color:var(--text3);margin-bottom:1.1rem;font-weight:500}
.bell-canvas{width:100%;height:120px}

/* Breakdown */
.breakdown-section{width:100%;background:var(--navy2);border:1px solid rgba(201,147,58,.12);border-radius:10px;padding:1.4rem 1.8rem;margin-bottom:1.2rem;position:relative;overflow:hidden}
.breakdown-section::before{content:'';position:absolute;top:0;left:0;right:0;height:1px;background:linear-gradient(90deg,transparent,rgba(201,147,58,.4),transparent)}
.breakdown-row{display:flex;align-items:center;gap:10px;margin-bottom:11px}
.breakdown-row:last-child{margin-bottom:0}
.br-label{font-size:.7rem;text-transform:uppercase;letter-spacing:.05em;color:var(--text2);width:80px;flex-shrink:0}
.br-track{flex:1;height:7px;background:rgba(255,255,255,.06);border-radius:4px;overflow:hidden}
.br-fill{height:100%;border-radius:4px;width:0;transition:width 1s .3s cubic-bezier(.4,0,.2,1)}
.br-score{font-family:'DM Mono',monospace;font-size:.78rem;color:var(--text2);width:32px;text-align:right;flex-shrink:0}

/* Review */
.review-section{width:100%;margin-bottom:1.4rem}
.review-item{display:flex;align-items:flex-start;gap:10px;padding:10px 0;border-bottom:1px solid rgba(255,255,255,.05);font-size:.82rem}
.review-icon{flex-shrink:0;font-size:1rem;margin-top:1px}
.review-q{color:var(--text2);flex:1;line-height:1.55}
.review-detail{font-size:.74rem;margin-top:3px}
.rev-wrong{color:#e88080}
.rev-correct{color:#70d0a8}

/* Actions */
.results-actions{display:flex;gap:.8rem;width:100%;flex-wrap:wrap}
.btn-ghost{flex:1;min-width:120px;background:transparent;border:1px solid rgba(255,255,255,.12);color:var(--text2);padding:12px;border-radius:6px;font-family:'DM Sans',sans-serif;font-size:.85rem;cursor:pointer;transition:all .2s;text-transform:uppercase;letter-spacing:.04em;font-weight:500}
.btn-ghost:hover{border-color:rgba(255,255,255,.25);color:var(--text)}
.btn-gold{flex:1;min-width:120px;background:var(--gold);border:none;color:var(--navy);padding:12px;border-radius:6px;font-family:'DM Sans',sans-serif;font-size:.85rem;cursor:pointer;transition:all .2s;font-weight:600;text-transform:uppercase;letter-spacing:.04em}
.btn-gold:hover{background:var(--gold2);transform:translateY(-1px)}
.share-toast{position:fixed;bottom:2rem;left:50%;transform:translateX(-50%) translateY(20px);background:var(--navy2);border:1px solid rgba(201,147,58,.3);border-radius:8px;padding:10px 20px;font-size:.82rem;color:var(--gold2);opacity:0;transition:all .3s;pointer-events:none;z-index:999}
.share-toast.show{opacity:1;transform:translateX(-50%) translateY(0)}

/* Confetti */
.confetti-piece{position:fixed;top:-10px;border-radius:2px;animation:confettiFall linear forwards;pointer-events:none;z-index:999}
@keyframes confettiFall{to{transform:translateY(110vh) rotate(720deg);opacity:0}}

/* ── KEYBOARD HINT ── */
.kb-hint{font-size:.66rem;color:var(--text3);text-align:center;margin-top:.5rem;letter-spacing:.05em}

@media(max-width:500px){
  .options-grid{grid-template-columns:1fr}
  #screen-game{padding:1.2rem 1rem}
  .q-card{padding:1.4rem 1.2rem}
  .stats-strip{gap:1.5rem}
  .diff-btn .diff-name{font-size:.72rem}
  .iq-val{font-size:3rem}
}
</style>
</head>
<body>
<div id="app">

<!-- ══ LANDING ══ -->
<section id="screen-landing" class="screen active">
  <div class="logo-ring"><span class="logo-text">IQ</span></div>
  <h1 class="landing-title">Intelligence<br>Assessment</h1>
  <p class="landing-sub">Cognitive Skills Evaluation</p>

  <div class="cat-pills">
    <span class="cat-pill">🔭 Logic</span>
    <span class="cat-pill">🔢 Math</span>
    <span class="cat-pill">🧩 Pattern</span>
    <span class="cat-pill">🔤 Verbal</span>
    <span class="cat-pill">📐 Spatial</span>
  </div>

  <div class="setup-card">
    <span class="setup-label">Your name</span>
    <input class="name-input" id="player-name" type="text" placeholder="Enter your name…" maxlength="30" autocomplete="off"/>
    <span class="setup-label">Difficulty</span>
    <div class="diff-row">
      <div class="diff-btn active" onclick="setDiff(this,30,'Easy')" data-diff="Easy">
        <span class="diff-name">Easy</span><span class="diff-time">30s / question</span>
      </div>
      <div class="diff-btn" onclick="setDiff(this,20,'Medium')" data-diff="Medium">
        <span class="diff-name">Medium</span><span class="diff-time">20s / question</span>
      </div>
      <div class="diff-btn" onclick="setDiff(this,15,'Hard')" data-diff="Hard">
        <span class="diff-name">Hard</span><span class="diff-time">15s / question</span>
      </div>
    </div>
  </div>

  <div class="stats-strip">
    <div class="stat-item"><span class="stat-num">30</span><span class="stat-lbl">Questions</span></div>
    <div class="stat-item"><span class="stat-num">2</span><span class="stat-lbl">Lifelines</span></div>
    <div class="stat-item"><span class="stat-num">5</span><span class="stat-lbl">Categories</span></div>
  </div>

  <button class="btn-start" onclick="startGame()">Begin Assessment →</button>
  <p class="landing-note">This test covers logical reasoning, mathematics, verbal ability, pattern recognition, and spatial intelligence. For educational purposes only.</p>
</section>

<!-- ══ GAME ══ -->
<section id="screen-game" class="screen">
  <div class="game-topbar">
    <div class="progress-wrap">
      <div class="progress-meta">
        <span class="q-counter" id="q-counter">Question 1 of 30</span>
        <div style="display:flex;gap:.5rem;align-items:center">
          <span class="streak-badge hidden" id="streak-badge">🔥 <span id="streak-num">0</span></span>
          <span class="score-badge" id="score-badge">0 pts</span>
        </div>
      </div>
      <div class="progress-track"><div class="progress-fill" id="prog-fill" style="width:0%"></div></div>
    </div>
    <div class="timer-wrap">
      <svg viewBox="0 0 56 56" width="56" height="56">
        <circle class="t-track" cx="28" cy="28" r="23"/>
        <circle class="t-fill" id="t-fill" cx="28" cy="28" r="23"/>
      </svg>
      <div class="timer-num" id="t-num">30</div>
    </div>
  </div>

  <div class="lifelines">
    <button class="lifeline-btn" id="ll-5050" onclick="useLifeline5050()">
      <span class="ll-icon">✂️</span> 50 / 50
    </button>
    <button class="lifeline-btn" id="ll-skip" onclick="useLifelineSkip()">
      <span class="ll-icon">⏭</span> Skip
    </button>
    <span class="lifeline-sep"></span>
    <span class="diff-indicator" id="diff-indicator">Medium · 20s</span>
  </div>

  <div class="q-card" id="q-card">
    <div class="q-num-row">
      <span class="q-num-tag" id="q-num-tag">01 — LOGIC</span>
      <span id="cat-tag"></span>
    </div>
    <p class="q-text" id="q-text"></p>
    <div id="q-extra"></div>
  </div>

  <div class="feedback-strip" id="fb-strip"></div>
  <div class="feedback-box" id="fb-box">
    <span class="fb-icon" id="fb-icon"></span>
    <span id="fb-text"></span>
  </div>
  <div class="options-grid" id="opts-grid"></div>
  <button class="next-btn" id="next-btn" onclick="nextQuestion()">Continue →</button>
  <p class="kb-hint">Keyboard: 1–4 to answer · Enter to continue</p>
</section>

<!-- ══ RESULTS ══ -->
<section id="screen-results" class="screen">
  <div class="results-hero">
    <div class="iq-dial">
      <svg viewBox="0 0 200 200" width="200" height="200">
        <circle cx="100" cy="100" r="86" fill="none" stroke="rgba(201,147,58,.09)" stroke-width="7"/>
        <circle id="iq-ring" cx="100" cy="100" r="86" fill="none" stroke="var(--gold)" stroke-width="7"
          stroke-linecap="round" stroke-dasharray="540" stroke-dashoffset="540"
          transform="rotate(-90 100 100)" style="transition:stroke-dashoffset 1.6s cubic-bezier(.4,0,.2,1)"/>
      </svg>
      <div class="iq-inner">
        <div class="iq-val" id="iq-val">—</div>
        <div class="iq-unit">IQ Score</div>
      </div>
    </div>
    <div class="iq-grade" id="iq-grade"></div>
    <div class="iq-pct" id="iq-pct"></div>
    <p class="iq-blurb" id="iq-blurb"></p>
  </div>

  <div class="bell-section">
    <div class="section-title">Score Distribution</div>
    <canvas class="bell-canvas" id="bell-canvas" height="120"></canvas>
  </div>

  <div class="breakdown-section">
    <div class="section-title">Category Breakdown</div>
    <div id="breakdown-rows"></div>
  </div>

  <div class="review-section">
    <div class="section-title" style="margin-bottom:.8rem">Question Review</div>
    <div id="review-list"></div>
  </div>

  <div class="results-actions">
    <button class="btn-ghost" onclick="goHome()">← Home</button>
    <button class="btn-ghost" onclick="shareResult()">Share 📋</button>
    <button class="btn-gold" onclick="startGame()">Retake Test →</button>
  </div>
</section>
</div>

<div class="share-toast" id="share-toast">Copied to clipboard! 📋</div>

<script>
/* ══════════════════ QUESTIONS BANK ══════════════════ */
const QB = [
  // ── LOGIC ──
  {c:'Logic',q:'If all Bloops are Razzles, and all Razzles are Lazzles, which statement must be true?',o:['All Bloops are Lazzles','All Lazzles are Bloops','All Razzles are Bloops','None of the above'],a:0,e:'Transitive property: Bloops → Razzles → Lazzles, therefore all Bloops are Lazzles.'},
  {c:'Logic',q:'A train travels 60 km in 40 minutes. How far will it travel in 2 hours at the same speed?',o:['120 km','180 km','160 km','200 km'],a:1,e:'Speed = 60 ÷ (40/60) = 90 km/h. Distance in 2 hours = 90 × 2 = 180 km.'},
  {c:'Logic',q:'Which item does NOT belong with the others?',o:['Inch','Ounce','Centimeter','Yard'],a:1,e:'An ounce measures weight; Inch, Centimeter, and Yard all measure length.'},
  {c:'Logic',q:'A clock reads exactly 3:15. What is the angle between the hour and minute hands?',o:['0°','7.5°','22.5°','45°'],a:1,e:'At 3:15: minute hand = 90°, hour hand = 90° + 7.5° (quarter hour offset) = 97.5°. Difference = 7.5°.'},
  {c:'Logic',q:'Today is Wednesday. What day of the week will it be in 100 days?',o:['Monday','Tuesday','Friday','Saturday'],a:2,e:'100 ÷ 7 = 14 remainder 2. Wednesday + 2 days = Friday.'},
  {c:'Logic',q:'Mary is older than John. John is older than Sam. Tom is older than Mary. Who is the youngest?',o:['John','Mary','Sam','Tom'],a:2,e:'Order: Tom > Mary > John > Sam. Sam is youngest.'},
  // ── MATH ──
  {c:'Math',q:'What is the next number in the sequence?',o:['40','42','44','48'],a:1,x:'seq',s:'2, 6, 12, 20, 30, ?',e:'Differences: 4, 6, 8, 10, 12. Next term = 30 + 12 = 42.'},
  {c:'Math',q:'If 3x + 7 = 22, what is the value of 2x?',o:['5','8','10','12'],a:2,e:'3x = 15 → x = 5 → 2x = 10.'},
  {c:'Math',q:'A square has a perimeter of 48 cm. What is its area?',o:['96 cm²','112 cm²','144 cm²','164 cm²'],a:2,e:'Side = 48 ÷ 4 = 12 cm. Area = 12² = 144 cm².'},
  {c:'Math',q:'What percentage of 80 is 12?',o:['10%','12%','15%','20%'],a:2,e:'(12 ÷ 80) × 100 = 15%.'},
  {c:'Math',q:'If 5 workers build a wall in 8 days, how many days will 10 workers take?',o:['2 days','4 days','6 days','8 days'],a:1,e:'Inverse proportion: 5 × 8 = 10 × d → d = 4 days.'},
  {c:'Math',q:'A car depreciates by 15% per year. What is its value after 2 years if originally worth $20,000?',o:['$14,450','$14,500','$16,000','$17,000'],a:0,e:'Year 1: 20000 × 0.85 = 17000. Year 2: 17000 × 0.85 = $14,450.'},
  // ── PATTERN ──
  {c:'Pattern',q:'Find the missing number in the matrix:',o:['22','24','26','28'],a:1,x:'matrix',m:[[3,6,9],[12,15,18],[21,'?',27]],e:'Each cell increases by 3. Row 3: 21, 24, 27. The missing value is 24.'},
  {c:'Pattern',q:'What comes next in the letter series?',o:['KL','MN','YZ','LK'],a:0,x:'seq',s:'AB, CD, EF, GH, IJ, ?',e:'Consecutive letter pairs in alphabetical order: IJ → KL.'},
  {c:'Pattern',q:'If A = 1, B = 2, C = 3 … what is the numerical value of MATH?',o:['40','42','44','46'],a:1,e:'M=13, A=1, T=20, H=8. Sum = 13+1+20+8 = 42.'},
  {c:'Pattern',q:'What is the next number in this famous sequence?',o:['18','20','21','25'],a:2,x:'seq',s:'1, 1, 2, 3, 5, 8, 13, ?',e:'Fibonacci sequence: each number = sum of previous two. 8 + 13 = 21.'},
  {c:'Pattern',q:'Which number is the odd one out?',o:['4','9','35','49'],a:2,x:'seq',s:'4,  9,  16,  25,  35,  49',e:'All others are perfect squares (2², 3², 4², 5², 7²). 35 is not a perfect square.'},
  {c:'Pattern',q:'What is the next number?',o:['96','127','128','130'],a:1,x:'seq',s:'3,  7,  15,  31,  63,  ?',e:'Each term = previous × 2 + 1. So 63 × 2 + 1 = 127.'},
  // ── VERBAL ──
  {c:'Verbal',q:'"Ephemeral" most nearly means:',o:['Long-lasting','Transitory','Profound','Vast'],a:1,e:'Ephemeral means lasting a very short time — fleeting or transitory.'},
  {c:'Verbal',q:'Complete the analogy: Book is to Library as Painting is to ___.',o:['Brush','Artist','Gallery','Canvas'],a:2,e:'A book is housed and displayed in a library; a painting is housed and displayed in a gallery.'},
  {c:'Verbal',q:'Which pair are ANTONYMS?',o:['Happy / Joyful','Brave / Courageous','Vivid / Dull','Swift / Fast'],a:2,e:'Vivid means bright and intense; Dull means lacking brightness. They are antonyms.'},
  {c:'Verbal',q:'Which word does NOT belong with the others?',o:['LISTEN','DOCTOR','SILENT','ENLIST'],a:1,e:'LISTEN, SILENT, and ENLIST are all anagrams of each other. DOCTOR has entirely different letters.'},
  {c:'Verbal',q:'"Loquacious" most nearly means:',o:['Talkative','Quiet','Clever','Honest'],a:0,e:'Loquacious describes someone who talks a great deal — talkative or garrulous.'},
  {c:'Verbal',q:'What is the correct plural of "phenomenon"?',o:['Phenomena','Phenomenons','Phenomenas','Phenomenae'],a:0,e:'The correct Greek-derived plural of phenomenon is "phenomena".'},
  // ── SPATIAL ──
  {c:'Spatial',q:'A cube has 6 faces. How many different nets (flat unfoldings) of a cube are possible?',o:['8','11','14','16'],a:1,e:'There are exactly 11 distinct nets that can fold into a cube — a proven geometric fact.'},
  {c:'Spatial',q:'If you rotate the letter "P" by 180°, which letter does it most resemble?',o:['d','q','b','u'],a:1,e:'Rotating "P" 180° produces a shape that closely resembles the letter "q".'},
  {c:'Spatial',q:'A rectangle is 12 cm long and 5 cm wide. What is the length of its diagonal?',o:['11 cm','13 cm','15 cm','17 cm'],a:1,e:'Pythagorean theorem: √(12² + 5²) = √(144 + 25) = √169 = 13 cm.'},
  {c:'Spatial',q:'Which 3D shape has exactly 5 faces, 8 edges, and 5 vertices?',o:['Triangular prism','Cube','Square pyramid','Tetrahedron'],a:2,e:'A square pyramid: 1 square base + 4 triangular faces = 5 faces, 8 edges, 5 vertices.'},
  {c:'Spatial',q:'How many squares of ALL sizes can be found in a standard 4 × 4 grid of unit squares?',o:['16','20','30','36'],a:2,e:'1×1: 16, 2×2: 9, 3×3: 4, 4×4: 1. Total = 16 + 9 + 4 + 1 = 30 squares.'},
  {c:'Spatial',q:'How many diagonals does a regular hexagon have?',o:['6','9','12','15'],a:1,e:'Formula: n(n−3)/2 = 6 × 3 / 2 = 9 diagonals.'},
];

/* ══════════════════ STATE ══════════════════ */
let qs=[], qi=0, score=0, streak=0, tLeft=0, tMax=30, diff='Easy', tInterval=null;
let answers=[], catS={}, catT={};
let ll5050used=false, llSkipused=false;
let playerName='Student';

const CAT_TAG={Logic:'tag-logic',Math:'tag-math',Verbal:'tag-verbal',Pattern:'tag-pattern',Spatial:'tag-spatial'};
const CAT_ICON={Logic:'🔭',Math:'🔢',Verbal:'🧩',Pattern:'📐',Spatial:'📐'};
const CAT_ICON2={Logic:'🔭',Math:'🔢',Verbal:'🔤',Pattern:'🧩',Spatial:'📐'};
const CAT_COL={Logic:'#c0a0ff',Math:'#90b8ff',Verbal:'#70d0a8',Pattern:'#ffa870',Spatial:'#80d8f0'};

/* ══════════════════ AUDIO ══════════════════ */
let ctx=null;
function initAudio(){if(!ctx)try{ctx=new(window.AudioContext||window.webkitAudioContext)()}catch(e){}}
function beep(freq,dur,type='sine',vol=.18){
  if(!ctx)return;
  const o=ctx.createOscillator(),g=ctx.createGain();
  o.connect(g);g.connect(ctx.destination);
  o.type=type;o.frequency.value=freq;
  g.gain.setValueAtTime(vol,ctx.currentTime);
  g.gain.exponentialRampToValueAtTime(.001,ctx.currentTime+dur);
  o.start();o.stop(ctx.currentTime+dur);
}
function sfxCorrect(){initAudio();beep(523,.08);setTimeout(()=>beep(659,.12),80);setTimeout(()=>beep(784,.2),170)}
function sfxWrong(){initAudio();beep(220,.15,'sawtooth',.12);setTimeout(()=>beep(180,.2,'sawtooth',.1),130)}
function sfxTick(){initAudio();beep(880,.04,'square',.05)}
function sfxComplete(){initAudio();[523,587,659,698,784].forEach((f,i)=>setTimeout(()=>beep(f,.25),i*100))}

/* ══════════════════ SETUP ══════════════════ */
function setDiff(el,secs,name){
  document.querySelectorAll('.diff-btn').forEach(b=>b.classList.remove('active'));
  el.classList.add('active');
  tMax=secs; diff=name;
}
function shuffle(a){let b=[...a];for(let i=b.length-1;i>0;i--){let j=Math.floor(Math.random()*(i+1));[b[i],b[j]]=[b[j],b[i]];}return b;}

function startGame(){
  initAudio();
  playerName = document.getElementById('player-name').value.trim() || 'Student';
  qs=shuffle(QB); qi=0; score=0; streak=0;
  ll5050used=false; llSkipused=false;
  answers=[]; catS={}; catT={};
  qs.forEach(q=>{catT[q.c]=(catT[q.c]||0)+1; catS[q.c]=catS[q.c]||0;});
  document.getElementById('ll-5050').disabled=false;
  document.getElementById('ll-skip').disabled=false;
  document.getElementById('diff-indicator').textContent=`${diff} · ${tMax}s`;
  showScreen('screen-game');
  loadQ();
}

function showScreen(id){document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));document.getElementById(id).classList.add('active')}
function goHome(){clearInterval(tInterval);showScreen('screen-landing')}

/* ══════════════════ QUESTION ══════════════════ */
function loadQ(){
  const q=qs[qi], total=qs.length;
  document.getElementById('q-counter').textContent=`Question ${qi+1} of ${total}`;
  document.getElementById('score-badge').textContent=`${score} pts`;
  document.getElementById('prog-fill').style.width=`${(qi/total)*100}%`;
  document.getElementById('q-num-tag').textContent=`${String(qi+1).padStart(2,'0')} — ${q.c.toUpperCase()}`;
  document.getElementById('cat-tag').innerHTML=`<span class="tag ${CAT_TAG[q.c]}">${CAT_ICON2[q.c]} ${q.c}</span>`;
  document.getElementById('q-text').textContent=q.q;

  const ex=document.getElementById('q-extra');
  ex.innerHTML='';
  if(q.x==='seq'){ex.innerHTML=`<div class="seq-display">${q.s}</div>`}
  else if(q.x==='matrix'){
    const rows=q.m.length,cols=q.m[0].length;
    let h=`<div class="matrix-grid" style="grid-template-columns:repeat(${cols},54px)">`;
    q.m.forEach(row=>row.forEach(v=>{h+=`<div class="m-cell${v==='?'?' miss':''}">${v}</div>`}));
    ex.innerHTML=h+'</div>';
  }

  const grid=document.getElementById('opts-grid');
  grid.innerHTML='';
  const lbls=['A','B','C','D'];
  q.o.forEach((opt,i)=>{
    const b=document.createElement('button');
    b.className='opt-btn'; b.dataset.idx=i;
    b.innerHTML=`<span class="opt-lbl">${lbls[i]}</span>${opt}`;
    b.onclick=()=>pickAnswer(i);
    grid.appendChild(b);
  });

  document.getElementById('fb-strip').className='feedback-strip';
  document.getElementById('fb-box').className='feedback-box';
  document.getElementById('next-btn').classList.remove('show');
  updateStreak();
  startTimer();
}

/* ══════════════════ TIMER ══════════════════ */
function startTimer(){
  clearInterval(tInterval); tLeft=tMax; updateTimerUI(tLeft);
  tInterval=setInterval(()=>{
    tLeft--;
    updateTimerUI(tLeft);
    if(tLeft<=5&&tLeft>0)sfxTick();
    if(tLeft<=0){clearInterval(tInterval);timeout();}
  },1000);
}
function updateTimerUI(t){
  const circ=document.getElementById('t-fill'),txt=document.getElementById('t-num');
  const pct=t/tMax;
  circ.style.strokeDashoffset=144*(1-pct);
  circ.style.stroke=t<=5?'#e24b4a':t<=Math.floor(tMax*.35)?'#ef9f27':'var(--gold)';
  txt.textContent=t;
  txt.style.color=t<=5?'#e24b4a':'var(--text)';
}
function timeout(){
  const q=qs[qi];
  lockOptions(); highlightCorrect(q.a);
  sfxWrong(); streak=0; updateStreak();
  showFeedback(false,'⏱ Time\'s up! '+q.e);
  answers.push({q,chosen:-1,ok:false});
  document.getElementById('next-btn').classList.add('show');
}

/* ══════════════════ ANSWER ══════════════════ */
function pickAnswer(idx){
  clearInterval(tInterval);
  const q=qs[qi];
  lockOptions();
  const btns=document.querySelectorAll('.opt-btn');
  const ok=idx===q.a;
  btns[idx].classList.add(ok?'correct':'wrong');
  if(!ok) highlightCorrect(q.a);
  if(ok){score+=10;streak++;catS[q.c]++;sfxCorrect()}else{streak=0;sfxWrong()}
  updateStreak();
  showFeedback(ok,ok?`✓ Correct! ${q.e}`:`✗ ${q.e}`);
  answers.push({q,chosen:idx,ok});
  document.getElementById('score-badge').textContent=`${score} pts`;
  document.getElementById('next-btn').classList.add('show');
}
function lockOptions(){document.querySelectorAll('.opt-btn').forEach(b=>b.classList.add('disabled'))}
function highlightCorrect(a){document.querySelectorAll('.opt-btn')[a]?.classList.add('correct')}

function showFeedback(ok,msg){
  const strip=document.getElementById('fb-strip'),box=document.getElementById('fb-box');
  strip.className=`feedback-strip show ${ok?'ok':'bad'}`;
  box.className=`feedback-box show ${ok?'ok':'bad'}`;
  document.getElementById('fb-icon').textContent=ok?'✓':'✗';
  document.getElementById('fb-text').textContent=msg.replace(/^[✓✗] /,'');
}
function updateStreak(){
  const badge=document.getElementById('streak-badge');
  document.getElementById('streak-num').textContent=streak;
  if(streak>=2){badge.classList.remove('hidden');badge.classList.toggle('active',streak>=3)}
  else badge.classList.add('hidden');
}

/* ══════════════════ LIFELINES ══════════════════ */
function useLifeline5050(){
  if(ll5050used)return;
  ll5050used=true; document.getElementById('ll-5050').disabled=true;
  const q=qs[qi];
  const btns=document.querySelectorAll('.opt-btn');
  const wrongs=[];
  btns.forEach((b,i)=>{if(i!==q.a)wrongs.push(i)});
  const toFade=shuffle(wrongs).slice(0,2);
  toFade.forEach(i=>{btns[i].classList.add('faded','disabled')});
}
function useLifelineSkip(){
  if(llSkipused)return;
  llSkipused=true; document.getElementById('ll-skip').disabled=true;
  clearInterval(tInterval);
  answers.push({q:qs[qi],chosen:-2,ok:false,skipped:true});
  streak=0; updateStreak();
  nextQuestion();
}

/* ══════════════════ NEXT ══════════════════ */
function nextQuestion(){
  qi++;
  if(qi>=qs.length){clearInterval(tInterval);showResults();return}
  const card=document.getElementById('q-card');
  card.style.animation='none';card.offsetHeight;card.style.animation='';
  const og=document.getElementById('opts-grid');
  og.style.animation='none';og.offsetHeight;og.style.animation='';
  loadQ();
}

/* ══════════════════ KEYBOARD ══════════════════ */
document.addEventListener('keydown',e=>{
  if(document.querySelector('#screen-game.active')){
    if(['1','2','3','4'].includes(e.key)){
      const idx=parseInt(e.key)-1;
      const btn=document.querySelectorAll('.opt-btn:not(.disabled):not(.faded)')[idx];
      if(btn)btn.click();
    }
    if(e.key==='Enter'){
      const nb=document.getElementById('next-btn');
      if(nb.classList.contains('show'))nb.click();
    }
  }
});

/* ══════════════════ RESULTS ══════════════════ */
function showResults(){
  showScreen('screen-results');
  sfxComplete();
  const total=qs.length, pct=score/(total*10);
  const iq=Math.round(60+pct*90);
  const pctile=Math.round(normCDF((iq-100)/15)*100);

  // Animate IQ counter
  let displayed=60;
  const step=Math.ceil((iq-60)/60);
  const anim=setInterval(()=>{
    displayed=Math.min(displayed+step,iq);
    document.getElementById('iq-val').textContent=displayed;
    if(displayed>=iq)clearInterval(anim);
  },25);

  // Ring
  setTimeout(()=>{document.getElementById('iq-ring').style.strokeDashoffset=540*(1-pct)},100);

  const grades=[
    {min:145,name:'Profoundly Gifted',pctText:'Top 0.1%',blurb:'An extraordinary result — you demonstrate exceptional cognitive abilities across all domains.'},
    {min:130,name:'Highly Gifted',pctText:'Top 2%',blurb:`Outstanding, ${playerName}! Your reasoning and problem-solving place you among the highest performers.`},
    {min:120,name:'Superior Intelligence',pctText:'Top 10%',blurb:`Well done, ${playerName}! You show strong analytical thinking and above-average cognitive performance.`},
    {min:110,name:'Above Average',pctText:'Top 25%',blurb:`Good work, ${playerName}. You performed above average with solid reasoning skills.`},
    {min:90,name:'Average',pctText:'50th Percentile',blurb:`Nice effort, ${playerName}. Your score is in the typical range — consistent practice will push it higher.`},
    {min:0,name:'Below Average',pctText:'Lower range',blurb:`Keep at it, ${playerName}! Regular practice in logic, math, and reading significantly improves cognitive scores.`},
  ];
  const g=grades.find(g=>iq>=g.min)||grades[grades.length-1];
  document.getElementById('iq-grade').textContent=g.name;
  document.getElementById('iq-pct').textContent=g.pctText+` · ${score}/${total*10} points`;
  document.getElementById('iq-blurb').textContent=g.blurb;

  if(pct>=.85)launchConfetti();

  // Bell curve
  setTimeout(()=>drawBell(iq),300);

  // Breakdown
  const br=document.getElementById('breakdown-rows');
  br.innerHTML='';
  Object.keys(catT).forEach(c=>{
    const s=catS[c]||0,t=catT[c],p=Math.round((s/t)*100);
    br.innerHTML+=`<div class="breakdown-row">
      <span class="br-label">${c}</span>
      <div class="br-track"><div class="br-fill" id="brf-${c}" style="background:${CAT_COL[c]}"></div></div>
      <span class="br-score">${s}/${t}</span>
    </div>`;
    setTimeout(()=>{const el=document.getElementById(`brf-${c}`);if(el)el.style.width=p+'%'},300);
  });

  // Review
  const rl=document.getElementById('review-list');
  rl.innerHTML='';
  answers.forEach(a=>{
    const icon=a.ok?'✅':a.skipped?'⏭':'❌';
    const chosen=a.chosen===-1?'(timed out)':a.chosen===-2?'(skipped)':a.q.o[a.chosen];
    rl.innerHTML+=`<div class="review-item">
      <span class="review-icon">${icon}</span>
      <div>
        <div class="review-q">${a.q.q.substring(0,70)}${a.q.q.length>70?'…':''}</div>
        ${!a.ok?`<div class="review-detail rev-wrong">Your answer: ${chosen}</div><div class="review-detail rev-correct">✓ ${a.q.o[a.q.a]}</div>`:''}
      </div>
    </div>`;
  });
}

/* ══════════════════ BELL CURVE ══════════════════ */
function normCDF(z){
  const a1=.254829592,a2=-.284496736,a3=1.421413741,a4=-1.453152027,a5=1.061405429,p=.3275911;
  const sign=z<0?-1:1; z=Math.abs(z)/Math.SQRT2;
  const t=1/(1+p*z);
  return .5*(1+sign*(1-((((a5*t+a4)*t+a3)*t+a2)*t+a1)*t*Math.exp(-z*z)));
}
function normPDF(x){return Math.exp(-.5*x*x)/Math.sqrt(2*Math.PI)}

function drawBell(userIQ){
  const canvas=document.getElementById('bell-canvas');
  if(!canvas)return;
  const W=canvas.offsetWidth||600,H=120;
  canvas.width=W;canvas.height=H;
  const ctx2=canvas.getContext('2d');
  const mu=100,sigma=15;
  const xMin=55,xMax=145;

  function toX(iq){return (iq-xMin)/(xMax-xMin)*W}
  function toY(pdf){return H-10-(pdf/normPDF(0))*(H-30)}

  // Shaded fill under curve
  ctx2.beginPath();
  ctx2.moveTo(toX(xMin),H-10);
  for(let iq=xMin;iq<=xMax;iq+=.5){
    const pdf=normPDF((iq-mu)/sigma)/sigma;
    ctx2.lineTo(toX(iq),toY(pdf));
  }
  ctx2.lineTo(toX(xMax),H-10);
  ctx2.closePath();
  ctx2.fillStyle='rgba(201,147,58,0.07)';
  ctx2.fill();

  // Curve line
  ctx2.beginPath();
  for(let iq=xMin;iq<=xMax;iq+=.5){
    const pdf=normPDF((iq-mu)/sigma)/sigma;
    iq===xMin?ctx2.moveTo(toX(iq),toY(pdf)):ctx2.lineTo(toX(iq),toY(pdf));
  }
  ctx2.strokeStyle='rgba(201,147,58,0.35)';ctx2.lineWidth=1.5;ctx2.stroke();

  // Highlight user area
  const iqClamped=Math.max(xMin,Math.min(xMax,userIQ));
  ctx2.beginPath();
  ctx2.moveTo(toX(xMin),H-10);
  for(let iq=xMin;iq<=iqClamped;iq+=.5){
    const pdf=normPDF((iq-mu)/sigma)/sigma;
    ctx2.lineTo(toX(iq),toY(pdf));
  }
  ctx2.lineTo(toX(iqClamped),H-10);
  ctx2.closePath();
  ctx2.fillStyle='rgba(201,147,58,0.22)';ctx2.fill();

  // User marker line
  const ux=toX(iqClamped);
  const uyTop=toY(normPDF((iqClamped-mu)/sigma)/sigma);
  ctx2.beginPath();ctx2.moveTo(ux,uyTop);ctx2.lineTo(ux,H-10);
  ctx2.strokeStyle='var(--gold)';ctx2.lineWidth=2;ctx2.stroke();

  // IQ label
  ctx2.fillStyle='#c9933a';ctx2.font='bold 12px DM Mono,monospace';
  ctx2.textAlign='center';ctx2.fillText(`IQ ${userIQ}`,ux,uyTop-8);

  // X-axis labels
  ctx2.fillStyle='rgba(168,152,128,0.6)';ctx2.font='10px DM Mono,monospace';
  [70,85,100,115,130].forEach(v=>{
    ctx2.textAlign='center';ctx2.fillText(v,toX(v),H-1);
  });
}

/* ══════════════════ CONFETTI ══════════════════ */
function launchConfetti(){
  const colors=['#c9933a','#e8b060','#f5d08c','#70d0a8','#90b8ff','#ffa870'];
  for(let i=0;i<80;i++){
    const el=document.createElement('div');
    el.className='confetti-piece';
    el.style.cssText=`left:${Math.random()*100}vw;width:${6+Math.random()*8}px;height:${6+Math.random()*8}px;background:${colors[Math.floor(Math.random()*colors.length)]};animation-duration:${1.5+Math.random()*2}s;animation-delay:${Math.random()*.8}s;opacity:${.7+Math.random()*.3}`;
    document.body.appendChild(el);
    setTimeout(()=>el.remove(),(3+Math.random()*2)*1000);
  }
}

/* ══════════════════ SHARE ══════════════════ */
function shareResult(){
  const iq=document.getElementById('iq-val').textContent;
  const grade=document.getElementById('iq-grade').textContent;
  const text=`🧠 IQ Assessment Result\n${playerName} scored IQ ${iq} — ${grade}\n${score} points on the IQ Master test!`;
  navigator.clipboard.writeText(text).then(()=>{
    const t=document.getElementById('share-toast');
    t.classList.add('show');
    setTimeout(()=>t.classList.remove('show'),2500);
  });
}
</script>
</body>
</html>
