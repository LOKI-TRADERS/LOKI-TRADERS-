<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="LOKI TRADERS — dealer and trader of areca leaf plates. Contact us for product details, pricing and wholesale enquiries.">
  <meta name="theme-color" content="#243d2b">
  <title>LOKI TRADERS | Areca Leaf Plates</title>
  <style>
    :root {
      --forest:#243d2b; --leaf:#56764a; --moss:#87966a;
      --cream:#f7f3e9; --sand:#e8ddc8; --brown:#79583c;
      --ink:#263128; --muted:#667064; --white:#fffdf8;
      --shadow:0 18px 50px rgba(35,48,34,.12);
    }
    *{box-sizing:border-box}
    html{scroll-behavior:smooth}
    body{margin:0;background:var(--cream);color:var(--ink);font-family:Arial,Helvetica,sans-serif;line-height:1.6}
    a{color:inherit;text-decoration:none}
    .container{width:min(1160px,calc(100% - 40px));margin:auto}
    .topbar{background:var(--forest);color:#f7f3e9;font-size:13px;padding:9px 0}
    .topbar .container{display:flex;justify-content:space-between;gap:14px;flex-wrap:wrap}
    header{position:sticky;top:0;z-index:10;background:rgba(247,243,233,.96);backdrop-filter:blur(12px);border-bottom:1px solid rgba(36,61,43,.12)}
    .nav{height:78px;display:flex;align-items:center;justify-content:space-between;gap:20px}
    .brand{display:flex;align-items:center;gap:12px;font-weight:800;letter-spacing:1.5px;color:var(--forest)}
    .brand-mark{width:42px;height:42px;border-radius:50% 50% 46% 46%;background:var(--forest);display:grid;place-items:center;color:#f4e8ce;font-size:21px}
    .brand small{display:block;font-size:10px;letter-spacing:2.2px;color:var(--brown);font-weight:700;margin-top:-3px}
    .navlinks{display:flex;align-items:center;gap:27px;font-size:14px;font-weight:700;color:#475447}
    .navlinks a:hover{color:var(--brown)}
    .btn{display:inline-flex;align-items:center;justify-content:center;gap:9px;padding:13px 21px;border-radius:999px;background:var(--forest);color:white;font-weight:700;font-size:14px;border:1px solid var(--forest);transition:.2s}
    .btn:hover{background:var(--leaf);border-color:var(--leaf);transform:translateY(-2px)}
    .btn.outline{background:transparent;color:var(--forest)}
    .menu{display:none;background:none;border:0;font-size:27px;color:var(--forest)}
    .hero{position:relative;overflow:hidden;background:linear-gradient(112deg,#1f3828 0%,#38553a 57%,#71815a 100%);color:#fffdf6;padding:90px 0 86px}
    .hero:before,.hero:after{content:"";position:absolute;border:1px solid rgba(255,255,255,.12);border-radius:50%;width:430px;height:430px;right:-100px;top:-190px}
    .hero:after{width:560px;height:560px;right:-160px;top:-245px}
    .hero-grid{display:grid;grid-template-columns:1.1fr .9fr;align-items:center;gap:55px;position:relative;z-index:1}
    .eyebrow{display:inline-flex;align-items:center;gap:9px;text-transform:uppercase;letter-spacing:2.5px;font-size:11px;font-weight:800;color:#d8dfbd}
    .eyebrow:before{content:"";width:28px;height:1px;background:#d8dfbd}
    h1{font-family:Georgia,serif;font-size:clamp(42px,6vw,70px);line-height:1.04;letter-spacing:-1.7px;margin:20px 0}
    h1 em{font-weight:400;color:#d9c69f}
    .hero p{max-width:550px;color:#e6eadf;font-size:17px;margin:0 0 28px}
    .hero-actions{display:flex;gap:13px;flex-wrap:wrap}
    .hero .btn{background:#f1e5cc;color:var(--forest);border-color:#f1e5cc}
    .hero .btn.outline{background:transparent;color:#fff;border-color:rgba(255,255,255,.55)}
    .hero-art{min-height:360px;display:grid;place-items:center;position:relative}
    .plate-stack{width:min(390px,90%);aspect-ratio:1;position:relative;display:grid;place-items:center}
    .plate{position:absolute;width:78%;aspect-ratio:1;border-radius:50%;background:radial-gradient(circle at 45% 40%,#ead9b6 0 48%,#c8a878 49% 52%,#a77d4e 53% 57%,#e2cda8 58% 64%,#9c7449 65% 67%,#d9c49f 68% 100%);box-shadow:0 25px 40px rgba(0,0,0,.25);transform:rotate(-12deg)}
    .plate.second{width:72%;transform:translate(30px,27px) rotate(9deg);background:radial-gradient(circle at 45% 40%,#ddc69f 0 48%,#b99160 49% 53%,#916a42 54% 58%,#d9c49f 59% 100%)}
    .plate.third{width:65%;transform:translate(-28px,48px) rotate(18deg);background:radial-gradient(circle at 45% 40%,#e8d8b9 0 48%,#bd9869 49% 53%,#9b754c 54% 58%,#e2cfad 59% 100%)}
    .plate-center{position:absolute;width:36%;aspect-ratio:1;border:1px solid rgba(102,73,42,.45);border-radius:50%;z-index:2}
    .art-label{position:absolute;bottom:8px;right:0;background:#f1e5cc;color:var(--forest);padding:12px 17px;border-radius:12px;font-family:Georgia,serif;font-size:15px;box-shadow:var(--shadow)}
    .trustbar{background:var(--white);border-bottom:1px solid var(--sand)}
    .trust-grid{display:grid;grid-template-columns:repeat(3,1fr);padding:23px 0;gap:18px;text-align:center}
    .trust-grid div{font-size:13px;color:var(--muted);font-weight:700}
    .trust-grid strong{display:block;color:var(--forest);font-family:Georgia,serif;font-size:19px;font-weight:600}
    section{padding:82px 0}
    .section-head{text-align:center;max-width:680px;margin:0 auto 42px}
    .kicker{color:var(--brown);text-transform:uppercase;letter-spacing:2.2px;font-size:11px;font-weight:800}
    h2{font-family:Georgia,serif;color:var(--forest);font-size:clamp(32px,4vw,46px);line-height:1.15;margin:12px 0}
    .section-head p{color:var(--muted);margin:0}
    .about-grid{display:grid;grid-template-columns:.9fr 1.1fr;gap:60px;align-items:center}
    .about-visual{min-height:360px;border-radius:24px;background:linear-gradient(145deg,#d9c9a8,#b5a17a);position:relative;overflow:hidden;display:grid;place-items:center}
    .leaf-shape{position:absolute;width:230px;height:350px;background:linear-gradient(130deg,#71875b,#2f5639);border-radius:100% 0 100% 0;transform:rotate(35deg);opacity:.9}
    .leaf-shape:after{content:"";position:absolute;left:50%;top:8%;height:84%;width:2px;background:rgba(245,239,218,.55);transform:rotate(-12deg)}
    .mini-plate{position:absolute;width:205px;height:205px;border-radius:50%;background:radial-gradient(circle,#e8d8b9 0 55%,#b68d5d 56% 60%,#e8d8b9 61% 100%);box-shadow:0 20px 30px rgba(52,42,27,.25);bottom:28px;right:30px}
    .about-copy p{color:var(--muted)}
    .feature-list{display:grid;grid-template-columns:1fr 1fr;gap:15px;margin-top:25px}
    .feature{background:var(--white);border:1px solid var(--sand);padding:16px;border-radius:13px;font-size:14px;font-weight:700;color:var(--forest)}
    .feature span{display:block;font-size:20px;margin-bottom:6px}
    .products{background:#eee8d9}
    .product-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
    .product-card{background:var(--white);border:1px solid #e1d6c1;border-radius:18px;overflow:hidden;transition:.2s}
    .product-card:hover{transform:translateY(-5px);box-shadow:var(--shadow)}
    .product-art{height:190px;display:grid;place-items:center;background:linear-gradient(140deg,#e4d7bd,#c5b18d);position:relative;overflow:hidden}
    .product-art:before{content:"";width:150px;height:150px;border-radius:50%;background:radial-gradient(circle,#e8d9b9 0 54%,#b68d5d 55% 59%,#e9d9b7 60% 100%);box-shadow:0 15px 22px rgba(69,51,29,.2)}
    .product-art.bowl:before{width:150px;height:100px;border-radius:10px 10px 70px 70px;background:linear-gradient(#ead9b7,#c39a68);border:7px solid #a77d4e}
    .product-art.tray:before{width:190px;height:120px;border-radius:28px;background:radial-gradient(ellipse,#e7d6b5 0 65%,#b88e5c 66% 72%,#e7d6b5 73% 100%)}
    .product-info{padding:21px}
    .product-info h3{font-family:Georgia,serif;color:var(--forest);font-size:22px;margin:0 0 7px}
    .product-info p{color:var(--muted);font-size:14px;margin:0 0 16px}
    .text-link{font-size:13px;color:var(--brown);font-weight:800}
    .why-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
    .why-card{padding:25px;background:var(--white);border:1px solid var(--sand);border-radius:16px}
    .why-icon{width:44px;height:44px;border-radius:13px;background:#e7eadb;display:grid;place-items:center;font-size:21px;margin-bottom:15px}
    .why-card h3{font-family:Georgia,serif;color:var(--forest);font-size:21px;margin:0 0 7px}
    .why-card p{font-size:14px;color:var(--muted);margin:0}
    .cta{padding:0 0 82px}
    .cta-panel{background:var(--forest);border-radius:24px;padding:52px;display:flex;align-items:center;justify-content:space-between;gap:30px;color:white;overflow:hidden;position:relative}
    .cta-panel:after{content:"";position:absolute;width:270px;height:270px;border:1px solid rgba(255,255,255,.13);border-radius:50%;right:16%;top:-170px}
    .cta-panel h2{color:#f7f1e4;margin:0 0 10px}
    .cta-panel p{color:#dce3d6;margin:0;max-width:570px}
    .cta-panel .btn{background:#e9d9b9;color:var(--forest);border-color:#e9d9b9;white-space:nowrap;position:relative;z-index:1}
    .contact-grid{display:grid;grid-template-columns:1fr 1fr;gap:35px}
    .contact-card{background:var(--white);border:1px solid var(--sand);padding:28px;border-radius:18px}
    .contact-card h3{font-family:Georgia,serif;color:var(--forest);font-size:24px;margin:0 0 18px}
    .contact-row{display:flex;gap:13px;margin:17px 0;color:var(--muted);font-size:14px}
    .contact-row b{color:var(--forest);display:block}
    .contact-icon{width:38px;height:38px;border-radius:12px;background:#e7eadb;display:grid;place-items:center;flex:none}
    .contact-card p{color:var(--muted);font-size:14px}
    footer{background:#192d20;color:#e8eadf;padding:30px 0}
    .footer-inner{display:flex;justify-content:space-between;align-items:center;gap:18px;flex-wrap:wrap}
    footer small{color:#b9c4b5}
    .float-wa{position:fixed;right:20px;bottom:20px;z-index:20;background:#287c49;color:white;border-radius:999px;padding:14px 18px;box-shadow:0 8px 25px rgba(0,0,0,.2);font-weight:800;font-size:14px}
    @media(max-width:800px){
      .navlinks{display:none;position:absolute;left:0;right:0;top:78px;background:var(--cream);padding:20px;flex-direction:column;align-items:flex-start;border-bottom:1px solid var(--sand)}
      .navlinks.open{display:flex}.menu{display:block}.nav>.btn{display:none}
      .hero{padding:65px 0}.hero-grid,.about-grid,.contact-grid{grid-template-columns:1fr}
      .hero-art{min-height:290px}.about-grid{gap:30px}.product-grid,.why-grid{grid-template-columns:1fr 1fr}
      .cta-panel{padding:35px;align-items:flex-start;flex-direction:column}
    }
    @media(max-width:520px){
      .container{width:min(100% - 30px,1160px)}
      .topbar .container{justify-content:center;text-align:center}
      .trust-grid{grid-template-columns:1fr;gap:12px}
      section{padding:62px 0}.product-grid,.why-grid{grid-template-columns:1fr}
      .feature-list{grid-template-columns:1fr 1fr}
      .hero p{font-size:15px}.hero-art{min-height:250px}
      .cta-panel{padding:28px 23px}.float-wa{right:12px;bottom:12px}
    }
  </style>
</head>
<body>
  <div class="topbar"><div class="container"><span>Natural tableware • Areca leaf plates</span><span>Enquiries & orders: +91 63619 32136</span></div></div>
  <header>
    <div class="container nav">
      <a class="brand" href="#home" aria-label="LOKI TRADERS home"><span class="brand-mark">✦</span><span>LOKI TRADERS<small>ARECA LEAF PLATES</small></span></a>
      <nav class="navlinks" id="navlinks"><a href="#home">Home</a><a href="#about">About</a><a href="#products">Products</a><a href="#why-us">Why Us</a><a href="#contact">Contact</a></nav>
      <a class="btn" href="https://wa.me/916361932136?text=Hello%2C%20I%20am%20interested%20in%20your%20areca%20plates.%20Please%20share%20the%20price%20and%20details." target="_blank" rel="noopener">WhatsApp Us ↗</a>
      <button class="menu" aria-label="Open navigation" onclick="document.getElementById('navlinks').classList.toggle('open')">☰</button>
    </div>
  </header>

  <main>
    <section class="hero" id="home">
      <div class="container hero-grid">
        <div>
          <span class="eyebrow">A natural choice for serving</span>
          <h1>Bring nature<br>to your <em>table.</em></h1>
          <p>Discover areca leaf plates through LOKI TRADERS. We are dealers and traders focused on helping customers enquire about natural tableware and find the right options for their needs.</p>
          <div class="hero-actions">
            <a class="btn" href="#products">Explore Products ↓</a>
            <a class="btn outline" href="https://wa.me/916361932136?text=Hello%20LOKI%20TRADERS%2C%20I%20would%20like%20to%20make%20an%20enquiry." target="_blank" rel="noopener">Enquire on WhatsApp</a>
          </div>
        </div>
        <div class="hero-art" aria-label="Decorative illustration of natural areca leaf plates">
          <div class="plate-stack"><div class="plate second"></div><div class="plate third"></div><div class="plate"></div><div class="plate-center"></div></div>
          <div class="art-label">Simple • Natural • Thoughtful</div>
        </div>
      </div>
    </section>

    <div class="trustbar"><div class="container trust-grid">
      <div><strong>Areca Leaf Plates</strong>Natural tableware range</div>
      <div><strong>Dealer & Trader</strong>Product enquiries welcome</div>
      <div><strong>Direct Contact</strong>Connect with us on WhatsApp</div>
    </div></div>

    <section id="about">
      <div class="container about-grid">
        <div class="about-visual"><div class="leaf-shape"></div><div class="mini-plate"></div></div>
        <div class="about-copy">
          <span class="kicker">About our business</span>
          <h2>A thoughtful way to serve.</h2>
          <p><strong>LOKI TRADERS</strong> is an areca leaf plates dealer and trading business. We help customers enquire about areca leaf tableware for gatherings, food service and everyday occasions.</p>
          <p>Our focus is to make product enquiries straightforward, provide clear information and help customers connect with us for availability and pricing.</p>
          <div class="feature-list">
            <div class="feature"><span>🍃</span>Nature-inspired products</div>
            <div class="feature"><span>🤝</span>Customer-focused service</div>
            <div class="feature"><span>📦</span>Wholesale enquiries</div>
            <div class="feature"><span>💬</span>Easy WhatsApp contact</div>
          </div>
        </div>
      </div>
    </section>

    <section class="products" id="products">
      <div class="container">
        <div class="section-head"><span class="kicker">Product categories</span><h2>Explore our areca range</h2><p>Looking for a particular shape or size? Contact us to ask about current availability, sizes and pricing.</p></div>
        <div class="product-grid">
          <article class="product-card"><div class="product-art"></div><div class="product-info"><h3>Areca Leaf Plates</h3><p>Ask us about available plate sizes and styles for your requirements.</p><a class="text-link" href="https://wa.me/916361932136?text=Hello%2C%20please%20share%20details%20about%20areca%20leaf%20plates." target="_blank" rel="noopener">Enquire about plates ↗</a></div></article>
          <article class="product-card"><div class="product-art bowl"></div><div class="product-info"><h3>Areca Bowls</h3><p>Contact us to check whether bowl options are available in our range.</p><a class="text-link" href="https://wa.me/916361932136?text=Hello%2C%20I%20would%20like%20to%20ask%20about%20areca%20bowls." target="_blank" rel="noopener">Ask about bowls ↗</a></div></article>
          <article class="product-card"><div class="product-art tray"></div><div class="product-info"><h3>Serving Plates & Trays</h3><p>Tell us what you need and we can share the available options.</p><a class="text-link" href="https://wa.me/916361932136?text=Hello%2C%20please%20share%20your%20serving%20plate%20and%20tray%20options." target="_blank" rel="noopener">Enquire about trays ↗</a></div></article>
        </div>
      </div>
    </section>

    <section id="why-us">
      <div class="container">
        <div class="section-head"><span class="kicker">Why connect with us</span><h2>Clear, convenient service</h2><p>We make it easy to ask questions and discuss your product requirements directly.</p></div>
        <div class="why-grid">
          <article class="why-card"><div class="why-icon">🌿</div><h3>Natural product focus</h3><p>Areca leaf tableware is at the heart of our business.</p></article>
          <article class="why-card"><div class="why-icon">📋</div><h3>Product information</h3><p>Ask about sizes, designs, availability and pricing before ordering.</p></article>
          <article class="why-card"><div class="why-icon">💬</div><h3>Easy enquiries</h3><p>Reach LOKI TRADERS directly through WhatsApp for a simple conversation.</p></article>
        </div>
      </div>
    </section>

    <div class="container cta"><div class="cta-panel"><div><span class="eyebrow">Let's talk</span><h2>Need areca leaf plates?</h2><p>Share your requirement with us. Contact LOKI TRADERS for product details, availability and wholesale enquiries.</p></div><a class="btn" href="https://wa.me/916361932136?text=Hello%2C%20I%20am%20interested%20in%20areca%20leaf%20plates.%20Please%20contact%20me%20with%20details." target="_blank" rel="noopener">Chat on WhatsApp ↗</a></div></div>

    <section id="contact">
      <div class="container">
        <div class="section-head"><span class="kicker">Get in touch</span><h2>Contact LOKI TRADERS</h2><p>We welcome your questions and product enquiries.</p></div>
        <div class="contact-grid">
          <div class="contact-card"><h3>Business contact</h3>
            <div class="contact-row"><div class="contact-icon">📱</div><div><b>Phone / WhatsApp</b><a href="https://wa.me/916361932136" target="_blank" rel="noopener">+91 63619 32136</a></div></div>
            <div class="contact-row"><div class="contact-icon">📍</div><div><b>Business location</b><span>Bhadravathi, Shivamogga, Karnataka, India</span></div></div>
            <div class="contact-row"><div class="contact-icon">🕒</div><div><b>Business hours</b><span>Please contact us to confirm availability</span></div></div>
          </div>
          <div class="contact-card"><h3>Send an enquiry</h3><p>For product details, wholesale enquiries or pricing, message us directly. Include the product type and approximate quantity you are looking for.</p><a class="btn" href="https://wa.me/916361932136?text=Hello%20LOKI%20TRADERS%2C%0AI%20would%20like%20to%20make%20an%20enquiry.%0AProduct%3A%20%0AQuantity%3A%20%0APlease%20share%20the%20details." target="_blank" rel="noopener">Start WhatsApp Enquiry ↗</a></div>
        </div>
      </div>
    </section>
  </main>

  <footer><div class="container footer-inner"><div><strong>LOKI TRADERS</strong><br><small>Areca Leaf Plates • Dealer & Trader</small></div><small>© <span id="year"></span> LOKI TRADERS. All rights reserved.</small></div></footer>
  <a class="float-wa" href="https://wa.me/916361932136?text=Hello%20LOKI%20TRADERS%2C%20I%20am%20interested%20in%20your%20areca%20plates." target="_blank" rel="noopener">✆ WhatsApp</a>
  <script>document.getElementBy
