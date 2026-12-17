`<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#fff7f0">
  <title>Little Bloom Cafe — Home</title>
  <style>
    :root {
      color-scheme: light;
      --ink: #34242d;
      --muted: #715e66;
      --accent: #c94f63;
      --accent-dark: #a63c51;
      --paper: #fffaf6;
      --surface: #fff;
      --line: #38e80c;
    }

    * { box-sizing: border-box; }
    body {
      margin: 0;
      background: var(--paper);
      color: var(--ink);
      font-family: "Trebuchet MS", Arial, sans-serif;
      line-height: 1.6;
    }
    a { color: inherit; }
    .topbar {
      align-items: center;
      display: flex;
      justify-content: space-between;
      margin: auto;
      max-width: 1120px;
      padding: 22px 28px;
    }
    .brand {
      color: var(--ink);
      font-size: 1.1rem;
      font-weight: 800;
      letter-spacing: .02em;
      text-decoration: none;
    }
    .brand span { color: var(--accent); }
    nav { display: flex; gap: 10px; }
    nav a {
      border-radius: 999px;
      color: var(--muted);
      font-size: .95rem;
      padding: 9px 16px;
      text-decoration: none;
    }
    nav a[aria-current="page"] {
      background: #f8e4e5;
      color: var(--accent-dark);
      font-weight: 700;
    }
    main { margin: auto; max-width: 1120px; padding: 28px; }
    .hero {
      align-items: center;
      background: #f9e8e4;
      border-radius: 28px;
      display: grid;
      gap: 36px;
      grid-template-columns: 1.1fr .9fr;
      min-height: 440px;
      overflow: hidden;
      padding: clamp(30px, 6vw, 72px);
    }
    .eyebrow {
      color: var(--accent-dark);
      font-size: .78rem;
      font-weight: 800;
      letter-spacing: .16em;
      text-transform: uppercase;
    }
    h1 {
      font-family: Georgia, "Times New Roman", serif;
      font-size: clamp(3rem, 7vw, 5.6rem);
      letter-spacing: -.055em;
      line-height: .98;
      margin: 16px 0 20px;
      max-width: 560px;
    }
    .hero p { color: var(--muted); font-size: 1.08rem; max-width: 440px; }
    .button {
      background: var(--accent);
      border-radius: 999px;
      color: white;
      display: inline-block;
      font-weight: 700;
      margin-top: 16px;
      padding: 13px 22px;
      text-decoration: none;
      transition: background .2s, transform .2s;
    }
    .button:hover { background: var(--accent-dark); transform: translateY(-2px); }
    .art {
      align-items: center;
      aspect-ratio: 1;
      background: #f3c6b9;
      border: 12px solid rgba(255,255,255,.55);
      border-radius: 50%;
      display: flex;
      justify-content: center;
      justify-self: center;
      max-width: 340px;
      width: 100%;
    }
    .cup {
      align-items: center;
      background: #fffaf6;
      border-radius: 18px 18px 48px 48px;
      box-shadow: 0 20px 35px #8f4e4b26;
      color: #b94a5a;
      display: flex;
      font-size: 5rem;
      height: 190px;
      justify-content: center;
      position: relative;
      transform: rotate(-7deg);
      width: 190px;
    }
    .cup::after {
      border: 12px solid #fffaf6;
      border-left: 0;
      border-radius: 0 30px 30px 0;
      content: "";
      height: 55px;
      position: absolute;
      right: -30px;
      top: 52px;
      width: 28px;
    }
    .cup span { filter: drop-shadow(0 2px 0 #f6d5ca); }
    .details {
      display: grid;
      gap: 20px;
      grid-template-columns: repeat(3, 1fr);
      margin: 26px 0;
    }
    .detail {
      background: var(--surface);
      border: 1px solid var(--line);
      border-radius: 18px;
      padding: 22px;
    }
    .detail strong { display: block; margin-bottom: 5px; }
    .detail p { color: var(--muted); margin: 0; }
    footer { color: var(--muted); font-size: .9rem; padding: 20px 28px 34px; text-align: center; }
    @media (max-width: 720px) {
      .topbar { padding: 18px 20px; }
      main { padding: 12px 20px; }
      .hero { grid-template-columns: 1fr; text-align: center; }
      .hero p { margin-left: auto; margin-right: auto; }
      .art { max-width: 230px; }
      .cup { font-size: 4rem; height: 140px; width: 140px; }
      .cup::after { height: 42px; right: -25px; top: 39px; width: 23px; }
      .details { grid-template-columns: 1fr; }
    }
    @media (max-width: 420px) {
      .topbar { align-items: flex-start; flex-direction: column; gap: 12px; }
      nav { width: 100%; }
      nav a { padding-left: 12px; padding-right: 12px; }
    }
  </style>
</head>
<body>
  <header class="topbar">
    <a class="brand" href="hoho.html">Little <span>Bloom</span> Cafe</a>
    <nav aria-label="Main navigation">
      <a href="hoho.html" aria-current="page">Home</a>
      <a href="menu.html">Menu</a>
    </nav>
  </header>
  <main>
    <section class="hero">
      <div>
        <div class="eyebrow">Good coffee, good company</div>
        <h1>A little joy in every cup.</h1>
        <p>Your cozy neighborhood stop for slow mornings, fresh pastries, and coffee made with care.</p>
        <a class="button" href="menu.html">Explore our menu <span aria-hidden="true">→</span></a>
      </div>
      <div class="art" role="img" aria-label="Illustration of a warm cup of coffee">
        <div class="cup"><span aria-hidden="true">☕</span></div>
      </div>
    </section>
    <section class="details" aria-label="Cafe highlights">
      <article class="detail">
        <strong>Fresh every morning</strong>
        <p>Small-batch pastries baked daily, ready for your first coffee.</p>
      </article>
      <article class="detail">
        <strong>Thoughtful coffee</strong>
        <p>Beans from kind growers, brewed just the way you like them.</p>
      </article>
      <article class="detail">
        <strong>Come as you are</strong>
        <p>A sunny corner, a friendly hello, and a seat saved for you.</p>
      </article>
    </section>
  </main>
  <footer>Made with warmth at Little Bloom Cafe · Open daily, 7am–5pm</footer>
</body>
</html>
`
