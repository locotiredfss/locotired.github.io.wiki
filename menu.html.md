`<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#eef5ed">
  <title>Little Bloom Cafe — Menu</title>
  <style>
    :root {
      color-scheme: light;
      --ink: #203d35;
      --muted: #587168;
      --accent: #39765f;
      --accent-dark: #285d49;
      --paper: #f5f8f1;
      --surface: #fff;
      --line: #2c0ef1;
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
      background: #dcebe0;
      color: var(--accent-dark);
      font-weight: 700;
    }
    main { margin: auto; max-width: 1000px; padding: 34px 28px 60px; }
    .intro {
      background: #e4efe3;
      border-radius: 28px;
      margin-bottom: 30px;
      padding: clamp(30px, 6vw, 58px);
      text-align: center;
    }
    .eyebrow {
      color: var(--accent-dark);
      font-size: .78rem;
      font-weight: 800;
      letter-spacing: .16em;
      text-transform: uppercase;
    }
    h1, h2 { font-family: Georgia, "Times New Roman", serif; }
    h1 {
      font-size: clamp(2.8rem, 7vw, 4.7rem);
      letter-spacing: -.05em;
      line-height: 1;
      margin: 12px 0;
    }
    .intro p { color: var(--muted); margin: 0 auto; max-width: 520px; }
    .menu-grid { display: grid; gap: 22px; grid-template-columns: 1fr 1fr; }
    .menu-card {
      background: var(--surface);
      border: 1px solid var(--line);
      border-radius: 20px;
      padding: 26px;
    }
    .menu-card h2 { font-size: 1.7rem; margin: 0 0 16px; }
    .item {
      align-items: baseline;
      border-bottom: 1px dashed var(--line);
      display: flex;
      gap: 12px;
      justify-content: space-between;
      padding: 13px 0;
    }
    .item:last-child { border-bottom: 0; padding-bottom: 0; }
    .item strong { display: block; }
    .item small { color: var(--muted); display: block; font-size: .88rem; }
    .price { color: var(--accent-dark); font-weight: 800; white-space: nowrap; }
    .back {
      color: var(--accent-dark);
      display: block;
      font-weight: 700;
      margin: 30px auto 0;
      text-align: center;
      text-decoration: none;
      width: fit-content;
    }
    footer { color: var(--muted); font-size: .9rem; padding: 20px 28px 34px; text-align: center; }
    @media (max-width: 680px) {
      .topbar { padding: 18px 20px; }
      main { padding: 18px 20px 42px; }
      .menu-grid { grid-template-columns: 1fr; }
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
      <a href="hoho.html">Home</a>
      <a href="menu.html" aria-current="page">Menu</a>
    </nav>
  </header>
  <main>
    <section class="intro">
      <div class="eyebrow">Made fresh, served with a smile</div>
      <h1>The little menu</h1>
      <p>Pick a favorite, try something new, and make yourself at home. Prices are in dollars.</p>
    </section>
    <section class="menu-grid" aria-label="Cafe menu">
      <article class="menu-card">
        <h2>Coffee & tea</h2>
        <div class="item"><div><strong>House latte</strong><small>Espresso, steamed milk, a little love</small></div><span class="price">$4.50</span></div>
        <div class="item"><div><strong>Honey oat cappuccino</strong><small>Oat milk with a touch of local honey</small></div><span class="price">$5.00</span></div>
        <div class="item"><div><strong>Maple cold brew</strong><small>Slow-steeped and poured over ice</small></div><span class="price">$4.75</span></div>
        <div class="item"><div><strong>Mint garden tea</strong><small>Fresh mint with a bright, gentle finish</small></div><span class="price">$3.50</span></div>
      </article>
      <article class="menu-card">
        <h2>From the oven</h2>
        <div class="item"><div><strong>Butter croissant</strong><small>Flaky, golden, baked this morning</small></div><span class="price">$3.75</span></div>
        <div class="item"><div><strong>Blueberry muffin</strong><small>Soft center, crunchy sugar top</small></div><span class="price">$3.50</span></div>
        <div class="item"><div><strong>Rosemary focaccia</strong><small>Olive oil, sea salt, fresh herbs</small></div><span class="price">$4.25</span></div>
        <div class="item"><div><strong>Chocolate cookie</strong><small>Chewy middle, generous chocolate</small></div><span class="price">$2.75</span></div>
      </article>
    </section>
    <a class="back" href="hoho.html">← Back to the home page</a>
  </main>
  <footer>Have an allergy or a question? Just ask our friendly team.</footer>
</body>
</html>
`