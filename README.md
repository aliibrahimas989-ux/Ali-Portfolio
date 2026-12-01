<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Eng. Ali Ibrahim | Portfolio</title>

    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Cairo:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <style>

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        :root {
            --blue: #1677ff;
            --dark-blue: #064c9e;
            --ice: #eaf5ff;
            --white: #ffffff;
            --text: #172b4d;
            --gray: #718096;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: #f5faff;
            color: var(--text);
            overflow-x: hidden;
        }

        /* Background */

        body::before {
            content: "";
            position: fixed;
            width: 500px;
            height: 500px;
            background: #b9ddff;
            filter: blur(130px);
            border-radius: 50%;
            top: -200px;
            right: -100px;
            z-index: -1;
            opacity: .6;
        }

        body::after {
            content: "";
            position: fixed;
            width: 400px;
            height: 400px;
            background: #d4eaff;
            filter: blur(130px);
            border-radius: 50%;
            bottom: -150px;
            left: -100px;
            z-index: -1;
        }

        /* Navigation */

        nav {
            width: 90%;
            max-width: 1250px;
            margin: 20px auto;
            padding: 17px 25px;

            display: flex;
            justify-content: space-between;
            align-items: center;

            background: rgba(255,255,255,.75);
            backdrop-filter: blur(20px);

            border: 1px solid rgba(255,255,255,.9);
            border-radius: 20px;

            box-shadow: 0 10px 40px rgba(30,100,180,.08);

            position: sticky;
            top: 15px;
            z-index: 100;
        }

        .logo {
            font-size: 22px;
            font-weight: 800;
            color: var(--blue);
        }

        nav ul {
            display: flex;
            gap: 30px;
            list-style: none;
        }

        nav a {
            text-decoration: none;
            color: var(--text);
            font-size: 14px;
            font-weight: 600;
            transition: .3s;
        }

        nav a:hover {
            color: var(--blue);
        }

        .lang-btn {
            background: var(--blue);
            color: white;
            border: none;
            padding: 10px 18px;
            border-radius: 12px;
            cursor: pointer;
            font-weight: 700;
        }

        /* Hero */

        .hero {
            max-width: 1200px;
            width: 90%;
            min-height: 85vh;
            margin: auto;

            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 50px;
        }

        .hero-text {
            flex: 1;
            animation: slideIn 1s ease;
        }

        .badge {
            display: inline-block;
            padding: 10px 17px;
            border-radius: 30px;
            background: #e2f0ff;
            color: var(--blue);
            font-size: 13px;
            font-weight: 700;
            margin-bottom: 25px;
        }

        .hero h1 {
            font-size: clamp(40px, 6vw, 68px);
            line-height: 1.15;
            margin-bottom: 20px;
            font-weight: 800;
        }

        .hero h1 span {
            color: var(--blue);
        }

        .hero p {
            max-width: 550px;
            color: var(--gray);
            line-height: 1.9;
            font-size: 16px;
            margin-bottom: 30px;
        }

        .buttons {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
        }

        .btn {
            text-decoration: none;
            padding: 15px 25px;
            border-radius: 13px;
            font-weight: 700;
            transition: .3s;
        }

        .primary {
            background: var(--blue);
            color: white;
            box-shadow: 0 10px 25px rgba(22,119,255,.25);
        }

        .secondary {
            background: white;
            color: var(--blue);
            border: 1px solid #dceaff;
        }

        .btn:hover {
            transform: translateY(-5px);
        }

        /* Profile Card */

        .hero-card {
            width: 360px;
            min-height: 400px;

            background: rgba(255,255,255,.65);
            backdrop-filter: blur(20px);

            border: 1px solid white;
            border-radius: 35px;

            box-shadow: 0 25px 70px rgba(25,100,180,.15);

            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;

            position: relative;
            animation: float 5s infinite ease-in-out;
        }

        .avatar {
            width: 150px;
            height: 150px;
            border-radius: 50%;

            background: linear-gradient(135deg,#1677ff,#8bcaff);

            display: flex;
            justify-content: center;
            align-items: center;

            color: white;
            font-size: 45px;
            font-weight: 800;

            box-shadow: 0 15px 35px rgba(22,119,255,.3);
            border: 7px solid white;

            margin-bottom: 25px;
        }

        .hero-card h2 {
            font-size: 24px;
            margin-bottom: 10px;
        }

        .hero-card p {
            color: var(--gray);
        }

        .floating-icon {
            position: absolute;
            background: white;
            padding: 15px;
            border-radius: 17px;
            box-shadow: 0 10px 30px rgba(0,0,0,.08);
            font-size: 25px;
        }

        .icon-one {
            top: 40px;
            right: -20px;
        }

        .icon-two {
            bottom: 50px;
            left: -20px;
        }

        /* Sections */

        section {
            padding: 100px 5%;
        }

        .section-title {
            text-align: center;
            margin-bottom: 55px;
        }

        .section-title h2 {
            font-size: 38px;
            margin-bottom: 15px;
        }

        .section-title h2 span {
            color: var(--blue);
        }

        .section-title p {
            color: var(--gray);
        }

        /* About */

        .about-container {
            max-width: 1100px;
            margin: auto;

            display: grid;
            grid-template-columns: repeat(2,1fr);
            gap: 30px;
        }

        .glass-card {
            background: rgba(255,255,255,.8);
            border: 1px solid white;
            border-radius: 25px;
            padding: 35px;

            box-shadow: 0 15px 45px rgba(30,100,180,.07);
            transition: .4s;
        }

        .glass-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 25px 50px rgba(30,100,180,.13);
        }

        .glass-card h3 {
            font-size: 22px;
            margin-bottom: 18px;
        }

        .glass-card p {
            color: var(--gray);
            line-height: 1.9;
        }

        /* Skills */

        .skills-container {
            max-width: 1100px;
            margin: auto;

            display: grid;
            grid-template-columns: repeat(3,1fr);
            gap: 25px;
        }

        .skill-card {
            text-align: center;
        }

        .skill-icon {
            font-size: 45px;
            margin-bottom: 20px;
        }

        .skill-card h3 {
            margin-bottom: 12px;
        }

        .skill-card p {
            color: var(--gray);
            line-height: 1.7;
            font-size: 14px;
        }

        .tag {
            display: inline-block;
            margin-top: 20px;
            background: #e6f2ff;
            color: var(--blue);
            padding: 8px 15px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: 700;
        }

        /* Goals */

        .goals {
            max-width: 1100px;
            margin: auto;
            display: grid;
            grid-template-columns: repeat(2,1fr);
            gap: 25px;
        }

        /* Contact */

        .contact-box {
            max-width: 750px;
            margin: auto;
            text-align: center;
        }

        .contact-box p {
            color: var(--gray);
            line-height: 1.9;
            margin-bottom: 30px;
        }

        /* Footer */

        footer {
            text-align: center;
            padding: 30px;
            color: var(--gray);
            border-top: 1px solid #e5effa;
            font-size: 14px;
        }

        /* Animations */

        @keyframes float {
            0%,100% {
                transform: translateY(0);
            }

            50% {
                transform: translateY(-15px);
            }
        }

        @keyframes slideIn {
            from {
                opacity: 0;
                transform: translateX(-40px);
            }

            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        /* Arabic */

        body.arabic {
            font-family: 'Cairo', sans-serif;
            direction: rtl;
        }

        body.arabic .hero-text {
            text-align: right;
        }

        body.arabic .hero p {
            margin-right: 0;
        }

        /* Responsive */

        @media(max-width:850px) {

            nav ul {
                display: none;
            }

            .hero {
                flex-direction: column;
                justify-content: center;
                text-align: center;
                padding-top: 70px;
            }

            .hero-text {
                text-align: center;
            }

            .hero p {
                margin: auto auto 30px;
            }

            .buttons {
                justify-content: center;
            }

            .hero-card {
                width: 90%;
                max-width: 360px;
                margin: 20px auto 50px;
            }

            .about-container,
            .skills-container,
            .goals {
                grid-template-columns: 1fr;
            }

            .section-title h2 {
                font-size: 30px;
            }
        }

    </style>
</head>

<body>

    <!-- Navigation -->

    <nav>

        <div class="logo">ALI.</div>

        <ul>
            <li><a href="#home" data-en="Home" data-ar="الرئيسية">Home</a></li>
            <li><a href="#about" data-en="About" data-ar="عني">About</a></li>
            <li><a href="#skills" data-en="Skills" data-ar="المهارات">Skills</a></li>
            <li><a href="#goals" data-en="Goals" data-ar="أهدافي">Goals</a></li>
            <li><a href="#contact" data-en="Contact" data-ar="التواصل">Contact</a></li>
        </ul>

        <button class="lang-btn" onclick="toggleLanguage()">العربية</button>

    </nav>


    <!-- Hero Section -->

    <header class="hero" id="home">

        <div class="hero-text">

            <span class="badge" data-en="WELCOME TO MY PORTFOLIO" data-ar="مرحباً بك في موقعي الشخصي">
                WELCOME TO MY PORTFOLIO
            </span>

            <h1>
                <span data-en="Hello, I'm" data-ar="مرحباً، أنا">Hello, I'm</span>
                <br>
                <span>Ali Ibrahim</span>
            </h1>

            <p
                data-en="Computer Science Student passionate about programming, technology, and building creative digital experiences. Always learning, always developing."
                data-ar="طالب علوم حاسب، شغوف بالبرمجة والتكنولوجيا وبناء التجارب الرقمية الإبداعية. أؤمن بالتعلم المستمر وتطوير المهارات كل يوم.">

                Computer Science Student passionate about programming,
                technology, and building creative digital experiences.
                Always learning, always developing.

            </p>

            <div class="buttons">

                <a href="#about" class="btn primary"
                   data-en="Discover More →" data-ar="اكتشف المزيد ←">
                    Discover More →
                </a>

                <a href="#contact" class="btn secondary"
                   data-en="Contact Me" data-ar="تواصل معي">
                    Contact Me
                </a>

            </div>

        </div>


        <div class="hero-card">

            <div class="floating-icon icon-one">💻</div>

            <div class="avatar">AI</div>

            <h2>Eng. Ali Ibrahim</h2>

            <p data-en="Computer Science Student"
               data-ar="طالب علوم الحاسب">
                Computer Science Student
            </p>

            <div class="floating-icon icon-two">🚀</div>

        </div>

    </header>


    <!-- About Section -->

    <section id="about">

        <div class="section-title">

            <h2 data-en="About <span>Me</span>" data-ar="من <span>أنا؟</span>">
                About <span>Me</span>
            </h2>

            <p data-en="A little introduction about myself"
               data-ar="نبذة بسيطة عني وعن اهتماماتي">
                A little introduction about myself
            </p>

        </div>


        <div class="about-container">

            <div class="glass-card">

                <h3>👨‍💻 <span data-en="Who Am I?" data-ar="من أنا؟">Who Am I?</span></h3>

                <p
                data-en="I'm Ali Ibrahim, a Computer Science student interested in software development and modern technologies. I'm continuously improving my programming skills and exploring new fields in technology."
                data-ar="أنا علي إبراهيم، طالب في علوم الحاسب، مهتم بتطوير البرمجيات والتقنيات الحديثة. أعمل باستمرار على تطوير مهاراتي البرمجية واستكشاف مجالات جديدة في التكنولوجيا.">

                I'm Ali Ibrahim, a Computer Science student interested
                in software development and modern technologies.

                </p>

            </div>


            <div class="glass-card">

                <h3>🎯 <span data-en="My Philosophy" data-ar="فلسفتي">My Philosophy</span></h3>

                <p
                data-en="I believe that consistency, curiosity, and practical experience are the keys to becoming a successful software engineer."
                data-ar="أؤمن أن الاستمرارية والفضول والتطبيق العملي هي مفاتيح النجاح في عالم البرمجة وتطوير البرمجيات.">

                I believe that consistency, curiosity, and practical
                experience are the keys to becoming a successful software engineer.

                </p>

            </div>

        </div>

    </section>


    <!-- Skills Section -->

    <section id="skills">

        <div class="section-title">

            <h2 data-en="My <span>Interests</span>" data-ar="اهتماماتي <span>التقنية</span>">
                My <span>Interests</span>
            </h2>

            <p data-en="Technologies and fields I'm exploring"
               data-ar="مجالات أتعلمها وأطور مهاراتي فيها">
                Technologies and fields I'm exploring
            </p>

        </div>


        <div class="skills-container">

            <div class="glass-card skill-card">

                <div class="skill-icon">🐍</div>

                <h3>Python</h3>

                <p
                data-en="Learning programming fundamentals, problem solving, and application development."
                data-ar="تعلم أساسيات البرمجة وحل المشكلات وتطوير التطبيقات.">

                Learning programming fundamentals and application development.

                </p>

                <span class="tag">Learning</span>

            </div>


            <div class="glass-card skill-card">

                <div class="skill-icon">🌐</div>

                <h3>Web Development</h3>

                <p
                data-en="Exploring modern web technologies and building interactive websites."
                data-ar="استكشاف تقنيات الويب الحديثة وبناء مواقع إلكترونية تفاعلية.">

                Exploring modern web technologies and building websites.

                </p>

                <span class="tag">Learning</span>

            </div>


            <div class="glass-card skill-card">

                <div class="skill-icon">🎮</div>

                <h3>Game Development</h3>

                <p
                data-en="Exploring game development, creative programming, and interactive experiences."
                data-ar="استكشاف تطوير الألعاب والبرمجة الإبداعية والتجارب التفاعلية.">

                Exploring game development and interactive experiences.

                </p>

                <span class="tag">Learning</span>

            </div>

        </div>

    </section>


    <!-- Goals Section -->

    <section id="goals">

        <div class="section-title">

            <h2 data-en="My <span>Future Goals</span>"
                data-ar="أهدافي <span>المستقبلية</span>">

                My <span>Future Goals</span>

            </h2>

            <p data-en="Where I want to go"
               data-ar="ما أسعى إلى تحقيقه">
                Where I want to go
            </p>

        </div>


        <div class="goals">

            <div class="glass-card">

                <h3>🚀 Software Engineering</h3>

                <p
                data-en="Become a skilled software engineer capable of designing and building professional applications."
                data-ar="أن أصبح مهندس برمجيات محترفاً قادراً على تصميم وبناء تطبيقات وبرامج احترافية.">

                Become a skilled software engineer capable of designing
                and building professional applications.

                </p>

            </div>


            <div class="glass-card">

                <h3>🔐 Cybersecurity</h3>

                <p
                data-en="Develop strong cybersecurity knowledge and understand how to protect digital systems."
                data-ar="اكتساب معرفة قوية بالأمن السيبراني وفهم كيفية حماية الأنظمة الرقمية.">

                Develop strong cybersecurity knowledge and understand
                how to protect digital systems.

                </p>

            </div>


            <div class="glass-card">

                <h3>🌍 Global Opportunities</h3>

                <p
                data-en="Work with international teams and contribute to meaningful technology projects."
                data-ar="العمل مع فرق دولية والمساهمة في مشاريع تقنية ذات قيمة.">

                Work with international teams and contribute
                to meaningful technology projects.

                </p>

            </div>


            <div class="glass-card">

                <h3>📚 Continuous Learning</h3>

                <p
                data-en="Keep learning new technologies and continuously improve my technical and personal skills."
                data-ar="الاستمرار في تعلم التقنيات الجديدة وتطوير مهاراتي التقنية والشخصية.">

                Keep learning new technologies and continuously
                improve my skills.

                </p>

            </div>

        </div>

    </section>


    <!-- Contact -->

    <section id="contact">

        <div class="contact-box glass-card">

            <div class="section-title">

                <h2 data-en="Let's <span>Connect</span>"
                    data-ar="لنتواصل <span>معاً</span>">

                    Let's <span>Connect</span>

                </h2>

            </div>

            <p
            data-en="Interested in technology, programming, or collaboration? Feel free to connect with me."
            data-ar="إذا كنت مهتماً بالتكنولوجيا أو البرمجة أو التعاون في المشاريع التقنية، يسعدني التواصل معك.">

            Interested in technology, programming, or collaboration?
            Feel free to connect with me.

            </p>

        </div>

    </section>


    <!-- Footer -->

    <footer>

        <p>
            © 2026 Eng. Ali Ibrahim.
            <span data-en="All Rights Reserved." data-ar="جميع الحقوق محفوظة.">
                All Rights Reserved.
            </span>
        </p>

        <br>

        <p>Designed with 💙 and passion for technology.</p>

    </footer>


    <!-- JavaScript -->

    <script>

        let currentLanguage = "en";

        function toggleLanguage() {

            const elements = document.querySelectorAll("[data-en]");

            const button = document.querySelector(".lang-btn");

            if (currentLanguage === "en") {

                currentLanguage = "ar";

                document.body.classList.add("arabic");

                document.documentElement.lang = "ar";

                document.body.style.direction = "rtl";

                button.textContent = "English";

                elements.forEach(element => {

                    element.innerHTML = element.dataset.ar;

                });

            } else {

                currentLanguage = "en";

                document.body.classList.remove("arabic");

                document.documentElement.lang = "en";

                document.body.style.direction = "ltr";

                button.textContent = "العربية";

                elements.forEach(element => {

                    element.innerHTML = element.dataset.en;

                });

            }

        }

    </script>

</body>
</html>
