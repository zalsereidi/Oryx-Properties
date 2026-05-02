[oryx-mvp.html](https://github.com/user-attachments/files/27306250/oryx-mvp.html)
# Oryx-MVP
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Find Your Perfect Property in UAE | Oryx Properties</title>
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@300;400;500;600&family=Playfair+Display:ital,wght@0,700;1,400&display=swap" rel="stylesheet">
<style>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
:root {
  --ink: #0D0F14;
  --ink-mid: #1C2030;
  --accent: #F5A623;
  --accent-pale: #FEF3DC;
  --white: #FFFFFF;
  --muted: #6B7280;
  --border: rgba(255,255,255,0.08);
}
html { scroll-behavior: smooth; }
body { font-family: 'Sora', sans-serif; background: var(--ink); color: var(--white); overflow-x: hidden; line-height: 1.6; }

/* HERO */
.hero {
  min-height: 100vh; display: flex; flex-direction: column;
  justify-content: center; align-items: center; text-align: center;
  padding: 5rem 1.5rem 4rem; position: relative; overflow: hidden;
}
.hero-glow {
  position: absolute; top: -200px; left: 50%; transform: translateX(-50%);
  width: 800px; height: 600px;
  background: radial-gradient(ellipse, rgba(245,166,35,0.12) 0%, transparent 70%);
  pointer-events: none;
}
.hero-grid {
  position: absolute; inset: 0; pointer-events: none;
  background-image: linear-gradient(rgba(245,166,35,0.04) 1px, transparent 1px),
    linear-gradient(90deg, rgba(245,166,35,0.04) 1px, transparent 1px);
  background-size: 60px 60px;
}
.badge {
  display: inline-flex; align-items: center; gap: 6px;
  background: rgba(245,166,35,0.12); border: 1px solid rgba(245,166,35,0.3);
  color: var(--accent); font-size: 12px; font-weight: 500;
  letter-spacing: 0.06em; padding: 6px 16px; border-radius: 100px;
  margin-bottom: 2rem; text-transform: uppercase;
}
.badge-dot { width: 6px; height: 6px; border-radius: 50%; background: var(--accent); animation: pulse 2s infinite; }
@keyframes pulse { 0%,100%{opacity:1} 50%{opacity:.4} }
.hero h1 {
  font-family: 'Playfair Display', serif;
  font-size: clamp(36px, 6vw, 72px); font-weight: 700;
  line-height: 1.08; letter-spacing: -0.02em;
  max-width: 820px; margin-bottom: 1.25rem;
}
.hero h1 span { color: var(--accent); font-style: italic; }
.hero-sub { font-size: clamp(15px, 2vw, 18px); font-weight: 300; color: rgba(255,255,255,0.55); max-width: 520px; margin-bottom: 2.5rem; line-height: 1.7; }
.cta-main {
  display: inline-flex; align-items: center; gap: 10px;
  background: var(--accent); color: var(--ink); font-size: 15px; font-weight: 600;
  padding: 16px 36px; border-radius: 100px; border: none; cursor: pointer;
  text-decoration: none; transition: all 0.2s; letter-spacing: 0.02em;
}
.cta-main:hover { background: #FFB83F; transform: translateY(-2px); box-shadow: 0 12px 32px rgba(245,166,35,0.3); }

/* TRUST */
.trust {
  background: var(--ink-mid); border-top: 1px solid var(--border); border-bottom: 1px solid var(--border);
  padding: 2.5rem 1.5rem; display: flex; justify-content: center;
  gap: clamp(2rem,5vw,5rem); flex-wrap: wrap;
}
.trust-item { display: flex; align-items: center; gap: 12px; }
.trust-icon { width: 36px; height: 36px; background: rgba(245,166,35,0.1); border-radius: 8px; display: flex; align-items: center; justify-content: center; font-size: 16px; }
.trust-text strong { display: block; font-size: 16px; font-weight: 600; }
.trust-text span { font-size: 12px; color: rgba(255,255,255,0.4); }

/* QUIZ */
.quiz-section { padding: 6rem 1.5rem; max-width: 700px; margin: 0 auto; }
.quiz-section h2 { font-family: 'Playfair Display', serif; font-size: clamp(28px,4vw,42px); text-align: center; margin-bottom: 0.5rem; }
.quiz-sub { text-align: center; color: rgba(255,255,255,0.45); font-size: 14px; margin-bottom: 3rem; }
.progress-wrap { margin-bottom: 2.5rem; }
.progress-label { display: flex; justify-content: space-between; font-size: 12px; color: rgba(255,255,255,0.35); margin-bottom: 8px; }
.progress-track { height: 3px; background: rgba(255,255,255,0.08); border-radius: 100px; overflow: hidden; }
.progress-fill { height: 100%; background: var(--accent); border-radius: 100px; transition: width 0.4s cubic-bezier(.4,0,.2,1); }
.quiz-card { background: var(--ink-mid); border: 1px solid var(--border); border-radius: 16px; padding: 2.5rem; display: none; }
.quiz-card.active { display: block; }
.quiz-q { font-size: clamp(18px,3vw,22px); font-weight: 500; margin-bottom: 1.75rem; line-height: 1.4; }
.quiz-options { display: flex; flex-direction: column; gap: 12px; }
.quiz-opt {
  display: flex; align-items: center; gap: 14px; padding: 14px 18px;
  background: rgba(255,255,255,0.03); border: 1px solid rgba(255,255,255,0.1);
  border-radius: 10px; cursor: pointer; transition: all 0.18s;
  font-size: 15px; color: rgba(255,255,255,0.8); text-align: left;
  width: 100%; font-family: 'Sora', sans-serif;
}
.quiz-opt:hover { background: rgba(245,166,35,0.08); border-color: rgba(245,166,35,0.4); color: var(--white); }
.quiz-opt.selected { background: rgba(245,166,35,0.12); border-color: var(--accent); color: var(--white); }
.opt-emoji { font-size: 20px; width: 28px; text-align: center; }

/* LEAD FORM */
.lead-card { background: var(--ink-mid); border: 1px solid var(--border); border-radius: 16px; padding: 2.5rem; display: none; }
.lead-card.active { display: block; }
.lead-headline { font-family: 'Playfair Display', serif; font-size: 26px; margin-bottom: 0.5rem; }
.lead-sub { font-size: 13px; color: rgba(255,255,255,0.4); margin-bottom: 2rem; }
.form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin-bottom: 14px; }
.form-grid .full { grid-column: span 2; }
.field label { display: block; font-size: 11px; letter-spacing: 0.12em; text-transform: uppercase; color: rgba(255,255,255,0.35); margin-bottom: 6px; }
.field input {
  width: 100%; background: rgba(255,255,255,0.05); border: 1px solid rgba(255,255,255,0.12);
  border-radius: 8px; padding: 12px 14px; font-size: 14px; font-family: 'Sora', sans-serif;
  color: var(--white); outline: none; transition: border-color 0.2s;
}
.field input:focus { border-color: var(--accent); }
.field input::placeholder { color: rgba(255,255,255,0.2); }
.submit-btn {
  width: 100%; padding: 16px; background: var(--accent); color: var(--ink);
  font-size: 15px; font-weight: 600; font-family: 'Sora', sans-serif;
  border: none; border-radius: 10px; cursor: pointer; margin-top: 6px; transition: all 0.2s;
}
.submit-btn:hover { background: #FFB83F; }
.matches-preview {
  margin-top: 1.5rem; padding: 14px; background: rgba(245,166,35,0.06);
  border: 1px solid rgba(245,166,35,0.15); border-radius: 8px;
  font-size: 13px; color: rgba(255,255,255,0.5); text-align: center;
}
.matches-preview strong { color: var(--accent); }

/* SUCCESS */
.success-card { background: var(--ink-mid); border: 1px solid rgba(245,166,35,0.3); border-radius: 16px; padding: 3rem 2.5rem; text-align: center; display: none; }
.success-card.active { display: block; }
.success-ring { width: 64px; height: 64px; border-radius: 50%; border: 2px solid var(--accent); display: flex; align-items: center; justify-content: center; margin: 0 auto 1.5rem; font-size: 24px; }
.success-card h3 { font-family: 'Playfair Display', serif; font-size: 28px; margin-bottom: 0.75rem; }
.success-card p { font-size: 14px; color: rgba(255,255,255,0.5); line-height: 1.7; max-width: 380px; margin: 0 auto; }

/* BOTTOM CTA */
.bottom-cta { background: var(--ink-mid); border-top: 1px solid var(--border); padding: 5rem 1.5rem; text-align: center; }
.bottom-cta h2 { font-family: 'Playfair Display', serif; font-size: clamp(26px,4vw,42px); margin-bottom: 1rem; }
.bottom-cta p { color: rgba(255,255,255,0.45); font-size: 15px; margin-bottom: 2rem; }
footer { padding: 2rem 1.5rem; text-align: center; border-top: 1px solid var(--border); font-size: 12px; color: rgba(255,255,255,0.2); }
footer span { color: var(--accent); opacity: 0.7; }

@media (max-width: 540px) {
  .form-grid { grid-template-columns: 1fr; }
  .form-grid .full { grid-column: span 1; }
  .quiz-card, .lead-card { padding: 1.75rem 1.25rem; }
  .trust { flex-direction: column; align-items: center; gap: 1.25rem; }
}
</style>
</head>
<body>

<!-- HERO -->
<section class="hero" id="top">
  <div class="hero-glow"></div>
  <div class="hero-grid"></div>
  <div class="badge"><span class="badge-dot"></span> UAE Property Matching — Free</div>
  <h1>Find Your Perfect Property<br>in the UAE in <span>60 Seconds</span></h1>
  <p class="hero-sub">Answer a few quick questions and get matched with properties + a trusted broker instantly.</p>
  <a class="cta-main" href="#quiz">👉 Start Free Property Match →</a>
</section>

<!-- TRUST -->
<div class="trust">
  <div class="trust-item">
    <div class="trust-icon">👥</div>
    <div class="trust-text"><strong>100+ buyers</strong><span>matched monthly</span></div>
  </div>
  <div class="trust-item">
    <div class="trust-icon">🏆</div>
    <div class="trust-text"><strong>Top UAE brokers</strong><span>RERA certified</span></div>
  </div>
  <div class="trust-item">
    <div class="trust-icon">⚡</div>
    <div class="trust-text"><strong>Fast response</strong><span>within minutes</span></div>
  </div>
</div>

<!-- QUIZ -->
<section class="quiz-section" id="quiz">
  <h2>Find Your Match</h2>
  <p class="quiz-sub">5 quick questions · Takes under 60 seconds</p>

  <div class="progress-wrap" id="progress-wrap" style="display:none">
    <div class="progress-label">
      <span id="step-label">Question 1 of 5</span>
      <span id="step-pct">20%</span>
    </div>
    <div class="progress-track"><div class="progress-fill" id="progress-fill" style="width:20%"></div></div>
  </div>

  <!-- Step 0 -->
  <div class="quiz-card active" id="step-0">
    <div class="quiz-q">Ready to find your perfect UAE property? 🇦🇪</div>
    <p style="color:rgba(255,255,255,0.45);font-size:14px;margin-bottom:1.5rem">We'll ask 5 quick questions about your goals, budget and timeline — then connect you with the right broker instantly.</p>
    <button class="cta-main" onclick="goStep(1)" style="width:100%;justify-content:center;border-radius:10px">Let's go →</button>
  </div>

  <!-- Step 1 -->
  <div class="quiz-card" id="step-1">
    <div class="quiz-q">1 / 5 — What are you looking for?</div>
    <div class="quiz-options">
      <button class="quiz-opt" onclick="select(this,'intent','Buy')"><span class="opt-emoji">🏠</span> Buy a home</button>
      <button class="quiz-opt" onclick="select(this,'intent','Invest')"><span class="opt-emoji">📈</span> Invest in property</button>
      <button class="quiz-opt" onclick="select(this,'intent','Rent')"><span class="opt-emoji">🔑</span> Rent</button>
    </div>
  </div>

  <!-- Step 2 -->
  <div class="quiz-card" id="step-2">
    <div class="quiz-q">2 / 5 — What's your budget?</div>
    <div class="quiz-options">
      <button class="quiz-opt" onclick="select(this,'budget','Under 500K AED')"><span class="opt-emoji">💛</span> Under 500K AED</button>
      <button class="quiz-opt" onclick="select(this,'budget','500K – 1M AED')"><span class="opt-emoji">🟡</span> 500K – 1M AED</button>
      <button class="quiz-opt" onclick="select(this,'budget','1M – 3M AED')"><span class="opt-emoji">🟠</span> 1M – 3M AED</button>
      <button class="quiz-opt" onclick="select(this,'budget','3M+ AED')"><span class="opt-emoji">💎</span> 3M+ AED</button>
    </div>
  </div>

  <!-- Step 3 -->
  <div class="quiz-card" id="step-3">
    <div class="quiz-q">3 / 5 — Preferred location?</div>
    <div class="quiz-options">
      <button class="quiz-opt" onclick="select(this,'location','Dubai')"><span class="opt-emoji">🌆</span> Dubai</button>
      <button class="quiz-opt" onclick="select(this,'location','Abu Dhabi')"><span class="opt-emoji">🕌</span> Abu Dhabi</button>
      <button class="quiz-opt" onclick="select(this,'location','Sharjah')"><span class="opt-emoji">🏙️</span> Sharjah</button>
      <button class="quiz-opt" onclick="select(this,'location','Flexible')"><span class="opt-emoji">🗺️</span> Open / Flexible</button>
    </div>
  </div>

  <!-- Step 4 -->
  <div class="quiz-card" id="step-4">
    <div class="quiz-q">4 / 5 — What's your timeline?</div>
    <div class="quiz-options">
      <button class="quiz-opt" onclick="select(this,'timeline','ASAP')"><span class="opt-emoji">🚀</span> ASAP — I'm ready now</button>
      <button class="quiz-opt" onclick="select(this,'timeline','1–3 months')"><span class="opt-emoji">📅</span> 1–3 months</button>
      <button class="quiz-opt" onclick="select(this,'timeline','Just exploring')"><span class="opt-emoji">👀</span> Just exploring</button>
    </div>
  </div>

  <!-- Step 5 -->
  <div class="quiz-card" id="step-5">
    <div class="quiz-q">5 / 5 — Are you ready to be contacted by a broker?</div>
    <div class="quiz-options">
      <button class="quiz-opt" onclick="select(this,'contact','Yes')"><span class="opt-emoji">✅</span> Yes — show me my matches</button>
      <button class="quiz-opt" onclick="select(this,'contact','No')"><span class="opt-emoji">🕐</span> Not yet, just browsing</button>
    </div>
  </div>

  <!-- Lead capture -->
  <div class="lead-card" id="step-lead">
    <div class="lead-headline">🎯 Your matches are ready!</div>
    <div class="lead-sub">Enter your details to see your matched properties and connect with a broker.</div>
    <div class="form-grid">
      <div class="field">
        <label>Full Name</label>
        <input type="text" id="lead-name" placeholder="Ahmed Al Mansouri" />
      </div>
      <div class="field">
        <label>WhatsApp / Phone</label>
        <input type="tel" id="lead-phone" placeholder="+971 50 000 0000" />
      </div>
      <div class="field full">
        <label>Email Address</label>
        <input type="email" id="lead-email" placeholder="ahmed@email.com" />
      </div>
    </div>
    <button class="submit-btn" onclick="submitLead()">View My Matches →</button>
    <div class="matches-preview">
      Based on your answers, we found <strong id="match-count">12</strong> properties and <strong>3 brokers</strong> ready to help 🏠
    </div>
  </div>

  <!-- Success -->
  <div class="success-card" id="step-success">
    <div class="success-ring">✓</div>
    <h3>You're all set!</h3>
    <p>A trusted UAE broker will reach out via WhatsApp within minutes with properties matched to your profile. Keep an eye on your phone!</p>
  </div>
</section>

<!-- BOTTOM CTA -->
<div class="bottom-cta">
  <h2>Don't wait — the best<br>properties move fast</h2>
  <p>Join 100+ buyers who found their UAE property through Oryx.</p>
  <a class="cta-main" href="#quiz">Get matched now →</a>
</div>

<footer>
  <p>© 2026 <span>Oryx Properties</span> · UAE · All rights reserved · info@oryxproperties.ae</p>
</footer>

<script>
var answers = {};
var currentStep = 0;

function goStep(n) {
  var prev = document.getElementById('step-' + currentStep);
  if (prev) prev.classList.remove('active');
  currentStep = n;
  var next = document.getElementById('step-' + n);
  if (next) { next.classList.add('active'); next.scrollIntoView({behavior:'smooth', block:'center'}); }
  var wrap = document.getElementById('progress-wrap');
  if (n >= 1 && n <= 5) {
    wrap.style.display = 'block';
    var pct = Math.round((n / 5) * 100);
    document.getElementById('progress-fill').style.width = pct + '%';
    document.getElementById('step-label').textContent = 'Question ' + n + ' of 5';
    document.getElementById('step-pct').textContent = pct + '%';
  } else { wrap.style.display = 'none'; }
}

function select(btn, key, val) {
  btn.parentElement.querySelectorAll('.quiz-opt').forEach(function(b){ b.classList.remove('selected'); });
  btn.classList.add('selected');
  answers[key] = val;
  setTimeout(function(){
    if (currentStep < 5) {
      goStep(currentStep + 1);
    } else {
      document.getElementById('step-' + currentStep).classList.remove('active');
      document.getElementById('step-lead').classList.add('active');
      document.getElementById('step-lead').scrollIntoView({behavior:'smooth', block:'center'});
      document.getElementById('progress-wrap').style.display = 'none';
      var counts = {'Under 500K AED':8,'500K – 1M AED':14,'1M – 3M AED':19,'3M+ AED':11};
      document.getElementById('match-count').textContent = counts[answers.budget] || 12;
    }
  }, 350);
}

function submitLead() {
  var name  = document.getElementById('lead-name').value.trim();
  var phone = document.getElementById('lead-phone').value.trim();
  var email = document.getElementById('lead-email').value.trim();

  if (!name || !phone || !email) {
    ['lead-name','lead-phone','lead-email'].forEach(function(id){
      var el = document.getElementById(id);
      if (!el.value.trim()) {
        el.style.borderColor = '#E05252';
        setTimeout(function(){ el.style.borderColor = 'rgba(255,255,255,0.12)'; }, 2000);
      }
    });
    return;
  }

  // ══ INTEGRATION POINTS ═══════════════════════════════════════════════
  //
  // OPTION A — WhatsApp to broker (replace with real broker number):
  // var msg = '🏠 New Lead\nName: '+name+'\nPhone: '+phone+'\nEmail: '+email
  //   +'\nLooking to: '+answers.intent+'\nBudget: '+answers.budget
  //   +'\nLocation: '+answers.location+'\nTimeline: '+answers.timeline;
  // window.open('https://wa.me/971XXXXXXXXX?text='+encodeURIComponent(msg));
  //
  // OPTION B — Zapier webhook:
  // fetch('https://hooks.zapier.com/hooks/catch/YOUR_ID/', {
  //   method:'POST', body: JSON.stringify({name,phone,email,...answers})
  // });
  //
  // OPTION C — Formspree (free tier available):
  // fetch('https://formspree.io/f/YOUR_FORM_ID', {
  //   method:'POST', headers:{'Content-Type':'application/json'},
  //   body: JSON.stringify({name,phone,email,...answers})
  // });
  //
  // OPTION D — Google Sheets via Apps Script:
  // fetch('https://script.google.com/macros/s/YOUR_SCRIPT_ID/exec', {
  //   method:'POST', body: JSON.stringify({name,phone,email,...answers})
  // });
  // ═════════════════════════════════════════════════════════════════════

  console.log('Lead captured:', {name, phone, email, ...answers});

  document.getElementById('step-lead').classList.remove('active');
  document.getElementById('step-success').classList.add('active');
  document.getElementById('step-success').scrollIntoView({behavior:'smooth', block:'center'});
}
</script>
</body>
</html>
