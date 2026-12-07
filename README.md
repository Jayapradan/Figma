# Ex09 Event Registration Web Application
# Date:06/12/2026
# AIM:
To design, develop and deploy a web application for event registration.

# DESIGN STEPS:
## Step 1:
Create a new frame.

## Step 2:
Select any one preset size of your choice.

## Step 3:
Select the shapes you need.

## Step 4:
Import images as needed.

## Step 5:
Create pages based on your need and link them.

## Step 6:
Validate the HTML and CSS code.

## Step 6:
Publish the website in the given URL.

# DESIGN TOOL:
Figma

# CODE:
## index.html 
```

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>BLUEWAVE 2026 | College Fest</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

<nav class="navbar">
  <a class="logo" href="index.html">BLUEWAVE<span>.</span></a>
  <a href="register.html" class="nav-btn">Register Now ↗</a>
</nav>

<main class="hero">
  <div class="hero-content">
    <span class="tag">✦ THE ANNUAL COLLEGE FEST 2026</span>

    <h1>CREATE.<br>CONNECT.<br><span>CELEBRATE.</span></h1>

    <p class="subtitle">
      One campus. Endless possibilities.
      Join us for a day filled with creativity,
      innovation, music and unforgettable moments.
    </p>

    <a href="register.html" class="primary-btn">
      Secure Your Spot →
    </a>

    <div class="event-meta">
      <div>
        <small>DATE</small>
        <h3>20 DEC 2026</h3>
      </div>
      <div>
        <small>VENUE</small>
        <h3>Saveetha Engineering College</h3>
      </div>
    </div>
  </div>

  <div class="hero-visual">
    <div class="orb orb-one"></div>
    <div class="orb orb-two"></div>
    <div class="visual-card">
      <span class="visual-label">BLUEWAVE / 2026</span>
      <div class="visual-symbol">✦</div>
      <h2>MAKE<br>IT<br>MEMORABLE.</h2>
      <span class="visual-bottom">A NEW EXPERIENCE AWAITS</span>
    </div>
  </div>
</main>

<section class="activities">
  <div class="section-heading">
    <span class="tag">WHAT'S WAITING FOR YOU</span>
    <h2>Explore the experience.</h2>
  </div>

  <div class="activity-grid">
    <div class="activity-card">
      <span>01 / CREATIVE</span>
      <h3>Art & Design</h3>
      <p>Show your creativity and artistic talent.</p>
    </div>
    <div class="activity-card">
      <span>02 / INNOVATION</span>
      <h3>Tech Events</h3>
      <p>Discover ideas and challenge your skills.</p>
    </div>
    <div class="activity-card">
      <span>03 / ENTERTAINMENT</span>
      <h3>Music & Fun</h3>
      <p>Enjoy performances and unforgettable moments.</p>
    </div>
  </div>
</section>

<footer>
  <p>BLUEWAVE 2026 © | Designed with creativity.</p>
</footer>

</body>
</html>
```
## Register.html
```

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Register | BLUEWAVE 2026</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

<nav class="navbar">
  <a class="logo" href="index.html">BLUEWAVE<span>.</span></a>
  <a href="index.html" class="nav-btn">← Home</a>
</nav>

<main class="form-page">
  <div class="form-intro">
    <span class="tag">YOUR EXPERIENCE STARTS HERE</span>
    <h1>Be part of<br><span>something big.</span></h1>
    <p>Complete the form to register for BLUEWAVE 2026.</p>
  </div>

  <form class="registration-form" action="success.html" method="get">

    <h2>Event Registration</h2>
    <p class="form-description">Fill in your details below.</p>

    <label>Would you like to attend?</label>
    <div class="radio-options">
      <label><input type="radio" name="attendance" value="Yes" required> Yes</label>
      <label><input type="radio" name="attendance" value="No"> No</label>
    </div>

    <label for="name">Full Name</label>
    <input type="text" id="name" name="name"
      placeholder="Enter your full name" required>

    <label for="email">Email Address</label>
    <input type="email" id="email" name="email"
      placeholder="you@example.com" required>

    <label for="phone">Phone Number</label>
    <input type="tel" id="phone" name="phone"
      placeholder="10-digit mobile number"
      pattern="[0-9]{10}" maxlength="10" required>

    <button type="submit" class="primary-btn full-btn">
      Submit Registration →
    </button>

    <p class="privacy-note">Your details are required for this event registration.</p>
  </form>
</main>

<footer>
  <p>BLUEWAVE 2026 © | Designed with creativity.</p>
</footer>

</body>
</html>
```
## success.html
```

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Registration Complete | BLUEWAVE</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

<nav class="navbar">
  <a class="logo" href="index.html">BLUEWAVE<span>.</span></a>
</nav>

<main class="success-page">
  <div class="success-card">
    <div class="success-icon">✓</div>
    <span class="tag">REGISTRATION SUBMITTED</span>
    <h1>You're on<br><span>the list!</span></h1>
    <p>Thank you for registering for BLUEWAVE 2026.
       We look forward to seeing you there.</p>
    <a href="index.html" class="primary-btn">Back to Home →</a>
  </div>
</main>

<footer>
  <p>BLUEWAVE 2026 © | Designed with creativity.</p>
</footer>

</body>
</html>
```
Style.css
```

@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap');

:root {
  --bg: #050B18;
  --panel: #0D1930;
  --blue: #1677FF;
  --cyan: #55C8FF;
  --white: #F4F8FF;
  --muted: #91A5C3;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: var(--bg);
  color: var(--white);
  font-family: 'Inter', sans-serif;
  min-height: 100vh;
}

a {
  text-decoration: none;
  color: inherit;
}

.navbar {
  height: 85px;
  padding: 0 8%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #ffffff12;
}

.logo {
  font-size: 25px;
  font-weight: 900;
  letter-spacing: -1px;
}

.logo span,
h1 span {
  color: var(--cyan);
}

.nav-btn {
  border: 1px solid #438dff70;
  padding: 12px 22px;
  border-radius: 8px;
  font-size: 13px;
  transition: .3s;
}

.nav-btn:hover {
  background: var(--blue);
}

.hero {
  min-height: 620px;
  padding: 75px 10%;
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  align-items: center;
  gap: 60px;
  background:
    radial-gradient(ellipse at 80% 50%, #1053a333, transparent 45%);
}

.tag {
  color: var(--cyan);
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 2px;
}

.hero h1 {
  font-size: clamp(55px, 7vw, 90px);
  line-height: .98;
  letter-spacing: -6px;
  margin: 28px 0;
  font-weight: 900;
}

.subtitle {
  color: var(--muted);
  max-width: 450px;
  line-height: 1.9;
  font-size: 14px;
  margin-bottom: 32px;
}

.primary-btn {
  display: inline-block;
  padding: 16px 27px;
  background: linear-gradient(110deg, #1265F5, #168EFF);
  color: white;
  border: none;
  border-radius: 7px;
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  transition: .3s;
}

.primary-btn:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 30px #1677ff55;
}

.event-meta {
  display: flex;
  gap: 55px;
  margin-top: 65px;
}

.event-meta small {
  color: var(--cyan);
  font-size: 10px;
  letter-spacing: 2px;
}

.event-meta h3 {
  font-size: 13px;
  margin-top: 12px;
}

.hero-visual {
  min-height: 410px;
  position: relative;
  display: grid;
  place-items: center;
}

.visual-card {
  width: 310px;
  height: 390px;
  padding: 30px;
  border-radius: 18px;
  background: linear-gradient(145deg, #1553A7, #07172F 75%);
  border: 1px solid #6CBFFF55;
  box-shadow: 0 20px 80px #087aff30;
  position: relative;
  z-index: 2;
  transform: rotate(3deg);
  transition: .4s;
}

.visual-card:hover {
  transform: rotate(0deg) scale(1.04);
}

.visual-label,
.visual-bottom {
  font-size: 10px;
  letter-spacing: 2px;
  color: #B4DCFF;
}

.visual-symbol {
  font-size: 85px;
  color: #74D6FF;
  margin: 30px 0 15px;
  text-shadow: 0 0 35px #55C8FF;
}

.visual-card h2 {
  font-size: 43px;
  line-height: 1.05;
  font-weight: 900;
  letter-spacing: -2px;
}

.visual-bottom {
  position: absolute;
  bottom: 25px;
}

.orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(3px);
}

.orb-one {
  width: 160px;
  height: 160px;
  background: #087AFF;
  opacity: .25;
  top: 0;
  right: 0;
  filter: blur(65px);
}

.orb-two {
  width: 150px;
  height: 150px;
  background: #00C8FF;
  opacity: .2;
  bottom: 0;
  left: 0;
  filter: blur(70px);
}

.activities {
  padding: 85px 10%;
  background: #080F20;
}

.section-heading h2 {
  font-size: 36px;
  margin-top: 18px;
}

.activity-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
  margin-top: 40px;
}

.activity-card {
  padding: 32px;
  min-height: 190px;
  border: 1px solid #24446B;
  border-radius: 12px;
  background: linear-gradient(145deg, #101F38, #091326);
  transition: .3s;
}

.activity-card:hover {
  border-color: var(--cyan);
  transform: translateY(-7px);
}

.activity-card span {
  color: var(--cyan);
  font-size: 10px;
  letter-spacing: 1px;
}

.activity-card h3 {
  font-size: 21px;
  margin: 25px 0 12px;
}

.activity-card p {
  color: var(--muted);
  font-size: 13px;
  line-height: 1.7;
}

/* Registration page */

.form-page {
  min-height: 750px;
  padding: 80px 10%;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 70px;
  align-items: center;
  background: radial-gradient(ellipse at 15% 40%, #1254A333, transparent 50%);
}

.form-intro h1,
.success-card h1 {
  font-size: clamp(45px, 5vw, 65px);
  line-height: 1.05;
  margin: 25px 0;
  letter-spacing: -3px;
}

.form-intro p,
.success-card p {
  color: var(--muted);
  line-height: 1.9;
  font-size: 14px;
}

.registration-form {
  background: #0D1A30;
  border: 1px solid #31547E;
  padding: 38px;
  border-radius: 16px;
  box-shadow: 0 20px 60px #0005;
}

.registration-form h2 {
  font-size: 25px;
  margin-bottom: 10px;
}

.form-description {
  color: var(--muted);
  font-size: 13px;
  margin-bottom: 30px;
}

.registration-form > label {
  display: block;
  font-size: 13px;
  margin: 22px 0 10px;
  color: #D6E7FF;
}

.registration-form input:not([type="radio"]) {
  width: 100%;
  height: 48px;
  background: #071226;
  border: 1px solid #294669;
  border-radius: 7px;
  padding: 12px;
  color: white;
  outline: none;
}

.registration-form input:focus {
  border-color: var(--cyan);
  box-shadow: 0 0 0 3px #55C8FF15;
}

.registration-form input::placeholder {
  color: #657C9B;
}

.radio-options {
  display: flex;
  gap: 35px;
  margin: 15px 0 25px;
}

.radio-options label {
  font-size: 14px;
  display: flex;
  gap: 9px;
  align-items: center;
  cursor: pointer;
}

.radio-options input {
  accent-color: var(--blue);
}

.full-btn {
  width: 100%;
  margin-top: 30px;
}

.privacy-note {
  color: var(--muted);
  font-size: 10px;
  text-align: center;
  margin-top: 18px;
}

/* Success page */

.success-page {
  min-height: 75vh;
  display: grid;
  place-items: center;
  padding: 40px 20px;
  background: radial-gradient(circle, #1254A344, transparent 65%);
}

.success-card {
  text-align: center;
  max-width: 500px;
  padding: 45px;
  border-radius: 16px;
  border: 1px solid #31547E;
  background: #0D1A30;
}

.success-icon {
  width: 75px;
  height: 75px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  margin: 0 auto 30px;
  background: #1265F5;
  font-size: 40px;
}

.success-card p {
  margin-bottom: 30px;
}

footer {
  padding: 25px;
  text-align: center;
  color: #7186A5;
  border-top: 1px solid #ffffff12;
  font-size: 11px;
}

/* Responsive design */

@media(max-width: 800px) {
  .hero,
  .form-page {
    grid-template-columns: 1fr;
    padding: 55px 7%;
    gap: 40px;
  }

  .hero-visual {
    min-height: 400px;
  }

  .activity-grid {
    grid-template-columns: 1fr;
  }

  .event-meta {
    flex-wrap: wrap;
    gap: 25px;
  }

  .hero h1 {
    letter-spacing: -3px;
  }

  .form-page {
    padding-top: 50px;
  }
}

@media(max-width: 480px) {
  .navbar {
    padding: 0 5%;
  }

  .logo {
    font-size: 21px;
  }

  .registration-form {
    padding: 24px 18px;
  }

  .visual-card {
    width: 270px;
    height: 350px;
  }

  .visual-card h2 {
    font-size: 38px;
  }

  .event-meta h3 {
    font-size: 11px;
  }
}
```
# OUTPUT:
<img width="1534" height="822" alt="output1" src="https://github.com/user-attachments/assets/c5dc4db2-28c7-4e68-a3ea-3b378b433335" />
<img width="1527" height="817" alt="output2" src="https://github.com/user-attachments/assets/2f773664-7be8-4ef5-b4c2-5770c2fda181" />
<img width="1534" height="815" alt="output3" src="https://github.com/user-attachments/assets/6dd51f05-72f1-4e8c-80c8-ad415f9018d9" />

# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
