<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
  <title>Chosen College | Theological Studies, Research & Chaplaincy</title>
  <!-- Google Fonts + simple reset -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,600;14..32,700;14..32,800&family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400&display=swap" rel="stylesheet">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Inter', sans-serif;
      background-color: #fefcf5;
      color: #1e2a2f;
      line-height: 1.5;
      scroll-behavior: smooth;
    }

    h1, h2, h3, h4, .logo-text, .hero-title {
      font-family: 'Cormorant Garamond', serif;
      font-weight: 600;
      letter-spacing: -0.01em;
    }

    .container {
      max-width: 1280px;
      margin: 0 auto;
      padding: 0 2rem;
    }

    /* header / nav */
    .navbar {
      background: white;
      box-shadow: 0 4px 20px rgba(0, 0, 0, 0.02);
      position: sticky;
      top: 0;
      z-index: 100;
      backdrop-filter: blur(2px);
      background: rgba(255, 253, 245, 0.96);
      border-bottom: 1px solid #e8e0d0;
    }

    .nav-container {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      padding: 0.9rem 2rem;
      max-width: 1400px;
      margin: 0 auto;
    }

    .logo-area {
      display: flex;
      align-items: baseline;
      gap: 0.3rem;
      flex-wrap: wrap;
    }

    .logo-icon {
      font-size: 1.9rem;
      font-weight: 700;
      background: #9b2e2e;
      color: white;
      width: 42px;
      height: 42px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      border-radius: 50%;
      font-family: serif;
      margin-right: 0.5rem;
    }

    .logo-text {
      font-size: 1.6rem;
      font-weight: 700;
      color: #2c3e2f;
      letter-spacing: -0.3px;
    }

    .logo-sub {
      font-size: 0.75rem;
      font-weight: 500;
      color: #6b4c3b;
      letter-spacing: 0.3px;
      margin-left: 0.3rem;
    }

    .nav-links {
      display: flex;
      gap: 2rem;
      list-style: none;
    }

    .nav-links a {
      text-decoration: none;
      font-weight: 500;
      color: #2c3e2f;
      font-size: 1rem;
      transition: 0.2s;
      border-bottom: 2px solid transparent;
      padding-bottom: 0.25rem;
    }

    .nav-links a:hover {
      border-bottom-color: #b76e3e;
      color: #9b2e2e;
    }

    /* buttons */
    .btn {
      display: inline-block;
      background-color: #9b2e2e;
      color: white;
      padding: 0.7rem 1.6rem;
      border-radius: 40px;
      font-weight: 600;
      text-decoration: none;
      transition: 0.25s;
      border: none;
      cursor: pointer;
      font-size: 0.9rem;
      letter-spacing: 0.3px;
    }

    .btn-outline {
      background: transparent;
      border: 1.5px solid #9b2e2e;
      color: #9b2e2e;
    }

    .btn-outline:hover {
      background: #9b2e2e;
      color: white;
    }

    .btn:hover {
      background-color: #701f1f;
      transform: translateY(-2px);
      box-shadow: 0 6px 14px rgba(0, 0, 0, 0.08);
    }

    /* Hero */
    .hero {
      background: linear-gradient(105deg, #f8f2e6 0%, #f3ebe0 100%);
      padding: 5rem 0 4rem;
    }

    .hero-grid {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 3rem;
    }

    .hero-content {
      flex: 1.2;
    }

    .hero-badge {
      font-size: 0.85rem;
      text-transform: uppercase;
      letter-spacing: 2px;
      color: #9b2e2e;
      font-weight: 600;
      margin-bottom: 1rem;
    }

    .hero-title {
      font-size: 3.8rem;
      line-height: 1.2;
      font-weight: 700;
      color: #2c3e2f;
      margin-bottom: 1rem;
    }

    .hero-desc {
      font-size: 1.15rem;
      color: #3e4d45;
      margin: 1.5rem 0 2rem;
      max-width: 90%;
    }

    .hero-stats {
      display: flex;
      gap: 2rem;
      margin-top: 2rem;
    }

    .stat-item h3 {
      font-size: 2rem;
      font-weight: 800;
      color: #9b2e2e;
      font-family: 'Inter', sans-serif;
    }

    .hero-image {
      flex: 0.9;
      background: #dccfbc;
      border-radius: 28px;
      overflow: hidden;
      box-shadow: 0 20px 35px -12px rgba(0, 0, 0, 0.2);
    }

    .hero-image img {
      width: 100%;
      height: auto;
      display: block;
      object-fit: cover;
    }

    /* Section general */
    section {
      padding: 5rem 0;
    }

    .section-title {
      font-size: 2.5rem;
      font-weight: 700;
      color: #2c3e2f;
      margin-bottom: 1rem;
      text-align: center;
    }

    .section-sub {
      text-align: center;
      max-width: 720px;
      margin: 0 auto 3rem auto;
      color: #5c6e63;
      font-size: 1.1rem;
    }

    /* Cards grid */
    .card-grid {
      display: flex;
      flex-wrap: wrap;
      gap: 2rem;
      justify-content: center;
    }

    .card {
      background: white;
      border-radius: 24px;
      padding: 2rem 1.8rem;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.04);
      transition: all 0.25s;
      flex: 1 1 280px;
      border: 1px solid #ede3d4;
      text-align: center;
    }

    .card:hover {
      transform: translateY(-6px);
      box-shadow: 0 20px 30px -12px rgba(0, 0, 0, 0.1);
      border-color: #cdb79e;
    }

    .card-icon {
      font-size: 2.8rem;
      margin-bottom: 1rem;
    }

    .card h3 {
      font-size: 1.6rem;
      margin-bottom: 0.75rem;
    }

    /* Programs */
    .program-list {
      display: flex;
      flex-wrap: wrap;
      gap: 1.5rem;
      justify-content: center;
    }

    .program-item {
      background: white;
      border-radius: 20px;
      padding: 1.3rem 1.8rem;
      width: 260px;
      box-shadow: 0 5px 12px rgba(0, 0, 0, 0.03);
      border-left: 6px solid #9b2e2e;
      transition: 0.2s;
    }

    .program-item h4 {
      font-size: 1.35rem;
      margin-bottom: 0.5rem;
      font-weight: 700;
    }

    /* faculty grid */
    .faculty-grid {
      display: flex;
      flex-wrap: wrap;
      gap: 2rem;
      justify-content: center;
    }

    .faculty-card {
      background: white;
      border-radius: 28px;
      width: 260px;
      text-align: center;
      padding: 1.8rem 1rem;
      box-shadow: 0 10px 20px rgba(0, 0, 0, 0.03);
      border: 1px solid #f0e3d6;
    }

    .faculty-img {
      width: 110px;
      height: 110px;
      background: #e6dacf;
      border-radius: 50%;
      margin: 0 auto 1rem;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 3rem;
      font-weight: bold;
      color: #6f4c3e;
    }

    /* Chaplaincy section */
    .chaplaincy-bg {
      background: #f1ebe2;
      border-radius: 48px;
      padding: 3rem;
      margin-top: 2rem;
    }

    /* contact & footer */
    .contact-flex {
      display: flex;
      flex-wrap: wrap;
      gap: 3rem;
      background: #ffffffea;
      border-radius: 32px;
      padding: 2rem;
      box-shadow: 0 12px 28px rgba(0, 0, 0, 0.05);
    }

    .contact-info {
      flex: 1;
    }

    .contact-form {
      flex: 1;
      display: flex;
      flex-direction: column;
      gap: 1rem;
    }

    input, textarea {
      width: 100%;
      padding: 0.9rem 1rem;
      border: 1px solid #ddd2c0;
      border-radius: 28px;
      font-family: inherit;
      background: #fffdf9;
      outline: none;
    }

    textarea {
      border-radius: 24px;
      resize: vertical;
    }

    footer {
      background: #1e2a2a;
      color: #d9cdbc;
      padding: 2.5rem 0;
      text-align: center;
      margin-top: 2rem;
    }

    @media (max-width: 860px) {
      .nav-container {
        flex-direction: column;
        gap: 1rem;
      }
      .hero-title {
        font-size: 2.6rem;
      }
      .container {
        padding: 0 1.5rem;
      }
      .hero-desc {
        max-width: 100%;
      }
      .chaplaincy-bg {
        padding: 1.8rem;
      }
    }
  </style>
</head>
<body>
  <header class="navbar">
    <div class="nav-container">
      <div class="logo-area">
        <span class="logo-icon">✞</span>
        <span class="logo-text">Chosen College</span>
        <span class="logo-sub">Theological · Research · Chaplaincy</span>
      </div>
      <ul class="nav-links">
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#programs">Academics</a></li>
        <li><a href="#chaplaincy">Chaplaincy</a></li>
        <li><a href="#contact">Enroll</a></li>
      </ul>
      <a href="#contact" class="btn" style="padding: 0.5rem 1.3rem;">Apply Now</a>
    </div>
  </header>

  <main>
    <!-- Hero section -->
    <section id="home" class="hero">
      <div class="container hero-grid">
        <div class="hero-content">
          <div class="hero-badge">Since 1987 · Globally Accredited</div>
          <h1 class="hero-title">Equipping Servant Leaders for <span style="color:#9b2e2e;">Kingdom Impact</span></h1>
          <p class="hero-desc">Chosen College of Theological Studies, Research and Chaplaincy integrates rigorous academics, spiritual formation, and practical chaplaincy training to transform communities worldwide.</p>
          <div style="display: flex; gap: 1rem; flex-wrap: wrap;">
            <a href="#programs" class="btn">Explore Programs</a>
            <a href="#contact" class="btn btn-outline">Request Info</a>
          </div>
          <div class="hero-stats">
            <div class="stat-item"><h3>35+</h3><p>Years of Excellence</p></div>
            <div class="stat-item"><h3>1,200+</h3><p>Alumni Chaplains</p></div>
            <div class="stat-item"><h3>8</h3><p>Research Centers</p></div>
          </div>
        </div>
        <div class="hero-image">
          <!-- Decorative academic & spiritual imagery (campus) - inline SVG placeholder, but semantic -->
          <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 600 400'%3E%3Crect width='600' height='400' fill='%23b87c4f'/%3E%3Ctext x='40' y='180' font-family='Georgia' fill='%23fef6e8' font-size='28' font-weight='bold'%3EChosen College%3C/text%3E%3Ctext x='40' y='230' fill='%23ffefcf' font-size='18'%3ETheology · Research · Chaplaincy%3C/text%3E%3Ccircle cx='500' cy='100' r='35' fill='%23e9c78e'/%3E%3C/svg%3E" alt="Chosen College campus emblem">
        </div>
      </div>
    </section>

    <!-- About & Mission -->
    <section id="about">
      <div class="container">
        <div class="section-title">Rooted in Truth, Reaching in Love</div>
        <div class="section-sub">A reformed theological institution that bridges academic excellence with compassionate chaplaincy and groundbreaking research.</div>
        <div class="card-grid" style="margin-top: 2rem;">
          <div class="card"><div class="card-icon">📖</div><h3>Reformed & Ecumenical</h3><p>Biblical fidelity with a generous orthodox spirit, preparing leaders for diverse ministry contexts.</p></div>
          <div class="card"><div class="card-icon">🔬</div><h3>Research Driven</h3><p>Centers for practical theology, chaplaincy studies, and spiritual care research impacting global missions.</p></div>
          <div class="card"><div class="card-icon">🕊️</div><h3>Chaplaincy Focus</h3><p>One of the first institutions to offer a dedicated Doctor of Chaplaincy (D.Chaplain) and clinical pastoral training.</p></div>
        </div>
      </div>
    </section>

    <!-- Academic Programs -->
    <section id="programs" style="background: #fefaf4;">
      <div class="container">
        <div class="section-title">Programs of Formation</div>
        <div class="section-sub">From certificate to doctoral studies, every program integrates scholarship, spiritual direction, and field chaplaincy.</div>
        <div class="program-list">
          <div class="program-item"><h4>🕯️ Certificate in Chaplaincy</h4><p>12 credits · Basic Clinical Training</p></div>
          <div class="program-item"><h4>📜 B.A. Theological Studies</h4><p>Biblical languages · History · Ethics</p></div>
          <div class="program-item"><h4>🎓 M.Div. & M.A. Chaplaincy</h4><p>ACPEE accredited · Residency option</p></div>
          <div class="program-item"><h4>📘 Doctor of Ministry (D.Min)</h4><p>Research in Spiritual Care & Leadership</p></div>
          <div class="program-item"><h4>🧠 Ph.D. in Practical Theology</h4><p>Chaplaincy, pastoral counseling, empirical research</p></div>
          <div class="program-item"><h4>🌍 Global Research Fellows</h4><p>Post-grad chaplaincy research grants</p></div>
        </div>
        <div style="text-align: center; margin-top: 2.5rem;">
          <a href="#contact" class="btn">Begin your application →</a>
        </div>
      </div>
    </section>

    <!-- Chaplaincy Distinctives -->
    <section id="chaplaincy">
      <div class="container">
        <div class="section-title">Center for Chaplaincy & Spiritual Care</div>
        <div class="section-sub">Training chaplains for hospitals, military, prisons, corporate, and disaster response settings.</div>
        <div class="chaplaincy-bg">
          <div style="display: flex; flex-wrap: wrap; gap: 2rem; justify-content: space-between;">
            <div style="flex:1"><h3 style="font-size: 1.9rem;">Clinical Pastoral Education (CPE)</h3><p>Full residency programs at partner medical centers and trauma units. Our CPE program is recognized by major healthcare networks. Gain real-world experience under certified supervisors.</p>
            <ul style="margin-top: 1rem; list-style-type: none; padding-left: 0;"><li>✓ 400+ hours of clinical training</li><li>✓ Board Certified Chaplain Prep</li><li>✓ Endorsement services</li></ul>
            </div>
            <div style="flex:1"><h3 style="font-size: 1.9rem;">Research & Publications</h3><p>Chosen Press and the *Journal of Chaplaincy & Public Theology* publish cutting-edge research. Join research cohorts on moral injury, grief, and community care.</p>
            <div style="margin-top: 1.2rem;"><span style="background:#9b2e2e20; padding:0.3rem 0.8rem; border-radius:50px;">📘 2025 Chaplaincy Symposium</span></div>
            </div>
          </div>
        </div>
        <div class="card-grid" style="margin-top: 3rem;">
          <div class="card"><div class="card-icon">🏥</div><h3>Healthcare Chaplaincy</h3><p>Specialized modules in palliative, oncology & mental health.</p></div>
          <div class="card"><div class="card-icon">⚖️</div><h3>Correctional & Veterans</h3><p>Unique tracks for prison and military chaplaincy endorsed by faith groups.</p></div>
          <div class="card"><div class="card-icon">🌪️</div><h3>Crisis & Disaster Response</h3><p>First responder spiritual care certificate + deployment network.</p></div>
        </div>
      </div>
    </section>

    <!-- faculty / leadership -->
    <section style="background:#fff9f2;">
      <div class="container">
        <div class="section-title">Faculty of Renown</div>
        <div class="section-sub">Scholar-practitioners shaping the future of theological research and chaplaincy leadership.</div>
        <div class="faculty-grid">
          <div class="faculty-card"><div class="faculty-img">📘</div><h3>Dr. Margaret Obiora</h3><p>Professor of Pastoral Theology & Director of Chaplaincy Research</p></div>
          <div class="faculty-card"><div class="faculty-img">📖</div><h3>Rev. Dr. Samuel K. Cole</h3><p>NT Studies & Ethics, Dean of Spiritual Formation</p></div>
          <div class="faculty-card"><div class="faculty-img">🕯️</div><h3>Dr. Rachel Chen</h3><p>Clinical Chaplaincy, CPE Supervisor, Trauma Specialist</p></div>
          <div class="faculty-card"><div class="faculty-img">🌍</div><h3>Prof. Michael Oduor</h3><p>Global Mission & Chaplaincy in Conflict Zones</p></div>
        </div>
      </div>
    </section>

    <!-- contact & enrollment section -->
    <section id="contact">
      <div class="container">
        <div class="section-title">Take Your Next Step</div>
        <div class="section-sub">Join a community dedicated to theological depth, compassionate care, and world-changing research.</div>
        <div class="contact-flex">
          <div class="contact-info">
            <h3 style="font-size: 1.7rem; margin-bottom: 1rem;">📞 Get in touch</h3>
            <p><strong>Chosen College of Theological Studies, Research & Chaplaincy</strong><br>📍 2100 Faith Drive, Alexandria, VA 22314<br>📧 admissions@chosencts.edu<br>📞 (804) 342-9800<br>🕊️ Accredited by ATS & CHEA candidate status</p>
            <hr style="margin: 1.5rem 0; border-color:#e6d8ca;">
            <p><strong>Office Hours:</strong> Mon–Fri 9am–5pm EST<br>🌐 Online & Hybrid programs available worldwide</p>
          </div>
          <div class="contact-form">
            <h3 style="font-size: 1.4rem;">Request information or Apply</h3>
            <form id="enquiryForm" action="#" method="post">
              <input type="text" placeholder="Full name" id="name" required>
              <input type="email" placeholder="Email address" id="email" required>
              <input type="tel" placeholder="Phone (optional)" id="phone">
              <select style="background:#fffdf9; border:1px solid #ddd2c0; border-radius:40px; padding:0.9rem;" id="programInterest">
                <option>Select Program of Interest</option>
                <option>Certificate in Chaplaincy</option>
                <option>B.A. Theological Studies</option>
                <option>M.Div / M.A. Chaplaincy</option>
                <option>Doctor of Ministry (D.Min)</option>
                <option>Ph.D. in Practical Theology</option>
              </select>
              <textarea rows="3" placeholder="Your message or question..." id="message"></textarea>
              <button type="submit" class="btn" style="width:100%; text-align:center;">Send Inquiry →</button>
              <p id="formFeedback" style="font-size:0.85rem; margin-top:0.7rem; color:#2f6b47;"></p>
            </form>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">
      <p>© 2025 Chosen College of Theological Studies, Research and Chaplaincy — Forming hearts, sharpening minds, healing communities.</p>
      <p style="margin-top: 0.8rem; font-size: 0.85rem;">Accredited candidate · Center for Chaplaincy Excellence · Member of the International Fellowship of Chaplaincy Educators</p>
    </div>
  </footer>

  <!-- simple JS for contact form (demo) -->
  <script>
    (function() {
      const form = document.getElementById('enquiryForm');
      const feedback = document.getElementById('formFeedback');
      if(form){
        form.addEventListener('submit', function(e) {
          e.preventDefault();
          const name = document.getElementById('name')?.value.trim();
          const email = document.getElementById('email')?.value.trim();
          if(!name || !email){
            feedback.textContent = '❌ Please provide your name and email address.';
            feedback.style.color = '#b13e3e';
            return;
          }
          // Simple email pattern
          const emailPattern = /^[^\s@]+@([^\s@.,]+\.)+[^\s@.,]{2,}$/;
          if(!emailPattern.test(email)){
            feedback.textContent = '❌ Please enter a valid email address.';
            feedback.style.color = '#b13e3e';
            return;
          }
          feedback.textContent = '✓ Thank you! An admissions advisor will reach out within 24 hours. God bless you.';
          feedback.style.color = '#2a6b47';
          form.reset();  // clear fields
          setTimeout(() => {
            feedback.textContent = '';
          }, 5000);
        });
      }
    })();
  </script>
</body>
</html>
