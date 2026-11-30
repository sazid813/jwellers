<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="SONAR MADINA GOLD HOUSE — মানসম্মত স্বর্ণালংকার ও আধুনিক ডিজাইন।">
  <title>SONAR MADINA — Fine Gold Jewellery</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Bengali:wght@400;500;600;700&display=swap" rel="stylesheet">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600;700&family=DM+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root{--gold:#d6ad63;--gold2:#f0d69b;--ink:#11110f;--muted:#a7a196;--cream:#f5f0e7}
    *{box-sizing:border-box;margin:0;padding:0}
    html{scroll-behavior:smooth}
    body{font-family:"DM Sans","Noto Sans Bengali",sans-serif;background:var(--ink);color:#f8f4ec}
    a{color:inherit;text-decoration:none}
    .announcement{text-align:center;background:var(--gold);color:#17140e;padding:9px 16px;font-size:11px;letter-spacing:2px;text-transform:uppercase}
    header{height:82px;padding:0 7%;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid #ffffff18;background:#11110ff2;position:sticky;top:0;z-index:10;backdrop-filter:blur(12px)}
    .logo{font-family:"Cormorant Garamond",serif;font-size:32px;letter-spacing:5px;color:var(--gold2);font-weight:600}
    .logo small{display:block;font:9px "DM Sans",sans-serif;letter-spacing:4px;text-align:center;color:#b7ad9b;margin-top:-5px}
    nav{display:flex;gap:32px;font-size:12px;letter-spacing:1px;color:#ddd5c8}
    nav a:hover,.text-link:hover{color:var(--gold2)}
    .header-cta{border:1px solid var(--gold);padding:12px 19px;color:var(--gold2);font-size:11px;letter-spacing:1.5px;text-transform:uppercase}
    .menu{display:none;background:none;border:0;color:var(--gold);font-size:25px}
    .hero{min-height:690px;display:grid;grid-template-columns:1fr 1fr;align-items:center;padding:70px 9%;gap:50px;position:relative;overflow:hidden;background:radial-gradient(ellipse at 78% 45%,#49391f55,transparent 48%),linear-gradient(110deg,#11110f 45%,#1c1913)}
    .eyebrow{color:var(--gold);font-size:11px;letter-spacing:4px;text-transform:uppercase;margin-bottom:22px}
    h1,h2,h3{font-family:"Cormorant Garamond",serif;font-weight:500}
    h1{font-size:clamp(54px,6.2vw,88px);line-height:.94;max-width:610px}
    h1 em{color:var(--gold2);font-weight:400}
    .hero-copy{color:#b9b2a6;line-height:1.9;font-size:14px;max-width:440px;margin:26px 0 34px}
    .btn{display:inline-block;background:var(--gold);color:#17140e;padding:16px 27px;font-size:11px;font-weight:700;letter-spacing:1.7px;text-transform:uppercase;transition:.25s}
    .btn:hover{background:var(--gold2);transform:translateY(-2px)}
    .outline-btn{display:inline-block;border:1px solid #8c7958;color:var(--gold2);padding:15px 25px;font-size:11px;letter-spacing:1.5px;text-transform:uppercase;margin-left:10px}
    .hero-visual{height:520px;position:relative;display:flex;align-items:center;justify-content:center}
    .hero-visual:before{content:"";position:absolute;width:390px;height:470px;border:1px solid #cba45b66;border-radius:48% 48% 4px 4px;transform:rotate(7deg)}
    .hero-visual img{width:min(100%,440px);height:490px;object-fit:cover;object-position:center;border-radius:48% 48% 4px 4px;filter:saturate(.8);position:relative;z-index:1}
    .seal{position:absolute;bottom:20px;left:0;background:#1d1a14;border:1px solid #9c7b42;border-radius:50%;width:104px;height:104px;display:grid;place-content:center;text-align:center;color:var(--gold2);font-family:"Cormorant Garamond",serif;font-size:17px;line-height:1.1;z-index:2}
    .seal span{font:8px "DM Sans",sans-serif;letter-spacing:2px;margin-top:5px}
    .trust{display:grid;grid-template-columns:repeat(3,1fr);border-top:1px solid #ffffff18;border-bottom:1px solid #ffffff18;padding:27px 9%;gap:20px;text-align:center}
    .trust strong{display:block;color:var(--gold2);font:22px "Cormorant Garamond",serif;margin-bottom:5px}
    .trust span{font-size:10px;color:#aaa397;letter-spacing:1.5px;text-transform:uppercase}
    section{padding:100px 9%}
    .section-head{text-align:center;margin-bottom:48px}
    .section-head h2{font-size:clamp(40px,5vw,58px)}
    .section-head p{font-size:13px;color:var(--muted);margin-top:12px}
    .categories{background:#f2ede4;color:#17140e}
    .category-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:18px}
    .category{position:relative;overflow:hidden;height:320px;background:#ddd}
    .category img{width:100%;height:100%;object-fit:cover;transition:transform .6s}
    .category:hover img{transform:scale(1.06)}
    .category:after{content:"";position:absolute;inset:45% 0 0;background:linear-gradient(transparent,#000b)}
    .category-label{position:absolute;z-index:1;bottom:22px;left:20px;color:white}
    .category-label h3{font-size:27px}
    .category-label span{font-size:9px;letter-spacing:2px;text-transform:uppercase;color:#e9d5ad}
    .products{background:#171612}
    .product-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:22px}
    .product-card{background:#211f19;padding:12px 12px 22px}
    .product-card img{width:100%;height:300px;object-fit:cover;background:#302a1e}
    .product-info{padding:17px 7px 0}
    .product-info small{color:var(--gold);font-size:9px;letter-spacing:2px;text-transform:uppercase}
    .product-info h3{font-size:25px;margin:7px 0}
    .product-info p{color:#a9a397;font-size:12px}
    .product-bottom{display:flex;justify-content:space-between;align-items:center;margin-top:18px}
    .price{color:var(--gold2);font-size:13px}
    .order{font-size:10px;letter-spacing:1px;border-bottom:1px solid var(--gold);padding-bottom:4px;color:var(--gold2)}
    .story{display:grid;grid-template-columns:1fr 1fr;gap:70px;align-items:center;background:#e9e1d4;color:#1a1711}
    .story img{width:100%;height:470px;object-fit:cover}
    .story h2{font-size:clamp(42px,5vw,62px);line-height:1}
    .story p{color:#696052;line-height:1.9;font-size:13px;margin:22px 0 28px}
    .story .eyebrow{color:#8b672b}
    .story .btn{background:#1b1914;color:var(--gold2)}
    .contact{text-align:center;background:radial-gradient(ellipse at center,#47371d55,transparent 65%),#11110f}
    .contact h2{font-size:clamp(42px,5vw,62px)}
    .contact p{color:#aaa397;max-width:500px;margin:15px auto 28px;font-size:13px;line-height:1.8}
    footer{padding:28px 9%;border-top:1px solid #ffffff18;display:flex;justify-content:space-between;gap:20px;flex-wrap:wrap;color:#948d81;font-size:10px;letter-spacing:1px}
    .wa{position:fixed;right:22px;bottom:22px;z-index:20;background:#25d366;color:#071b0d;padding:14px 18px;border-radius:30px;font-size:12px;font-weight:700;box-shadow:0 5px 25px #0006}
    @media(max-width:850px){nav{gap:16px}.hero{padding:55px 6%;gap:20px}.hero-visual{height:430px}.hero-visual img{height:400px}.hero-visual:before{height:390px;width:300px}section{padding:75px 6%}.category-grid{grid-template-columns:repeat(2,1fr)}.story{gap:35px}}
    @media(max-width:620px){header{height:70px;padding:0 5%}.menu{display:block}.header-cta{display:none}nav{display:none;position:absolute;top:70px;left:0;right:0;background:#171612;padding:22px;flex-direction:column;gap:22px}nav.open{display:flex}.hero{grid-template-columns:1fr;padding:60px 7% 45px;text-align:center}.hero-copy{margin:22px auto 28px}.hero-visual{height:380px}.hero-visual img{height:350px;width:85%}.hero-visual:before{height:335px;width:75%}.seal{left:5%;bottom:0;width:82px;height:82px;font-size:14px}.trust{padding:22px 5%;gap:8px}.trust strong{font-size:18px}.trust span{font-size:8px}.category-grid{gap:10px}.category{height:235px}.category-label{left:13px;bottom:15px}.category-label h3{font-size:22px}.product-grid{grid-template-columns:1fr 1fr;gap:12px}.product-card{padding:8px 8px 15px}.product-card img{height:190px}.product-info h3{font-size:20px}.product-info p{font-size:10px}.product-bottom{align-items:flex-start;gap:8px;flex-direction:column}.story{grid-template-columns:1fr;gap:30px}.story img{height:330px}.story-copy{order:-1}footer{justify-content:center;text-align:center}.outline-btn{margin:12px 0 0}}
  </style>
</head>
<body>
  <div class="announcement">Complimentary gift packaging on every order · Since 1998</div>
  <header>
    <a class="logo" href="#">SONAR MADINA<small>GOLD HOUSE</small></a>
    <nav id="nav"><a href="#home">হোম · HOME</a><a href="#collections">কালেকশন · COLLECTIONS</a><a href="#bestsellers">জনপ্রিয় · BESTSELLERS</a><a href="#about">আমাদের কথা · OUR STORY</a><a href="#contact">যোগাযোগ · CONTACT</a></nav>
    <a class="header-cta" href="#contact">দোকানে আসুন · VISIT</a>
    <button class="menu" aria-label="Toggle menu" onclick="document.getElementById('nav').classList.toggle('open')">☰</button>
  </header>

  <main>
    <section class="hero" id="home">
      <div>
        <div class="eyebrow">সোনার আভিজাত্য • The art of timeless elegance</div>
        <h1>আপনার গল্পে সোনার ছোঁয়া<br><em>Gold for every story.</em></h1>
        <p class="hero-copy">জীবনের বিশেষ মুহূর্তগুলোকে স্মরণীয় করে রাখতে আমাদের বাছাই করা স্বর্ণালংকার। Discover beautifully crafted gold jewellery for your most meaningful moments.</p>
        <a class="btn" href="#collections">কালেকশন দেখুন · Explore</a>
        <a class="outline-btn" href="#about">Our story</a>
      </div>
      <div class="hero-visual">
        <img src="https://images.unsplash.com/photo-1611652022419-a9419f74343d?auto=format&fit=crop&w=1000&q=85" alt="Elegant gold jewellery">
        <div class="seal">Made to<br>treasure<span>EST. 1998</span></div>
      </div>
    </section>

    <div class="trust">
      <div><strong>22K / 18K</strong><span>Gold purity options</span></div>
      <div><strong>Since 1998</strong><span>Crafted with heritage</span></div>
      <div><strong>Made for you</strong><span>Personalised service</span></div>
    </div>

    <section class="categories" id="collections">
      <div class="section-head"><div class="eyebrow">আপনার পছন্দের গয়না খুঁজে নিন · Find your forever piece</div><h2>আমাদের কালেকশন · Explore our collections</h2><p>প্রতিটি নকশায় আপনার নিজস্বতা · Every detail, a little expression of you.</p></div>
      <div class="category-grid">
        <a class="category" href="#bestsellers"><img src="https://images.unsplash.com/photo-1599643478518-a784e5dc4c8f?auto=format&fit=crop&w=700&q=85" alt="Gold necklaces"><div class="category-label"><h3>Necklaces</h3><span>কালেকশন দেখুন · Explore ↗</span></div></a>
        <a class="category" href="#bestsellers"><img src="https://images.unsplash.com/photo-1605100804763-247f67b3557e?auto=format&fit=crop&w=700&q=85" alt="Gold rings"><div class="category-label"><h3>Rings</h3><span>কালেকশন দেখুন · Explore ↗</span></div></a>
        <a class="category" href="#bestsellers"><img src="https://images.unsplash.com/photo-1617038220319-276d3cfab638?auto=format&fit=crop&w=700&q=85" alt="Gold earrings"><div class="category-label"><h3>Earrings</h3><span>কালেকশন দেখুন · Explore ↗</span></div></a>
        <a class="category" href="#bestsellers"><img src="https://images.unsplash.com/photo-1611591437281-460bfbe1220a?auto=format&fit=crop&w=700&q=85" alt="Gold bracelet"><div class="category-label"><h3>Bracelets</h3><span>কালেকশন দেখুন · Explore ↗</span></div></a>
      </div>
    </section>

    <section class="products" id="bestsellers">
      <div class="section-head"><div class="eyebrow">ভালোবাসায় বাছাই করা · Chosen with love</div><h2>জনপ্রিয় কালেকশন · Customer favourites</h2><p>জীবনের প্রতিটি স্মরণীয় অধ্যায়ের জন্য সুন্দর গয়না।</p></div>
      <div class="product-grid">
        <article class="product-card"><img src="https://images.unsplash.com/photo-1599643477877-530eb83abc8e?auto=format&fit=crop&w=700&q=85" alt="Classic gold necklace"><div class="product-info"><small>Necklace · 22K</small><h3>The Heirloom</h3><p>Classic craftsmanship, modern grace.</p><div class="product-bottom"><span class="price">Price on request</span><a class="order" href="#contact">ENQUIRE ↗</a></div></div></article>
        <article class="product-card"><img src="https://images.unsplash.com/photo-1605100804763-247f67b3557e?auto=format&fit=crop&w=700&q=85" alt="Elegant gold ring"><div class="product-info"><small>Ring · 18K</small><h3>Golden Promise</h3><p>A little sparkle, a lasting memory.</p><div class="product-bottom"><span class="price">Price on request</span><a class="order" href="#contact">ENQUIRE ↗</a></div></div></article>
        <article class="product-card"><img src="https://images.unsplash.com/photo-1617038220319-276d3cfab638?auto=format&fit=crop&w=700&q=85" alt="Gold earrings"><div class="product-info"><small>Earrings · 22K</small><h3>The Lumière</h3><p>Understated elegance for every day.</p><div class="product-bottom"><span class="price">Price on request</span><a class="order" href="#contact">ENQUIRE ↗</a></div></div></article>
      </div>
    </section>

    <section class="story" id="about">
      <img src="https://images.unsplash.com/photo-1617038260897-41a1f14a8ca0?auto=format&fit=crop&w=1000&q=85" alt="Jewellery artisan crafting a gold piece">
      <div class="story-copy"><div class="eyebrow">নিখুঁত কারুকাজের ঐতিহ্য · A legacy of craftsmanship</div><h2>শুধু গয়না নয়, আপনার গল্পের অংশ।</h2><p>SONAR MADINA GOLD HOUSE-এ আমরা বিশ্বাস করি, প্রতিটি গয়নার সঙ্গে জড়িয়ে থাকে স্মৃতি ও আবেগ। ঐতিহ্য ও নিপুণ কারুকাজে তৈরি প্রতিটি গয়না হয়ে উঠুক আপনার জীবনের গল্পের অংশ।</p><a class="btn" href="#contact">আমাদের সম্পর্কে জানুন · Our story</a></div>
    </section>

    <section class="contact" id="contact">
      <div class="eyebrow">আপনার জন্য বিশেষ আয়োজন · A personal experience awaits</div>
      <h2>আপনার পছন্দের গয়না খুঁজে নিন।</h2>
      <p>গয়না দেখতে, দাম জানতে বা কাস্টম ডিজাইনের জন্য আমাদের সঙ্গে যোগাযোগ করুন। Visit us or chat with our team for product details and personal assistance.</p>
      <a class="btn" href="https://wa.me/880162572948?text=Hello%2C%20I%20would%20like%20to%20know%20about%20your%20jewellery%20collection." target="_blank" rel="noopener">হোয়াটসঅ্যাপে যোগাযোগ করুন · WhatsApp</a>
    </section>
  </main>

  <footer><span>© 2026 SONAR MADINA GOLD HOUSE. ALL RIGHTS RESERVED.</span><span>CRAFTED WITH CARE · MADE TO LAST</span></footer>
  <a class="wa" href="https://wa.me/880162572948" target="_blank" rel="noopener">WhatsApp-এ কথা বলুন ↗</a>
</body>
</html># jwellers
