# Ex02 Commercial Website
## Date:

## AIM
To create a commercial website using CSS Flexbox.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for Homepage, Products / Services, About Us, Contact Details and User Account.

### STEP 5
Include social media links at the footer with copyright information.

### STEP 6
Define global styles for fonts, colors, and layout.

### STEP 7
Style the header, navigation bar, and sections.

### STEP 8
Use Flexbox for layout design.

### STEP 9
Add hover effects and transitions for interactivity.

### STEP 10
Add Images and Media.

### STEP 11
Use optimized images for a professional look.

### STEP 12
Open the HTML file in a browser to check layout and functionality.

### STEP 13
Fix styling issues and refine content placement.

### STEP 14
Deploy the website.

### STEP 15
Upload to GitHub Pages for free hosting.

## PROGRAM

index.html
```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nova | Business Solutions</title>
    <link rel="stylesheet" href="./style.css">
</head>

<body>

    <!-- Header -->
    <header>
        <div class="logo">
            NOVA<span>.</span>
            <small>BUSINESS SOLUTIONS</small>
        </div>

        <nav>
            <a href="#home">Home</a>
            <a href="#services">Our Services</a>
            <a href="#special">Packages</a>
            <a href="#about">About Us</a>
            <a href="#contact">Contact</a>
        </nav>

        <a href="#contact" class="nav-button">Get Started</a>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">

        <div class="hero-content">
            <p class="eyebrow">YOUR PARTNER IN BUSINESS GROWTH</p>

            <h1>Big ideas.<span>Better business.</span></h1>

            <p class="hero-text">
                Transform your ideas into success with innovative
                digital solutions, creative strategies and expert
                business guidance.
            </p>

            <a href="#services" class="main-button">
                Explore Our Services →
            </a>

            <p class="hero-note">
                Built on trust. Driven by innovation.
            </p>
        </div>

        <div class="hero-image">
            <img src="https://images.unsplash.com/photo-1521737711867-e3b97375f902?w=900" alt="Business team">
        </div>

    </section>

    <!-- Features Section -->
    <section class="categories">

        <div class="category">
            <span>💡</span>
            <h3>Innovation</h3>
            <p>Creative business solutions</p>
        </div>

        <div class="category">
            <span>📈</span>
            <h3>Business Growth</h3>
            <p>Strategies for success</p>
        </div>

        <div class="category">
            <span>🤝</span>
            <h3>Trusted Partners</h3>
            <p>Building strong relationships</p>
        </div>

        <div class="category">
            <span>🎯</span>
            <h3>Quality Results</h3>
            <p>Focused on your goals</p>
        </div>

    </section>

    <!-- Services Section -->
    <section class="services" id="services">

        <div class="section-heading">
            <p class="eyebrow">SOLUTIONS DESIGNED FOR YOU</p>
            <h2>Everything your business needs.</h2>
            <p>Discover our professional business services.</p>
        </div>

        <div class="service-container">

            <div class="service-card">
                <img src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?w=600" alt="Web development">

                <div class="card-info">
                    <span>DIGITAL SOLUTIONS</span>
                    <h3>Web Development</h3>
                    <p>Modern and responsive websites for your business.</p>
                    <a href="#contact" class="text-link">Learn More →</a>
                </div>
            </div>

            <div class="service-card">
                <img src="https://images.unsplash.com/photo-1460925895917-afdab827c52f?w=600" alt="Digital marketing">

                <div class="card-info">
                    <span>BUSINESS GROWTH</span>
                    <h3>Digital Marketing</h3>
                    <p>Reach more customers with effective marketing strategies.</p>
                    <a href="#contact" class="text-link">Learn More →</a>
                </div>
            </div>

            <div class="service-card">
                <img src="https://images.unsplash.com/photo-1552664730-d307ca884978?w=600" alt="Business consulting">

                <div class="card-info">
                    <span>EXPERT GUIDANCE</span>
                    <h3>Business Consulting</h3>
                    <p>Expert advice to improve your business performance.</p>
                    <a href="#contact" class="text-link">Learn More →</a>
                </div>
            </div>

            <div class="service-card">
                <img src="https://images.unsplash.com/photo-1561070791-2526d30994b5?w=600" alt="Brand design">

                <div class="card-info">
                    <span>CREATIVE SOLUTIONS</span>
                    <h3>Brand Design</h3>
                    <p>Create a unique and memorable brand identity.</p>
                    <a href="#contact" class="text-link">Learn More →</a>
                </div>
            </div>

        </div>

    </section>

    <!-- Special Package Section -->
    <section class="special" id="special">

        <div class="special-image">
            <img src="https://images.unsplash.com/photo-1522071820081-009f0129c71c?w=800" alt="Startup business team">
        </div>

        <div class="special-content">

            <p class="eyebrow">START SOMETHING GREAT</p>

            <h2>Give your business the perfect start.</h2>

            <p>
                Launch your business with our affordable startup
                package. Get everything you need to establish
                a professional online presence.
            </p>

            <h3>STARTUP BUSINESS PACKAGE</h3>

            <h2 class="offer-price">
                ₹4,999 <span>Starting at</span>
            </h2>

            <a href="#contact" class="main-button">
                Get Your Package →
            </a>

        </div>

    </section>

    <!-- About Section -->
    <section class="about" id="about">

        <div class="about-content">

            <p class="eyebrow">THE PEOPLE BEHIND NOVA</p>

            <h2>More than a company. Your growth partner.</h2>

            <p>
                At Nova, we believe every business deserves
                the opportunity to succeed. Our team combines
                creativity, technology and business expertise
                to deliver meaningful solutions.
            </p>

            <p>
                From small startups to growing companies,
                we help businesses build their identity,
                reach new customers and achieve long-term success.
            </p>

            <a href="#contact" class="text-link">
                Let's work together →
            </a>

        </div>

        <div class="about-image">
            <img src="https://images.unsplash.com/photo-1497366754035-f200968a6e72?w=800" alt="Modern business office">
        </div>

    </section>

    <!-- Quote Section -->
    <section class="quote">

        <p>
            “Great businesses begin with great ideas
            and the courage to grow.”
        </p>

        <span>— NOVA BUSINESS SOLUTIONS</span>

    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">

        <div class="section-heading">
            <p class="eyebrow">LET'S BUILD SOMETHING TOGETHER</p>
            <h2>Get in touch with us.</h2>
            <p>We would love to hear about your business.</p>
        </div>

        <div class="contact-container">

            <div class="contact-info">
                <h3>Contact Information</h3>

                <p>📍 Chennai, Tamil Nadu, India</p>
                <p>✉ Email: info@nova.example</p>
                <p>☎ Phone: +91 98765 43210</p>
                <p>🕒 Monday - Saturday: 9 AM - 6 PM</p>
            </div>

            <form onsubmit="event.preventDefault(); alert('Thank you for contacting Nova! This is a demo form.');">

                <input type="text" placeholder="Your Name" required>

                <input type="email" placeholder="Your Email" required>

                <input type="text" placeholder="Business Name" required>

                <textarea rows="5" placeholder="Your Message" required></textarea>

                <button type="submit" class="main-button">
                    Send Message →
                </button>

            </form>

        </div>

    </section>

    <!-- Footer -->
    <footer>

        <div class="footer-logo">
            NOVA<span>.</span>
            <p>BIG IDEAS. BETTER BUSINESS.</p>
        </div>

        <div class="footer-links">
            <a href="#home">Home</a>
            <a href="#services">Services</a>
            <a href="#about">About</a>
            <a href="#contact">Contact</a>
        </div>

        <div class="social-links">
            <a href="https://www.instagram.com/">Instagram</a>
            <a href="https://www.facebook.com/">Facebook</a>
            <a href="https://www.linkedin.com/">LinkedIn</a>
        </div>

        <p class="copyright">
            © 2026 Nova Business. All Rights Reserved.
        </p>

    </footer>

</body>

</html>
```

style.css
```
/* Global Styles */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: Arial, sans-serif;
    background-color: #f8f6f0;
    color: #24354b;
}

a {
    text-decoration: none;
}

/* Header */

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 25px 8%;
    background: #f8f6f0;
    border-bottom: 1px solid #e0ddd5;
}

.logo {
    font-size: 28px;
    font-weight: bold;
    letter-spacing: 4px;
}

.logo span {
    color: #b68b55;
}

.logo small {
    display: block;
    font-size: 10px;
    letter-spacing: 3px;
    text-align: center;
    margin-top: 5px;
}

nav {
    display: flex;
    gap: 30px;
}

nav a {
    color: #24354b;
    font-size: 14px;
    font-weight: bold;
    transition: 0.3s;
}

nav a:hover {
    color: #b68b55;
}

/* Buttons */

.nav-button,
.main-button {
    display: inline-block;
    background-color: #24354b;
    color: white;
    padding: 15px 25px;
    border-radius: 30px;
    font-size: 14px;
    font-weight: bold;
    border: none;
    cursor: pointer;
    transition: 0.3s;
}

.nav-button:hover,
.main-button:hover {
    background-color: #a47b48;
    transform: translateY(-3px);
}

/* Hero Section */

.hero {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 70px;
    padding: 80px 8%;
}

.hero-content,
.hero-image {
    flex: 1;
    min-width: 0;
}

.eyebrow {
    color: #a47b48;
    font-size: 11px;
    font-weight: bold;
    letter-spacing: 3px;
    margin-bottom: 25px;
}

.hero h1 {
    font-size: 65px;
    line-height: 1.2;
    margin-bottom: 25px;
}

.hero h1 span {
    display: block;
    color: #b68b55;
    font-style: italic;
}

.hero-text {
    font-size: 17px;
    line-height: 1.8;
    color: #69717a;
    max-width: 480px;
    margin-bottom: 30px;
}

.hero-note {
    font-size: 12px;
    color: #a47b48;
    margin-top: 25px;
}

.hero-image img {
    display: block;
    width: 100%;
    height: 430px;
    object-fit: cover;
    border-radius: 180px 180px 15px 15px;
    box-shadow: 12px 12px 0 #e4dacb;
}

/* Features Section */

.categories {
    display: flex;
    justify-content: space-around;
    align-items: center;
    gap: 25px;
    background-color: #eae5db;
    padding: 40px 8%;
}

.category {
    flex: 1;
    text-align: center;
}

.category span {
    font-size: 32px;
}

.category h3 {
    font-size: 16px;
    margin: 15px 0 10px;
}

.category p {
    font-size: 13px;
    color: #69717a;
}

/* Services Section */

.services {
    padding: 80px 10%;
}

.section-heading {
    text-align: center;
    margin-bottom: 45px;
}

.section-heading h2 {
    font-size: 38px;
    margin-bottom: 20px;
}

.section-heading p:not(.eyebrow) {
    font-size: 15px;
    color: #69717a;
}

.service-container {
    display: flex;
    justify-content: center;
    align-items: stretch;
    gap: 25px;
}

.service-card {
    display: flex;
    flex-direction: column;
    flex: 1;
    min-width: 0;
    background-color: white;
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 6px 20px rgba(0, 0, 0, 0.06);
    transition: 0.3s;
}

.service-card:hover {
    transform: translateY(-10px);
    box-shadow: 0 12px 25px rgba(0, 0, 0, 0.12);
}

.service-card img {
    display: block;
    width: 100%;
    height: 220px;
    object-fit: cover;
}

.card-info {
    display: flex;
    flex-direction: column;
    flex: 1;
    padding: 25px 20px;
}

.card-info span {
    color: #a47b48;
    font-size: 10px;
    font-weight: bold;
    letter-spacing: 1px;
}

.card-info h3 {
    font-size: 21px;
    margin: 18px 0 12px;
}

.card-info p {
    font-size: 14px;
    line-height: 1.7;
    color: #69717a;
    margin-bottom: 20px;
}

.card-info .text-link {
    margin-top: auto;
}

.text-link {
    color: #a47b48;
    font-size: 14px;
    font-weight: bold;
}

.text-link:hover {
    text-decoration: underline;
}

/* Special Package Section */

.special {
    display: flex;
    align-items: center;
    gap: 60px;
    padding: 65px 9%;
    background-color: #e7dfd1;
}

.special-image,
.special-content {
    flex: 1;
    min-width: 0;
}

.special-image img {
    display: block;
    width: 100%;
    height: 360px;
    object-fit: cover;
    border-radius: 12px;
}

.special-content h2 {
    font-size: 38px;
    margin-bottom: 25px;
}

.special-content p:not(.eyebrow) {
    font-size: 15px;
    line-height: 1.8;
    color: #69717a;
    margin-bottom: 25px;
}

.special-content h3 {
    font-size: 13px;
    letter-spacing: 2px;
    margin-bottom: 15px;
}

.special-content .offer-price {
    font-size: 40px;
    color: #a47b48;
}

.offer-price span {
    font-size: 15px;
}

/* About Section */

.about {
    display: flex;
    align-items: center;
    gap: 60px;
    padding: 80px 9%;
}

.about-content,
.about-image {
    flex: 1;
    min-width: 0;
}

.about-content h2 {
    font-size: 38px;
    margin-bottom: 25px;
}

.about-content p:not(.eyebrow) {
    font-size: 15px;
    line-height: 1.9;
    color: #69717a;
    margin-bottom: 20px;
}

.about-image img {
    display: block;
    width: 100%;
    height: 370px;
    object-fit: cover;
    border-radius: 12px;
}

/* Quote Section */

.quote {
    background-color: #34465c;
    color: white;
    text-align: center;
    padding: 65px 10%;
}

.quote p {
    font-size: 27px;
    font-weight: bold;
    font-style: italic;
    margin-bottom: 25px;
}

.quote span {
    font-size: 11px;
    letter-spacing: 4px;
    color: #d9b88d;
}

/* Contact Section */

.contact {
    padding: 70px 9%;
}

.contact-container {
    display: flex;
    align-items: stretch;
    gap: 40px;
}

.contact-info {
    flex: 1;
    background-color: #eae5db;
    padding: 35px;
    border-radius: 12px;
}

.contact-info h3 {
    font-size: 24px;
    margin-bottom: 25px;
}

.contact-info p {
    font-size: 15px;
    line-height: 1.8;
    margin-bottom: 15px;
}

form {
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 15px;
}

input,
textarea {
    width: 100%;
    padding: 15px;
    border: 1px solid #d5cfc5;
    border-radius: 8px;
    background-color: white;
    font-family: Arial, sans-serif;
    font-size: 14px;
}

textarea {
    resize: vertical;
}

input:focus,
textarea:focus {
    outline: 2px solid #b68b55;
}

/* Footer */

footer {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 25px;
    background-color: #1d2b3c;
    color: white;
    padding: 50px 8% 25px;
    text-align: center;
}

.footer-logo {
    font-size: 32px;
    font-weight: bold;
    letter-spacing: 5px;
    color: #d9b88d;
}

.footer-logo span {
    color: white;
}

.footer-logo p {
    font-size: 10px;
    letter-spacing: 3px;
    margin-top: 15px;
}

.footer-links,
.social-links {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 30px;
}

.footer-links a,
.social-links a {
    color: #f0e7da;
    font-size: 13px;
}

.footer-links a:hover,
.social-links a:hover {
    color: #d9b88d;
}

.copyright {
    width: 100%;
    border-top: 1px solid #526071;
    padding-top: 25px;
    font-size: 12px;
    color: #c6c6c6;
}

/* Responsive Design */

@media (max-width: 1000px) {

    header {
        flex-wrap: wrap;
        gap: 20px;
    }

    .service-container {
        flex-wrap: wrap;
    }

    .service-card {
        flex: 1 1 40%;
    }

    .hero h1 {
        font-size: 48px;
    }
}

@media (max-width: 768px) {

    header {
        flex-direction: column;
        gap: 25px;
    }

    nav {
        flex-wrap: wrap;
        justify-content: center;
        gap: 15px;
    }

    .hero,
    .special,
    .about,
    .contact-container {
        flex-direction: column;
        gap: 35px;
    }

    .hero,
    .special,
    .about {
        padding: 45px 6%;
    }

    .hero-content,
    .special-content,
    .about-content {
        text-align: center;
    }

    .hero-image,
    .special-image,
    .about-image {
        width: 100%;
    }

    .hero h1 {
        font-size: 42px;
    }

    .hero-image img,
    .special-image img,
    .about-image img {
        height: 320px;
    }

    .categories {
        flex-wrap: wrap;
    }

    .category {
        flex: 1 1 40%;
    }

    .service-card {
        flex: 1 1 100%;
    }

    .section-heading h2,
    .special-content h2,
    .about-content h2 {
        font-size: 30px;
    }

    .contact-info,
    form {
        width: 100%;
    }

    .quote p {
        font-size: 22px;
    }
}
```


## OUTPUT
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-4.png)

## RESULT
The program for creating commercial website using CSS Flexbox is executed successfully.
