<!--
Single-file HTML website for an entrepreneurship class project: selling paintings.
How to use:
1. Copy the entire content below into a file named `index.html`.
2. Open `index.html` in a browser to preview.
3. Replace placeholder text, images, prices, and contact email with your own.
-->

<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Iron Brush Studio — Original Paintings for Sale</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@500;700&family=Inter:wght@300;400;600&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#ffffff;
      --card:#fff6f2;
      --accent:#ff6ec7;
      --muted:#555;
      --fun1:#ffd93d;
      --fun2:#6ee7ff;
      --fun3:#ff9f59;
    }
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter,system-ui,Segoe UI,Arial;background:linear-gradient(135deg,#ffffff,#b5e9ff,#71c8ff,#ffffff);color:#222;line-height:1.5;}
    header{padding:28px 20px;display:flex;align-items:center;justify-content:space-between;gap:16px}
    .logo{display:flex;align-items:center;gap:12px}
    .logo .mark{width:48px;height:48px;background:linear-gradient(135deg,var(--accent),#ef4444);border-radius:10px;display:flex;align-items:center;justify-content:center;font-weight:700}
    nav a{color:var(--muted);text-decoration:none;margin-left:18px;font-weight:600}
    .container{max-width:1200px;margin:0 auto;padding:0 20px}

    .hero{display:grid;grid-template-columns:1fr;gap:24px;align-items:center;padding:20px 0}
    .hero-inner{display:flex;flex-direction:column;gap:18px}
    .kicker{color:var(--accent);font-weight:700;letter-spacing:1px}
    h1{font-family:Montserrat, sans-serif;font-size:clamp(28px,5vw,44px);margin:0}
    p.lead{color:var(--muted);margin:0;max-width:60ch}

    .cta-row{display:flex;gap:12px;flex-wrap:wrap}
    .btn{background:var(--accent);color:#081021;padding:10px 16px;border-radius:10px;border:none;font-weight:700;cursor:pointer}
    .btn.ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--muted)}

    /* Gallery */
    .gallery{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:12px;margin-top:18px}
    .card{background:var(--card);border-radius:12px;overflow:hidden;padding:10px}
    .card img{width:100%;height:160px;object-fit:cover;border-radius:8px}
    .meta{display:flex;justify-content:space-between;align-items:center;padding-top:8px}
    .title{font-weight:600}
    .price{color:var(--accent);font-weight:700}

    /* Pricing grid */
    .grid-3{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:14px;margin-top:18px}
    .price-card{background:linear-gradient(180deg,rgba(255,255,255,0.02),transparent);padding:18px;border-radius:12px}

    footer{padding:28px 20px;color:var(--muted);font-size:14px}

    /* Modal */
    .modal{position:fixed;inset:0;background:rgba(3,7,18,0.7);display:none;align-items:center;justify-content:center;padding:20px}
    .modal.open{display:flex}
    .modal .frame{background:var(--card);padding:18px;border-radius:10px;max-width:900px;width:100%}
    .modal img{width:100%;height:auto;border-radius:8px}

    /* Contact */
    form{display:grid;gap:10px}
    input, textarea{background:var(--glass);border:1px solid rgba(255,255,255,0.03);padding:12px;border-radius:8px;color:inherit}

    @media(min-width:880px){
      header{padding:28px 0}
      .hero{grid-template-columns:1fr 420px}
      .gallery img{height:220px}
    }
  </style>
</head>
<body>
  <header class="container">
    <div class="logo">
      <div class="mark">IB</div>
      <div>
        <div style="font-weight:700">Iron Brush Studio</div>
        <div style="font-size:12px;color:var(--muted)">Original paintings & prints</div>
      </div>
    </div>
    <nav>
      <a href="#about">About</a>
      <a href="#gallery">Gallery</a>
      <a href="#pricing">Pricing</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <main class="container">
    <section class="hero">
      <div class="hero-inner">
        <div class="kicker">Original Art — Limited Editions</div>
        <h1>Handmade paintings that bring color to homes & offices</h1>
        <p class="lead">Custom paintings made to order. My portfolio is currently being created, but commissions are open. Tell me the colors, size, and style you want.</p>
        <div class="cta-row">
          <button class="btn" onclick="document.getElementById('gallery').scrollIntoView({behavior:'smooth'})">View Gallery</button>
          <button class="btn ghost" onclick="document.getElementById('contact').scrollIntoView({behavior:'smooth'})">Contact to Commission</button>
        </div>
      </div>
    </section>

    <section id="about" style="margin-top:24px">
      <h2 style="font-family:Montserrat, sans-serif">About the Artist</h2>
      <p style="color:var(--muted);max-width:70ch">Hi — I'm Ahmad, a painter who mixes bold color, texture, and light to create pieces for modern interiors. I sell originals and limited prints, and I accept commissions for custom sizes and color schemes. My work has been shown in local pop-ups and online marketplaces.</p>
    </section>

    <section id="gallery" style="margin-top:22px; text-align:center; padding:60px 0;">
      <h2 style="font-family:Montserrat, sans-serif">Gallery</h2>
      <p style="color:var(--muted); font-weight:600; font-size:1.2rem; margin-top:20px;">✨ Art Collection Coming Soon ✨</p>
      <p style="color:var(--muted);">I'm currently creating my first series of original paintings. Stay tuned!</p>
    </section>

    <section id="pricing" style="margin-top:22px">
      <h2 style="font-family:Montserrat, sans-serif">Pricing</h2>
      <div class="grid-3">
        <div class="price-card">
          <h3 style="margin:6px 0">Original Paintings</h3>
          <p style="color:var(--muted);margin:6px 0">Unique, signed originals. Sizes and prices vary.</p>
          <ul style="color:var(--muted);margin:8px 0; padding-left:18px">
            <li>Small (12x12–16x16): $120–$300</li>
            <li>Medium (18x24): $300–$600</li>
            <li>Large (24x36+): $600–$1,800+</li>
          </ul>
          <button class="btn" onclick="alert('To purchase, email art@yourdomain.com or use the contact form.')">Inquire</button>
        </div>

        <div class="price-card">
          <h3 style="margin:6px 0">Limited Edition Prints</h3>
          <p style="color:var(--muted);margin:6px 0">High-quality giclée prints, signed and numbered.</p>
          <ul style="color:var(--muted);margin:8px 0;padding-left:18px">
            <li>8x10 — $30</li>
            <li>11x14 — $50</li>
            <li>16x20 — $90</li>
          </ul>
          <button class="btn" onclick="alert('Print orders: email art@yourdomain.com with print size and title.')">Order Print</button>
        </div>

        <div class="price-card">
          <h3 style="margin:6px 0">Commissions</h3>
          <p style="color:var(--muted);margin:6px 0">Custom work made to your size and color preferences.</p>
          <ul style="color:var(--muted);margin:8px 0;padding-left:18px">
            <li>Starting at $200 — Price depends on size & materials</li>
            <li>Deposit: 30% to book</li>
            <li>Lead time: 2–6 weeks (depends on complexity)</li>
          </ul>
          <button class="btn" onclick="document.getElementById('contact').scrollIntoView({behavior:'smooth'})">Request Commission</button>
        </div>
      </div>
    </section>

    <section id="process" style="margin-top:22px">
      <h2 style="font-family:Montserrat, sans-serif">My Process</h2>
      <ol style="color:var(--muted);max-width:70ch">
        <li><strong>Inspiration & sketching:</strong> I gather references and sketch composition ideas.</li>
        <li><strong>Underpainting:</strong> Blocking shapes and atmosphere with a base layer.</li>
        <li><strong>Layering:</strong> Building color, texture, and details with acrylics and mixed media.</li>
        <li><strong>Finishing:</strong> Varnish, sign, and package carefully for shipping or pickup.</li>
      </ol>
    </section>

    <section id="contact" style="margin-top:22px;margin-bottom:36px">
      <h2 style="font-family:Montserrat, sans-serif">Contact & Order</h2>
      <p style="color:var(--muted)">Use the form to request a commission, ask about availability, or place an order. Replace the example email with your own in the HTML.</p>
      <form onsubmit="handleForm(event)">
        <input type="text" id="name" placeholder="Your name" required>
        <input type="email" id="email" placeholder="Your email" required>
        <input type="text" id="subject" placeholder="Subject (e.g. Commission: 24x18)" required>
        <textarea id="message" rows="5" placeholder="Tell me about the colors, size, and anything else..." required></textarea>
        <div style="display:flex;gap:8px">
          <button class="btn" type="submit">Send Message</button>
          <button class="btn ghost" type="button" onclick="copyEmail()">Copy Email</button>
        </div>
      </form>
    </section>

  </main>

  <footer>
    <div class="container" style="display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap">
      <div>© <span id="year"></span> Iron Brush Studio — Hand-painted originals</div>
      <div style="color:var(--muted)">Email: <span style="color:var(--accent);font-weight:700">art@yourdomain.com</span></div>
    </div>
  </footer>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();

    function handleForm(e){
      e.preventDefault();
      const name = document.getElementById('name').value;
      const email = document.getElementById('email').value;
      const subject = document.getElementById('subject').value;
      const message = document.getElementById('message').value;
      const body = `Name: ${name}\nEmail: ${email}\nSubject: ${subject}\nMessage: ${message}`;
      window.location.href = `mailto:art@yourdomain.com?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`;
    }

    function copyEmail(){
      navigator.clipboard?.writeText('art@yourdomain.com').then(()=>{
        alert('Email copied to clipboard — paste it into your email client to contact.');
      }).catch(()=>{
        alert('Copy failed — email is art@yourdomain.com');
      });
    }
  </script>
</body>
</html>
