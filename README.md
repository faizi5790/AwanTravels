<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
  <title>Awans Travel and Tours | Umrah, UAE, Baku & SE Asia Experts</title>
  <!-- Google Fonts & Font Awesome CDN -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,500;14..32,600;14..32,700;14..32,800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Inter', sans-serif;
      background-color: #ffffff;
      color: #1e2a41;
      line-height: 1.5;
      scroll-behavior: smooth;
    }

    .container {
      max-width: 1280px;
      margin: 0 auto;
      padding: 0 28px;
    }

    /* modern navbar */
    .navbar {
      background: rgba(255, 255, 255, 0.98);
      backdrop-filter: blur(6px);
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.02), 0 1px 0 rgba(0,0,0,0.05);
      position: sticky;
      top: 0;
      z-index: 100;
    }
    .nav-container {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      padding: 12px 28px;
      max-width: 1360px;
      margin: 0 auto;
    }
    .logo-area {
      display: flex;
      align-items: center;
      gap: 12px;
    }
    .logo-img {
      height: 52px;
      width: auto;
      object-fit: contain;
      filter: drop-shadow(0 2px 4px rgba(0,0,0,0.05));
    }
    .logo-text {
      font-size: 1.55rem;
      font-weight: 800;
      letter-spacing: -0.4px;
      background: linear-gradient(135deg, #0b4f5e, #e67e22);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }
    .nav-links {
      display: flex;
      gap: 36px;
      list-style: none;
    }
    .nav-links a {
      text-decoration: none;
      font-weight: 600;
      color: #1e2a41;
      transition: 0.2s;
      font-size: 1rem;
    }
    .nav-links a:hover {
      color: #e67e22;
    }
    @media (max-width: 760px) {
      .nav-container {
        flex-direction: column;
        gap: 14px;
        padding: 12px 20px;
      }
      .nav-links {
        gap: 28px;
        flex-wrap: wrap;
        justify-content: center;
      }
    }

    /* hero */
    .hero {
      background: linear-gradient(105deg, rgba(0, 0, 0, 0.55) 0%, rgba(0, 0, 0, 0.65) 100%), url('https://images.unsplash.com/photo-1583417319070-4a69db38a482?w=1600&h=800&fit=crop') center/cover no-repeat;
      min-height: 88vh;
      display: flex;
      align-items: center;
      text-align: center;
    }
    .hero-content {
      max-width: 820px;
      margin: 0 auto;
    }
    .hero-content h1 {
      font-size: 3.4rem;
      font-weight: 800;
      margin-bottom: 1rem;
      letter-spacing: -0.02em;
      background: linear-gradient(to right, #fff, #ffe1b9);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }
    .hero-content p {
      font-size: 1.25rem;
      margin-bottom: 2rem;
      opacity: 0.96;
      font-weight: 400;
      color: #fef6e6;
    }
    .hero-buttons {
      display: flex;
      justify-content: center;
      gap: 16px;
      margin-top: 24px;
    }
    .btn-primary {
      background: #e67e22;
      color: white;
      border: none;
      padding: 14px 36px;
      font-weight: 700;
      font-size: 1rem;
      border-radius: 60px;
      cursor: pointer;
      transition: 0.25s ease;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      text-decoration: none;
      box-shadow: 0 8px 18px rgba(0,0,0,0.15);
    }
    .btn-primary:hover {
      background: #cf711f;
      transform: translateY(-3px);
      box-shadow: 0 14px 24px rgba(0,0,0,0.2);
    }
    .btn-outline {
      background: transparent;
      border: 2px solid white;
      color: white;
      padding: 12px 30px;
      border-radius: 60px;
      font-weight: 600;
      transition: 0.2s;
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      gap: 8px;
    }
    .btn-outline:hover {
      background: white;
      color: #e67e22;
      border-color: white;
    }
    @media (max-width: 580px) {
      .hero-buttons { flex-direction: column; gap: 14px; align-items: center; }
      .hero-content h1 { font-size: 2.3rem; }
    }

    /* stats */
    .stats {
      background: #fef9f2;
      padding: 44px 0;
      border-bottom: 1px solid #ffe1c4;
    }
    .stats-grid {
      display: flex;
      justify-content: center;
      gap: 70px;
      flex-wrap: wrap;
      text-align: center;
    }
    .stat-item h3 {
      font-size: 2.6rem;
      font-weight: 800;
      color: #e67e22;
      margin-bottom: 8px;
    }
    .stat-item p {
      font-size: 1rem;
      font-weight: 600;
      color: #2c3e50;
      letter-spacing: -0.2px;
    }

    .section-title {
      font-size: 2.3rem;
      font-weight: 800;
      text-align: center;
      margin-bottom: 48px;
      color: #1e2a41;
      position: relative;
    }
    .section-title:after {
      content: '';
      width: 80px;
      height: 4px;
      background: #e67e22;
      display: block;
      margin: 14px auto 0;
      border-radius: 4px;
    }

    /* packages grid */
    .packages-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 34px;
      margin: 30px 0 20px;
    }
    .package-card {
      background: white;
      border-radius: 32px;
      overflow: hidden;
      box-shadow: 0 20px 32px -12px rgba(0, 0, 0, 0.08);
      transition: all 0.3s cubic-bezier(0.2, 0, 0, 1);
      border: 1px solid rgba(230, 126, 34, 0.12);
    }
    .package-card:hover {
      transform: translateY(-8px);
      box-shadow: 0 28px 40px -16px rgba(0, 0, 0, 0.2);
      border-color: rgba(230, 126, 34, 0.3);
    }
    .package-card img {
      width: 100%;
      height: 220px;
      object-fit: cover;
      transition: transform 0.4s;
    }
    .package-card:hover img {
      transform: scale(1.02);
    }
    .card-content {
      padding: 22px 22px 26px;
    }
    .card-content h3 {
      font-size: 1.55rem;
      font-weight: 700;
      margin-bottom: 10px;
    }
    .details {
      display: flex;
      justify-content: space-between;
      margin: 14px 0 8px;
      color: #5a6e85;
      font-size: 0.9rem;
      font-weight: 500;
    }
    .btn-book {
      background: #0f4c5c;
      color: white;
      border: none;
      padding: 12px 0;
      width: 100%;
      border-radius: 44px;
      font-weight: 700;
      font-size: 0.95rem;
      cursor: pointer;
      transition: 0.2s;
      margin-top: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
    }
    .btn-book:hover {
      background: #0a3e4b;
      transform: scale(0.98);
    }

    /* features */
    .features {
      background: #fefaf5;
      padding: 70px 0;
      margin: 50px 0 20px;
    }
    .features-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 48px;
      text-align: center;
    }
    .feature-item i {
      font-size: 3rem;
      color: #e67e22;
      margin-bottom: 20px;
    }
    .feature-item h4 {
      font-size: 1.45rem;
      margin-bottom: 12px;
      font-weight: 700;
    }

    /* testimonials */
    .testimonials {
      padding: 60px 0 40px;
    }
    .testimonial-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
      gap: 32px;
    }
    .testimonial-card {
      background: #ffffff;
      border-radius: 36px;
      padding: 28px 26px;
      box-shadow: 0 12px 28px rgba(0, 0, 0, 0.04);
      border: 1px solid #f0e6db;
      transition: 0.2s;
    }
    .stars {
      color: #f5b042;
      margin-bottom: 18px;
      font-size: 1rem;
    }
    .testimonial-card p {
      font-style: normal;
      font-weight: 450;
      color: #2c3e50;
      margin-bottom: 24px;
      line-height: 1.5;
    }
    .client {
      font-weight: 700;
      display: flex;
      align-items: center;
      gap: 12px;
      font-size: 1rem;
    }
    .client i {
      font-size: 2rem;
      color: #0f4c5c;
    }

    /* contact */
    .contact-section {
      background: #ffffff;
      padding: 70px 0 90px;
    }
    .form-wrapper {
      max-width: 760px;
      margin: 0 auto;
      background: #fef9f2;
      padding: 44px 44px;
      border-radius: 56px;
      box-shadow: 0 20px 38px rgba(0, 0, 0, 0.05);
    }
    .form-group {
      margin-bottom: 24px;
    }
    .form-group input, .form-group select, .form-group textarea {
      width: 100%;
      padding: 15px 20px;
      border: 1px solid #e2dcd2;
      border-radius: 48px;
      font-family: inherit;
      font-size: 1rem;
      background: white;
      transition: 0.2s;
    }
    .form-group input:focus, .form-group select:focus, .form-group textarea:focus {
      outline: none;
      border-color: #e67e22;
      box-shadow: 0 0 0 4px rgba(230, 126, 34, 0.15);
    }
    .form-group label {
      font-weight: 700;
      margin-bottom: 8px;
      display: block;
      color: #1e2a41;
    }
    .btn-submit {
      background: #0f4c5c;
      color: white;
      width: 100%;
      padding: 15px;
      font-size: 1.1rem;
      font-weight: 800;
      border: none;
      border-radius: 60px;
      cursor: pointer;
      transition: 0.2s;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
    }
    .btn-submit:hover {
      background: #0a3f4d;
      transform: translateY(-2px);
    }
    .form-status {
      margin-top: 18px;
      text-align: center;
      font-weight: 500;
      font-size: 0.9rem;
    }

    /* footer */
    footer {
      background: #0a2c33;
      color: #e2f0f2;
      padding: 52px 0 28px;
    }
    .footer-content {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 40px;
      margin-bottom: 38px;
    }
    .footer-col {
      flex: 1;
      min-width: 210px;
    }
    .footer-col h4 {
      color: #ffd8b5;
      margin-bottom: 18px;
      font-size: 1.25rem;
    }
    .footer-col p, .footer-col a {
      color: #cde3e8;
      text-decoration: none;
      line-height: 1.6;
      display: block;
      margin-bottom: 8px;
      transition: 0.2s;
    }
    .footer-col a:hover {
      color: #e67e22;
    }
    .social-icons a {
      text-decoration: none;
      color: #d7e9ef;
    }
    .social-icons i {
      font-size: 1.8rem;
      margin-right: 20px;
      cursor: pointer;
      transition: 0.2s;
    }
    .social-icons i:hover {
      color: #e67e22;
      transform: scale(1.05);
    }
    .copyright {
      text-align: center;
      border-top: 1px solid #235b64;
      padding-top: 28px;
      font-size: 0.85rem;
    }
    @media (max-width: 640px) {
      .form-wrapper { padding: 28px 20px; }
      .section-title { font-size: 1.9rem; }
      .stat-item h3 { font-size: 2rem; }
      .stats-grid { gap: 32px; }
    }
  </style>
</head>
<body>

<nav class="navbar">
  <div class="nav-container">
    <div class="logo-area">
      <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Ccircle cx='50' cy='50' r='45' fill='%230f4c5c'/%3E%3Ctext x='50' y='70' font-size='48' text-anchor='middle' fill='%23e67e22' font-family='monospace'%3EA%3C/text%3E%3C/svg%3E" alt="Awans Travel Logo" class="logo-img" style="border-radius: 50%; background: white; padding: 4px;">
      <div class="logo-text">Awans Travel and Tours</div>
    </div>
    <ul class="nav-links">
      <li><a href="#home">Home</a></li>
      <li><a href="#packages">Packages</a></li>
      <li><a href="#contact">Inquiry</a></li>
    </ul>
  </div>
</nav>

<section id="home" class="hero">
  <div class="container">
    <div class="hero-content">
      <h1>Awans Travel & Tours</h1>
      <p>Your gateway to sacred journeys & luxury escapes — Umrah, UAE, Baku & South East Asia. Trusted service, seamless visas, lifetime memories.</p>
      <div class="hero-buttons">
        <a href="#packages" class="btn-primary"><i class="fas fa-map-marked-alt"></i> View packages</a>
        <a href="#contact" class="btn-outline"><i class="fas fa-comment-dots"></i> Request a quote</a>
      </div>
    </div>
  </div>
</section>

<!-- Stats Section -->
<div class="stats">
  <div class="container">
    <div class="stats-grid">
      <div class="stat-item"><h3>1+</h3><p>Years Excellence</p></div>
      <div class="stat-item"><h3>250+</h3><p>Happy Travelers</p></div>
      <div class="stat-item"><h3>1</h3><p>Branch (Phularwan)</p></div>
    </div>
  </div>
</div>

<section id="packages" class="container" style="padding: 70px 0 40px;">
  <h2 class="section-title">✨ Our Signature Packages</h2>
  <div class="packages-grid">
    
    <!-- Umrah 15 Days -->
    <div class="package-card" data-pkg="Umrah Package - 15 Days">
      <img src="https://images.unsplash.com/photo-1580418827493-f2b22c0a76cb?w=600&h=400&fit=crop" alt="Holy Kaaba view" loading="lazy">
      <div class="card-content">
        <h3>Umrah Package – 15 Days</h3>
        <div class="details"><span><i class="far fa-calendar-alt"></i> 15D / 14N</span><span><i class="fas fa-hotel"></i> 5* Hotels + Ziyarat</span></div>
        <button class="btn-book book-now-btn"><i class="fas fa-kaaba"></i> Request Quote</button>
      </div>
    </div>
    
    <!-- Umrah 21 Days -->
    <div class="package-card" data-pkg="Umrah Package - 21 Days">
      <img src="https://images.unsplash.com/photo-1591604129939-f1efa4d9f7fa?w=600&h=400&fit=crop" alt="Masjid Al Nabawi courtyard" loading="lazy">
      <div class="card-content">
        <h3>Umrah Package – 21 Days</h3>
        <div class="details"><span><i class="far fa-clock"></i> 21 Days / 20 Nights</span><span><i class="fas fa-mosque"></i> VIP transfer</span></div>
        <button class="btn-book book-now-btn"><i class="fas fa-hand-sparkles"></i> Request Quote</button>
      </div>
    </div>

    <!-- Thailand Getaway -->
    <div class="package-card" data-pkg="Thailand Getaway">
      <img src="https://images.unsplash.com/photo-1552465011-b4e21bf6e79a?w=600&h=400&fit=crop" alt="Longtail boat Thailand" loading="lazy">
      <div class="card-content">
        <h3>Thailand Getaway</h3>
        <div class="details"><span><i class="fas fa-map-marker-alt"></i> Bangkok & Phuket</span><span><i class="fas fa-shuttle-van"></i> Tours Incl.</span></div>
        <button class="btn-book book-now-btn"><i class="fas fa-palmtree"></i> Request Quote</button>
      </div>
    </div>

    <!-- Malaysia Wonders -->
    <div class="package-card" data-pkg="Malaysia Wonders">
      <img src="https://images.unsplash.com/photo-1518509562904-e7ef99cdcc86?w=600&h=400&fit=crop" alt="Petronas Towers and skyline" loading="lazy">
      <div class="card-content">
        <h3>Malaysia Wonders</h3>
        <div class="details"><span><i class="fas fa-city"></i> Kuala Lumpur</span><span><i class="fas fa-cloud-sun"></i> Genting High.</span></div>
        <button class="btn-book book-now-btn"><i class="fas fa-archway"></i> Request Quote</button>
      </div>
    </div>

    <!-- Singapore -->
    <div class="package-card" data-pkg="Singapore City Tech">
      <img src="https://images.unsplash.com/photo-1525596662741-e94ff9f26de1?w=600&h=400&fit=crop" alt="Singapore Marina Bay Sands" loading="lazy">
      <div class="card-content">
        <h3>Singapore City Tech</h3>
        <div class="details"><span><i class="fas fa-fish"></i> Sentosa Island</span><span><i class="fas fa-tree"></i> Gardens by Bay</span></div>
        <button class="btn-book book-now-btn"><i class="fas fa-landmark"></i> Request Quote</button>
      </div>
    </div>

    <!-- Philippine Tropical -->
    <div class="package-card" data-pkg="Philippine Tropical">
      <img src="https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=600&h=400&fit=crop" alt="Palawan island beach" loading="lazy">
      <div class="card-content">
        <h3>Philippine Tropical</h3>
        <div class="details"><span><i class="fas fa-umbrella-beach"></i> Manila & Palawan</span><span><i class="fas fa-ship"></i> Island Hopping</span></div>
        <button class="btn-book book-now-btn"><i class="fas fa-sun"></i> Request Quote</button>
      </div>
    </div>
    
    <!-- UAE Luxury -->
    <div class="package-card" data-pkg="UAE Luxury Escape">
      <img src="https://images.unsplash.com/photo-1512453979798-5ea266f8880c?w=600&h=400&fit=crop" alt="Burj Khalifa Dubai" loading="lazy">
      <div class="card-content">
        <h3>UAE Luxury Escape</h3>
        <div class="details"><span><i class="fas fa-umbrella-beach"></i> 5D / 4N</span><span><i class="fas fa-dune"></i> Desert safari</span></div>
        <button class="btn-book book-now-btn"><i class="fas fa-building"></i> Request Quote</button>
      </div>
    </div>
    
    <!-- Baku Discovery -->
    <div class="package-card" data-pkg="Baku Discovery">
      <img src="https://images.pexels.com/photos/2913847/pexels-photo-2913847.jpeg?auto=compress&cs=tinysrgb&w=600&h=400&fit=crop" alt="Baku Flame Towers at night" loading="lazy">
      <div class="card-content">
        <h3>Baku Discovery</h3>
        <div class="details"><span><i class="far fa-clock"></i> 4D / 3N</span><span><i class="fas fa-fire"></i> Mud volcanoes</span></div>
        <button class="btn-book book-now-btn"><i class="fas fa-globe-asia"></i> Request Quote</button>
      </div>
    </div>
  </div>
</section>

<div class="features">
  <div class="container">
    <h2 class="section-title">Why Choose Awans Travel</h2>
    <div class="features-grid">
      <div class="feature-item"><i class="fas fa-hands-helping"></i><h4>Umrah Specialists</h4><p>Visa, spiritual guidance & seamless Makkah/Madinah logistics.</p></div>
      <div class="feature-item"><i class="fas fa-passport"></i><h4>Hassle‑free Visas</h4><p>UAE, SE Asia & Azerbaijan visas, documents handled with care.</p></div>
      <div class="feature-item"><i class="fas fa-headset"></i><h4>24/7 Support</h4><p>Dedicated travel experts before & during your journey.</p></div>
    </div>
  </div>
</div>

<div class="testimonials container">
  <h2 class="section-title">Traveler's Stories</h2>
  <div class="testimonial-grid">
    <div class="testimonial-card"><div class="stars"><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i></div><p>"Umrah 15 days was beyond expectations – everything was perfectly organized. Awans team took care of every detail."</p><div class="client"><i class="fas fa-user-circle"></i> Fatima & Ahmed</div></div>
    <div class="testimonial-card"><div class="stars"><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star-half-alt"></i></div><p>"UAE package was incredible: Burj Khalifa, desert safari & amazing 5-star stay. Great value and hospitality!"</p><div class="client"><i class="fas fa-user-circle"></i> Sarah Johnson</div></div>
    <div class="testimonial-card"><div class="stars"><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i></div><p>"Baku discovery exceeded all hopes – Flame Towers, old city, and perfect coordination. Highly recommend!"</p><div class="client"><i class="fas fa-user-circle"></i> The Williams Family</div></div>
  </div>
</div>

<section id="contact" class="contact-section">
  <div class="container">
    <h2 class="section-title">Plan Your Journey</h2>
    <div class="form-wrapper">
      <!-- Netlify-ready form: data-netlify + hidden _form-name -->
      <form id="travel-inquiry-form" method="POST" data-netlify="true" name="travel-inquiry-form">
        <input type="hidden" name="_form-name" value="travel-inquiry-form">
        <div class="form-group">
          <label>Full name *</label>
          <input type="text" id="fullname" name="fullname" placeholder="Your name" required>
        </div>
        <div class="form-group">
          <label>Email address *</label>
          <input type="email" id="email" name="email" placeholder="hello@example.com" required>
        </div>
        <div class="form-group">
          <label>Select your package</label>
          <select id="package-select" name="package">
            <option value="Umrah Package - 15 Days">Umrah Package – 15 Days (Makkah+Madinah)</option>
            <option value="Umrah Package - 21 Days">Umrah Package – 21 Days Extended</option>
            <option value="Thailand Getaway">Thailand Getaway (Bangkok & Phuket)</option>
            <option value="Malaysia Wonders">Malaysia Wonders (Kuala Lumpur)</option>
            <option value="Singapore City Tech">Singapore City Tech (Marina Bay)</option>
            <option value="Philippine Tropical">Philippine Tropical (Palawan & Manila)</option>
            <option value="UAE Luxury Escape">UAE Luxury Escape (Dubai, Abu Dhabi)</option>
            <option value="Baku Discovery">Baku Discovery (Azerbaijan)</option>
            <option value="Custom trip">Custom / Combined itinerary</option>
          </select>
        </div>
        <div class="form-group">
          <label>Preferred travel date</label>
          <input type="date" id="travel-date" name="travel_date">
        </div>
        <div class="form-group">
          <label>Special requests / message</label>
          <textarea rows="3" id="message" name="message" placeholder="Group size, room preferences, add-ons..."></textarea>
        </div>
        <button type="submit" class="btn-submit" id="submitBtn"><i class="fas fa-paper-plane"></i> Send inquiry</button>
        <div id="form-status" class="form-status"></div>
        <p style="font-size: 0.75rem; margin-top: 18px; text-align: center;">📞 A travel expert will contact you within 12 hours.</p>
      </form>
    </div>
  </div>
</section>

<footer>
  <div class="container">
    <div class="footer-content">
      <div class="footer-col">
        <h4>Awans Travel and Tours</h4>
        <p>Near Gondal Chowk, Bhera-Salam Road<br>Phularwan, Sargodha, Punjab, Pakistan</p>
        <p><i class="fas fa-envelope"></i> <a href="mailto:awanstravelandtours07@gmail.com">awanstravelandtours07@gmail.com</a></p>
      </div>
      <div class="footer-col">
        <h4>Contact</h4>
        <p><i class="fas fa-phone-alt"></i> <a href="tel:+923100072906">Muhammad Imran: +92 310 0072906</a></p>
        <p><i class="fas fa-phone-alt"></i> <a href="tel:+923073395802">Muhammad Hasnain: +92 307 3395802</a></p>
        <p><i class="fas fa-phone-alt"></i> <a href="tel:+923186087917">Muhammad Faizan: +92 318 6087917</a></p>
      </div>
      <div class="footer-col">
        <h4>Follow Us</h4>
        <div class="social-icons">
          <a href="https://www.instagram.com/awansrtravelandtours/?hl=en" target="_blank" rel="noopener noreferrer"><i class="fab fa-instagram"></i></a>
          <a href="#" target="_blank" rel="noopener noreferrer"><i class="fab fa-facebook"></i></a>
          <a href="#" target="_blank" rel="noopener noreferrer"><i class="fab fa-x-twitter"></i></a>
        </div>
        <p style="margin-top: 14px;">🏆 1+ Years Excellence | 250+ Travelers</p>
      </div>
    </div>
    <div class="copyright">
      <p>© <span id="current-year"></span> Awans Travel and Tours — Trusted travel partner. All rights reserved.</p>
    </div>
  </div>
</footer>

<script>
  (function() {
    document.getElementById('current-year').innerText = new Date().getFullYear();

    const bookButtons = document.querySelectorAll('.book-now-btn');
    const packageSelect = document.getElementById('package-select');
    const contactSection = document.getElementById('contact');

    function setPackageAndScroll(packageName) {
      if (packageSelect) {
        let matched = false;
        for (let i = 0; i < packageSelect.options.length; i++) {
          if (packageSelect.options[i].value === packageName) {
            packageSelect.selectedIndex = i;
            matched = true;
            break;
          }
        }
        if (!matched && packageName.includes('Umrah')) packageSelect.value = "Umrah Package - 15 Days";
        else if (!matched) packageSelect.value = "Custom trip";
      }
      if (contactSection) {
        contactSection.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
      setTimeout(() => {
        alert(`✨ "${packageName}" selected! Fill the form and our travel expert will contact you.`);
      }, 100);
    }

    bookButtons.forEach(btn => {
      btn.addEventListener('click', (e) => {
        e.preventDefault();
        const card = btn.closest('.package-card');
        let pkgTitle = card?.querySelector('.card-content h3')?.innerText.trim() || '';
        if (pkgTitle === "Umrah Package – 15 Days") pkgTitle = "Umrah Package - 15 Days";
        else if (pkgTitle === "Umrah Package – 21 Days") pkgTitle = "Umrah Package - 21 Days";
        else if (pkgTitle === "UAE Luxury Escape") pkgTitle = "UAE Luxury Escape";
        else if (pkgTitle === "Baku Discovery") pkgTitle = "Baku Discovery";
        else if (pkgTitle === "Thailand Getaway") pkgTitle = "Thailand Getaway";
        else if (pkgTitle === "Malaysia Wonders") pkgTitle = "Malaysia Wonders";
        else if (pkgTitle === "Singapore City Tech") pkgTitle = "Singapore City Tech";
        else if (pkgTitle === "Philippine Tropical") pkgTitle = "Philippine Tropical";
        if (pkgTitle) setPackageAndScroll(pkgTitle);
        else setPackageAndScroll("Custom trip");
      });
    });

    const inquiryForm = document.getElementById('travel-inquiry-form');
    const formStatusDiv = document.getElementById('form-status');
    const submitBtn = document.getElementById('submitBtn');

    if (inquiryForm) {
      inquiryForm.addEventListener('submit', async function(e) {
        e.preventDefault();
        
        const name = document.getElementById('fullname')?.value.trim();
        const email = document.getElementById('email')?.value.trim();
        
        if (!name || !email) {
          formStatusDiv.innerHTML = '<span style="color:#c0392b;">❌ Please enter your name and email address.</span>';
          setTimeout(() => { formStatusDiv.innerHTML = ''; }, 3000);
          return;
        }
        if (!email.includes('@') || !email.includes('.')) {
          formStatusDiv.innerHTML = '<span style="color:#c0392b;">📧 Please enter a valid email address (e.g., name@domain.com).</span>';
          setTimeout(() => { formStatusDiv.innerHTML = ''; }, 3000);
          return;
        }

        // Prepare form data for Netlify submission (AJAX)
        const formData = new FormData(inquiryForm);
        
        try {
          submitBtn.disabled = true;
          submitBtn.innerHTML = '<i class="fas fa-spinner fa-pulse"></i> Sending...';
          
          const response = await fetch('/', {
            method: 'POST',
            body: formData
          });
          
          if (response.ok) {
            formStatusDiv.innerHTML = '<span style="color:#2e7d32;">✅ Thank you! Your inquiry has been sent. We’ll reply within 12 hours.</span>';
            inquiryForm.reset();
            setTimeout(() => {
              formStatusDiv.innerHTML = '';
            }, 5000);
          } else {
            throw new Error('Netlify submission failed');
          }
        } catch (error) {
          console.warn('Fallback: form error', error);
          formStatusDiv.innerHTML = '<span style="color:#c0392b;">⚠️ Temporary issue. Please email us directly or call. We apologize.</span>';
          setTimeout(() => { formStatusDiv.innerHTML = ''; }, 4000);
        } finally {
          submitBtn.disabled = false;
          submitBtn.innerHTML = '<i class="fas fa-paper-plane"></i> Send inquiry';
        }
      });
    }

    // smooth scroll for all anchor links
    document.querySelectorAll('.nav-links a, a[href="#packages"], a[href="#contact"], a[href="#home"]').forEach(link => {
      link.addEventListener('click', function(e) {
        const hash = this.getAttribute('href');
        if (hash && hash.startsWith('#')) {
          e.preventDefault();
          const targetId = hash.substring(1);
          const target = document.getElementById(targetId);
          if (target) target.scrollIntoView({ behavior: 'smooth' });
          else if (targetId === 'home') window.scrollTo({ top: 0, behavior: 'smooth' });
        }
      });
    });
  })();
</script>
</body>
</html>
