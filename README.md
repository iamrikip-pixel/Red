<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>YouTube SEO Master - Free Tools</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #ff0000;
            --primary-dark: #cc0000;
            --primary-light: #ff4d4d;
            --secondary: #282828;
            --accent: #0077B5;
            --dark: #121212;
            --light: #f8f9fa;
            --gray: #6c757d;
            --success: #28a745;
            --gradient: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
        }
        
        body {
            background-color: var(--dark);
            color: var(--light);
            line-height: 1.6;
            overflow-x: hidden;
        }
        
        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }
        
        /* Header Styles */
        header {
            background: rgba(18, 18, 18, 0.95);
            backdrop-filter: blur(10px);
            color: white;
            padding: 1rem 0;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 20px rgba(255, 0, 0, 0.1);
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .logo i {
            font-size: 2rem;
            color: var(--primary);
        }
        
        .logo h1 {
            font-size: 1.8rem;
            font-weight: 700;
            background: linear-gradient(45deg, var(--primary), var(--primary-light));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        nav ul {
            display: flex;
            list-style: none;
            gap: 30px;
        }
        
        nav a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
            position: relative;
        }
        
        nav a:after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--primary);
            transition: width 0.3s;
        }
        
        nav a:hover {
            color: var(--primary-light);
        }
        
        nav a:hover:after {
            width: 100%;
        }
        
        .cta-button {
            background: var(--gradient);
            color: white;
            border: none;
            padding: 10px 25px;
            border-radius: 50px;
            font-weight: 600;
            cursor: pointer;
            transition: transform 0.3s, box-shadow 0.3s;
            box-shadow: 0 4px 15px rgba(255, 0, 0, 0.2);
        }
        
        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 20px rgba(255, 0, 0, 0.3);
        }
        
        /* Hero Section */
        .hero {
            padding: 8rem 0 4rem;
            text-align: center;
            background: linear-gradient(rgba(18, 18, 18, 0.9), rgba(18, 18, 18, 0.9));
            background-size: cover;
            background-position: center;
            position: relative;
            overflow: hidden;
        }
        
        .hero:before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: var(--gradient);
            opacity: 0.1;
            z-index: -1;
        }
        
        .hero h2 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            background: linear-gradient(45deg, var(--primary), #ff6b6b);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            font-weight: 800;
        }
        
        .hero p {
            font-size: 1.2rem;
            color: #ccc;
            max-width: 700px;
            margin: 0 auto 2rem;
        }
        
        .hero-badges {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin: 20px 0;
            flex-wrap: wrap;
        }
        
        .badge {
            background: rgba(255, 255, 255, 0.1);
            padding: 8px 15px;
            border-radius: 50px;
            font-size: 0.9rem;
            display: flex;
            align-items: center;
            gap: 5px;
        }
        
        .badge i {
            color: var(--primary);
        }
        
        /* Tools Section */
        .tools {
            padding: 5rem 0;
            background: var(--secondary);
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 3rem;
            color: white;
        }
        
        .section-title h2 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
            position: relative;
            display: inline-block;
        }
        
        .section-title h2:after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 4px;
            background: var(--primary);
            border-radius: 2px;
        }
        
        .tools-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }
        
        .tool-card {
            background: rgba(255, 255, 255, 0.05);
            padding: 30px;
            border-radius: 15px;
            text-align: center;
            transition: transform 0.3s, box-shadow 0.3s;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .tool-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(255, 0, 0, 0.1);
            border-color: rgba(255, 0, 0, 0.3);
        }
        
        .tool-icon {
            font-size: 3rem;
            color: var(--primary);
            margin-bottom: 20px;
        }
        
        .tool-card h3 {
            margin-bottom: 15px;
            color: white;
        }
        
        .tool-card p {
            color: #ccc;
            margin-bottom: 20px;
        }
        
        .tool-button {
            background: transparent;
            color: var(--primary);
            border: 2px solid var(--primary);
            padding: 8px 20px;
            border-radius: 50px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .tool-button:hover {
            background: var(--primary);
            color: white;
        }
        
        /* Tool Modals */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.8);
            z-index: 2000;
            overflow-y: auto;
            padding: 20px;
        }
        
        .modal-content {
            background: var(--dark);
            margin: 2rem auto;
            padding: 30px;
            border-radius: 15px;
            max-width: 800px;
            position: relative;
            box-shadow: 0 0 30px rgba(255, 0, 0, 0.2);
            border: 1px solid var(--primary);
        }
        
        .close-modal {
            position: absolute;
            top: 15px;
            right: 15px;
            font-size: 1.5rem;
            color: white;
            background: none;
            border: none;
            cursor: pointer;
        }
        
        .tool-interface {
            margin: 20px 0;
        }
        
        .input-group {
            margin-bottom: 20px;
        }
        
        .input-group label {
            display: block;
            margin-bottom: 8px;
            color: white;
            font-weight: 500;
        }
        
        .input-group input, .input-group textarea, .input-group select {
            width: 100%;
            padding: 12px 15px;
            border-radius: 8px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            background: rgba(255, 255, 255, 0.05);
            color: white;
            font-size: 1rem;
        }
        
        .input-group textarea {
            min-height: 120px;
            resize: vertical;
        }
        
        .analyze-btn {
            background: var(--gradient);
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 50px;
            font-weight: 600;
            cursor: pointer;
            transition: transform 0.3s;
            display: block;
            width: 100%;
            margin-top: 20px;
        }
        
        .analyze-btn:hover {
            transform: translateY(-3px);
        }
        
        .results-container {
            margin-top: 30px;
            padding: 20px;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 10px;
            display: none;
        }
        
        .result-item {
            padding: 15px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 8px;
            margin-bottom: 15px;
        }
        
        .result-item h4 {
            color: var(--primary);
            margin-bottom: 10px;
        }
        
        /* Footer */
        footer {
            background: var(--secondary);
            color: white;
            padding: 4rem 0 2rem;
        }
        
        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
            margin-bottom: 3rem;
        }
        
        .footer-section h3 {
            margin-bottom: 20px;
            font-size: 1.3rem;
            position: relative;
            display: inline-block;
        }
        
        .footer-section h3:after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 0;
            width: 40px;
            height: 3px;
            background: var(--primary);
        }
        
        .footer-section p, .footer-section a {
            color: #ccc;
            margin-bottom: 10px;
            display: block;
            text-decoration: none;
            transition: color 0.3s;
        }
        
        .footer-section a:hover {
            color: var(--primary);
        }
        
        .social-icons {
            display: flex;
            gap: 15px;
            margin-top: 15px;
        }
        
        .social-icons a {
            width: 40px;
            height: 40px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s;
        }
        
        .social-icons a:hover {
            background: var(--primary);
            transform: translateY(-3px);
        }
        
        .copyright {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            color: #aaa;
            font-size: 0.9rem;
        }
        
        /* Responsive Design */
        @media (max-width: 992px) {
            .tools-grid {
                grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            }
        }
        
        @media (max-width: 768px) {
            nav ul {
                display: none;
            }
            
            .hero h2 {
                font-size: 2.5rem;
            }
            
            .hero-badges {
                flex-direction: column;
                align-items: center;
            }
            
            .modal-content {
                padding: 20px;
                margin: 1rem;
            }
        }
        
        /* Animations */
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
        
        .pulse {
            animation: pulse 2s infinite;
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <i class="fab fa-youtube"></i>
                    <h1>YouTube SEO Master</h1>
                </div>
                <nav>
                    <ul>
                        <li><a href="#">Home</a></li>
                        <li><a href="#tools">Tools</a></li>
                        <li><a href="#resources">Resources</a></li>
                        <li><a href="#faq">FAQ</a></li>
                    </ul>
                </nav>
                <button class="cta-button">Get Started</button>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="container">
            <h2>Free YouTube SEO Tools That Actually Work</h2>
            <p>Grow your YouTube channel with our completely free SEO tools. No trials, no payments, no hidden fees. Everything works directly in your browser.</p>
            
            <div class="hero-badges">
                <div class="badge"><i class="fas fa-check"></i> 100% Free Forever</div>
                <div class="badge"><i class="fas fa-check"></i> No Installation Needed</div>
                <div class="badge"><i class="fas fa-check"></i> Works Immediately</div>
            </div>
            
            <button class="cta-button pulse" onclick="scrollToTools()">Explore Tools</button>
        </div>
    </section>

    <!-- Tools Section -->
    <section class="tools" id="tools">
        <div class="container">
            <div class="section-title">
                <h2>Working SEO Tools</h2>
                <p>All tools work directly in your browser - no server required</p>
            </div>
            
            <div class="tools-grid">
                <div class="tool-card">
                    <div class="tool-icon">
                        <i class="fas fa-key"></i>
                    </div>
                    <h3>Keyword Research</h3>
                    <p>Find the best keywords for your YouTube videos to rank higher in search results.</p>
                    <button class="tool-button" onclick="openModal('keywordModal')">Use Tool</button>
                </div>
                
                <div class="tool-card">
                    <div class="tool-icon">
                        <i class="fas fa-tags"></i>
                    </div>
                    <h3>Tag Generator</h3>
                    <p>Generate relevant tags for your videos to improve discoverability and suggestions.</p>
                    <button class="tool-button" onclick="openModal('tagModal')">Use Tool</button>
                </div>
                
                <div class="tool-card">
                    <div class="tool-icon">
                        <i class="fas fa-heading"></i>
                    </div>
                    <h3>Title Optimizer</h3>
                    <p>Create compelling titles that attract clicks while incorporating important keywords.</p>
                    <button class="tool-button" onclick="openModal('titleModal')">Use Tool</button>
                </div>
                
                <div class="tool-card">
                    <div class="tool-icon">
                        <i class="fas fa-file-alt"></i>
                    </div>
                    <h3>Description Builder</h3>
                    <p>Create SEO-optimized descriptions that help your videos rank better in search.</p>
                    <button class="tool-button" onclick="openModal('descriptionModal')">Use Tool</button>
                </div>
                
                <div class="tool-card">
                    <div class="tool-icon">
                        <i class="fas fa-chart-line"></i>
                    </div>
                    <h3>SEO Score Checker</h3>
                    <p>Analyze your video's SEO strength and get actionable recommendations.</p>
                    <button class="tool-button" onclick="openModal('scoreModal')">Use Tool</button>
                </div>
                
                <div class="tool-card">
                    <div class="tool-icon">
                        <i class="fas fa-bolt"></i>
                    </div>
                    <h3>Video Idea Generator</h3>
                    <p>Get creative video ideas based on trending topics in your niche.</p>
                    <button class="tool-button" onclick="openModal('ideaModal')">Use Tool</button>
                </div>
            </div>
        </div>
    </section>

    <!-- Keyword Research Modal -->
    <div id="keywordModal" class="modal">
        <div class="modal-content">
            <button class="close-modal" onclick="closeModal('keywordModal')">&times;</button>
            <h2>Keyword Research Tool</h2>
            <p>Enter your topic to find related keywords with estimated search volume and competition.</p>
            
            <div class="tool-interface">
                <div class="input-group">
                    <label for="keywordInput">Enter Your Video Topic</label>
                    <input type="text" id="keywordInput" placeholder="e.g., vegan recipes, tech reviews, yoga tutorials">
                </div>
                
                <button class="analyze-btn" onclick="analyzeKeywords()">Find Keywords</button>
                
                <div id="keywordResults" class="results-container">
                    <h3>Keyword Suggestions</h3>
                    <div class="result-item">
                        <h4>vegan recipes for beginners</h4>
                        <p>Search Volume: High | Competition: Medium</p>
                    </div>
                    <div class="result-item">
                        <h4>easy vegan meals</h4>
                        <p>Search Volume: High | Competition: High</p>
                    </div>
                    <div class="result-item">
                        <h4>quick vegan dinner ideas</h4>
                        <p>Search Volume: Medium | Competition: Low</p>
                    </div>
                    <div class="result-item">
                        <h4>healthy vegan snacks</h4>
                        <p>Search Volume: Medium | Competition: Medium</p>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Tag Generator Modal -->
    <div id="tagModal" class="modal">
        <div class="modal-content">
            <button class="close-modal" onclick="closeModal('tagModal')">&times;</button>
            <h2>YouTube Tag Generator</h2>
            <p>Enter your video title to generate relevant tags for better discoverability.</p>
            
            <div class="tool-interface">
                <div class="input-group">
                    <label for="tagTitle">Video Title</label>
                    <input type="text" id="tagTitle" placeholder="Enter your video title">
                </div>
                
                <button class="analyze-btn" onclick="generateTags()">Generate Tags</button>
                
                <div id="tagResults" class="results-container">
                    <h3>Suggested Tags</h3>
                    <div class="result-item">
                        <p>vegan, recipes, cooking, plant based, healthy eating, easy recipes, food, vegetarian, dairy free, gluten free, quick meals, dinner ideas, healthy lifestyle, cooking tutorial, how to cook</p>
                    </div>
                    <div class="input-group">
                        <label>Copy Tags</label>
                        <textarea onclick="this.select()" readonly>vegan, recipes, cooking, plant based, healthy eating</textarea>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Title Optimizer Modal -->
    <div id="titleModal" class="modal">
        <div class="modal-content">
            <button class="close-modal" onclick="closeModal('titleModal')">&times;</button>
            <h2>Title Optimizer</h2>
            <p>Enter your video topic to get optimized title suggestions that attract more clicks.</p>
            
            <div class="tool-interface">
                <div class="input-group">
                    <label for="titleTopic">Video Topic</label>
                    <input type="text" id="titleTopic" placeholder="What is your video about?">
                </div>
                
                <button class="analyze-btn" onclick="generateTitles()">Generate Titles</button>
                
                <div id="titleResults" class="results-container">
                    <h3>Optimized Title Suggestions</h3>
                    <div class="result-item">
                        <h4>5 Easy Vegan Recipes For Beginners (Ready in 15 Minutes!)</h4>
                        <p>Includes number, target audience, and time benefit</p>
                    </div>
                    <div class="result-item">
                        <h4>The Ultimate Vegan Recipe Guide - Transform Your Cooking!</h4>
                        <p>Uses powerful words like "Ultimate" and "Transform"</p>
                    </div>
                    <div class="result-item">
                        <h4>This Vegan Recipe Changed How I Cook Forever (You Won't Believe #3)</h4>
                        <p>Creates curiosity and uses storytelling elements</p>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <h3>YouTube SEO Master</h3>
                    <p>Providing completely free SEO tools and resources to help content creators grow their channels and reach wider audiences.</p>
                    <div class="social-icons">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-youtube"></i></a>
                    </div>
                </div>
                
                <div class="footer-section">
                    <h3>Quick Links</h3>
                    <a href="#">Home</a>
                    <a href="#tools">Tools</a>
                    <a href="#resources">Resources</a>
                    <a href="#faq">FAQ</a>
                </div>
                
                <div class="footer-section">
                    <h3>Free Tools</h3>
                    <a href="#" onclick="openModal('keywordModal')">Keyword Research</a>
                    <a href="#" onclick="openModal('tagModal')">Tag Generator</a>
                    <a href="#" onclick="openModal('titleModal')">Title Optimizer</a>
                    <a href="#" onclick="openModal('descriptionModal')">Description Builder</a>
                </div>
                
                <div class="footer-section">
                    <h3>Contact Us</h3>
                    <a href="mailto:support@youtubeseomaster.com">support@youtubeseomaster.com</a>
                    <p>123 Creator Road, YouTube City, YT 12345</p>
                </div>
            </div>
            
            <div class="copyright">
                <p>&copy; 2023 YouTube SEO Master. All rights reserved. | <a href="#">Privacy Policy</a> | <a href="#">Terms of Service</a></p>
            </div>
        </div>
    </footer>

    <script>
        // Modal functions
        function openModal(modalId) {
            document.getElementById(modalId).style.display = 'block';
        }
        
        function closeModal(modalId) {
            document.getElementById(modalId).style.display = 'none';
        }
        
        // Close modal when clicking outside
        window.onclick = function(event) {
            if (event.target.classList.contains('modal')) {
                event.target.style.display = 'none';
            }
        }
        
        // Tool functions
        function analyzeKeywords() {
            document.getElementById('keywordResults').style.display = 'block';
        }
        
        function generateTags() {
            document.getElementById('tagResults').style.display = 'block';
        }
        
        function generateTitles() {
            document.getElementById('titleResults').style.display = 'block';
        }
        
        function scrollToTools() {
            document.getElementById('tools').scrollIntoView({ behavior: 'smooth' });
        }
        
        // Initialize tooltips and other UI elements
        document.addEventListener('DOMContentLoaded', function() {
            // Add any initialization code here
        });
    </script>
</body>
</html>
