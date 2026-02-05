<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ryan Gardula - Sports Data Analyst Portfolio</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary-blue: #2E5C8A;
            --ice-blue: #4A90E2;
            --dark-gray: #2C2C2C;
            --medium-gray: #5A5A5A;
            --light-gray: #F5F5F5;
            --white: #FFFFFF;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
            line-height: 1.6;
            color: var(--dark-gray);
            background-color: var(--white);
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header & Navigation */
        header {
            background-color: var(--white);
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1.5rem 0;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--primary-blue);
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        nav a {
            text-decoration: none;
            color: var(--medium-gray);
            font-weight: 500;
            transition: color 0.3s;
        }

        nav a:hover {
            color: var(--ice-blue);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, var(--light-gray) 0%, var(--white) 100%);
            padding: 6rem 0 4rem;
            text-align: center;
        }

        .hero h1 {
            font-size: 3.5rem;
            color: var(--dark-gray);
            margin-bottom: 0.5rem;
        }

        .hero .title {
            font-size: 1.5rem;
            color: var(--ice-blue);
            font-weight: 600;
            margin-bottom: 0.5rem;
        }

        .hero .subtitle {
            font-size: 1.1rem;
            color: var(--medium-gray);
            margin-bottom: 2rem;
        }

        .cta-buttons {
            display: flex;
            gap: 1rem;
            justify-content: center;
            flex-wrap: wrap;
        }

        .btn {
            padding: 0.8rem 2rem;
            text-decoration: none;
            border-radius: 5px;
            font-weight: 600;
            transition: all 0.3s;
            display: inline-block;
        }

        .btn-primary {
            background-color: var(--ice-blue);
            color: var(--white);
        }

        .btn-primary:hover {
            background-color: var(--primary-blue);
            transform: translateY(-2px);
        }

        .btn-secondary {
            background-color: var(--white);
            color: var(--ice-blue);
            border: 2px solid var(--ice-blue);
        }

        .btn-secondary:hover {
            background-color: var(--ice-blue);
            color: var(--white);
        }

        /* Section Styles */
        section {
            padding: 4rem 0;
        }

        .section-title {
            font-size: 2.5rem;
            color: var(--dark-gray);
            margin-bottom: 1rem;
            text-align: center;
        }

        .section-subtitle {
            text-align: center;
            color: var(--medium-gray);
            margin-bottom: 3rem;
            font-size: 1.1rem;
        }

        /* About Section */
        .about-content {
            max-width: 800px;
            margin: 0 auto;
            text-align: center;
            font-size: 1.1rem;
            line-height: 1.8;
            color: var(--medium-gray);
        }

        /* Projects Section */
        .projects {
            background-color: var(--light-gray);
        }

        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
        }

        .project-card {
            background-color: var(--white);
            border-radius: 8px;
            padding: 2rem;
            box-shadow: 0 4px 15px rgba(0,0,0,0.08);
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .project-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 25px rgba(0,0,0,0.12);
        }

        .project-card h3 {
            color: var(--primary-blue);
            margin-bottom: 1rem;
            font-size: 1.4rem;
        }

        .project-card p {
            color: var(--medium-gray);
            margin-bottom: 1.5rem;
            line-height: 1.7;
        }

        .project-tags {
            display: flex;
            flex-wrap: wrap;
            gap: 0.5rem;
            margin-bottom: 1rem;
        }

        .tag {
            background-color: var(--light-gray);
            color: var(--ice-blue);
            padding: 0.3rem 0.8rem;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 600;
        }

        .project-link {
            color: var(--ice-blue);
            text-decoration: none;
            font-weight: 600;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
        }

        .project-link:hover {
            color: var(--primary-blue);
        }

        /* Project Images */
        .project-images {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 0.5rem;
            margin-bottom: 1.5rem;
        }

        .project-image {
            width: 100%;
            height: 120px;
            object-fit: cover;
            border-radius: 5px;
            cursor: pointer;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .project-image:hover {
            transform: scale(1.05);
            box-shadow: 0 4px 12px rgba(0,0,0,0.2);
        }

        /* Modal for full-size images */
        .modal {
            display: none;
            position: fixed;
            z-index: 1000;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.9);
            overflow: auto;
        }

        .modal-content {
            margin: auto;
            display: block;
            max-width: 90%;
            max-height: 90%;
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
        }

        .close-modal {
            position: absolute;
            top: 20px;
            right: 35px;
            color: #f1f1f1;
            font-size: 40px;
            font-weight: bold;
            cursor: pointer;
        }

        .close-modal:hover {
            color: var(--ice-blue);
        }

        /* Skills Section */
        .skills-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            max-width: 900px;
            margin: 0 auto;
        }

        .skill-category h3 {
            color: var(--primary-blue);
            margin-bottom: 1rem;
            font-size: 1.3rem;
        }

        .skill-list {
            list-style: none;
        }

        .skill-list li {
            padding: 0.6rem 0;
            color: var(--medium-gray);
            border-bottom: 1px solid var(--light-gray);
        }

        .skill-list li:last-child {
            border-bottom: none;
        }

        /* Education Section */
        .education {
            background-color: var(--light-gray);
        }

        .education-timeline {
            max-width: 800px;
            margin: 0 auto;
        }

        .education-item {
            background-color: var(--white);
            padding: 2rem;
            border-radius: 8px;
            margin-bottom: 1.5rem;
            border-left: 4px solid var(--ice-blue);
        }

        .education-item h3 {
            color: var(--primary-blue);
            font-size: 1.4rem;
            margin-bottom: 0.5rem;
        }

        .education-item .school {
            color: var(--dark-gray);
            font-weight: 600;
            margin-bottom: 0.3rem;
        }

        .education-item .date {
            color: var(--ice-blue);
            font-weight: 600;
            font-size: 0.95rem;
        }

        .education-item .details {
            color: var(--medium-gray);
            margin-top: 0.5rem;
        }

        /* Contact Section */
        .contact-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            max-width: 900px;
            margin: 0 auto;
        }

        .contact-item {
            text-align: center;
            padding: 1.5rem;
        }

        .contact-item h3 {
            color: var(--primary-blue);
            margin-bottom: 1rem;
            font-size: 1.2rem;
        }

        .contact-item a {
            color: var(--ice-blue);
            text-decoration: none;
            font-weight: 500;
            word-break: break-all;
        }

        .contact-item a:hover {
            color: var(--primary-blue);
        }

        /* Footer */
        footer {
            background-color: var(--dark-gray);
            color: var(--white);
            text-align: center;
            padding: 2rem 0;
        }

        footer p {
            color: #CCCCCC;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .hero h1 {
                font-size: 2.5rem;
            }

            .hero .title {
                font-size: 1.2rem;
            }

            nav ul {
                flex-direction: column;
                gap: 1rem;
            }

            .projects-grid {
                grid-template-columns: 1fr;
            }

            .section-title {
                font-size: 2rem;
            }
        }
    </style>
</head>
<body>
    <!-- Header & Navigation -->
    <header>
        <nav class="container">
            <div class="logo">RG</div>
            <ul>
                <li><a href="#about">About</a></li>
                <li><a href="#projects">Projects</a></li>
                <li><a href="#skills">Skills</a></li>
                <li><a href="#education">Education</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="container">
            <h1>Ryan Gardula</h1>
            <p class="title">Aspiring Data Analyst in Sports</p>
            <p class="subtitle">Analyst, Shot Tracker at Clear Sight Analytics</p>
            <div class="cta-buttons">
                <a href="#projects" class="btn btn-primary">View Projects</a>
                <a href="#contact" class="btn btn-secondary">Get in Touch</a>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about">
        <div class="container">
            <h2 class="section-title">About Me</h2>
            <div class="about-content">
                <p>I am a sport data analyst focused on turning raw game data into clear, actionable insight. My background blends hockey coaching, live NHL shot tracking, and model building across multiple sports. I work heavily in Excel, Python, and data visualization to evaluate performance, identify trends, and support decision making. My long term goal is a full time role in sports analytics or operations.</p>
            </div>
        </div>
    </section>

    <!-- Projects Section -->
    <section id="projects" class="projects">
        <div class="container">
            <h2 class="section-title">Featured Projects</h2>
            <p class="section-subtitle">Analytical work spanning NHL, MLB, and hockey analytics</p>
            
            <div class="projects-grid">
                <!-- Project 1 -->
                <div class="project-card">
                    <h3>2025 NHL Draft Prospect Analysis Model</h3>
                    <div class="project-images">
                        <img src="draft-cards.jpeg" alt="NHL Draft Player Evaluation Cards" class="project-image" onclick="openModal(this.src)">
                        <img src="draft-scatter.jpeg" alt="Draft Score vs Consensus Rank Analysis" class="project-image" onclick="openModal(this.src)">
                        <img src="draft-comparison.jpeg" alt="Player Comparison Engine" class="project-image" onclick="openModal(this.src)">
                    </div>
                    <p>Built a multi-year draft model comparing player production (NHLe), physical traits, and consensus rankings across 2015–2025 classes. Integrated five scouting sources, generated positional tiers, and included data-driven comparables to aid scouting decisions. Designed for use by front offices, analysts, and content creators.</p>
                    <div class="project-tags">
                        <span class="tag">Python</span>
                        <span class="tag">Excel</span>
                        <span class="tag">Predictive Modeling</span>
                    </div>
                </div>

                <!-- Project 2 -->
                <div class="project-card">
                    <h3>MLB Game Prediction & Betting Model</h3>
                    <div class="project-images">
                        <img src="mlb-model.jpeg" alt="MLB Game Predictions and Betting Edges" class="project-image" onclick="openModal(this.src)">
                        <img src="mlb-weather.png" alt="Ballpark and Weather Adjustments" class="project-image" onclick="openModal(this.src)">
                        <img src="mlb-stats.png" alt="Player Statistics Dashboard" class="project-image" onclick="openModal(this.src)">
                    </div>
                    <p>Created a daily MLB prediction tool using advanced metrics like xERA, FIP, bullpen ERA, BaseRuns, ballpark and weather factors. Optimized for runline, over/under, and moneyline edges, with weighted stat inputs and ROI tracking. Designed for bettors, analysts, and predictive modeling.</p>
                    <div class="project-tags">
                        <span class="tag">Python</span>
                        <span class="tag">Excel</span>
                        <span class="tag">SQL</span>
                    </div>
                </div>

                <!-- Project 3 -->
                <div class="project-card">
                    <h3>UNH Hockey Shot Location Visualization</h3>
                    <div class="project-images">
                        <img src="unh-visualization.jpeg" alt="UNH Hockey Shot Map with Player Stats" class="project-image" onclick="openModal(this.src)">
                        <img src="unh-data.jpeg" alt="Shot Tracking Data Tables" class="project-image" onclick="openModal(this.src)">
                    </div>
                    <p>Developed a shot visualization map for UNH Club Hockey using manually tracked Corsi/Fenwick data, goal differential, and danger zone shot types. Identified scoring trends, defensive gaps, and optimal deployment strategies. Used by coaching staff for in-season adjustments.</p>
                    <div class="project-tags">
                        <span class="tag">Excel</span>
                        <span class="tag">Data Visualization</span>
                        <span class="tag">Tableau</span>
                    </div>
                </div>

                <!-- Project 4 -->
                <div class="project-card">
                    <h3>NHL Game Prediction & Betting Model</h3>
                    <div class="project-images">
                        <img src="nhl-betting.jpeg" alt="NHL Betting Predictions and Edge Analysis" class="project-image" onclick="openModal(this.src)">
                        <img src="nhl-goalies.jpeg" alt="Goalie Performance Metrics with Expected Goals" class="project-image" onclick="openModal(this.src)">
                    </div>
                    <p>Built an NHL prediction tool using xGoals, Corsi%, high-danger chances, xRebound Goals, and weighted goalie metrics. Incorporates recent form adjustments via L10 goal differential, PDO, and expected goals. Calculates fair odds and betting edges using Pythagorean win expectation. Optimized for moneyline betting with 8% edge threshold and comprehensive ROI tracking.</p>
                    <div class="project-tags">
                        <span class="tag">Python</span>
                        <span class="tag">R</span>
                        <span class="tag">Excel</span>
                    </div>
                </div>

                <!-- Project 5 -->
                <div class="project-card">
                    <h3>Expected Goals and Shot Quality in Hockey Analytics</h3>
                    <p>In this project, I break down expected goals and shot quality using real game data. I explain how location, angle, and context drive scoring value. This work shows my ability to interpret modern hockey metrics and connect video analysis to player and team evaluation.</p>
                    <div class="project-tags">
                        <span class="tag">Python</span>
                        <span class="tag">Data Analysis</span>
                        <span class="tag">Video Analysis</span>
                    </div>
                    <a href="https://youtu.be/Zz2rg4yhqyw" target="_blank" class="project-link">
                        Watch on YouTube →
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- Skills Section -->
    <section id="skills">
        <div class="container">
            <h2 class="section-title">Technical Skills</h2>
            <p class="section-subtitle">Tools and competencies for sports analytics</p>
            
            <div class="skills-grid">
                <div class="skill-category">
                    <h3>Analytics & Modeling</h3>
                    <ul class="skill-list">
                        <li>Sports Analytics</li>
                        <li>Predictive Modeling</li>
                        <li>Model Building</li>
                        <li>Hockey Analytics</li>
                    </ul>
                </div>

                <div class="skill-category">
                    <h3>Programming & Tools</h3>
                    <ul class="skill-list">
                        <li>Python</li>
                        <li>R</li>
                        <li>SQL (Basics)</li>
                        <li>Excel & Google Sheets</li>
                    </ul>
                </div>

                <div class="skill-category">
                    <h3>Data Management</h3>
                    <ul class="skill-list">
                        <li>Data Cleaning</li>
                        <li>Data Visualization</li>
                        <li>Tableau</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- Education Section -->
    <section id="education" class="education">
        <div class="container">
            <h2 class="section-title">Education</h2>
            <p class="section-subtitle">Academic background in sport management and analytics</p>
            
            <div class="education-timeline">
                <div class="education-item">
                    <h3>Master of Science in Sport Analytics</h3>
                    <p class="school">Syracuse University</p>
                    <p class="date">Expected Graduation: December 2026</p>
                </div>

                <div class="education-item">
                    <h3>Bachelor of Science in Sport Management and Leadership</h3>
                    <p class="school">University of New Hampshire</p>
                    <p class="date">Graduated: May 2025</p>
                    <p class="details">Minor in Business Administration</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact">
        <div class="container">
            <h2 class="section-title">Get in Touch</h2>
            <p class="section-subtitle">Let's connect and discuss sports analytics</p>
            
            <div class="contact-grid">
                <div class="contact-item">
                    <h3>Email</h3>
                    <a href="mailto:ryangardula@gmail.com">ryangardula@gmail.com</a>
                </div>

                <div class="contact-item">
                    <h3>Phone</h3>
                    <a href="tel:7743450767">(774) 345-0767</a>
                </div>

                <div class="contact-item">
                    <h3>LinkedIn</h3>
                    <a href="https://linkedin.com/in/ryan-gardula" target="_blank">linkedin.com/in/ryan-gardula</a>
                </div>

                <div class="contact-item">
                    <h3>YouTube</h3>
                    <a href="https://youtube.com/@ryangardula" target="_blank">@ryangardula</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <p>&copy; 2026 Ryan Gardula. All rights reserved.</p>
        </div>
    </footer>

    <!-- Image Modal -->
    <div id="imageModal" class="modal" onclick="closeModal()">
        <span class="close-modal" onclick="closeModal()">&times;</span>
        <img class="modal-content" id="modalImage">
    </div>

    <script>
        function openModal(src) {
            document.getElementById('imageModal').style.display = 'block';
            document.getElementById('modalImage').src = src;
        }

        function closeModal() {
            document.getElementById('imageModal').style.display = 'none';
        }

        // Close modal with Escape key
        document.addEventListener('keydown', function(event) {
            if (event.key === 'Escape') {
                closeModal();
            }
        });
    </script>
</body>
</html>
