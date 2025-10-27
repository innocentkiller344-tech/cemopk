<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CEMO NGO – Empowering Communities</title>
  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', Roboto, sans-serif;
      background-color: #f5f9fa;
      color: #333;
    }
    header.hero {
      background-color: #008080;
      color: white;
      padding: 60px 20px;
      text-align: center;
    }
    .hero h1 {
      font-size: 3em;
      margin-bottom: 10px;
    }
    .btn-primary {
      background-color: #ffffff;
      color: #008080;
      padding: 10px 20px;
      text-decoration: none;
      font-weight: bold;
      border-radius: 5px;
      display: inline-block;
      margin-top: 20px;
    }
    nav.navbar {
      background-color: #004d4d;
      padding: 10px 0;
    }
    nav.navbar ul {
      list-style: none;
      display: flex;
      justify-content: center;
      margin: 0;
      padding: 0;
    }
    nav.navbar li {
      margin: 0 15px;
    }
    nav.navbar a {
      color: white;
      text-decoration: none;
      font-weight: bold;
    }
    main {
      max-width: 900px;
      margin: auto;
    }
    .section {
      padding: 40px 20px;
    }
    .section.alt {
      background-color: #e0f7f7;
    }
    ul {
      padding-left: 20px;
    }
    footer {
      background-color: #004d4d;
      color: white;
      text-align: center;
      padding: 20px;
    }
  </style>
  <script>
    document.addEventListener("DOMContentLoaded", function () {
      document.querySelectorAll("nav a").forEach(link => {
        link.addEventListener("click", function (e) {
          e.preventDefault();
          const target = document.querySelector(this.getAttribute("href"));
          if (target) {
            target.scrollIntoView({ behavior: "smooth" });
          }
        });
      });
    });
  </script>
</head>
<body>
  <header class="hero">
    <h1>CEMO NGO</h1>
    <p>Community Empowerment & Motivation Organization</p>
    <a href="#contact" class="btn-primary">Donate Now</a>
  </header>

  <nav class="navbar">
    <ul>
      <li><a href="#about">About</a></li>
      <li><a href="#vision">Vision & Mission</a></li>
      <li><a href="#goals">Goals</a></li>
      <li><a href="#execution">Execution</a></li>
      <li><a href="#partners">Partners</a></li>
      <li><a href="#budget">Budget</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>

  <main>
    <section id="about" class="section">
      <h2>About CEMO</h2>
      <p>We work across Pakistan to provide education, healthcare, and sustainable livelihood support to the nation’s most vulnerable families.</p>
      <p><strong>Presented by:</strong> Khurshid Anwar</p>
    </section>

    <section id="vision" class="section alt">
      <h2>Vision & Mission</h2>
      <h3>Vision</h3>
      <p>A Pakistan where poverty is not destiny; a nation of resilient communities empowered to determine their own prosperous futures with dignity.</p>
      <h3>Mission</h3>
      <p>To sustainably lift the poor of Pakistan out of destitution by providing essential access to quality resources and fostering community-led development.</p>
    </section>

    <section id="goals" class="section">
      <h2>Project Goals</h2>
      <p><strong>General Goal:</strong> Fostering self-reliant and resilient communities, free from chronic poverty.</p>
      <ul>
        <li>Beneficiary count and fund utilization</li>
        <li>Long-term behavioral and economic improvements</li>
        <li>Local leadership and transparency</li>
      </ul>
    </section>

    <section id="execution" class="section alt">
      <h2>Execution Strategy</h2>
      <ul>
        <li>Phased Implementation</li>
        <li>Community Participation</li>
        <li>Evidence-Based Practices</li>
      </ul>
    </section>

    <section id="partners" class="section">
      <h2>Partners & Stakeholders</h2>
      <ul>
        <li>Local & International NGOs</li>
        <li>Government Agencies</li>
        <li>Donors, CSR, Volunteers</li>
      </ul>
    </section>

    <section id="budget" class="section alt">
      <h2>Budget & Monitoring</h2>
      <p>We ensure transparent financial planning and proactive risk management to maximize impact and accountability.</p>
    </section>

    <section id="contact" class="section">
      <h2>Contact Us</h2>
      <p><strong>Headquarters:</strong> Flat#1 (A) Ameer Mohd Plaza, Khyber Super Market, Bara Road Peshawar Cantt.</p>
      <p><strong>Branch:</strong> Flat No A2, opposite PAF complex, Mansehra Road Abbottabad.</p>
      <p><strong>Phone:</strong> 0315-8003492 / 0300-5976232</p>
      <p><strong>Email:</strong> cemopkorg@gmail.com / khursheedanwar32@gmail.com</p>
      <p><strong>Website:</strong> <a href="http://www.cemopk.org">www.cemopk.org</a></p>
    </section>
  </main>

  <footer>
    <p>&copy; 2025 CEMO NGO. All rights reserved.</p>
  </footer>
</body>
</html>
