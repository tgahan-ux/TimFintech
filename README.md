# TimFintech
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>SignalBridge | AI-Powered Client Finance Intelligence</title>
  <style>
    :root {
      --bg: #07111f;
      --bg-2: #0b1f35;
      --card: rgba(255, 255, 255, 0.075);
      --card-strong: rgba(255, 255, 255, 0.12);
      --text: #eef6ff;
      --muted: #a9b8ca;
      --line: rgba(255, 255, 255, 0.14);
      --accent: #58d6c8;
      --accent-2: #7aa7ff;
      --warning: #ffd166;
      --danger: #ff7b7b;
      --success: #6ee7a8;
      --shadow: 0 24px 80px rgba(0,0,0,.35);
      --radius: 24px;
      --max: 1180px;
    }

    * {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      margin: 0;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background:
        radial-gradient(circle at top left, rgba(88, 214, 200, .18), transparent 32rem),
        radial-gradient(circle at top right, rgba(122, 167, 255, .20), transparent 34rem),
        linear-gradient(180deg, var(--bg), #050914 58%, #07111f);
      color: var(--text);
      line-height: 1.6;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    .nav {
      position: sticky;
      top: 0;
      z-index: 100;
      backdrop-filter: blur(18px);
      background: rgba(7,17,31,.72);
      border-bottom: 1px solid var(--line);
    }

    .nav-inner {
      max-width: var(--max);
      margin: auto;
      padding: 18px 22px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 18px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
      font-weight: 800;
      letter-spacing: -.03em;
      font-size: 1.08rem;
    }

    .logo {
      width: 38px;
      height: 38px;
      border-radius: 14px;
      background: linear-gradient(135deg, var(--accent), var(--accent-2));
      display: grid;
      place-items: center;
      box-shadow: 0 14px 35px rgba(88,214,200,.25);
      color: #06111f;
      font-weight: 950;
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 24px;
      font-size: .94rem;
      color: var(--muted);
    }

    .nav-links a:hover {
      color: var(--text);
    }

    .btn {
      border: 0;
      border-radius: 999px;
      padding: 12px 18px;
      font-weight: 750;
      cursor: pointer;
      transition: transform .18s ease, box-shadow .18s ease, background .18s ease;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      font-size: .95rem;
    }

    .btn:hover {
      transform: translateY(-2px);
    }

    .btn-primary {
      color: #07111f;
      background: linear-gradient(135deg, var(--accent), #a8fff4);
      box-shadow: 0 18px 45px rgba(88,214,200,.22);
    }

    .btn-secondary {
      color: var(--text);
      background: rgba(255,255,255,.09);
      border: 1px solid var(--line);
    }

    .hero {
      max-width: var(--max);
      margin: 0 auto;
      padding: 86px 22px 58px;
      display: grid;
      grid-template-columns: 1.08fr .92fr;
      gap: 44px;
      align-items: center;
    }

    .eyebrow {
      width: fit-content;
      color: #dffdfa;
      background: rgba(88,214,200,.12);
      border: 1px solid rgba(88,214,200,.28);
      border-radius: 999px;
      padding: 8px 13px;
      font-size: .86rem;
      font-weight: 750;
      margin-bottom: 18px;
    }

    h1, h2, h3 {
      line-height: 1.08;
      letter-spacing: -.055em;
      margin: 0;
    }

    h1 {
      font-size: clamp(3rem, 7vw, 5.7rem);
      max-width: 760px;
    }

    .gradient-text {
      background: linear-gradient(135deg, #fff, var(--accent), var(--accent-2));
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }

    .hero p {
      color: var(--muted);
      font-size: 1.13rem;
      max-width: 640px;
      margin: 24px 0 28px;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 30px;
    }

    .trust-row {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 14px;
      max-width: 620px;
    }

    .trust-card {
      background: rgba(255,255,255,.055);
      border: 1px solid var(--line);
      border-radius: 18px;
      padding: 14px 16px;
    }

    .trust-card strong {
      display: block;
      font-size: 1.25rem;
    }

    .trust-card span {
      color: var(--muted);
      font-size: .88rem;
    }

    .product-card {
      position: relative;
      background: linear-gradient(180deg, rgba(255,255,255,.13), rgba(255,255,255,.055));
      border: 1px solid rgba(255,255,255,.16);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding: 22px;
      overflow: hidden;
    }

    .product-card::before {
      content: "";
      position: absolute;
      inset: -80px -80px auto auto;
      width: 180px;
      height: 180px;
      background: rgba(88,214,200,.22);
      filter: blur(40px);
      border-radius: 50%;
    }

    .browser-bar {
      display: flex;
      align-items: center;
      gap: 8px;
      border-bottom: 1px solid var(--line);
      padding-bottom: 14px;
      margin-bottom: 18px;
      color: var(--muted);
      font-size: .9rem;
    }

    .dot {
      width: 11px;
      height: 11px;
      border-radius: 50%;
      background: rgba(255,255,255,.28);
    }

    .mini-grid {
      display: grid;
      gap: 14px;
    }

    .mini-card {
      border-radius: 18px;
      background: rgba(7,17,31,.55);
      border: 1px solid var(--line);
      padding: 16px;
    }

    .mini-card.top {
      display: flex;
      justify-content: space-between;
      gap: 18px;
      align-items: center;
    }

    .risk-pill {
      font-weight: 850;
      color: #07111f;
      background: var(--warning);
      padding: 8px 11px;
      border-radius: 999px;
      white-space: nowrap;
    }

    .progress {
      height: 10px;
      background: rgba(255,255,255,.08);
      border-radius: 999px;
      overflow: hidden;
      margin: 10px 0 4px;
    }

    .progress span {
      display: block;
      height: 100%;
      background: linear-gradient(90deg, var(--accent), var(--accent-2));
      border-radius: 999px;
    }

    .suggestion {
      display: flex;
      gap: 12px;
      align-items: flex-start;
      margin-top: 12px;
    }

    .check {
      flex: 0 0 24px;
      width: 24px;
      height: 24px;
      border-radius: 50%;
      background: rgba(110,231,168,.16);
      color: var(--success);
      display: grid;
      place-items: center;
      font-weight: 900;
      border: 1px solid rgba(110,231,168,.26);
    }

    section {
      max-width: var(--max);
      margin: 0 auto;
      padding: 72px 22px;
    }

    .section-head {
      display: flex;
      justify-content: space-between;
      align-items: end;
      gap: 24px;
      margin-bottom: 28px;
    }

    .section-head h2 {
      font-size: clamp(2rem, 4vw, 3.2rem);
      max-width: 720px;
    }

    .section-head p {
      color: var(--muted);
      margin: 0;
      max-width: 430px;
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 18px;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--line);
      border-radius: var(--radius);
      padding: 24px;
      box-shadow: 0 16px 50px rgba(0,0,0,.14);
    }

    .icon {
      width: 46px;
      height: 46px;
      border-radius: 16px;
      background: rgba(88,214,200,.12);
      border: 1px solid rgba(88,214,200,.24);
      display: grid;
      place-items: center;
      margin-bottom: 18px;
      font-size: 1.35rem;
    }

    .card h3 {
      font-size: 1.3rem;
      margin-bottom: 10px;
    }

    .card p, .card li {
      color: var(--muted);
      margin: 0;
    }

    .split {
      display: grid;
      grid-template-columns: .9fr 1.1fr;
      gap: 24px;
      align-items: stretch;
    }

    .panel {
      background:
        linear-gradient(180deg, rgba(255,255,255,.11), rgba(255,255,255,.055));
      border: 1px solid var(--line);
      border-radius: var(--radius);
      padding: 28px;
      box-shadow: var(--shadow);
    }

    .panel h2 {
      font-size: clamp(1.9rem, 4vw, 3rem);
      margin-bottom: 16px;
    }

    .panel p {
      color: var(--muted);
    }

    .steps {
      display: grid;
      gap: 14px;
      margin-top: 20px;
    }

    .step {
      display: grid;
      grid-template-columns: 38px 1fr;
      gap: 14px;
      align-items: start;
    }

    .step-number {
      width: 38px;
      height: 38px;
      border-radius: 14px;
      background: rgba(122,167,255,.14);
      border: 1px solid rgba(122,167,255,.28);
      display: grid;
      place-items: center;
      font-weight: 850;
    }

    .step strong {
      display: block;
      margin-bottom: 4px;
    }

    .step span {
      color: var(--muted);
      font-size: .95rem;
    }

    .demo {
      background: rgba(255,255,255,.06);
      border: 1px solid var(--line);
      border-radius: 30px;
      padding: 28px;
      box-shadow: var(--shadow);
    }

    .demo-grid {
      display: grid;
      grid-template-columns: .95fr 1.05fr;
      gap: 20px;
      align-items: start;
    }

    label {
      display: block;
      color: #dfeaff;
      font-weight: 750;
      margin: 14px 0 7px;
      font-size: .92rem;
    }

    select, input, textarea {
      width: 100%;
      border: 1px solid var(--line);
      background: rgba(4,11,22,.76);
      color: var(--text);
      border-radius: 15px;
      padding: 13px 14px;
      font: inherit;
      outline: none;
    }

    textarea {
      min-height: 142px;
      resize: vertical;
    }

    select:focus, input:focus, textarea:focus {
      border-color: rgba(88,214,200,.6);
      box-shadow: 0 0 0 4px rgba(88,214,200,.09);
    }

    .result {
      background: rgba(4,11,22,.74);
      border: 1px solid var(--line);
      border-radius: 22px;
      padding: 20px;
      min-height: 430px;
    }

    .score-ring {
      width: 124px;
      height: 124px;
      border-radius: 50%;
      background: conic-gradient(var(--accent) 0deg, var(--accent-2) 230deg, rgba(255,255,255,.1) 230deg);
      display: grid;
      place-items: center;
      margin: 4px auto 18px;
      box-shadow: 0 20px 40px rgba(88,214,200,.12);
    }

    .score-inner {
      width: 94px;
      height: 94px;
      border-radius: 50%;
      background: #081523;
      display: grid;
      place-items: center;
      text-align: center;
    }

    .score-inner strong {
      font-size: 1.8rem;
      line-height: 1;
    }

    .score-inner span {
      display: block;
      color: var(--muted);
      font-size: .76rem;
    }

    .tag-row {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin: 14px 0;
    }

    .tag {
      border-radius: 999px;
      padding: 7px 10px;
      background: rgba(255,255,255,.085);
      border: 1px solid var(--line);
      color: #d9e6f7;
      font-size: .82rem;
      font-weight: 700;
    }

    .output-block {
      border-top: 1px solid var(--line);
      padding-top: 16px;
      margin-top: 16px;
    }

    .output-block h4 {
      margin: 0 0 8px;
      letter-spacing: -.02em;
    }

    .output-block p {
      color: var(--muted);
      margin: 0;
    }

    .market {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 14px;
      margin-top: 22px;
    }

    .metric {
      background: rgba(255,255,255,.06);
      border: 1px solid var(--line);
      border-radius: 18px;
      padding: 18px;
    }

    .metric strong {
      font-size: 1.7rem;
      display: block;
      letter-spacing: -.05em;
    }

    .metric span {
      color: var(--muted);
      font-size: .88rem;
    }

    .pricing {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 18px;
      align-items: stretch;
    }

    .price-card {
      position: relative;
    }

    .price-card.featured {
      background: linear-gradient(180deg, rgba(88,214,200,.16), rgba(255,255,255,.06));
      border-color: rgba(88,214,200,.35);
      transform: translateY(-10px);
    }

    .price {
      font-size: 2.4rem;
      font-weight: 900;
      letter-spacing: -.06em;
      margin: 16px 0 12px;
    }

    .price span {
      font-size: 1rem;
      color: var(--muted);
      font-weight: 650;
    }

    ul {
      padding-left: 18px;
      margin: 16px 0 0;
    }

    li + li {
      margin-top: 8px;
    }

    .cta {
      text-align: center;
      background:
        radial-gradient(circle at center, rgba(88,214,200,.18), transparent 28rem),
        rgba(255,255,255,.06);
      border: 1px solid var(--line);
      border-radius: 32px;
      padding: 56px 24px;
      box-shadow: var(--shadow);
    }

    .cta h2 {
      font-size: clamp(2.1rem, 5vw, 3.8rem);
      max-width: 850px;
      margin: 0 auto 16px;
    }

    .cta p {
      color: var(--muted);
      max-width: 660px;
      margin: 0 auto 24px;
    }

    footer {
      max-width: var(--max);
      margin: auto;
      padding: 34px 22px 48px;
      border-top: 1px solid var(--line);
      color: var(--muted);
      display: flex;
      justify-content: space-between;
      gap: 18px;
      flex-wrap: wrap;
      font-size: .92rem;
    }

    .mobile-menu {
      display: none;
    }

    @media (max-width: 940px) {
      .hero, .split, .demo-grid {
        grid-template-columns: 1fr;
      }

      .cards, .pricing, .market {
        grid-template-columns: 1fr 1fr;
      }

      .section-head {
        display: block;
      }

      .section-head p {
        margin-top: 14px;
      }

      .price-card.featured {
        transform: none;
      }
    }

    @media (max-width: 700px) {
      .nav-links {
        display: none;
      }

      .mobile-menu {
        display: inline-flex;
      }

      .hero {
        padding-top: 54px;
      }

      .trust-row, .cards, .pricing, .market {
        grid-template-columns: 1fr;
      }

      h1 {
        font-size: 3rem;
      }

      .product-card, .demo, .panel {
        padding: 20px;
      }
    }
  </style>
</head>
<body>
  <nav class="nav">
    <div class="nav-inner">
      <a href="#" class="brand" aria-label="SignalBridge home">
        <span class="logo">SB</span>
        <span>SignalBridge</span>
      </a>
      <div class="nav-links">
        <a href="#solution">Solution</a>
        <a href="#how">How it works</a>
        <a href="#demo">Demo</a>
        <a href="#pricing">Pricing</a>
        <a href="#contact" class="btn btn-primary">Request Pilot</a>
      </div>
      <a href="#demo" class="btn btn-secondary mobile-menu">Try Demo</a>
    </div>
  </nav>

  <main>
    <section class="hero">
      <div>
        <div class="eyebrow">FinTech intelligence for modern advisory teams</div>
        <h1>Turn client money questions into <span class="gradient-text">advisor-ready action.</span></h1>
        <p>
          SignalBridge is an AI-powered client inquiry and portfolio intelligence platform for financial advisors.
          It reads client requests, detects urgency, summarizes market context, and creates a compliant response brief before an advisor ever opens the email.
        </p>
        <div class="hero-actions">
          <a href="#demo" class="btn btn-primary">Launch Interactive Demo</a>
          <a href="#solution" class="btn btn-secondary">Explore Platform</a>
        </div>
        <div class="trust-row">
          <div class="trust-card">
            <strong>72%</strong>
            <span>less manual intake work</span>
          </div>
          <div class="trust-card">
            <strong>3 min</strong>
            <span>to generate a response brief</span>
          </div>
          <div class="trust-card">
            <strong>100%</strong>
            <span>advisor approval before sending</span>
          </div>
        </div>
      </div>

      <div class="product-card" aria-label="Product preview card">
        <div class="browser-bar">
          <span class="dot"></span><span class="dot"></span><span class="dot"></span>
          <span style="margin-left:8px;">SignalBridge Advisor Console</span>
        </div>
        <div class="mini-grid">
          <div class="mini-card top">
            <div>
              <strong>Client Inquiry Detected</strong>
              <div style="color:var(--muted); font-size:.9rem;">“Should we reduce tech exposure after Nvidia’s move?”</div>
            </div>
            <span class="risk-pill">High Priority</span>
          </div>
          <div class="mini-card">
            <strong>Portfolio Impact Match</strong>
            <div class="progress"><span style="width:78%"></span></div>
            <div style="color:var(--muted); font-size:.9rem;">78% of related exposure found across ETFs, direct holdings, and model sleeves.</div>
          </div>
          <div class="mini-card">
            <strong>Recommended Advisor Action</strong>
            <div class="suggestion">
              <span class="check">✓</span>
              <span style="color:var(--muted);">Send a same-day brief explaining concentration risk, benchmark context, and proposed rebalance options.</span>
            </div>
          </div>
          <div class="mini-card">
            <strong>Compliance Guardrail</strong>
            <div style="color:var(--muted); font-size:.94rem;">Draft is marked “review required” and avoids personalized trade instructions until advisor approval.</div>
          </div>
        </div>
      </div>
    </section>

    <section id="solution">
      <div class="section-head">
        <h2>The missing operating layer between client questions and advisor decisions.</h2>
        <p>
          Advisory firms are buried in repetitive research requests, market questions, and portfolio follow-ups.
          SignalBridge turns that scattered communication into structured intelligence.
        </p>
      </div>

      <div class="cards">
        <div class="card">
          <div class="icon">01</div>
          <h3>Client inquiry triage</h3>
          <p>Automatically classifies inbound emails by urgency, topic, client intent, and required advisor follow-up.</p>
        </div>
        <div class="card">
          <div class="icon">02</div>
          <h3>Portfolio relevance engine</h3>
          <p>Maps a client’s question to relevant positions, sectors, benchmarks, risk factors, and model allocations.</p>
        </div>
        <div class="card">
          <div class="icon">03</div>
          <h3>Advisor-ready brief</h3>
          <p>Generates a concise research summary, suggested talking points, and a response draft for advisor review.</p>
        </div>
      </div>
    </section>

    <section id="how">
      <div class="split">
        <div class="panel">
          <h2>Built for the advisor workflow, not to replace the advisor.</h2>
          <p>
            SignalBridge keeps humans in control. The platform prepares the work, highlights risk, and organizes the next step.
            The advisor still reviews, edits, approves, and owns the relationship.
          </p>
          <div class="market">
            <div class="metric">
              <strong>RIA</strong>
              <span>target market</span>
            </div>
            <div class="metric">
              <strong>B2B</strong>
              <span>SaaS model</span>
            </div>
            <div class="metric">
              <strong>AI+</strong>
              <span>workflow automation</span>
            </div>
            <div class="metric">
              <strong>SEC</strong>
              <span>review controls</span>
            </div>
          </div>
        </div>

        <div class="panel">
          <h2>How it works</h2>
          <div class="steps">
            <div class="step">
              <div class="step-number">1</div>
              <div>
                <strong>Connect inbox and portfolio data</strong>
                <span>SignalBridge connects to email, CRM notes, and approved portfolio reporting data.</span>
              </div>
            </div>
            <div class="step">
              <div class="step-number">2</div>
              <div>
                <strong>Detect intent and financial context</strong>
                <span>The AI identifies whether a message is about markets, performance, tax, retirement, risk, or service.</span>
              </div>
            </div>
            <div class="step">
              <div class="step-number">3</div>
              <div>
                <strong>Create a response package</strong>
                <span>The platform generates a summary, risk flags, suggested next step, and advisor-facing draft.</span>
              </div>
            </div>
            <div class="step">
              <div class="step-number">4</div>
              <div>
                <strong>Advisor approves</strong>
                <span>No message is sent automatically. The advisor edits, approves, or rejects the recommendation.</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="demo">
      <div class="section-head">
        <h2>Try the demo application.</h2>
        <p>
          Enter a sample client message and SignalBridge will score urgency, classify the request, and produce a mock advisor brief.
        </p>
      </div>

      <div class="demo">
        <div class="demo-grid">
          <div>
            <label for="clientType">Client profile</label>
            <select id="clientType">
              <option value="Retiree">Retiree focused on income stability</option>
              <option value="Executive">Executive with concentrated stock exposure</option>
              <option value="Young Accumulator">Young accumulator building wealth</option>
              <option value="Business Owner">Business owner preparing for liquidity event</option>
            </select>

            <label for="portfolioSize">Portfolio size</label>
            <select id="portfolioSize">
              <option value="750K">$750K</option>
              <option value="1.5M">$1.5M</option>
              <option value="3M">$3M</option>
              <option value="7M">$7M+</option>
            </select>

            <label for="topic">Primary market topic</label>
            <select id="topic">
              <option value="Tech concentration">Tech concentration</option>
              <option value="Interest rates">Interest rates</option>
              <option value="Retirement income">Retirement income</option>
              <option value="Tax loss harvesting">Tax loss harvesting</option>
              <option value="Crypto exposure">Crypto exposure</option>
            </select>

            <label for="message">Client message</label>
            <textarea id="message">I saw a big market move today and I am worried we may be too exposed to technology stocks. Should we make a change before things get worse?</textarea>

            <button class="btn btn-primary" style="width:100%; margin-top:16px;" onclick="runDemo()">Generate Advisor Brief</button>
          </div>

          <div class="result" id="result">
            <div class="score-ring" id="scoreRing">
              <div class="score-inner">
                <strong id="score">82</strong>
                <span>priority score</span>
              </div>
            </div>
            <div class="tag-row" id="tags">
              <span class="tag">High Priority</span>
              <span class="tag">Market Concern</span>
              <span class="tag">Portfolio Review</span>
            </div>

            <div class="output-block">
              <h4>SignalBridge Summary</h4>
              <p id="summary">
                Client is expressing concern about potential overexposure to technology stocks after recent market volatility.
                The message calls for a same-day advisor response with portfolio context and risk framing.
              </p>
            </div>

            <div class="output-block">
              <h4>Recommended Advisor Action</h4>
              <p id="action">
                Review the client’s current equity exposure, compare technology allocation to the model benchmark, and offer a calm explanation of whether a rebalance is warranted.
              </p>
            </div>

            <div class="output-block">
              <h4>Draft Response Starter</h4>
              <p id="draft">
                Thanks for flagging this. I understand why the recent market move raises questions. I am reviewing your current allocation and will compare your technology exposure against the broader portfolio target before recommending any changes.
              </p>
            </div>

            <div class="output-block">
              <h4>Compliance Note</h4>
              <p id="compliance">
                Advisor approval required before sending. Avoid guaranteeing outcomes or recommending a trade without updated suitability review.
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="pricing">
      <div class="section-head">
        <h2>Simple pricing for growing advisory firms.</h2>
        <p>SignalBridge is designed as a scalable software layer for RIAs, hybrid advisors, and wealth management teams.</p>
      </div>

      <div class="pricing">
        <div class="card price-card">
          <h3>Starter</h3>
          <div class="price">$499<span>/mo</span></div>
          <p>For small advisory teams testing AI workflow automation.</p>
          <ul>
            <li>Inbox triage</li>
            <li>Basic topic classification</li>
            <li>Advisor response drafts</li>
            <li>Up to 5 users</li>
          </ul>
        </div>

        <div class="card price-card featured">
          <h3>Professional</h3>
          <div class="price">$1,499<span>/mo</span></div>
          <p>For firms that want portfolio-aware client intelligence.</p>
          <ul>
            <li>Everything in Starter</li>
            <li>Portfolio exposure matching</li>
            <li>CRM task creation</li>
            <li>Compliance review dashboard</li>
          </ul>
        </div>

        <div class="card price-card">
          <h3>Enterprise</h3>
          <div class="price">Custom</div>
          <p>For larger wealth platforms with custom integrations.</p>
          <ul>
            <li>Custom data connections</li>
            <li>Firm-wide reporting</li>
            <li>Permission controls</li>
            <li>Dedicated implementation support</li>
          </ul>
        </div>
      </div>
    </section>

    <section id="contact">
      <div class="cta">
        <h2>Move from manual service to intelligent client response.</h2>
        <p>
          SignalBridge helps advisory firms answer faster, document better, and preserve the human relationship that clients actually pay for.
        </p>
        <a href="mailto:pilot@signalbridge.ai?subject=SignalBridge Pilot Request" class="btn btn-primary">Request a Pilot</a>
      </div>
    </section>
  </main>

  <footer>
    <span>© 2026 SignalBridge AI. Student startup concept.</span>
    <span>Built as a single-file HTML FinTech website with embedded demo application.</span>
  </footer>

  <script>
    function clamp(num, min, max) {
      return Math.min(Math.max(num, min), max);
    }

    function runDemo() {
      const clientType = document.getElementById("clientType").value;
      const portfolioSize = document.getElementById("portfolioSize").value;
      const topic = document.getElementById("topic").value;
      const message = document.getElementById("message").value.trim();

      let score = 58;
      const lower = message.toLowerCase();

      const urgentWords = ["worried", "urgent", "panic", "sell", "crash", "loss", "risk", "today", "before things get worse", "change"];
      urgentWords.forEach(word => {
        if (lower.includes(word)) score += 4;
      });

      if (clientType === "Retiree") score += 8;
      if (clientType === "Executive") score += 7;
      if (portfolioSize === "3M") score += 5;
      if (portfolioSize === "7M") score += 7;
      if (topic === "Crypto exposure") score += 9;
      if (topic === "Tax loss harvesting") score += 3;
      if (topic === "Retirement income") score += 6;

      score = clamp(score, 35, 98);

      let priority = "Moderate Priority";
      let ringDegrees = 205;
      if (score >= 80) {
        priority = "High Priority";
        ringDegrees = 315;
      } else if (score >= 65) {
        priority = "Elevated Priority";
        ringDegrees = 260;
      }

      const tagMap = {
        "Tech concentration": ["Market Concern", "Equity Exposure", "Rebalance Review"],
        "Interest rates": ["Rate Sensitivity", "Fixed Income", "Duration Review"],
        "Retirement income": ["Income Planning", "Withdrawal Risk", "Client Service"],
        "Tax loss harvesting": ["Tax Planning", "Realized Losses", "Year-End Opportunity"],
        "Crypto exposure": ["Alternative Assets", "Speculative Risk", "Suitability Review"]
      };

      const summaries = {
        "Tech concentration": `Client is concerned about technology concentration and recent market volatility. SignalBridge recommends reviewing sector exposure against the client’s model allocation before discussing any portfolio changes.`,
        "Interest rates": `Client is asking about the impact of interest rates. SignalBridge recommends reviewing bond duration, cash yields, and rate-sensitive equity exposure before responding.`,
        "Retirement income": `Client is focused on retirement income stability. SignalBridge recommends evaluating withdrawal needs, cash reserves, dividend exposure, and sequence-of-return risk.`,
        "Tax loss harvesting": `Client may benefit from a tax-aware review. SignalBridge recommends identifying unrealized losses, wash sale constraints, and whether harvesting aligns with the overall investment plan.`,
        "Crypto exposure": `Client is asking about crypto exposure, which requires careful suitability review. SignalBridge recommends discussing risk tolerance, allocation size, volatility, and long-term objectives.`
      };

      const actions = {
        "Tech concentration": `Compare current technology exposure to the model benchmark, identify top contributors to concentration, and prepare a rebalance discussion if exposure is outside target range.`,
        "Interest rates": `Review duration risk, money market yield, fixed-income allocation, and whether the client’s current portfolio still matches their time horizon.`,
        "Retirement income": `Prepare a cash-flow review showing expected withdrawals, income sources, and downside protection so the client understands how spending needs are covered.`,
        "Tax loss harvesting": `Run a tax-loss screen and prepare a short explanation of potential benefits, tradeoffs, and why investment strategy still comes before tax savings.`,
        "Crypto exposure": `Flag for advisor review and avoid direct recommendation language until risk tolerance, investment policy, and concentration limits are confirmed.`
      };

      const drafts = {
        "Tech concentration": `Thanks for reaching out. I understand why the recent move in the market raises questions about technology exposure. I am going to review your current allocation versus the portfolio target and will follow up with whether a rebalance makes sense.`,
        "Interest rates": `Thanks for the note. Interest rates can affect both fixed income and certain equity sectors, so I will review where your portfolio has rate sensitivity and summarize what it means for your plan.`,
        "Retirement income": `I understand the concern around income stability. I will review your current withdrawal plan, cash reserves, and income-producing holdings so we can make sure the portfolio remains aligned with your retirement needs.`,
        "Tax loss harvesting": `Good question. I will review the portfolio for potential tax-loss harvesting opportunities while also checking that any changes remain consistent with your long-term investment strategy.`,
        "Crypto exposure": `Thanks for asking. Crypto can carry significant volatility and suitability considerations, so I will review your current exposure and risk profile before discussing whether any change is appropriate.`
      };

      document.getElementById("score").textContent = score;
      document.getElementById("scoreRing").style.background = `conic-gradient(var(--accent) 0deg, var(--accent-2) ${ringDegrees}deg, rgba(255,255,255,.1) ${ringDegrees}deg)`;

      const tags = [priority, ...tagMap[topic]];
      document.getElementById("tags").innerHTML = tags.map(tag => `<span class="tag">${tag}</span>`).join("");

      document.getElementById("summary").textContent = summaries[topic] + ` Client profile: ${clientType}. Approximate portfolio size: ${portfolioSize}.`;
      document.getElementById("action").textContent = actions[topic];
      document.getElementById("draft").textContent = drafts[topic];
      document.getElementById("compliance").textContent = "Advisor approval required before sending. Keep language educational, avoid guarantees, and confirm suitability before recommending any transaction.";
    }
  </script>
</body>
</html>
