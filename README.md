<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Saint Momina School | Jainpur Road, Bulandshahr</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* Minimalist Indian Patriotic Palette Setup */
        :root {
            --saffron: #FF9933;
            --white: #FFFFFF;
            --green: #128807;
            --navy: #000080;
            --dark: #1a1a1a;
            --gray-bg: #fdfdfd;
            --border: #eaeaea;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
        }

        body {
            color: var(--dark);
            background-color: var(--white);
            line-height: 1.7;
            display: flex;
            flex-direction: column;
            min-height: 100vh;
        }

        /* Patriotic Accent Bar */
        .national-accent {
            height: 4px;
            background: linear-gradient(to right, var(--saffron) 33.3%, #ffffff 33.3%, #ffffff 66.6%, var(--green) 66.6%);
            width: 100%;
        }

        /* Typography & Header Framework */
        header {
            border-bottom: 1px solid var(--border);
            background: var(--white);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .header-container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .brand h1 {
            font-size: 22px;
            font-weight: 800;
            color: var(--navy);
            letter-spacing: 0.5px;
        }

        .brand p {
            font-size: 11px;
            text-transform: uppercase;
            letter-spacing: 2.5px;
            color: var(--saffron);
            font-weight: 700;
        }

        nav {
            display: flex;
            gap: 20px;
        }

        nav a {
            text-decoration: none;
            color: #555;
            font-size: 14px;
            font-weight: 600;
            padding: 6px 12px;
            border-radius: 4px;
            transition: all 0.2s ease;
        }

        nav a:hover, nav a.active-link {
            color: var(--navy);
            background-color: #f0f4f8;
        }

        nav a.portal-link {
            background-color: var(--navy);
            color: var(--white);
        }

        nav a.portal-link:hover {
            opacity: 0.9;
            color: var(--white);
            background-color: var(--navy);
        }

        /* Dynamic Router Page Containers */
        .page-view {
            display: none;
            max-width: 1100px;
            margin: 0 auto;
            padding: 50px 20px;
            flex: 1;
            width: 100%;
        }

        .page-view.active-page {
            display: block;
            animation: fadeIn 0.4s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(6px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Text Layout Styling */
        h2.page-title {
            font-size: 32px;
            color: var(--navy);
            margin-bottom: 25px;
            font-weight: 700;
            border-left: 4px solid var(--saffron);
            padding-left: 15px;
        }

        p.lead-text {
            font-size: 18px;
            color: #444;
            margin-bottom: 30px;
            max-width: 800px;
        }

        .content-block {
            margin-bottom: 40px;
        }

        .content-block h3 {
            font-size: 20px;
            color: var(--green);
            margin-bottom: 12px;
        }

        .content-block p {
            color: #555;
            text-align: justify;
            margin-bottom: 15px;
        }

        /* Split Multi-Column Grid Components */
        .two-col-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
            align-items: start;
        }

        .three-col-grid {
            display: grid;
            grid-template-columns: 1fr 1fr 1fr;
            gap: 30px;
            margin-top: 20px;
        }

        @media (max-width: 768px) {
            .header-container { flex-direction: column; text-align: center; gap: 15px; }
            .two-col-grid, .three-col-grid { grid-template-columns: 1fr; gap: 35px; }
            nav { flex-wrap: wrap; justify-content: center; gap: 10px; }
        }

        /* Leadership Cards Framework (Image-Free) */
        .leader-card {
            background: var(--gray-bg);
            border: 1px solid var(--border);
            border-top: 3px solid var(--navy);
            border-radius: 4px;
            padding: 25px;
        }

        .leader-card h4 {
            color: var(--navy);
            font-size: 18px;
            margin-bottom: 2px;
        }

        .leader-card .designation {
            color: var(--saffron);
            font-size: 12px;
            text-transform: uppercase;
            font-weight: 700;
            letter-spacing: 1px;
            margin-bottom: 15px;
        }

        .leader-card p {
            font-size: 14px;
            color: #555;
            text-align: left;
            line-height: 1.6;
        }

        /* Interface Tab Elements */
        .auth-container {
            border: 1px solid var(--border);
            border-radius: 6px;
            background: var(--gray-bg);
            overflow: hidden;
        }

        .auth-tabs {
            display: flex;
            background: #f1f1f1;
            border-bottom: 1px solid var(--border);
        }

        .tab-trigger {
            flex: 1;
            padding: 14px;
            border: none;
            background: transparent;
            font-size: 15px;
            font-weight: 600;
            color: #666;
            cursor: pointer;
        }

        .tab-trigger.active-tab {
            background: var(--white);
            color: var(--navy);
            border-bottom: 2px solid var(--saffron);
        }

        .auth-form-wrapper {
            padding: 30px;
        }

        .auth-panel { display: none; }
        .auth-panel.active-panel { display: block; }

        .form-control {
            margin-bottom: 18px;
        }

        .form-control label {
            display: block;
            font-size: 13px;
            font-weight: 600;
            margin-bottom: 6px;
            color: #444;
        }

        .form-control input {
            width: 100%;
            padding: 10px;
            border: 1px solid var(--border);
            border-radius: 4px;
            outline: none;
            font-size: 14px;
        }

        .form-control input:focus {
            border-color: var(--navy);
        }

        .action-button {
            width: 100%;
            padding: 12px;
            border: none;
            border-radius: 4px;
            color: var(--white);
            font-weight: 600;
            font-size: 14px;
            cursor: pointer;
        }

        .student-theme { background-color: var(--navy); }
        .teacher-theme { background-color: var(--green); }

        /* Accurate Isolated Map Container Layout */
        .map-frame-box {
            border: 1px solid var(--border);
            border-radius: 6px;
            overflow: hidden;
            background: var(--gray-bg);
            padding: 10px;
        }

        .map-frame-box iframe {
            width: 100% !important;
            height: 380px !important;
            display: block;
        }

        .contact-list {
            list-style: none;
        }

        .contact-list li {
            display: flex;
            gap: 15px;
            margin-bottom: 22px;
            align-items: flex-start;
        }

        .contact-list i {
            color: var(--navy);
            font-size: 18px;
            margin-top: 4px;
        }

        .contact-list strong {
            display: block;
            color: #333;
            font-size: 14px;
        }

        .contact-list span {
            color: #666;
            font-size: 15px;
        }

        /* Welcome Popup Modal Layout */
        .modal-screen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.5);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 1000;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.3s ease;
        }

        .modal-screen.show-modal {
            opacity: 1;
            pointer-events: auto;
        }

        .modal-window {
            background: var(--white);
            padding: 40px;
            border-radius: 6px;
            max-width: 460px;
            width: 90%;
            text-align: center;
            border-top: 4px solid var(--saffron);
            border-bottom: 4px solid var(--green);
        }

        .modal-window h3 {
            color: var(--navy);
            font-size: 24px;
            margin-bottom: 12px;
        }

        .modal-window p {
            color: #555;
            font-size: 14px;
            margin-bottom: 25px;
        }

        .modal-close-btn {
            background: var(--navy);
            color: var(--white);
            border: none;
            padding: 10px 24px;
            border-radius: 4px;
            font-weight: 600;
            font-size: 14px;
            cursor: pointer;
        }

        /* Footer System */
        footer {
            background: var(--gray-bg);
            border-top: 1px solid var(--border);
            padding: 25px;
            text-align: center;
            font-size: 13px;
            color: #777;
            margin-top: auto;
        }
    </style>
</head>
<body>

    <div class="national-accent"></div>

    <header>
        <div class="header-container">
            <div class="brand">
                <h1>SAINT MOMINA SCHOOL</h1>
                <p>Jainpur Road, Bulandshahr</p>
            </div>
            <nav>
                <a href="#home" id="link-home" onclick="navigate('home')">Home</a>
                <a href="#about" id="link-about" onclick="navigate('about')">About Us</a>
                <a href="#contact" id="link-contact" onclick="navigate('contact')">Contact & Map</a>
                <a href="#portals" id="link-portals" class="portal-link" onclick="navigate('portals')">Login Portals</a>
            </nav>
        </div>
    </header>

    <!-- PAGE 1: HOME VIEW -->
    <div id="page-home" class="page-view active-page">
        <h2 class="page-title">Welcome to Our Institutional Domain</h2>
        <p class="lead-text">Serving standard educational frameworks across Bulandshahr, Uttar Pradesh. We guide students from dynamic early learning up through secondary development tracks with core values.</p>
        
        <div class="two-col-grid">
            <div class="content-block">
                <h3>Our Vision</h3>
                <p>To foster clear thinking, collaboration, deep inquisitive growth, and structured personal integrity within our students to build a logical, reliable generation for our progressive nation.</p>
            </div>
            <div class="content-block">
                <h3>Affiliation Information</h3>
                <p>Saint Momina School is fully recognized and operating under updated standard guidelines. Our infrastructure tracks optimized regular curriculums designed to make information transparent and accessible.</p>
            </div>
        </div>
    </div>

    <!-- PAGE 2: ABOUT VIEW -->
    <div id="page-about" class="page-view">
        <h2 class="page-title">About Our School</h2>
        <div class="content-block">
            <h3>The Spirit of Steadfastness</h3>
            <p>Saint Momina School is driven by a powerful will and structured administration to deliver optimized academic results. Situated neatly down Jainpur, Meerut Road, Bulandshahr, the complex stands as a centered hub of continuous instruction.</p>
            <p>We work to bring structural focus to classrooms while maintaining an empathetic balance. Our labs, standard rooms, and sports amenities are continually managed to offer reliable support setups for students scaling across all age groups.</p>
        </div>

        <!-- NEWLY ADDED LEADERSHIP SECTIONS (TEXT-BASED AND IMAGE-FREE) -->
        <div class="content-block" style="margin-top: 50px;">
            <h3>Institutional Leadership</h3>
            <p style="margin-bottom: 25px;">Our administrative council sets strict benchmarks for academic equity, civic values, and pedagogical innovation across all class divisions.</p>
            
            <div class="three-col-grid">
                <div class="leader-card">
                    <h4>Mr. Shah Faisal</h4>
                    <div class="designation">Chairman</div>
                    <p>Providing the primary vision and infrastructure governance, ensuring the school remains dedicated to providing affordable, premium-tier education with nationalistic ethics to the youth of Bulandshahr.</p>
                </div>
                
                <div class="leader-card">
                    <h4>Mr. Ajeet Sishodia</h4>
                    <div class="designation">Principal</div>
                    <p>Directing day-to-day academic administration, curriculum execution compliance, and teacher coordination models to maintain performance parity with state metrics.</p>
                </div>
                
                <div class="leader-card">
                    <h4>Mrs. Tanuja Chaudhary</h4>
                    <div class="designation">Vice Principal</div>
                    <p>Overseeing student developmental welfare, institutional code adherence, co-curricular integrations, and streamlined operational routines across primary sections.</p>
                </div>
            </div>
        </div>
    </div>

    <!-- PAGE 3: CONTACT & MAP VIEW -->
    <div id="page-contact" class="page-view">
        <h2 class="page-title">Contact & Campus Location</h2>
        
        <div class="two-col-grid">
            <div>
                <ul class="contact-list">
                    <li>
                        <i class="fa-solid fa-map-location-dot"></i>
                        <div>
                            <strong>Campus Location Address</strong>
                            <span>Village Jainpur, Meerut Road, Block Gulaothi, Bulandshahr, Uttar Pradesh - 203001</span>
                        </div>
                    </li>
                    <li>
                        <i class="fa-solid fa-phone-flip"></i>
                        <div>
                            <strong>Direct Helpline Desk</strong>
                            <span>+91 8171989805</span>
                        </div>
                    </li>
                    <li>
                        <i class="fa-solid fa-envelope-open-text"></i>
                        <div>
                            <strong>Inquiry Email Channels</strong>
                            <span>saintmominajnp@gmail.com</span>
                        </div>
                    </li>
                    <li>
                        <i class="fa-solid fa-fingerprint"></i>
                        <div>
                            <strong>Registration & Affiliation</strong>
                            <span>Affiliation No: 2132383 | School Code: 60971</span>
                        </div>
                    </li>
                </ul>
            </div>

            <!-- EXCLUSIVE MAP DISPLAY MODULE (No Images) -->
            <div class="map-frame-box">
                <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d46256.9345095511!2d77.83168275781253!3d28.46042201226671!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x390ca394a643777f%3A0x55908d9065d3e268!2sSaint%20Momina%20School%20Jainpur!5e1!3m2!1sen!2sin!4v1779159494462!5m2!1sen!2sin" width="600" height="450" style="border:0;" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
            </div>
        </div>
    </div>

    <!-- PAGE 4: LOGIN PORTALS -->
    <div id="page-portals" class="page-view">
        <h2 class="page-title">Authorized Portals Login</h2>
        <p class="lead-text">Access secure backend institutional services. Switch tabs below to route into your respective interface profile.</p>

        <div class="auth-container">
            <div class="auth-tabs">
                <button id="tab-student" class="tab-trigger active-tab" onclick="togglePortalTab('student')">Student Dashboard</button>
                <button id="tab-teacher" class="tab-trigger" onclick="togglePortalTab('teacher')">Teacher Dashboard</button>
            </div>
            
            <div class="auth-form-wrapper">
                <!-- Student Interface Panel -->
                <div id="panel-student" class="auth-panel active-panel">
                    <form onsubmit="executeMockLogin(event, 'Student')">
                        <div class="form-control">
                            <label>Admission / Roll Reference Number</label>
                            <input type="text" placeholder="e.g. SMS-2026-042" required>
                        </div>
                        <div class="form-control">
                            <label>Secure Student Password</label>
                            <input type="password" placeholder="••••••••" required>
                        </div>
                        <button type="submit" class="action-button student-theme">Sign In As Student</button>
                    </form>
                </div>

                <!-- Teacher Interface Panel -->
                <div id="panel-teacher" class="auth-panel">
                    <form onsubmit="executeMockLogin(event, 'Teacher')">
                        <div class="form-control">
                            <label>Institutional Employee ID / Email</label>
                            <input type="text" placeholder="e.g. teacher@saintmominaschool.in" required>
                        </div>
                        <div class="form-control">
                            <label>Secure Security Password</label>
                            <input type="password" placeholder="••••••••" required>
                        </div>
                        <button type="submit" class="action-button teacher-theme">Sign In As Teacher</button>
                    </form>
                </div>
            </div>
        </div>
    </div>

    <footer>
        <p>&copy; 2026 Saint Momina School, Bulandshahr. Minimal Multi-Page Framework Layout.</p>
    </footer>

    <!-- Welcome Modal Component Layer -->
    <div class="modal-screen" id="welcomePopup">
        <div class="modal-window">
            <h3>Welcome to Our School!</h3>
            <p>You have accessed the unified info framework for <strong>Saint Momina School, Jainpur Road, Bulandshahr</strong>. Select tabs or menu paths to view core resources instantly.</p>
            <button class="modal-close-btn" onclick="dismissWelcomeModal()">Enter Domain</button>
        </div>
    </div>

    <script>
        // Automatic execution of welcome popup overlay initialization
        window.addEventListener('DOMContentLoaded', () => {
            setTimeout(() => {
                document.getElementById('welcomePopup').classList.add('show-modal');
            }, 300);
            
            // Check hash links on immediate landing page entry
            const currentHash = window.location.hash.replace('#', '');
            if(['home', 'about', 'contact', 'portals'].includes(currentHash)) {
                navigate(currentHash);
            }
        });

        function dismissWelcomeModal() {
            document.getElementById('welcomePopup').classList.remove('show-modal');
        }

        // SPA Routing Controller Engine
        function navigate(pageId) {
            // Deactivate alternate paths
            document.querySelectorAll('.page-view').forEach(page => page.classList.remove('active-page'));
            document.querySelectorAll('nav a').forEach(link => link.classList.remove('active-link'));

            // Engage targets
            document.getElementById('page-' + pageId).classList.add('active-page');
            document.getElementById('link-' + pageId).classList.add('active-link');
            
            // Smoothly coordinate global scroll resetting
            window.scrollTo({top: 0, behavior: 'smooth'});
        }

        // Login Module tab switching execution logic
        function togglePortalTab(targetRole) {
            document.querySelectorAll('.auth-panel').forEach(panel => panel.classList.remove('active-panel'));
            document.querySelectorAll('.tab-trigger').forEach(tab => tab.classList.remove('active-tab'));

            if (targetRole === 'student') {
                document.getElementById('panel-student').classList.add('active-panel');
                document.getElementById('tab-student').classList.add('active-tab');
            } else {
                document.getElementById('panel-teacher').classList.add('active-panel');
                document.getElementById('tab-teacher').classList.add('active-tab');
            }
        }

        function executeMockLogin(event, roleTitle) {
            event.preventDefault();
            alert(`${roleTitle} core data authentication processing pipeline active.`);
        }
    </script>
</body>
</html>
