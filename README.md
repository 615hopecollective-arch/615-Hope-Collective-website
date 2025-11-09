# 615-Hope-Collective-website
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>15 Hope Collective — Restoring Dignity, Hope, and Connection</title>
    <style>
        /* Basic Reset and Variables */
        :root {
            --primary-color: #007BFF; /* A warm blue for hope/trust */
            --secondary-color: #28A745; /* A supportive green */
            --text-color: #333;
            --light-bg: #F8F9FA;
            --white: #FFFFFF;
            --font-family: 'Arial', sans-serif;
        }

        body {
            font-family: var(--font-family);
            margin: 0;
            padding: 0;
            color: var(--text-color);
            line-height: 1.6;
        }

        /* Utility Classes */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        .section {
            padding: 60px 0;
            text-align: center;
        }

        .section:nth-child(even) {
            background-color: var(--light-bg);
        }

        h2 {
            font-size: 2.2em;
            margin-bottom: 10px;
            color: var(--primary-color);
        }

        p {
            margin-bottom: 20px;
            font-size: 1.1em;
        }

        .btn {
            display: inline-block;
            padding: 12px 25px;
            margin: 5px 10px;
            border-radius: 5px;
            text-decoration: none;
            font-weight: bold;
            transition: background-color 0.3s ease;
            cursor: pointer;
        }

        .btn-primary {
            background-color: var(--primary-color);
            color: var(--white);
            border: 2px solid var(--primary-color);
        }

        .btn-primary:hover {
            background-color: #0056b3;
            border-color: #0056b3;
        }

        .btn-secondary {
            background-color: transparent;
            color: var(--primary-color);
            border: 2px solid var(--primary-color);
        }

        .btn-secondary:hover {
            background-color: var(--primary-color);
            color: var(--white);
        }

        /* --- Header/Navigation (Simple placeholder) --- */
        header {
            background: var(--white);
            padding: 15px 0;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
        }
        header .logo {
            font-size: 1.5em;
            font-weight: bold;
            color: var(--primary-color);
            text-decoration: none;
        }

        /* --- Hero Section --- */
        #hero {
            background: linear-gradient(rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.4)), url('placeholder-bg.jpg') center/cover; /* Replace 'placeholder-bg.jpg' with an actual background image */
            color: var(--white);
            padding: 100px 20px;
            min-height: 400px;
            display: flex;
            align-items: center;
        }

        #hero .hero-content {
            max-width: 800px;
            margin: 0 auto;
        }

        #hero h1 {
            font-size: 3em;
            margin-bottom: 15px;
            line-height: 1.2;
        }

        #hero p {
            font-size: 1.4em;
            font-weight: 300;
            margin-bottom: 30px;
        }

        /* --- Section 2: What We Do (3-Column Layout) --- */
        #what-we-do .grid-3 {
            display: flex;
            gap: 30px;
            margin-top: 40px;
            text-align: left;
        }

        #what-we-do .column {
            flex: 1;
            padding: 20px;
            background: var(--white);
            border-radius: 8px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.05);
        }

        #what-we-do .column h3 {
            color: var(--primary-color);
            font-size: 1.5em;
            margin-top: 10px;
            display: flex;
            align-items: center;
        }

        #what-we-do .column .icon {
            font-size: 2.5em; /* Icon placeholder size */
            margin-right: 10px;
            line-height: 1;
        }

        /* --- Section 4: Upcoming Drive / News --- */
        #upcoming-news {
            background-color: var(--secondary-color);
            color: var(--white);
        }
        #upcoming-news h2 {
            color: var(--white);
        }
        #upcoming-news .event-details {
            max-width: 700px;
            margin: 20px auto;
            padding: 30px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 8px;
        }
        #upcoming-news .event-details strong {
            display: block;
            font-size: 1.5em;
            margin-bottom: 10px;
        }
        #upcoming-news .event-details a {
            color: var(--light-bg);
            text-decoration: underline;
        }

        /* --- Footer (Simple placeholder) --- */
        footer {
            background: var(--text-color);
            color: var(--white);
            padding: 40px 0;
            font-size: 0.9em;
        }
        footer .mission-vision {
            display: flex;
            justify-content: space-around;
            text-align: left;
            margin-bottom: 30px;
        }
        footer .mission-vision div {
            flex: 1;
            max-width: 45%;
        }
        footer h3 {
            color: var(--secondary-color);
            margin-top: 0;
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            #hero h1 {
                font-size: 2.5em;
            }
            #hero p {
                font-size: 1.2em;
            }
            #what-we-do .grid-3 {
                flex-direction: column;
            }
            footer .mission-vision {
                flex-direction: column;
            }
            footer .mission-vision div {
                max-width: 100%;
                margin-bottom: 20px;
            }
        }
    </style>
</head>
<body>

    <header>
        <div class="container">
            <a href="/" class="logo">615 Hope Collective</a>
            </div>
    </header>

    <section id="hero" class="section">
        <div class="container hero-content">
            <h1>Restoring Dignity, Hope, and Connection — One Act of Kindness at a Time.</h1>
            <p>615 Hope Collective is a Nashville-based community initiative supporting unhoused individuals and at-risk youth through hygiene kits, outreach events, and neighbor-to-neighbor compassion.</p>
            <div>
                <a href="#donate-items-page" class="btn btn-primary">[Donate Items]</a>
                <a href="#get-involved-page" class="btn btn-secondary">[Get Involved]</a>
            </div>
        </div>
    </section>

    <section id="who-we-are" class="section">
        <div class="container">
            <h2>Who We Are</h2>
            <p style="max-width: 700px; margin: 0 auto 30px;">
                We’re neighbors helping neighbors. 615 Hope Collective started as a small effort to bring comfort and care to people experiencing homelessness in Nashville. What began with a few hygiene kits and heartfelt conversations has grown into a collective of volunteers, students, and community members working together to make hope tangible.
            </p>
            <p style="font-weight: bold; font-style: italic;">
                We believe that everyone deserves to feel seen, valued, and cared for.
            </p>
            <a href="#about-us-page" class="btn btn-secondary">[Learn More About Us]</a>
        </div>
    </section>

    <section id="what-we-do" class="section">
        <div class="container">
            <h2>What We Do</h2>
            <div class="grid-3">
                <div class="column">
                    <h3><span class="icon">🧴</span> Hygiene Kits</h3>
                    <p>We collect and distribute essential hygiene supplies to unhoused individuals across Nashville.</p>
                </div>
                <div class="column">
                    <h3><span class="icon">🍽️</span> Outreach Events</h3>
                    <p>We host community drives and pop-up events to meet people where they are with compassion and care.</p>
                </div>
                <div class="column">
                    <h3><span class="icon">💬</span> Connection & Support</h3>
                    <p>We listen, share resources, and build trust — because hope starts with human connection.</p>
                </div>
            </div>
        </div>
    </section>

    <section id="how-to-help" class="section">
        <div class="container">
            <h2>How You Can Help</h2>
            <p>It takes a community to build change — and there’s a place for you here.</p>

            <ul style="list-style: none; padding: 0; max-width: 400px; margin: 20px auto;">
                <li>**&#10003; Donate** hygiene items</li>
                <li>**&#10003; Volunteer** at an event</li>
                <li>**&#10003; Host** a donation box</li>
                <li>**&#10003; Spread** the word</li>
            </ul>

            <div>
                <a href="#donate-items-page" class="btn btn-primary">[Donate Items]</a>
                <a href="#volunteer-page" class="btn btn-secondary">[Volunteer]</a>
            </div>
        </div>
    </section>

    <section id="upcoming-news" class="section">
        <div class="container">
            <h2>Upcoming Event</h2>
            <div class="event-details">
                <p>🗓️ **Fall Hygiene Drive** — November 28th, 2025</p>
                <p>We’re collecting **200 hygiene items** for unhoused individuals in Nashville.</p>
                <p>Drop-off locations coming soon!</p>
            </div>
            <p>📩 Email us at <a href="mailto:615HopeCollective@gmail.com">615HopeCollective@gmail.com</a> to get involved.</p>
        </div>
    </section>

    <footer>
        <div class="container">
            <div class="mission-vision">
                <div>
                    <h3>Our Mission</h3>
                    <p>To bring hope, dignity, and care to Nashville’s unhoused and at-risk youth through grassroots outreach, volunteer action, and community connection.</p>
                </div>
                <div>
                    <h3>Our Vision</h3>
                    <p>A city where compassion is visible — and everyone has access to the essentials that restore self-worth and comfort.</p>
                </div>
            </div>
            <hr style="border-color: rgba(255, 255, 255, 0.2);">
            <p style="text-align: center; margin-top: 20px;">&copy; 2025 615 Hope Collective. All Rights Reserved.</p>
        </div>
    </footer>

</body>
</html>
