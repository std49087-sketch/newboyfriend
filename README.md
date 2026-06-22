<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>โปรไฟล์ของฉัน - My Digital Profile</title>
    
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600&family=Sarabun:wght@300;400;600;700&display=swap" rel="stylesheet">

    <style>
        /* --- ตั้งค่าตัวแปรสีและฟอนต์ (CSS Variables) --- */
        :root {
            --primary-blue: #2196F3;
            --light-blue: #E3F2FD;
            --dark-blue: #0d47a1;
            --bg-white: #FFFFFF;
            --text-dark: #333333;
            --text-muted: #666666;
            --font-main: 'Sarabun', 'Segoe UI', sans-serif;
            --transition: all 0.3s ease-in-out;
        }

        /* --- Reset & Base Styles --- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: var(--font-main);
            color: var(--text-dark);
            background-color: var(--bg-white);
            line-height: 1.6;
        }

        .container {
            max-width: 1000px;
            margin: 0 auto;
            padding: 0 1.5rem;
        }

        section {
            padding: 80px 0;
            min-height: 50vh;
        }

        .section-title {
            font-size: 2rem;
            color: var(--dark-blue);
            text-align: center;
            margin-bottom: 2.5rem;
            position: relative;
            font-weight: 700;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 50px;
            height: 4px;
            background-color: var(--primary-blue);
            margin: 10px auto 0 auto;
            border-radius: 2px;
        }

        /* --- 1. Sticky Navigation Bar --- */
        .navbar {
            position: sticky;
            top: 0;
            background-color: rgba(255, 255, 255, 0.95);
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
            z-index: 1000;
            backdrop-filter: blur(5px);
        }

        .nav-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            height: 70px;
        }

        .nav-logo {
            font-weight: 700;
            font-size: 1.3rem;
            color: var(--primary-blue);
            text-decoration: none;
        }

        .nav-menu {
            display: flex;
            gap: 2rem;
            list-style: none;
        }

        .nav-link {
            text-decoration: none;
            color: var(--text-dark);
            font-weight: 600;
            transition: var(--transition);
            font-size: 0.95rem;
        }

        .nav-link:hover {
            color: var(--primary-blue);
        }

        /* --- 2. Hero Section --- */
        .hero {
            background: linear-gradient(135deg, var(--light-blue) 0%, #ffffff 100%);
            display: flex;
            align-items: center;
            text-align: center;
            padding: 100px 0;
        }

        .hero-content {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 1.5rem;
        }

        .profile-img {
            width: 200px;
            height: 200px;
            border-radius: 50%;
            object-fit: cover;
            border: 5px solid var(--bg-white);
            box-shadow: 0 8px 20px rgba(33, 150, 243, 0.15);
        }

        .hero-name {
            font-size: 2.5rem;
            color: var(--dark-blue);
            font-weight: 700;
        }

        .hero-tagline {
            font-size: 1.25rem;
            color: var(--primary-blue);
            font-weight: 600;
            letter-spacing: 0.5px;
        }

        /* --- 3. About Me Section --- */
        .about {
            background-color: var(--bg-white);
        }

        .about-text {
            max-width: 750px;
            margin: 0 auto;
            text-align: center;
            font-size: 1.1rem;
            color: var(--text-muted);
            background: var(--light-blue);
            padding: 2.5rem;
            border-radius: 16px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.02);
        }

        /* --- 4. Skills Section (Progress Bars) --- */
        .skills {
            background-color: #fcfdfe;
        }

        .skills-container {
            max-width: 650px;
            margin: 0 auto;
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
        }

        .skill-item {
            display: flex;
            flex-direction: column;
            gap: 0.5rem;
        }

        .skill-info {
            display: flex;
            justify-content: space-between;
            font-weight: 600;
        }

        .progress-bar-bg {
            width: 100%;
            height: 12px;
            background-color: #e0e0e0;
            border-radius: 6px;
            overflow: hidden;
        }

        .progress-bar-fill {
            height: 100%;
            background-color: var(--primary-blue);
            border-radius: 6px;
            /* ตั้งค่าเริ่มต้นเป็น 0% เพื่อให้ JS สั่งเติบโตด้วย Animation */
            width: 0%; 
            transition: width 1.5s cubic-bezier(0.1, 0.8, 0.3, 1);
        }

        /* --- 5. Contact Section --- */
        .contact {
            background: linear-gradient(180deg, #ffffff 0%, var(--light-blue) 100%);
            text-align: center;
        }

        .contact-grid {
            display: flex;
            justify-content: center;
            gap: 2rem;
            flex-wrap: wrap;
            margin-top: 2rem;
        }

        .contact-card {
            background: var(--bg-white);
            padding: 1.5rem 2rem;
            border-radius: 12px;
            text-decoration: none;
            color: var(--text-dark);
            display: flex;
            align-items: center;
            gap: 10px;
            font-weight: 600;
            box-shadow: 0 4px 10px rgba(0,0,0,0.05);
            transition: var(--transition);
            border: 1px solid rgba(33, 150, 243, 0.1);
        }

        .contact-card svg {
            width: 24px;
            height: 24px;
            fill: var(--primary-blue);
            transition: var(--transition);
        }

        /* Contact Hover Effects */
        .contact-card:hover {
            transform: translateY(-5px);
            background-color: var(--primary-blue);
            color: var(--bg-white);
            box-shadow: 0 8px 20px rgba(33, 150, 243, 0.3);
        }

        .contact-card:hover svg {
            fill: var(--bg-white);
        }

        footer {
            text-align: center;
            padding: 2rem 0;
            font-size: 0.9rem;
            color: var(--text-muted);
            background-color: var(--light-blue);
            border-top: 1px solid rgba(0,0,0,0.05);
        }

        /* --- 6. Responsive Design (Media Query < 768px) --- */
        @media (max-width: 768px) {
            .nav-container {
                flex-direction: column;
                justify-content: center;
                height: auto;
                padding: 1rem 0;
                gap: 0.5rem;
            }

            .nav-menu {
                gap: 1.2rem;
            }

            .hero-name {
                font-size: 2rem;
            }

            .hero-tagline {
                font-size: 1.1rem;
            }

            .contact-grid {
                flex-direction: column;
                align-items: stretch;
                max-width: 320px;
                margin: 2rem auto 0 auto;
            }
        }
    </style>
</head>
<body>

    <nav class="navbar">
        <div class="container nav-container">
            <a href="#hero" class="nav-logo">MyPortfolio</a>
            <ul class="nav-menu">
                <li><a href="#hero" class="nav-link">หน้าแรก</a></li>
                <li><a href="#about" class="nav-link">ประวัติย่อ</a></li>
                <li><a href="#skills" class="nav-link">ทักษะ</a></li>
                <li><a href="#contact" class="nav-link">ติดต่อ</a></li>
            </ul>
        </div>
    </nav>

    <header id="hero" class="hero">
        <div class="container hero-content">
            <img src="https://placehold.co/200x200/2196F3/ffffff?text=My+Profile" alt="รูปโปรไฟล์" class="profile-img">
            <h1 class="hero-name">สมชาย รักดี</h1>
            <p class="hero-tagline">Frontend Developer & Tech Enthusiast</p>
        </div>
    </header>

    <section id="about" class="about">
        <div class="container">
            <h2 class="section-title">เกี่ยวกับฉัน</h2>
            <div class="about-text">
                สวัสดีครับ! ผมเป็นนักพัฒนาเว็บไซต์รุ่นใหม่ที่หลงใหลในการเขียนโค้ดเพื่อสร้างสรรค์ประสบการณ์บนเบราว์เซอร์ที่ยอดเยี่ยม มีความสนใจเป็นพิเศษในการทำ Responsive Design และมอบ UI/UX ที่เป็นมิตรกับผู้ใช้งาน เป้าหมายของผมคือการพัฒนาตนเองอย่างต่อเนื่องเพื่อก้าวเป็น Full-Stack Developer ในอนาคตและสร้างสรรค์ผลิตภัณฑ์ที่มีประโยชน์ต่อสังคมครับ
            </div>
        </div>
    </section>

    <section id="skills" class="skills">
        <div class="container">
            <h2 class="section-title">ทักษะความสามารถ</h2>
            <div class="skills-container">
                
                <div class="skill-item">
                    <div class="skill-info">
                        <span>HTML5 & CSS3</span>
                        <span>90%</span>
                    </div>
                    <div class="progress-bar-bg">
                        <div class="progress-bar-fill" data-progress="90%"></div>
                    </div>
                </div>

                <div class="skill-item">
                    <div class="skill-info">
                        <span>JavaScript (ES6+)</span>
                        <span>80%</span>
                    </div>
                    <div class="progress-bar-bg">
                        <div class="progress-bar-fill" data-progress="80%"></div>
                    </div>
                </div>

                <div class="skill-item">
                    <div class="skill-info">
                        <span>Responsive Design</span>
                        <span>85%</span>
                    </div>
                    <div class="progress-bar-bg">
                        <div class="progress-bar-fill" data-progress="85%"></div>
                    </div>
                </div>

                <div class="skill-item">
                    <div class="skill-info">
                        <span>React.js</span>
                        <span>70%</span>
                    </div>
                    <div class="progress-bar-bg">
                        <div class="progress-bar-fill" data-progress="70%"></div>
                    </div>
                </div>

                <div class="skill-item">
                    <div class="skill-info">
                        <span>Git & GitHub</span>
                        <span>75%</span>
                    </div>
                    <div class="progress-bar-bg">
                        <div class="progress-bar-fill" data-progress="75%"></div>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <section id="contact" class="contact">
        <div class="container">
            <h2 class="section-title">ช่องทางการติดต่อ</h2>
            <div class="contact-grid">
                
                <a href="mailto:somchai.rakdee@email.com" class="contact-card">
                    <svg viewBox="0 0 24 24"><path d="M20 4H4c-1.1 0-1.99.9-1.99 2L2 18c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 4l-8 5-8-5V6l8 5 8-5v2z"/></svg>
                    somchai.rakdee@email.com
                </a>

                <a href="tel:0812345678" class="contact-card">
                    <svg viewBox="0 0 24 24"><path d="M6.62 10.79c1.44 2.83 3.76 5.14 6.59 6.59l2.2-2.2c.27-.27.67-.36 1.02-.24 1.12.37 2.33.57 3.57.57.55 0 1 .45 1 1V20c0 .55-.45 1-1 1-9.39 0-17-7.61-17-17 0-.55.45-1 1-1h3.5c.55 0 1 .45 1 1 0 1.25.2 2.45.57 3.57.11.35.03.74-.25 1.02l-2.2 2.2z"/></svg>
                    081-234-5678
                </a>

                <a href="https://github.com" target="_blank" rel="noopener" class="contact-card">
                    <svg viewBox="0 0 24 24"><path d="M12 2A10 10 0 0 0 2 12c0 4.42 2.87 8.17 6.84 9.5.5.08.66-.23.66-.5v-1.69c-2.77.6-3.36-1.34-3.36-1.34-.46-1.16-1.11-1.47-1.11-1.47-.9-.62.07-.6.07-.6 1 .07 1.53 1.03 1.53 1.03.9 1.52 2.34 1.07 2.91.83.1-.65.35-1.09.63-1.34-2.22-.25-4.55-1.11-4.55-4.92 0-1.11.38-2 1.03-2.71-.1-.25-.45-1.29.1-2.64 0 0 .84-.27 2.75 1.02.79-.22 1.65-.33 2.5-.33.85 0 1.71.11 2.5.33 1.91-1.29 2.75-1.02 2.75-1.02.55 1.35.2 2.39.1 2.64.65.71 1.03 1.6 1.03 2.71 0 3.82-2.34 4.66-4.57 4.91.36.31.69.92.69 1.85V21c0 .27.16.59.67.5C19.14 20.16 22 16.42 22 12A10 10 0 0 0 12 2z"/></svg>
                    GitHub Profile
                </a>

            </div>
        </div>
    </section>

    <footer>
        <div class="container">
            <p>&copy; 2026 Somchai Rakdee. All rights reserved.</p>
        </div>
    </footer>

    <script>
        document.addEventListener("DOMContentLoaded", () => {
            // ดึงข้อมูลแถบความสามารถทั้งหมด
            const progressBars = document.querySelectorAll('.progress-bar-fill');
            
            // ใช้ setTimeout เล็กน้อยเพื่อให้เบราว์เซอร์เริ่มจับคู่ Transition หลังจากโหลดหน้าเสร็จ
            setTimeout(() => {
                progressBars.forEach(bar => {
                    // ดึงค่าเปอร์เซ็นต์จาก attribute 'data-progress'
                    const targetProgress = bar.getAttribute('data-progress');
                    // ปรับความกว้าง (width) เพื่อเริ่มต้นแอนิเมชันเติมเต็ม
                    bar.style.width = targetProgress;
                });
            }, 200);
        });
    </script>
</body>
</html>
