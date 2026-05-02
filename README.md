<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
  <title>Gouthami Lokare | Cinematic AI Portfolio</title>
  <!-- Google Fonts + Font Awesome 6 -->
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
      background: radial-gradient(circle at 10% 20%, #0a0c12, #030507);
      color: #edf2ff;
      line-height: 1.5;
      scroll-behavior: smooth;
      overflow-x: hidden;
    }

    /* premium scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #0f1219;
      border-radius: 10px;
    }
    ::-webkit-scrollbar-thumb {
      background: linear-gradient(135deg, #3b82f6, #a855f7);
      border-radius: 10px;
    }

    /* glassmorphism + neumorphism fusion */
    .glass-card {
      background: rgba(15, 20, 30, 0.55);
      backdrop-filter: blur(14px);
      border-radius: 2rem;
      border: 1px solid rgba(96, 165, 250, 0.25);
      box-shadow: 0 20px 35px -12px rgba(0, 0, 0, 0.5), inset 0 1px 0 rgba(255,255,255,0.03);
      transition: transform 0.2s ease, border-color 0.2s;
    }
    .glass-card:hover {
      border-color: rgba(96, 165, 250, 0.6);
      transform: translateY(-3px);
    }

    /* gradient text */
    .grad-text {
      background: linear-gradient(125deg, #c084fc, #60a5fa, #34d399);
      background-clip: text;
      -webkit-background-clip: text;
      color: transparent;
    }

    /* navigation - sticky premium */
    .navbar {
      position: fixed;
      top: 0;
      width: 100%;
      z-index: 1000;
      background: rgba(5, 7, 12, 0.85);
      backdrop-filter: blur(18px);
      border-bottom: 1px solid rgba(96, 165, 250, 0.3);
      transition: all 0.3s;
    }
    .nav-container {
      max-width: 1300px;
      margin: 0 auto;
      padding: 1rem 2rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
    }
    .logo {
      font-size: 1.8rem;
      font-weight: 800;
      letter-spacing: -0.02em;
      background: linear-gradient(135deg, #ffffff, #a0c0ff);
      background-clip: text;
      -webkit-background-clip: text;
      color: transparent;
    }
    .nav-links {
      display: flex;
      gap: 2.2rem;
      list-style: none;
    }
    .nav-links a {
      text-decoration: none;
      color: #ccd6f6;
      font-weight: 500;
      font-size: 0.95rem;
      transition: 0.2s;
      position: relative;
    }
    .nav-links a::after {
      content: '';
      position: absolute;
      bottom: -5px;
      left: 0;
      width: 0%;
      height: 2px;
      background: linear-gradient(90deg, #60a5fa, #c084fc);
      transition: 0.25s;
    }
    .nav-links a:hover::after, .nav-links a.active::after {
      width: 100%;
    }
    .nav-links a:hover, .nav-links a.active {
      color: #ffffff;
      text-shadow: 0 0 4px #60a5fa80;
    }

    /* progress bar */
    .progress-bar {
      position: fixed;
      top: 0;
      left: 0;
      width: 0%;
      height: 3px;
      background: linear-gradient(90deg, #a855f7, #3b82f6, #10b981);
      z-index: 1100;
      transition: width 0.08s linear;
    }

    /* back to top */
    .back-to-top {
      position: fixed;
      bottom: 2rem;
      right: 2rem;
      background: rgba(30, 40, 55, 0.8);
      backdrop-filter: blur(12px);
      width: 48px;
      height: 48px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      opacity: 0;
      visibility: hidden;
      transition: 0.3s;
      z-index: 100;
      border: 1px solid #60a5fa80;
      box-shadow: 0 8px 18px rgba(0,0,0,0.3);
    }
    .back-to-top.visible {
      opacity: 1;
      visibility: visible;
    }

    /* sections */
    section {
      padding: 5rem 2rem;
      max-width: 1300px;
      margin: 0 auto;
    }
    .hero {
      min-height: 100vh;
      display: flex;
      align-items: center;
      padding-top: 5rem;
      position: relative;
    }
    .hero-content h1 {
      font-size: 4.5rem;
      font-weight: 800;
      line-height: 1.2;
    }
    .typing-container {
      font-size: 1.8rem;
      font-weight: 500;
      margin: 1rem 0;
      display: flex;
      gap: 0.5rem;
      align-items: baseline;
      flex-wrap: wrap;
    }
    .typing {
      border-right: 3px solid #60a5fa;
      white-space: nowrap;
      overflow: hidden;
      font-weight: 600;
    }
    .btn-glow {
      background: linear-gradient(105deg, #2563eb, #7c3aed);
      border: none;
      padding: 0.8rem 2rem;
      border-radius: 3rem;
      font-weight: 600;
      color: white;
      cursor: pointer;
      transition: all 0.25s;
      box-shadow: 0 8px 18px rgba(37,99,235,0.3);
    }
    .btn-glow:hover {
      transform: scale(1.02);
      box-shadow: 0 12px 28px rgba(96,165,250,0.5);
    }

    /* section titles */
    .section-title {
      font-size: 2.6rem;
      font-weight: 700;
      margin-bottom: 2rem;
      position: relative;
      display: inline-block;
    }
    .section-title:after {
      content: '';
      position: absolute;
      bottom: -10px;
      left: 0;
      width: 70%;
      height: 3px;
      background: linear-gradient(90deg, #60a5fa, #c084fc);
      border-radius: 3px;
    }

    /* skill bars with animation */
    .skill-item {
      margin-bottom: 1.5rem;
    }
    .skill-name {
      display: flex;
      justify-content: space-between;
      margin-bottom: 6px;
    }
    .skill-bar-bg {
      background: #1e2a3a;
      border-radius: 30px;
      height: 10px;
      overflow: hidden;
    }
    .skill-fill {
      width: 0%;
      height: 100%;
      background: linear-gradient(90deg, #38bdf8, #a855f7);
      border-radius: 30px;
      transition: width 1.2s cubic-bezier(0.2, 0.9, 0.4, 1.1);
    }

    /* timeline */
    .timeline {
      position: relative;
      padding-left: 2rem;
    }
    .timeline-item {
      position: relative;
      margin-bottom: 2rem;
      padding-left: 2rem;
      border-left: 2px solid #3b82f6;
      transition: transform 0.3s, opacity 0.5s;
    }
    .timeline-item:hover {
      transform: translateX(8px);
      border-left-color: #c084fc;
    }
    .timeline-date {
      font-size: 0.8rem;
      font-weight: 500;
      color: #9ca3af;
      letter-spacing: 0.5px;
    }
    .timeline-title {
      font-size: 1.25rem;
      font-weight: 700;
      margin-top: 0.2rem;
    }

    /* project cards */
    .projects-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(310px, 1fr));
      gap: 2rem;
      margin-top: 2rem;
    }
    .project-card {
      background: rgba(18, 25, 40, 0.6);
      backdrop-filter: blur(8px);
      border-radius: 1.8rem;
      padding: 1.6rem;
      transition: all 0.35s ease;
      border: 1px solid rgba(96,165,250,0.2);
      cursor: pointer;
    }
    .project-card:hover {
      transform: translateY(-10px);
      border-color: #60a5fa;
      box-shadow: 0 30px 40px -15px rgba(0,0,0,0.6);
    }
    .project-icon {
      font-size: 2.2rem;
      color: #60a5fa;
      margin-bottom: 0.8rem;
    }

    /* modal */
    .modal {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(0, 0, 0, 0.85);
      backdrop-filter: blur(16px);
      z-index: 2000;
      display: flex;
      align-items: center;
      justify-content: center;
      visibility: hidden;
      opacity: 0;
      transition: 0.2s;
    }
    .modal.active {
      visibility: visible;
      opacity: 1;
    }
    .modal-content {
      background: #10151f;
      max-width: 480px;
      width: 90%;
      border-radius: 2rem;
      padding: 2rem;
      border: 1px solid #3b82f6;
    }

    /* contact form */
    .contact-form input, .contact-form textarea {
      width: 100%;
      background: rgba(255,255,255,0.05);
      border: 1px solid #2d3e55;
      border-radius: 1rem;
      padding: 0.9rem;
      margin-bottom: 1rem;
      color: #f0f3fa;
      font-family: 'Inter', sans-serif;
      transition: 0.2s;
    }
    .contact-form input:focus, .contact-form textarea:focus {
      outline: none;
      border-color: #60a5fa;
      box-shadow: 0 0 0 3px rgba(96,165,250,0.2);
    }
    footer {
      text-align: center;
      padding: 2rem;
      border-top: 1px solid #1e2a3a;
      font-size: 0.85rem;
    }
    .social-links i {
      font-size: 1.7rem;
      margin: 0 0.8rem;
      transition: all 0.2s;
      color: #b9c8ff;
    }
    .social-links i:hover {
      color: #60a5fa;
      transform: translateY(-5px);
    }

    /* animations */
    .hidden-init {
      opacity: 0;
      transform: translateY(35px);
      transition: opacity 0.7s cubic-bezier(0.2, 0.9, 0.4, 1), transform 0.6s ease;
    }
    .reveal {
      opacity: 1;
      transform: translateY(0);
    }

    /* certifications chips */
    .cert-grid {
      display: flex;
      flex-wrap: wrap;
      gap: 1rem;
      margin-top: 1rem;
    }
    .cert-badge {
      background: rgba(96,165,250,0.12);
      border: 1px solid #3b82f650;
      border-radius: 40px;
      padding: 0.5rem 1.3rem;
      font-weight: 500;
      backdrop-filter: blur(4px);
    }

    @media (max-width: 780px) {
      .hero-content h1 { font-size: 2.8rem; }
      .typing-container { font-size: 1.2rem; }
      .typing { white-space: normal; border-right: none; }
      .nav-container { flex-direction: column; gap: 0.8rem; }
      section { padding: 3rem 1.2rem; }
      .section-title { font-size: 2rem; }
    }
  </style>
</head>
<body>
<div class="progress-bar" id="progressBar"></div>
<nav class="navbar">
  <div class="nav-container">
    <div class="logo">Gouthami<span class="grad-text">.</span>dev</div>
    <ul class="nav-links">
      <li><a href="#home" class="nav-link">Home</a></li>
      <li><a href="#about" class="nav-link">About</a></li>
      <li><a href="#skills" class="nav-link">Skills</a></li>
      <li><a href="#experience" class="nav-link">Experience</a></li>
      <li><a href="#projects" class="nav-link">Projects</a></li>
      <li><a href="#education" class="nav-link">Education</a></li>
      <li><a href="#certifications" class="nav-link">Certifications</a></li>
      <li><a href="#contact" class="nav-link">Contact</a></li>
    </ul>
  </div>
</nav>
<div class="back-to-top" id="backTop"><i class="fas fa-chevron-up"></i></div>

<main>
  <!-- Hero Section -->
  <section id="home" class="hero">
    <div class="hero-content hidden-init">
      <span class="glass-card" style="padding: 0.4rem 1.2rem; display: inline-block; font-size: 0.85rem; letter-spacing: 0.5px;">
        <i class="fas fa-code"></i> AI Enthusiast & Full Stack Creator
      </span>
      <h1 style="margin-top: 1.2rem;">Crafting <span class="grad-text">Digital Experiences</span><br>with AI & Code</h1>
      <div class="typing-container">
        <span>✦</span>
        <span class="typing" id="typingEffect">Frontend Developer</span>
      </div>
      <p style="max-width: 560px; margin: 1.2rem 0; color: #b9c7dd;">Computer Science engineer specialized in React, Python, Data Intelligence & MERN. Turning complex problems into cinematic interfaces.</p>
      <div>
        <a href="#contact" class="btn-glow">Collaborate <i class="fas fa-arrow-right"></i></a>
        <a href="#projects" style="margin-left: 1.3rem; color: #8ca3cf; font-weight: 500;">View Projects →</a>
      </div>
    </div>
  </section>

  <!-- About Section -->
  <section id="about">
    <h2 class="section-title hidden-init">About the Architect</h2>
    <div class="glass-card hidden-init" style="padding: 2rem;">
      <p style="font-size: 1.1rem;">Hi, I'm <strong class="grad-text">Gouthami Lokare</strong> — a passionate developer from Ballari, India. I merge frontend artistry with data-driven logic and AI curiosity. With hands-on experience in MERN stack, real-time ML preprocessing, and API integrations, I build products that not only look futuristic but also solve real-world challenges. I believe in storytelling through code and minimalist-yet-powerful design.</p>
      <div style="margin-top: 1.5rem; display: flex; gap: 1.5rem; flex-wrap: wrap;">
        <span><i class="fas fa-map-marker-alt" style="color:#60a5fa;"></i> Ballari, Karnataka</span>
        <span><i class="fas fa-envelope"></i> gouthamilokaree@gmail.com</span>
        <span><i class="fas fa-phone-alt"></i> +91-9353003754</span>
        <span><i class="fab fa-linkedin"></i> /in/gouthami-lokare</span>
      </div>
    </div>
  </section>

  <!-- Skills Section with Progress Bars -->
  <section id="skills">
    <h2 class="section-title hidden-init">Technical Spectrum</h2>
    <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(290px,1fr)); gap: 2rem;">
      <div class="glass-card hidden-init" style="padding: 1.5rem;">
        <h3><i class="fab fa-react"></i> Languages & Frontend</h3>
        <div class="skill-item"><div class="skill-name"><span>JavaScript / React.js</span><span>92%</span></div><div class="skill-bar-bg"><div class="skill-fill" data-width="92"></div></div></div>
        <div class="skill-item"><div class="skill-name"><span>HTML5/CSS3</span><span>90%</span></div><div class="skill-bar-bg"><div class="skill-fill" data-width="90"></div></div></div>
        <div class="skill-item"><div class="skill-name"><span>Python (Pandas/NumPy)</span><span>86%</span></div><div class="skill-bar-bg"><div class="skill-fill" data-width="86"></div></div></div>
        <div class="skill-item"><div class="skill-name"><span>Java / C</span><span>78%</span></div><div class="skill-bar-bg"><div class="skill-fill" data-width="78"></div></div></div>
      </div>
      <div class="glass-card hidden-init" style="padding: 1.5rem;">
        <h3><i class="fas fa-database"></i> Data & Backend</h3>
        <div class="skill-item"><div class="skill-name"><span>SQL (MySQL, Oracle)</span><span>84%</span></div><div class="skill-bar-bg"><div class="skill-fill" data-width="84"></div></div></div>
        <div class="skill-item"><div class="skill-name"><span>MongoDB / Node.js</span><span>82%</span></div><div class="skill-bar-bg"><div class="skill-fill" data-width="82"></div></div></div>
        <div class="skill-item"><div class="skill-name"><span>REST APIs / OpenAI API</span><span>80%</span></div><div class="skill-bar-bg"><div class="skill-fill" data-width="80"></div></div></div>
        <div class="skill-item"><div class="skill-name"><span>Power BI (Basics)</span><span>72%</span></div><div class="skill-bar-bg"><div class="skill-fill" data-width="72"></div></div></div>
      </div>
    </div>
  </section>

  <!-- Experience Timeline -->
  <section id="experience">
    <h2 class="section-title hidden-init">Experience Orbit</h2>
    <div class="timeline">
      <div class="timeline-item hidden-init"><div class="timeline-date">Apr 2025 – Jun 2025</div><div class="timeline-title">AI Intern @ Placemantra (Remote)</div><p>Data cleaning, feature engineering & ML preprocessing for improving model accuracy; derived actionable insights from large datasets.</p></div>
      <div class="timeline-item hidden-init"><div class="timeline-date">Mar 2025</div><div class="timeline-title">Full Stack Intern @ Netivesofttech</div><p>Built full-stack applications with React, Node.js, MongoDB; designed REST APIs and optimized backend response times by 25%.</p></div>
      <div class="timeline-item hidden-init"><div class="timeline-date">2024</div><div class="timeline-title">Full Stack Web Intern @ Ultismart Info Tech</div><p>MERN stack modules, JWT authentication, deployment-ready components & integration of frontend-backend services.</p></div>
    </div>
  </section>

  <!-- Projects Section with Modal -->
  <section id="projects">
    <h2 class="section-title hidden-init">Signature Builds</h2>
    <div class="projects-grid">
      <div class="project-card hidden-init" data-modal="modal1"><div class="project-icon"><i class="fas fa-brain"></i></div><h3>Emotion Detection System</h3><p>Real-time facial expression recognition using Deep Learning → mental health & user behavior analytics.</p><span style="font-size:0.75rem; color:#78b3ff;">Python · Deep Learning · OpenCV</span></div>
      <div class="project-card hidden-init" data-modal="modal2"><div class="project-icon"><i class="fas fa-comment-dots"></i></div><h3>Lotus AI Chatbot</h3><p>Intelligent conversational agent using OpenAI API, NLP, with React frontend & MERN backend.</p><span style="font-size:0.75rem; color:#78b3ff;">OpenAI API · MERN · NLP</span></div>
      <div class="project-card hidden-init" data-modal="modal3"><div class="project-icon"><i class="fas fa-chart-pie"></i></div><h3>Personal Finance Tracker</h3><p>Track expenses, interactive visualizations, spending pattern reports, secure user auth.</p><span style="font-size:0.75rem; color:#78b3ff;">MERN · Chart.js · JWT</span></div>
      <div class="project-card hidden-init" data-modal="modal4"><div class="project-icon"><i class="fas fa-building"></i></div><h3>Humaxx - Employee Mgmt</h3><p>Role-based access, performance analytics dashboard, employee directory & attendance.</p><span style="font-size:0.75rem; color:#78b3ff;">MERN · RBAC · Recharts</span></div>
    </div>
  </section>

  <!-- Education Section -->
  <section id="education">
    <h2 class="section-title hidden-init">Academic Footprint</h2>
    <div class="glass-card hidden-init" style="padding: 1.8rem;">
      <div style="display: flex; justify-content: space-between; flex-wrap: wrap;"><span><strong>🎓 B.E. Computer Science & Engineering</strong> (2023 – Present)</span><span>78.55%</span></div>
      <div style="margin-top: 0.6rem;">Rao Bahadur Y. Mahabaleshwarappa Engineering College</div>
      <div style="margin-top: 1.3rem; display: flex; justify-content: space-between; flex-wrap: wrap;"><span><strong>📘 Diploma in Computer Science</strong> (2020 – 2023)</span><span>75.50%</span></div>
      <div>Government Polytechnic, Ballari</div>
    </div>
  </section>

  <!-- Certifications Section -->
  <section id="certifications">
    <h2 class="section-title hidden-init">Certifications & Badges</h2>
    <div class="cert-grid hidden-init">
      <span class="cert-badge"><i class="fab fa-python"></i> Python for Data Science (NPTEL)</span>
      <span class="cert-badge"><i class="fab fa-react"></i> React.js Mastery</span>
      <span class="cert-badge"><i class="fas fa-database"></i> SQL & Advanced DBMS</span>
      <span class="cert-badge"><i class="fas fa-cloud"></i> AI Fundamentals - OpenAI</span>
      <span class="cert-badge"><i class="fas fa-chart-simple"></i> Power BI Workshop</span>
    </div>
  </section>

  <!-- Contact Section -->
  <section id="contact">
    <h2 class="section-title hidden-init">Let's create magic</h2>
    <div class="glass-card hidden-init" style="padding: 2rem;">
      <form id="contactForm" class="contact-form">
        <input type="text" placeholder="Full Name" required>
        <input type="email" placeholder="Email Address" required>
        <textarea rows="3" placeholder="Tell me about your vision..."></textarea>
        <button type="submit" class="btn-glow"><i class="fas fa-paper-plane"></i> Send Message</button>
        <p id="formMessage" style="margin-top: 12px; font-size: 0.8rem;"></p>
      </form>
      <div class="social-links" style="margin-top: 2rem; text-align: center;">
        <a href="#"><i class="fab fa-linkedin"></i></a>
        <a href="#"><i class="fab fa-github"></i></a>
        <a href="#"><i class="fab fa-twitter"></i></a>
        <a href="#"><i class="fas fa-envelope"></i></a>
      </div>
    </div>
  </section>
  <footer>
    <p>© 2026 Gouthami Lokare — cinematic portfolio • AI infused • designed with <i class="fas fa-heart" style="color:#f472b6;"></i> </p>
  </footer>
</main>

<!-- Modals -->
<div id="modal1" class="modal"><div class="modal-content"><h3><i class="fas fa-brain"></i> Emotion Detection System</h3><p>Deep learning model recognizes real-time facial emotions (happy, sad, angry, neutral). Integrated with computer vision to assist mental health monitoring & user experience research.</p><button class="btn-glow" style="margin-top:1rem;" onclick="closeModal('modal1')">Close</button></div></div>
<div id="modal2" class="modal"><div class="modal-content"><h3><i class="fas fa-comment-dots"></i> Lotus AI Chatbot</h3><p>Built using OpenAI GPT API, fine-tuned with contextual prompts. MERN stack dashboard and React conversational UI for seamless AI-human interaction.</p><button class="btn-glow" onclick="closeModal('modal2')">Close</button></div></div>
<div id="modal3" class="modal"><div class="modal-content"><h3><i class="fas fa-chart-pie"></i> Personal Finance Tracker</h3><p>Complete expense management system with interactive graphs, monthly summaries, and expense categorization using MERN and Chart.js.</p><button class="btn-glow" onclick="closeModal('modal3')">Close</button></div></div>
<div id="modal4" class="modal"><div class="modal-content"><h3><i class="fas fa-building"></i> Humaxx - Employee Mgmt</h3><p>Role-based access (Admin/Employee), authentication, performance dashboards, employee directory & analytics. Built with MERN stack and JWT.</p><button class="btn-glow" onclick="closeModal('modal4')">Close</button></div></div>

<script>
  // Dynamic Typing Effect (Cinematic)
  const roles = ["Frontend Developer", "Data Analyst", "AI Enthusiast", "React & Python Crafter"];
  let roleIndex = 0, charIndex = 0, isDeletingFlag = false;
  const typingSpan = document.getElementById("typingEffect");
  function animateTyping() {
    const currentRole = roles[roleIndex];
    if (isDeletingFlag) {
      typingSpan.textContent = currentRole.substring(0, charIndex - 1);
      charIndex--;
    } else {
      typingSpan.textContent = currentRole.substring(0, charIndex + 1);
      charIndex++;
    }
    if (!isDeletingFlag && charIndex === currentRole.length) {
      isDeletingFlag = true;
      setTimeout(animateTyping, 2000);
      return;
    }
    if (isDeletingFlag && charIndex === 0) {
      isDeletingFlag = false;
      roleIndex = (roleIndex + 1) % roles.length;
      setTimeout(animateTyping, 300);
      return;
    }
    const speed = isDeletingFlag ? 50 : 100;
    setTimeout(animateTyping, speed);
  }
  animateTyping();

  // Intersection Observer + reveal + skill bars fill once
  const hiddenItems = document.querySelectorAll('.hidden-init');
  const skillFills = document.querySelectorAll('.skill-fill');
  let skillsTriggered = false;

  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('reveal');
        if (!skillsTriggered && entry.target.closest('#skills')) {
          skillFills.forEach(fill => {
            const widthVal = fill.getAttribute('data-width');
            if (widthVal) fill.style.width = widthVal + '%';
          });
          skillsTriggered = true;
        }
      }
    });
  }, { threshold: 0.2, rootMargin: "0px 0px -40px 0px" });
  hiddenItems.forEach(el => observer.observe(el));

  // Scroll progress & active nav highlight & back-to-top
  const progress = document.getElementById('progressBar');
  const backBtn = document.getElementById('backTop');
  const navLinks = document.querySelectorAll('.nav-link');
  window.addEventListener('scroll', () => {
    const scrollY = window.scrollY;
    const winHeight = document.documentElement.scrollHeight - window.innerHeight;
    const percent = (scrollY / winHeight) * 100;
    progress.style.width = percent + "%";
    if (scrollY > 300) backBtn.classList.add('visible');
    else backBtn.classList.remove('visible');

    // active section update
    let current = "";
    document.querySelectorAll("section").forEach(section => {
      const sectionTop = section.offsetTop - 180;
      if (scrollY >= sectionTop) current = section.getAttribute("id");
    });
    navLinks.forEach(link => {
      link.classList.remove("active");
      if (link.getAttribute("href") === `#${current}`) link.classList.add("active");
    });
  });
  backBtn.addEventListener('click', () => window.scrollTo({ top: 0, behavior: 'smooth' }));

  // Modal Logic
  const projectCards = document.querySelectorAll('.project-card');
  function openModalById(id) { const modal = document.getElementById(id); if(modal) modal.classList.add('active'); }
  window.closeModal = (id) => { document.getElementById(id).classList.remove('active'); };
  projectCards.forEach(card => {
    card.addEventListener('click', () => {
      const modalId = card.getAttribute('data-modal');
      if(modalId) openModalById(modalId);
    });
  });
  window.onclick = (e) => { if(e.target.classList && e.target.classList.contains('modal')) e.target.classList.remove('active'); };

  // Contact form UI only simulation
  const cForm = document.getElementById('contactForm');
  const msgSpan = document.getElementById('formMessage');
  if(cForm) {
    cForm.addEventListener('submit', (e) => {
      e.preventDefault();
      msgSpan.innerHTML = '<span style="color:#10b981;">✨ Message sent! (demo) — Gouthami will reach out.</span>';
      cForm.reset();
      setTimeout(() => msgSpan.innerHTML = '', 2800);
    });
  }
  // ensure skill bars if visible before scroll
  window.addEventListener('load', () => {
    if(window.innerHeight + window.scrollY >= document.body.offsetHeight - 100) {
      if(!skillsTriggered) skillFills.forEach(f => f.style.width = f.getAttribute('data-width')+'%');
    }
  });
</script>
</body>
</html>
