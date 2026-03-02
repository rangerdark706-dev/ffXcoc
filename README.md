<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ultimate Gamer Zone | Free Fire & CoC</title>
    <style>
        /* --- CSS VARIABLES & RESET --- */
        :root {
            --bg-dark: #050510;
            --bg-card: #0f0f1f;
            --neon-cyan: #00f3ff;
            --neon-purple: #bc13fe;
            --neon-orange: #ff9900;
            --neon-blue: #3b82f6;
            --text-main: #ffffff;
            --text-muted: #a0a0b0;
            --font-main: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            --font-heading: 'Impact', 'Arial Black', sans-serif;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            background-color: var(--bg-dark);
            color: var(--text-main);
            font-family: var(--font-main);
            overflow-x: hidden;
            line-height: 1.6;
        }

        /* --- TYPOGRAPHY --- */
        h1, h2, h3 {
            font-family: var(--font-heading);
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        .glow-text-cyan {
            text-shadow: 0 0 10px var(--neon-cyan), 0 0 20px var(--neon-cyan);
            color: var(--neon-cyan);
        }

        .glow-text-purple {
            text-shadow: 0 0 10px var(--neon-purple), 0 0 20px var(--neon-purple);
            color: var(--neon-purple);
        }

        /* --- NAVIGATION --- */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 1rem 5%;
            background: rgba(5, 5, 16, 0.9);
            backdrop-filter: blur(10px);
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
            transition: all 0.3s ease;
        }

        nav.sticky {
            padding: 0.5rem 5%;
            background: rgba(5, 5, 16, 0.95);
            box-shadow: 0 5px 20px rgba(0, 243, 255, 0.1);
        }

        .logo {
            font-size: 1.5rem;
            font-weight: bold;
            font-family: var(--font-heading);
            background: linear-gradient(90deg, var(--neon-cyan), var(--neon-purple));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .nav-links {
            display: flex;
            gap: 2rem;
            list-style: none;
        }

        .nav-links a {
            color: var(--text-main);
            text-decoration: none;
            font-weight: 600;
            position: relative;
            transition: color 0.3s;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            width: 0;
            height: 2px;
            bottom: -5px;
            left: 0;
            background-color: var(--neon-cyan);
            transition: width 0.3s;
        }

        .nav-links a:hover {
            color: var(--neon-cyan);
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .hamburger {
            display: none;
            cursor: pointer;
            font-size: 1.5rem;
        }

        /* --- HERO SECTION --- */
        .hero {
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            position: relative;
            background: url('https://image.qwenlm.ai/public_source/e30eb053-0c20-4bea-a0c1-9587b3971e17/12ffb43a0-1c01-412f-b153-0ce463295001.png') no-repeat center center/cover;
        }

        .hero-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(to bottom, rgba(5, 5, 16, 0.7), var(--bg-dark));
        }

        .hero-content {
            position: relative;
            z-index: 1;
            max-width: 800px;
            padding: 20px;
        }

        .hero-title {
            font-size: 4rem;
            margin-bottom: 1rem;
            line-height: 1.1;
            animation: fadeInDown 1s ease-out;
        }

        .hero-subtitle {
            font-size: 1.5rem;
            color: var(--text-muted);
            margin-bottom: 2rem;
            animation: fadeInUp 1s ease-out 0.3s backwards;
        }

        .btn-main {
            padding: 15px 40px;
            font-size: 1.2rem;
            font-weight: bold;
            text-transform: uppercase;
            color: white;
            background: transparent;
            border: 2px solid var(--neon-cyan);
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s;
            box-shadow: 0 0 15px rgba(0, 243, 255, 0.2);
            text-decoration: none;
            display: inline-block;
            animation: fadeInUp 1s ease-out 0.6s backwards;
        }

        .btn-main:hover {
            background: var(--neon-cyan);
            color: var(--bg-dark);
            box-shadow: 0 0 30px rgba(0, 243, 255, 0.6);
            transform: translateY(-3px);
        }

        /* --- SECTIONS GENERAL --- */
        section {
            padding: 80px 5%;
            position: relative;
        }

        .section-header {
            text-align: center;
            margin-bottom: 3rem;
        }

        .section-header h2 {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .section-header p {
            color: var(--text-muted);
            max-width: 600px;
            margin: 0 auto;
        }

        /* --- FREE FIRE SECTION --- */
        .ff-section {
            background: radial-gradient(circle at top right, rgba(188, 19, 254, 0.1), transparent 40%);
        }

        .game-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
        }

        .game-info h3 {
            font-size: 2.5rem;
            margin-bottom: 1.5rem;
            color: var(--neon-purple);
        }

        .feature-cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1.5rem;
            margin: 2rem 0;
        }

        .card {
            background: var(--bg-card);
            padding: 1.5rem;
            border-radius: 15px;
            border: 1px solid rgba(255, 255, 255, 0.05);
            transition: transform 0.3s, box-shadow 0.3s;
            text-align: center;
        }

        .card:hover {
            transform: translateY(-10px);
            box-shadow: 0 10px 30px rgba(188, 19, 254, 0.2);
            border-color: var(--neon-purple);
        }

        .card-icon {
            font-size: 2rem;
            margin-bottom: 1rem;
            color: var(--neon-purple);
        }

        .btn-ff {
            background: var(--neon-purple);
            color: white;
            padding: 12px 30px;
            border: none;
            border-radius: 5px;
            font-weight: bold;
            text-transform: uppercase;
            cursor: pointer;
            transition: 0.3s;
            box-shadow: 0 0 15px rgba(188, 19, 254, 0.4);
        }

        .btn-ff:hover {
            background: #d946ef;
            box-shadow: 0 0 25px rgba(188, 19, 254, 0.6);
        }

        .game-img-container {
            position: relative;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 0 30px rgba(188, 19, 254, 0.3);
            border: 2px solid rgba(188, 19, 254, 0.3);
        }

        .game-img-container img {
            width: 100%;
            height: auto;
            display: block;
            transition: transform 0.5s;
        }

        .game-img-container:hover img {
            transform: scale(1.05);
        }

        /* --- CLASH OF CLANS SECTION --- */
        .coc-section {
            background: radial-gradient(circle at bottom left, rgba(59, 130, 246, 0.1), transparent 40%);
        }

        .coc-section .game-info h3 {
            color: var(--neon-blue);
        }

        .coc-section .card:hover {
            box-shadow: 0 10px 30px rgba(59, 130, 246, 0.2);
            border-color: var(--neon-blue);
        }

        .coc-section .card-icon {
            color: var(--neon-blue);
        }

        .coc-section .game-img-container {
            box-shadow: 0 0 30px rgba(59, 130, 246, 0.3);
            border: 2px solid rgba(59, 130, 246, 0.3);
        }

        .btn-coc {
            background: var(--neon-blue);
            color: white;
            padding: 12px 30px;
            border: none;
            border-radius: 5px;
            font-weight: bold;
            text-transform: uppercase;
            cursor: pointer;
            transition: 0.3s;
            box-shadow: 0 0 15px rgba(59, 130, 246, 0.4);
        }

        .btn-coc:hover {
            background: #60a5fa;
            box-shadow: 0 0 25px rgba(59, 130, 246, 0.6);
        }

        /* --- STATS SECTION --- */
        .stats-section {
            background: #0a0a14;
            padding: 60px 5%;
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            gap: 2rem;
            border-top: 1px solid rgba(255,255,255,0.05);
            border-bottom: 1px solid rgba(255,255,255,0.05);
        }

        .stat-box {
            text-align: center;
        }

        .stat-number {
            font-size: 3rem;
            font-weight: bold;
            font-family: var(--font-heading);
            color: var(--neon-cyan);
            display: block;
        }

        .stat-label {
            color: var(--text-muted);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        /* --- GALLERY SECTION --- */
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
        }

        .gallery-item {
            position: relative;
            border-radius: 15px;
            overflow: hidden;
            height: 250px;
            cursor: pointer;
            border: 1px solid rgba(255,255,255,0.1);
        }

        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.4s ease;
        }

        .gallery-item:hover img {
            transform: scale(1.1);
        }

        .gallery-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            padding: 20px;
            background: linear-gradient(to top, rgba(0,0,0,0.9), transparent);
            opacity: 0;
            transition: opacity 0.3s;
        }

        .gallery-item:hover .gallery-overlay {
            opacity: 1;
        }

        /* --- CONTACT SECTION --- */
        .contact-container {
            max-width: 600px;
            margin: 0 auto;
            background: var(--bg-card);
            padding: 3rem;
            border-radius: 20px;
            border: 1px solid rgba(255,255,255,0.05);
            box-shadow: 0 0 30px rgba(0,0,0,0.5);
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            color: var(--neon-cyan);
            font-weight: bold;
        }

        .form-control {
            width: 100%;
            padding: 12px;
            background: rgba(255,255,255,0.05);
            border: 1px solid rgba(255,255,255,0.1);
            border-radius: 5px;
            color: white;
            font-family: var(--font-main);
        }

        .form-control:focus {
            outline: none;
            border-color: var(--neon-cyan);
            box-shadow: 0 0 10px rgba(0, 243, 255, 0.2);
        }

        .btn-submit {
            width: 100%;
            padding: 15px;
            background: linear-gradient(90deg, var(--neon-cyan), var(--neon-purple));
            border: none;
            border-radius: 5px;
            color: white;
            font-weight: bold;
            font-size: 1.1rem;
            cursor: pointer;
            transition: opacity 0.3s;
        }

        .btn-submit:hover {
            opacity: 0.9;
        }

        /* --- FOOTER --- */
        footer {
            background: #020205;
            padding: 3rem 5%;
            text-align: center;
            border-top: 1px solid rgba(255,255,255,0.05);
        }

        .social-icons {
            display: flex;
            justify-content: center;
            gap: 1.5rem;
            margin-bottom: 1.5rem;
        }

        .social-icon {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background: rgba(255,255,255,0.1);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            text-decoration: none;
            transition: all 0.3s;
        }

        .social-icon:hover {
            background: var(--neon-cyan);
            color: var(--bg-dark);
            transform: translateY(-5px);
        }

        .footer-text {
            color: var(--text-muted);
            font-size: 0.9rem;
        }

        /* --- ANIMATIONS --- */
        @keyframes fadeInDown {
            from { opacity: 0; transform: translateY(-30px); }
            to { opacity: 1; transform: translateY(0); }
        }

        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(30px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .reveal {
            opacity: 0;
            transform: translateY(50px);
            transition: all 0.8s ease-out;
        }

        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }

        /* --- RESPONSIVE --- */
        @media (max-width: 768px) {
            .hero-title { font-size: 2.5rem; }
            .game-container { grid-template-columns: 1fr; }
            .nav-links {
                position: absolute;
                top: 70px;
                right: 0;
                width: 100%;
                background: var(--bg-card);
                flex-direction: column;
                align-items: center;
                padding: 2rem 0;
                transform: translateY(-150%);
                transition: transform 0.3s ease-in-out;
                border-bottom: 1px solid rgba(255,255,255,0.1);
            }
            .nav-links.active { transform: translateY(0); }
            .hamburger { display: block; }
            .stats-section { flex-direction: column; }
        }
    </style>
</head>
<body>

    <!-- Navigation -->
    <nav id="navbar">
        <div class="logo">ULTIMATE GAMER ZONE</div>
        <div class="hamburger" onclick="toggleMenu()">☰</div>
        <ul class="nav-links">
            <li><a href="#home" onclick="toggleMenu()">Home</a></li>
            <li><a href="#freefire" onclick="toggleMenu()">Free Fire</a></li>
            <li><a href="#coc" onclick="toggleMenu()">Clash of Clans</a></li>
            <li><a href="#gallery" onclick="toggleMenu()">Gallery</a></li>
            <li><a href="#contact" onclick="toggleMenu()">Contact</a></li>
        </ul>
    </nav>

    <!-- Hero Section -->
    <header id="home" class="hero">
        <div class="hero-overlay"></div>
        <div class="hero-content">
            <h1 class="hero-title glow-text-cyan">ULTIMATE<br>GAMER ZONE</h1>
            <p class="hero-subtitle">The ultimate fan destination for Free Fire survivors and Clash Masters.</p>
            <a href="#freefire" class="btn-main">Enter the Battlefield</a>
        </div>
    </header>

    <!-- Stats Section -->
    <div class="stats-section">
        <div class="stat-box">
            <span class="stat-number" data-target="1000000">0</span>
            <span class="stat-label">Total Players</span>
        </div>
        <div class="stat-box">
            <span class="stat-number" data-target="5000">0</span>
            <span class="stat-label">Active Clans</span>
        </div>
        <div class="stat-box">
            <span class="stat-number" data-target="24">0</span>
            <span class="stat-label">Hours Online</span>
        </div>
    </div>

    <!-- Free Fire Section -->
    <section id="freefire" class="ff-section">
        <div class="game-container reveal">
            <div class="game-img-container">
                <img src="https://image.qwenlm.ai/public_source/e30eb053-0c20-4bea-a0c1-9587b3971e17/16f24f448-f133-4bd1-9fcd-a91aaa62d82c.png" alt="Free Fire Character">
            </div>
            <div class="game-info">
                <h3>FREE FIRE</h3>
                <p>Survive the ultimate battle royale experience. Drop onto remote islands, loot weapons, and be the last one standing. Master unique characters with special abilities and dominate the arena.</p>
                
                <div class="feature-cards">
                    <div class="card">
                        <div class="card-icon">⚡</div>
                        <h4>Fast Matches</h4>
                        <p style="font-size: 0.8rem; color: #aaa;">10-minute intense battles</p>
                    </div>
                    <div class="card">
                        <div class="card-icon">🦸</div>
                        <h4>Unique Heroes</h4>
                        <p style="font-size: 0.8rem; color: #aaa;">Special abilities & skills</p>
                    </div>
                    <div class="card">
                        <div class="card-icon">🏆</div>
                        <h4>Ranked Mode</h4>
                        <p style="font-size: 0.8rem; color: #aaa;">Climb to Heroic tier</p>
                    </div>
                </div>

                <button class="btn-ff">Booyah!</button>
            </div>
        </div>
    </section>

    <!-- Clash of Clans Section -->
    <section id="coc" class="coc-section">
        <div class="game-container reveal">
            <div class="game-info">
                <h3>CLASH OF CLANS</h3>
                <p>Join millions of players worldwide as you build your village, raise a clan, and compete in epic Clan Wars! Mustachioed Barbarians, fire wielding Wizards, and other unique troops are waiting for you!</p>
                
                <div class="feature-cards">
                    <div class="card">
                        <div class="card-icon">🏰</div>
                        <h4>Base Building</h4>
                        <p style="font-size: 0.8rem; color: #aaa;">Design your fortress</p>
                    </div>
                    <div class="card">
                        <div class="card-icon">⚔️</div>
                        <h4>Clan Wars</h4>
                        <p style="font-size: 0.8rem; color: #aaa;">Fight for glory</p>
                    </div>
                    <div class="card">
                        <div class="card-icon">🧪</div>
                        <h4>Upgrades</h4>
                        <p style="font-size: 0.8rem; color: #aaa;">Boost your troops</p>
                    </div>
                </div>

                <button class="btn-coc">Start Attack</button>
            </div>
            <div class="game-img-container">
                <img src="https://image.qwenlm.ai/public_source/e30eb053-0c20-4bea-a0c1-9587b3971e17/1b8ebeb43-b423-486c-bd53-fca010f8747a.png" alt="Clash of Clans Village">
            </div>
        </div>
    </section>

    <!-- Gallery Section -->
    <section id="gallery">
        <div class="section-header reveal">
            <h2 class="glow-text-cyan">BATTLE GALLERY</h2>
            <p>Snapshots from the front lines</p>
        </div>
        <div class="gallery-grid reveal">
            <div class="gallery-item">
                <img src="https://image.qwenlm.ai/public_source/e30eb053-0c20-4bea-a0c1-9587b3971e17/152f68147-c47b-4fe4-987c-88493d4a15bc.png" alt="FF Gameplay">
                <div class="gallery-overlay">
                    <h4>Squad Wipe</h4>
                    <p>Free Fire Ranked Match</p>
                </div>
            </div>
            <div class="gallery-item">
                <img src="https://image.qwenlm.ai/public_source/e30eb053-0c20-4bea-a0c1-9587b3971e17/16224660c-f758-40fc-9a2f-670d8f74abef.png" alt="CoC War">
                <div class="gallery-overlay">
                    <h4>Clan War League</h4>
                    <p>3-Star Attack Strategy</p>
                </div>
            </div>
            <div class="gallery-item">
                <img src="https://image.qwenlm.ai/public_source/e30eb053-0c20-4bea-a0c1-9587b3971e17/14cbe3232-7092-41fb-b092-3f4b7ba0197c.png" alt="Character Portrait">
                <div class="gallery-overlay">
                    <h4>Elite Operative</h4>
                    <p>Character Showcase</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact">
        <div class="section-header reveal">
            <h2 class="glow-text-purple">JOIN THE SQUAD</h2>
            <p>Have strategies to share? Contact us.</p>
        </div>
        <div class="contact-container reveal">
            <form onsubmit="event.preventDefault(); alert('Message Sent! Booyah!');">
                <div class="form-group">
                    <label>Gamer Tag / Name</label>
                    <input type="text" class="form-control" placeholder="Enter your name" required>
                </div>
                <div class="form-group">
                    <label>Email Address</label>
                    <input type="email" class="form-control" placeholder="Enter your email" required>
                </div>
                <div class="form-group">
                    <label>Message</label>
                    <textarea class="form-control" rows="5" placeholder="Type your message..." required></textarea>
                </div>
                <button type="submit" class="btn-submit">SEND MESSAGE</button>
            </form>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="social-icons">
            <a href="#" class="social-icon">📷</a>
            <a href="#" class="social-icon">🐦</a>
            <a href="#" class="social-icon">▶️</a>
            <a href="#" class="social-icon">💬</a>
        </div>
        <p class="footer-text">© 2023 Ultimate Gamer Zone. Made by Master.</p>
        <p class="footer-text" style="font-size: 0.8rem; margin-top: 10px; opacity: 0.5;">Not affiliated with Garena or Supercell.</p>
    </footer>

    <script>
        // Sticky Navigation
        window.addEventListener('scroll', function() {
            const navbar = document.getElementById('navbar');
            if (window.scrollY > 50) {
                navbar.classList.add('sticky');
            } else {
                navbar.classList.remove('sticky');
            }
        });

        // Mobile Menu Toggle
        function toggleMenu() {
            const navLinks = document.querySelector('.nav-links');
            navLinks.classList.toggle('active');
        }

        // Scroll Reveal Animation
        window.addEventListener('scroll', reveal);

        function reveal() {
            var reveals = document.querySelectorAll('.reveal');

            for (var i = 0; i < reveals.length; i++) {
                var windowheight = window.innerHeight;
                var revealtop = reveals[i].getBoundingClientRect().top;
                var revealpoint = 150;

                if (revealtop < windowheight - revealpoint) {
                    reveals[i].classList.add('active');
                }
            }
        }
        
        // Trigger reveal on load
        reveal();

        // Number Counter Animation
        const counters = document.querySelectorAll('.stat-number');
        const speed = 200;

        const animateCounters = () => {
            counters.forEach(counter => {
                const updateCount = () => {
                    const target = +counter.getAttribute('data-target');
                    const count = +counter.innerText;
                    const inc = target / speed;

                    if (count < target) {
                        counter.innerText = Math.ceil(count + inc);
                        setTimeout(updateCount, 20);
                    } else {
                        // Format numbers (e.g., 1M, 5k)
                        if(target >= 1000000) counter.innerText = (target/1000000).toFixed(1) + 'M+';
                        else if(target >= 1000) counter.innerText = (target/1000).toFixed(0) + 'k+';
                        else counter.innerText = target + '+';
                    }
                };
                updateCount();
            });
        };

        // Trigger counter animation when stats section is in view
        let counterAnimated = false;
        window.addEventListener('scroll', () => {
            const statsSection = document.querySelector('.stats-section');
            const sectionPos = statsSection.getBoundingClientRect().top;
            const screenPos = window.innerHeight / 1.3;

            if(sectionPos < screenPos && !counterAnimated) {
                animateCounters();
                counterAnimated = true;
            }
        });

    </script>
</body>
</html>

