Yes — now I understand exactly what you mean.

You want the same webpage as the Tejas webpage you sent, not a different design. I checked the actual page. It has this exact structure: KPRIT College Profile → navigation → WDP Assignment → student name → course → Explore College/Student Form → campus image → About → Academic Programs → Campus & Infrastructure → Student Opportunities → Student Review Snapshot → Student Details table → Student Information Form → footer.

I will keep that same structure and style, but change the personal details to yours:

K. Tejas → K. Durga Saikumar
Prepared by: K. Durga Saikumar
CSE – AIML
Student table with Sai, Bunny, Gani, Sindhu
Keep the KPRIT college information
Keep the campus images/sections
Keep the navigation
Keep the reviews section
Keep the student form
Keep the WDP assignment format
Keep the light professional background

So the final page will be essentially a K. Durga Saikumar version of the exact webpage you provided, rather than the previous webpage I made.

I can create that complete matching version as index.html + style.css for you.

yeah perpare webpage and provide link

Done. I prepared the webpage using the same structure and style as the Tejas webpage you provided, but changed the student details to K. Durga Saikumar.

Your webpage

Open K. Durga Saikumar Webpage

Complete website ZIP

Download K. Durga Saikumar KPRIT Website

It includes:

KPRIT College Profile
Same navigation structure
K. Durga Saikumar
CSE – AIML
About KPRIT
Campus & Infrastructure
Academic Programs
Student Opportunities
Student Review Snapshot
Student table: Sai, Bunny, Gani, Sindhu
Student Information Form
KPRIT admissions scrolling banner
Light background/design
Footer with Prepared by: K. Durga Saikumar
Separate index.html and style.css

To make it a public GitHub webpage, upload these two files to your GitHub repository and enable GitHub Pages. 

index.html
HTML
Pasted text.txt
Document
create link to above html file

Sure. Here is the direct link to the HTML webpage I created:

🌐 K. Durga Saikumar KPRIT Webpage

Open Webpage

And the complete files:

Download ZIP

The first link opens the index.html directly in ChatGPT's file viewer. It is not yet a public internet/GitHub link.

index.html
HTML
You're on the free plan
ChatGPT gets less accurate and may forget details in long conversations. Upgrade to chat longer with better memory.
Get Plus
New chat

<!DOCTYPE html>

<html lang="en"> <head> <meta charset="UTF-8"> <meta name="viewport" content="width=device-width, initial-scale=1.0"> <meta name="description" content="KPRIT College of Engineering - Premier Engineering Institution in Hyderabad"> <title>KPRIT College of Engineering | Comprehensive Guide</title> <style> * { margin: 0; padding: 0; box-sizing: border-box; }

{
--primary: #d946ef;
--secondary: #0891b2;
--accent: #16a34a;
--dark: #0f172a;
--light: #f8fafc;
--gray: #64748b;
--border: #e2e8f0;
--warning: #f59e0b;
}

html {
scroll-behavior: smooth;
}

body {
font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
color: var(--dark);
background: linear-gradient(135deg, #f8fafc 0%, #f1f5f9 100%);
line-height: 1.6;
}

/* Navigation */
nav {
position: fixed;
top: 0;
width: 100%;
z-index: 1000;
background: rgba(255, 255, 255, 0.98);
backdrop-filter: blur(10px);
padding: 1rem 5%;
display: flex;
justify-content: space-between;
align-items: center;
border-bottom: 2px solid var(--primary);
box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
}

.nav-brand {
font-size: 1.5rem;
font-weight: 800;
background: linear-gradient(135deg, var(--primary), var(--secondary));
-webkit-background-clip: text;
-webkit-text-fill-color: transparent;
background-clip: text;
}

.nav-links {
display: flex;
gap: 2rem;
list-style: none;
}

.nav-links a {
text-decoration: none;
color: var(--dark);
font-weight: 500;
transition: all 0.3s ease;
position: relative;
}

.nav-links a {
color: var(--primary);
}

.nav-links a::after {
content: '';
position: absolute;
bottom: -5px;
left: 0;
width: 0;
height: 3px;
background: var(--primary);
transition: width 0.3s ease;
}

.nav-links a:hover::after {
width: 100%;
}

/* Hero Section */
.hero {
margin-top: 60px;
min-height: 85vh;
display: flex;
align-items: center;
justify-content: space-between;
padding: 5rem 5%;
position: relative;
overflow: hidden;
background: linear-gradient(135deg, rgba(217, 70, 239, 0.1), rgba(8, 145, 178, 0.1));
}

.hero::before {
content: '';
position: absolute;
top: -50%;
right: -10%;
width: 600px;
height: 600px;
background: radial-gradient(circle, rgba(217, 70, 239, 0.15), transparent);
border-radius: 50%;
pointer-events: none;
}

.hero-content {
flex: 1;
max-width: 650px;
z-index: 1;
}

.hero-tag {
display: inline-block;
padding: 0.6rem 1.2rem;
background: linear-gradient(135deg, var(--primary), var(--secondary));
color: white;
border-radius: 50px;
font-size: 0.875rem;
font-weight: 700;
margin-bottom: 1.5rem;
text-transform: uppercase;
letter-spacing: 1.5px;
box-shadow: 0 4px 15px rgba(217, 70, 239, 0.3);
}

.hero h1 {
font-size: clamp(2.5rem, 8vw, 3.5rem);
line-height: 1.1;
margin-bottom: 1rem;
color: var(--dark);
}

.hero h1 span {
background: linear-gradient(135deg, var(--primary), var(--secondary));
-webkit-background-clip: text;
-webkit-text-fill-color: transparent;
background-clip: text;
}

.hero-desc {
font-size: 1.1rem;
color: var(--gray);
margin-bottom: 2rem;
line-height: 1.8;
}

.hero-buttons {
display: flex;
gap: 1rem;
flex-wrap: wrap;
}

.btn {
padding: 0.875rem 2rem;
border-radius: 8px;
text-decoration: none;
font-weight: 600;
transition: all 0.3s ease;
border: none;
cursor: pointer;
font-size: 1rem;
}

.btn-primary {
background: linear-gradient(135deg, var(--primary), var(--secondary));
color: white;
box-shadow: 0 10px 25px rgba(217, 70, 239, 0.3);
}

.btn-primary {
transform: translateY(-3px);
box-shadow: 0 15px 35px rgba(217, 70, 239, 0.4);
}

.btn-secondary {
background: white;
color: var(--primary);
border: 2px solid var(--primary);
}

.btn-secondary {
background: var(--primary);
color: white;
transform: translateY(-3px);
}

.hero-image {
flex: 1;
display: flex;
justify-content: center;
align-items: center;
position: relative;
}

.hero-image-box {
width: 100%;
max-width: 400px;
aspect-ratio: 1;
background: linear-gradient(135deg, var(--primary), var(--secondary));
border-radius: 20px;
display: flex;
align-items: center;
justify-content: center;
color: white;
font-size: 5rem;
box-shadow: 0 20px 60px rgba(217, 70, 239, 0.25);
}

/* Sections */
section {
padding: 5rem 5%;
max-width: 1200px;
margin: 0 auto;
}

.section-header {
text-align: center;
margin-bottom: 3rem;
}

.section-header h2 {
font-size: clamp(2rem, 5vw, 2.5rem);
margin-bottom: 1rem;
color: var(--dark);
}

.section-header p {
font-size: 1.1rem;
color: var(--gray);
max-width: 700px;
margin: 0 auto;
}

/* Grid */
.grid {
display: grid;
grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
gap: 2rem;
margin-top: 2rem;
}

.grid-3 {
grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
}

.grid-2 {
grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
}

/* Card */
.card {
background: white;
border-radius: 12px;
padding: 2rem;
border: 1px solid var(--border);
transition: all 0.3s ease;
cursor: pointer;
position: relative;
overflow: hidden;
}

.card::before {
content: '';
position: absolute;
top: 0;
left: 0;
width: 100%;
height: 4px;
background: linear-gradient(90deg, var(--primary), var(--secondary));
transform: scaleX(0);
transform-origin: left;
transition: transform 0.3s ease;
}

.card:hover::before {
transform: scaleX(1);
}

.card {
transform: translateY(-8px);
box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
}

.card-icon {
font-size: 2.5rem;
margin-bottom: 1rem;
}

.card h3 {
font-size: 1.25rem;
margin-bottom: 0.5rem;
color: var(--dark);
}

.card p {
color: var(--gray);
line-height: 1.7;
}

/* Stats */
.stats-grid {
display: grid;
grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
gap: 2rem;
margin-top: 2rem;
}

.stat-box {
background: white;
padding: 2rem;
border-radius: 12px;
text-align: center;
border: 2px solid var(--border);
transition: all 0.3s ease;
}

.stat-box {
border-color: var(--primary);
transform: translateY(-5px);
}

.stat-number {
font-size: 2.5rem;
font-weight: 800;
background: linear-gradient(135deg, var(--primary), var(--secondary));
-webkit-background-clip: text;
-webkit-text-fill-color: transparent;
background-clip: text;
margin-bottom: 0.5rem;
}

.stat-label {
color: var(--gray);
font-weight: 600;
}

/* Courses */
.course-item {
background: white;
padding: 2rem;
border-radius: 12px;
border-left: 4px solid var(--primary);
margin-bottom: 1.5rem;
transition: all 0.3s ease;
}

.course-item {
box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
transform: translateX(5px);
}

.course-title {
font-size: 1.25rem;
font-weight: 700;
color: var(--dark);
margin-bottom: 0.5rem;
}

.course-desc {
color: var(--gray);
line-height: 1.7;
margin-bottom: 1rem;
}

.course-meta {
display: flex;
gap: 1.5rem;
font-size: 0.9rem;
color: var(--secondary);
font-weight: 600;
}

.course-meta span {
display: flex;
align-items: center;
gap: 0.5rem;
}

/* Facilities */
.facility-list {
display: grid;
grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
gap: 1.5rem;
}

.facility-item {
display: flex;
gap: 1rem;
padding: 1.5rem;
background: white;
border-radius: 12px;
border: 1px solid var(--border);
}

.facility-icon {
font-size: 2rem;
flex-shrink: 0;
}

.facility-text h4 {
color: var(--dark);
margin-bottom: 0.3rem;
}

.facility-text p {
color: var(--gray);
font-size: 0.9rem;
}

/* Location */
.location-info {
background: white;
padding: 2rem;
border-radius: 12px;
border: 2px solid var(--border);
margin-top: 2rem;
}

.location-item {
display: flex;
gap: 1rem;
margin-bottom: 1.5rem;
padding-bottom: 1.5rem;
border-bottom: 1px solid var(--border);
}

.location-item {
border-bottom: none;
margin-bottom: 0;
padding-bottom: 0;
}

.location-icon {
font-size: 1.5rem;
color: var(--primary);
flex-shrink: 0;
}

.location-item h4 {
color: var(--dark);
margin-bottom: 0.3rem;
}

.location-item p {
color: var(--gray);
}

/* Highlights */
.highlight-box {
background: linear-gradient(135deg, var(--primary), var(--secondary));
color: white;
padding: 3rem;
border-radius: 16px;
text-align: center;
margin: 2rem 0;
box-shadow: 0 15px 40px rgba(217, 70, 239, 0.3);
}

.highlight-box h3 {
font-size: 2rem;
margin-bottom: 1rem;
}

.highlight-box p {
font-size: 1.1rem;
opacity: 0.95;
line-height: 1.8;
}

/* Contact Form */
.form-group {
margin-bottom: 1.5rem;
}

label {
display: block;
margin-bottom: 0.5rem;
font-weight: 600;
color: var(--dark);
}

input,
textarea,
select {
width: 100%;
padding: 0.875rem;
border: 1px solid var(--border);
border-radius: 8px;
font-family: inherit;
font-size: 1rem;
transition: border-color 0.3s ease;
}

input,
textarea,
select {
outline: none;
border-color: var(--primary);
box-shadow: 0 0 0 3px rgba(217, 70, 239, 0.1);
}

textarea {
resize: vertical;
min-height: 120px;
}

.form-row {
display: grid;
grid-template-columns: 1fr 1fr;
gap: 1rem;
}

/* Footer */
footer {
background: var(--dark);
color: white;
padding: 3rem 5%;
}

.footer-content {
max-width: 1200px;
margin: 0 auto;
display: grid;
grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
gap: 2rem;
margin-bottom: 2rem;
}

.footer-section h4 {
margin-bottom: 1rem;
color: var(--primary);
}

.footer-section p,
.footer-section a {
color: rgba(255, 255, 255, 0.7);
text-decoration: none;
display: block;
margin-bottom: 0.5rem;
transition: color 0.3s ease;
}

.footer-section a {
color: var(--primary);
}

.footer-bottom {
text-align: center;
border-top: 1px solid rgba(255, 255, 255, 0.1);
padding-top: 2rem;
color: rgba(255, 255, 255, 0.6);
}

/* Responsive */
@media (max-width: 768px) {
.hero {
flex-direction: column;
padding: 3rem 5%;
margin-top: 80px;
}

.hero-image {
margin-top: 2rem;
}

.nav-links {
gap: 1rem;
font-size: 0.9rem;
}

.form-row {
grid-template-columns: 1fr;
}

.hero-buttons {
flex-direction: column;
}

.btn {
width: 100%;
text-align: center;
}

.course-meta {
flex-direction: column;
gap: 0.5rem;
}
}
</style>

</head> <body>

<!-- Navigation -->

<nav> <div class="nav-brand">🎓 KPRIT-COE</div> <ul class="nav-links"> <li><a href="#home">Home</a></li> <li><a href="#about">About</a></li> <li><a href="#courses">Courses</a></li> <li><a href="#facilities">Facilities</a></li> <li><a href="#placements">Placements</a></li> <li><a href="#contact">Contact</a></li> </ul> </nav>

<!-- Hero Section -->

<section class="hero" id="home"> <div class="hero-content"> <span class="hero-tag">Welcome to KPRIT</span> <h1>KPRIT College of <span>Engineering</span></h1> <p class="hero-desc">A premier autonomous engineering institution in Hyderabad, committed to academic excellence, innovation, and developing skilled professionals for the tech industry.</p> <div class="hero-buttons"> <a href="#about" class="btn btn-primary">Learn More</a> <a href="#contact" class="btn btn-secondary">Get In Touch</a> </div> </div> <div class="hero-image"> <div class="hero-image-box">🏫</div> </div> </section>

<!-- About Section -->

<section id="about"> <div class="section-header"> <h2>About KPRIT</h2> <p>Understanding Our Institution's Mission and Vision</p> </div>

<div class="grid grid-2"> <div class="card"> <div class="card-icon">🎯</div> <h3>Our Mission</h3> <p>To provide quality technical education with a focus on practical skill development, innovation, and character building to create professionals who can contribute significantly to society and industry.</p> </div>

<div class="card">
  <div class="card-icon">⭐</div>
  <h3>Our Vision</h3>
  <p>To be recognized as a leading engineering institution that develops competent, ethical, and innovative engineers capable of addressing global challenges and advancing technology.</p>
</div>

<div class="card">
  <div class="card-icon">📚</div>
  <h3>Academic Excellence</h3>
  <p>Offering rigorous curriculum aligned with industry standards, modern teaching methodologies, and continuous skill enhancement programs for students.</p>
</div>

<div class="card">
  <div class="card-icon">🤝</div>
  <h3>Industry Interface</h3>
  <p>Strong collaborations with leading tech companies for internships, workshops, and placement opportunities ensuring students gain real-world exposure.</p>
</div>

</div>

<div class="highlight-box"> <h3>KPRIT at a Glance</h3> <p>Established in 2010 | 22-Acre Green Campus | AICTE Approved | Autonomous Institution | Affiliated to Osmania University</p> </div>

<div class="stats-grid"> <div class="stat-box"> <div class="stat-number">2010</div> <div class="stat-label">Year Established</div> </div> <div class="stat-box"> <div class="stat-number">22</div> <div class="stat-label">Acres Campus</div> </div> <div class="stat-box"> <div class="stat-number">120+</div> <div class="stat-label">Annual Intake</div> </div> <div class="stat-box"> <div class="stat-number">90%+</div> <div class="stat-label">Placement Rate</div> </div> </div> </section>

<!-- Courses Section -->

<section id="courses"> <div class="section-header"> <h2>Academic Programs</h2> <p>Comprehensive Engineering and Management Education</p> </div>

<div class="course-item"> <div class="course-title">🖥️ Computer Science & Engineering (CSE)</div> <div class="course-desc">Comprehensive program covering programming, algorithms, databases, operating systems, software development, web technologies, and computing fundamentals.</div> <div class="course-meta"> <span>📊 Intake: 120</span> <span>🎓 Duration: 4 Years</span> <span>✓ AICTE Approved</span> </div> </div>

<div class="course-item"> <div class="course-title">🤖 CSE - Artificial Intelligence & Machine Learning</div> <div class="course-desc">Specialized branch combining computer science with AI, machine learning, deep learning, data analytics, and intelligent systems development.</div> <div class="course-meta"> <span>📊 Intake: 120</span> <span>🎓 Duration: 4 Years</span> <span>✓ Latest Technology</span> </div> </div>

<div class="course-item"> <div class="course-title">💼 Master of Business Administration (MBA)</div> <div class="course-desc">Postgraduate management program designed for students interested in business strategy, leadership, entrepreneurship, and organizational management.</div> <div class="course-meta"> <span>📊 Intake: 20</span> <span>🎓 Duration: 2 Years</span> <span>✓ Industry Focus</span> </div> </div> </section>

<!-- Facilities Section -->

<section id="facilities"> <div class="section-header"> <h2>Campus & Infrastructure</h2> <p>Modern Facilities Supporting Academic and Co-curricular Excellence</p> </div>

<div class="facility-list"> <div class="facility-item"> <div class="facility-icon">📱</div> <div class="facility-text"> <h4>Smart Classrooms</h4> <p>ICT-enabled classrooms with interactive boards, projectors, and connectivity for enhanced learning experience.</p> </div> </div>

<div class="facility-item">
  <div class="facility-icon">🔬</div>
  <div class="facility-text">
    <h4>Advanced Laboratories</h4>
    <p>Well-equipped labs for programming, databases, networks, IoT, robotics, and other practical skill development.</p>
  </div>
</div>

<div class="facility-item">
  <div class="facility-icon">📖</div>
  <div class="facility-text">
    <h4>Central Library</h4>
    <p>Comprehensive library with thousands of books, journals, and digital resources for academic reference.</p>
  </div>
</div>

<div class="facility-item">
  <div class="facility-icon">🏃</div>
  <div class="facility-text">
    <h4>Sports & Gymnasium</h4>
    <p>Full-equipped sports facilities and gymnasium for physical fitness and wellness programs.</p>
  </div>
</div>

<div class="facility-item">
  <div class="facility-icon">🏠</div>
  <div class="facility-text">
    <h4>Hostel Facilities</h4>
    <p>Comfortable hostel accommodations with all modern amenities for outstation students.</p>
  </div>
</div>

<div class="facility-item">
  <div class="facility-icon">🍽️</div>
  <div class="facility-text">
    <h4>Cafeteria & Food Court</h4>
    <p>Hygienic food court offering diverse cuisine options and healthy meal choices for students.</p>
  </div>
</div>

<div class="facility-item">
  <div class="facility-icon">🚍</div>
  <div class="facility-text">
    <h4>Transport Services</h4>
    <p>College-operated transport with routes covering major areas in and around Hyderabad.</p>
  </div>
</div>

<div class="facility-item">
  <div class="facility-icon">💻</div>
  <div class="facility-text">
    <h4>Computer Centre</h4>
    <p>High-speed internet connectivity and powerful computing infrastructure for all students.</p>
  </div>
</div>

</div> </section>

<!-- Placements Section -->

<section id="placements"> <div class="section-header"> <h2>Placements & Career Support</h2> <p>Dedicated Support for Student Placement Success</p> </div>

<div class="grid grid-3"> <div class="card"> <div class="card-icon">🎯</div> <h3>Placement Cell</h3> <p>Dedicated placement team coordinating with companies, conducting mock interviews, and ensuring maximum student placements.</p> </div>

<div class="card">
  <div class="card-icon">📖</div>
  <h3>Training Programs</h3>
  <p>Comprehensive training in technical skills, aptitude, communication, and interview preparation conducted by industry experts.</p>
</div>

<div class="card">
  <div class="card-icon">🤝</div>
  <h3>Industry Interactions</h3>
  <p>Regular seminars, workshops, and industry visits providing exposure to current trends and recruitment opportunities.</p>
</div>

<div class="card">
  <div class="card-icon">💼</div>
  <h3>Internship Programs</h3>
  <p>Structured internship opportunities with leading tech companies gaining hands-on experience and building professional network.</p>
</div>

<div class="card">
  <div class="card-icon">📈</div>
  <h3>Career Counseling</h3>
  <p>One-on-one career guidance helping students identify strengths, develop skills, and plan their career path.</p>
</div>

<div class="card">
  <div class="card-icon">🏆</div>
  <h3>Alumni Network</h3>
  <p>Strong alumni community providing mentorship, networking opportunities, and career guidance to current students.</p>
</div>

</div>

<div class="highlight-box"> <h3>Placement Excellence</h3> <p>Average Package: ₹4.5 - 6.5 LPA | 90%+ Placement Rate | Placements across India with companies like TCS, Infosys, Wipro, HCL, and emerging startups</p> </div> </section>

<!-- Location Section -->

<section> <div class="section-header"> <h2>Location & Contact</h2> <p>Easy to Access from Anywhere in Hyderabad</p> </div>

<div class="location-info"> <div class="location-item"> <div class="location-icon">📍</div> <div> <h4>Campus Address</h4> <p>Survey No. 1140, Ghanpur, Ghatkesar, Hyderabad, Telangana - 500088</p> </div> </div>

<div class="location-item">
  <div class="location-icon">📞</div>
  <div>
    <h4>Phone</h4>
    <p>+91-40-2334-7777 | +91-40-2334-7778</p>
  </div>
</div>

<div class="location-item">
  <div class="location-icon">✉️</div>
  <div>
    <h4>Email</h4>
    <p>info@kpritcoe.in | admissions@kpritcoe.in</p>
  </div>
</div>

<div class="location-item">
  <div class="location-icon">🌐</div>
  <div>
    <h4>Website</h4>
    <p><a href="https://kpritcoe.in" target="_blank">www.kpritcoe.in</a></p>
  </div>
</div>

<div class="location-item">
  <div class="location-icon">🚗</div>
  <div>
    <h4>Directions</h4>
    <p>Located on the outskirts of Hyderabad, easily accessible via ORR. Transport services available from major city areas.</p>
  </div>
</div>

</div> </section>

<!-- Contact Form Section -->

<section id="contact"> <div class="section-header"> <h2>Connect With KPRIT</h2> <p>Have questions? Reach out to us!</p> </div>

<div style="max-width: 700px; margin: 0 auto;"> <form onsubmit="event.preventDefault(); alert('Thank you for reaching out! Our team will contact you soon.');"> <div class="form-row"> <div class="form-group"> <label for="name">Full Name *</label> <input type="text" id="name" name="name" required placeholder="Your Name"> </div> <div class="form-group"> <label for="email">Email Address *</label> <input type="email" id="email" name="email" required placeholder="your@email.com"> </div> </div>

  <div class="form-row">
    <div class="form-group">
      <label for="phone">Phone Number</label>
      <input type="tel" id="phone" name="phone" placeholder="+91">
    </div>
    <div class="form-group">
      <label for="subject">Subject *</label>
      <input type="text" id="subject" name="subject" required placeholder="Inquiry about...">
    </div>
  </div>

  <div class="form-group">
    <label for="message">Message *</label>
    <textarea id="message" name="message" required placeholder="Tell us more about your inquiry..."></textarea>
  </div>

  <button type="submit" class="btn btn-primary" style="width: 100%; text-align: center;">Send Message</button>
</form>

</div> </section>

<!-- Footer -->

<footer> <div class="footer-content"> <div class="footer-section"> <h4>About KPRIT</h4> <p>KPRIT College of Engineering is a leading autonomous institution dedicated to academic excellence and student development.</p> </div> <div class="footer-section"> <h4>Quick Links</h4> <a href="#about">About Us</a> <a href="#courses">Courses</a> <a href="#facilities">Facilities</a> <a href="#contact">Contact</a> </div> <div class="footer-section"> <h4>Important Info</h4> <p>Phone: +91-40-2334-7777</p> <p>Email: info@kpritcoe.in</p> <p>Campus: Ghanpur, Ghatkesar</p> </div> </div> <div class="footer-bottom"> <p>&copy; 2024 KPRIT College of Engineering. All rights reserved.</p> <p>Website created as part of Web Design & Development Course</p> </div> </footer>

</body> </html>

Close
