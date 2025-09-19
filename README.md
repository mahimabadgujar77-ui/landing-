<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Elevare</title>
  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap" rel="stylesheet">
  <!-- Font Awesome for icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: 'Poppins', sans-serif; line-height: 1.6; }

    /* Header */
    header {
      display: flex; justify-content: space-between; align-items: center;
      padding: 20px 50px; background: linear-gradient(90deg, #667eea, #764ba2); color: white;
    }
    header .logo { font-size: 1.5rem; font-weight: 600; }
    nav a {
      margin-left: 20px; color: white; text-decoration: none; transition: 0.3s;
    }
    nav a:hover { color: #ffd700; }

    /* Hero Section */
    .hero {
      height: 90vh; display: flex; flex-direction: column; justify-content: center; align-items: center;
      text-align: center; color: white;
      background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), 
                  url("https://picsum.photos/1600/900?blur=2") no-repeat center/cover;
    }
    .hero h1 { font-size: 3rem; margin-bottom: 10px; }
    .hero p { font-size: 1.2rem; margin-bottom: 20px; }
    .hero button {
      padding: 12px 25px; border: none; border-radius: 30px;
      background: #ffd700; color: black; font-size: 1rem; cursor: pointer;
      transition: 0.3s;
    }
    .hero button:hover { background: #ffcc00; transform: scale(1.05); }

    /* Features */
    .features {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px; padding: 60px 50px; background: #f9f9f9; text-align: center;
    }
    .feature-card {
      background: white; padding: 30px; border-radius: 15px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);
      transition: transform 0.3s;
    }
    .feature-card:hover { transform: translateY(-5px); }
    .feature-card i { font-size: 2.5rem; color: #667eea; margin-bottom: 15px; }
    .feature-card h3 { margin-bottom: 10px; }

    /* Footer */
    footer {
      background: #333; color: white; text-align: center; padding: 20px;
    }
    footer a { color: #ffd700; margin: 0 10px; text-decoration: none; }
    footer a:hover { text-decoration: underline; }

    /* Responsive */
    @media (max-width: 768px) {
      header { flex-direction: column; text-align: center; }
      nav { margin-top: 10px; }
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <div class="logo">Elevare</div>
    <nav>
      <a href="#">Home</a>
      <a href="#">About</a>
      <a href="#">Contact</a>
    </nav>
  </header>

  <!-- Hero -->
  <section class="hero">
    <h1>Welcome to Elevare</h1>
    <p>Elevating businesses to new heights.</p>
    <button>Get Started</button>
  </section>

  <!-- Features -->
  <section class="features">
    <div class="feature-card">
      <i class="fas fa-bolt"></i>
      <h3>Fast & Reliable</h3>
      <p>Get quick results with our efficient platform.</p>
    </div>
    <div class="feature-card">
      <i class="fas fa-lock"></i>
      <h3>Secure</h3>
      <p>Your data is safe with our top-notch security.</p>
    </div>
    <div class="feature-card">
      <i class="fas fa-users"></i>
      <h3>Community</h3>
      <p>Connect with like-minded people and grow together.</p>
    </div>
    <div class="feature-card">
      <i class="fas fa-headset"></i>
      <h3>24/7 Support</h3>
      <p>We’re here to help you anytime, anywhere.</p>
    </div>
  </section>

  <!-- Footer -->
  <footer>
    <p>&copy; 2025 Elevare | <a href="#">Privacy</a> | <a href="#">Terms</a></p>
  </footer>

</body>
</html>
