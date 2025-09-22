<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mobile Clinic - Mobile Repair Shop</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background: #f9f9f9;
      color: #333;
    }
    header {
      background: #0b3d91;
      color: #fff;
      padding: 20px;
      text-align: center;
    }
    header h1 {
      margin: 0;
      font-size: 2.5rem;
    }
    nav {
      margin-top: 10px;
    }
    nav a {
      color: #fff;
      margin: 0 15px;
      text-decoration: none;
      font-weight: bold;
    }
    nav a:hover {
      text-decoration: underline;
    }
    section {
      padding: 50px 20px;
      max-width: 1100px;
      margin: auto;
    }
    .services, .about, .pricing, .reviews, .contact {
      margin-bottom: 50px;
    }
    .services h2, .about h2, .pricing h2, .reviews h2, .contact h2 {
      color: #0b3d91;
      margin-bottom: 20px;
    }
    .service-box {
      background: #fff;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0px 3px 8px rgba(0,0,0,0.1);
      margin-bottom: 20px;
    }
    .pricing-table {
      display: flex;
      gap: 20px;
      flex-wrap: wrap;
    }
    .price-card {
      flex: 1;
      min-width: 250px;
      background: #fff;
      padding: 20px;
      border-radius: 10px;
      text-align: center;
      box-shadow: 0px 3px 8px rgba(0,0,0,0.1);
    }
    .price-card h3 {
      margin-bottom: 10px;
      color: #0b3d91;
    }
    .price-card p {
      font-size: 1.2rem;
      font-weight: bold;
    }
    .btn {
      display: inline-block;
      background: #0b3d91;
      color: #fff;
      padding: 10px 20px;
      border-radius: 5px;
      margin-top: 15px;
      text-decoration: none;
      font-weight: bold;
    }
    .btn:hover {
      background: #092c6a;
    }
    footer {
      background: #0b3d91;
      color: #fff;
      text-align: center;
      padding: 20px;
      margin-top: 20px;
    }
  </style>
</head>
<body>

  <header>
    <h1>Mobile Clinic</h1>
    <p>Your trusted mobile repair shop</p>
    <nav>
      <a href="#services">Services</a>
      <a href="#about">About</a>
      <a href="#pricing">Pricing</a>
      <a href="#reviews">Reviews</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section id="services" class="services">
    <h2>Our Services</h2>
    <div class="service-box">📱 Screen Replacement & Repair</div>
    <div class="service-box">🔋 Battery Replacement</div>
    <div class="service-box">⚡ Charging Port & Power Issues</div>
    <div class="service-box">💾 Data Recovery & Backup</div>
    <div class="service-box">🔓 Phone Unlocking & Software Fixes</div>
  </section>

  <section id="about" class="about">
    <h2>About Us</h2>
    <p>
      At <b>Mobile Clinic</b>, we specialize in repairing smartphones with speed and reliability. 
      With years of experience, our experts handle everything from cracked screens to software fixes. 
      We also provide quality accessories and refurbished phones at the best price.
    </p>
  </section>

  <section id="pricing" class="pricing">
    <h2>Pricing</h2>
    <div class="pricing-table">
      <div class="price-card">
        <h3>Screen Replacement</h3>
        <p>From ₹999</p>
        <a href="#contact" class="btn">Book Now</a>
      </div>
      <div class="price-card">
        <h3>Battery Replacement</h3>
        <p>From ₹699</p>
        <a href="#contact" class="btn">Book Now</a>
      </div>
      <div class="price-card">
        <h3>Software Repair</h3>
        <p>From ₹499</p>
        <a href="#contact" class="btn">Book Now</a>
      </div>
    </div>
  </section>

  <section id="reviews" class="reviews">
    <h2>Customer Reviews</h2>
    <div class="service-box">⭐⭐⭐⭐⭐ "Fast and affordable service!"</div>
    <div class="service-box">⭐⭐⭐⭐⭐ "They fixed my phone in just 30 minutes!"</div>
    <div class="service-box">⭐⭐⭐⭐⭐ "Trusted shop, highly recommend."</div>
  </section>

  <section id="contact" class="contact">
    <h2>Contact Us</h2>
    <p>📍 Address: Near Main Market, Your City</p>
    <p>📞 Phone: +91 9876543210</p>
    <p>📧 Email: support@mobileclinic.com</p>
    <a href="tel:+919876543210" class="btn">Call Now</a>
    <a href="https://wa.me/919876543210" target="_blank" class="btn">WhatsApp Us</a>
  </section>

  <footer>
    <p>© 2025 Mobile Clinic | All Rights Reserved</p>
  </footer>

</body>
</html>
