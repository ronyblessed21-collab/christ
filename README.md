<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Christ Evangelist Church</title>
    <meta name="description" content="Christ Evangelist Church - Faith, Hope, Love">
    <meta name="keywords" content="Church, Worship, Ministries, Christ Evangelist Church">
    <meta name="author" content="Christ Evangelist Church">

    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">

    <style>
        /* General Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Roboto', sans-serif;
            line-height: 1.6;
            background: #f4f4f4;
            color: #333;
        }
        a {
            text-decoration: none;
            color: inherit;
        }

        /* Header */
        header {
            background: #2c3e50;
            color: #fff;
            padding: 30px 20px;
            text-align: center;
        }
        header h1 {
            font-size: 2.5rem;
        }
        header p {
            font-size: 1.2rem;
        }

        /* Navigation */
        nav {
            background: #34495e;
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            position: sticky;
            top: 0;
            z-index: 1000;
        }
        nav a {
            color: white;
            margin: 10px 20px;
            font-weight: bold;
            padding: 10px;
            transition: background 0.3s;
        }
        nav a:hover {
            background: #1abc9c;
            border-radius: 5px;
        }

        /* Sections */
        section {
            padding: 60px 20px;
            max-width: 1000px;
            margin: 0 auto 40px auto;
            background: white;
            border-radius: 10px;
        }
        section h2 {
            color: #2c3e50;
            margin-bottom: 20px;
            text-align: center;
        }
        section p, section li {
            font-size: 1.1rem;
        }

        /* Ministries and Lists */
        ul {
            list-style: none;
            padding-left: 0;
        }
        li {
            padding: 8px 0;
        }

        /* Video */
        video {
            width: 100%;
            border-radius: 10px;
        }

        /* Contact Form */
        form {
            display: flex;
            flex-direction: column;
            max-width: 600px;
            margin: 0 auto;
        }
        input, textarea {
            padding: 10px;
            margin: 10px 0;
            border-radius: 5px;
            border: 1px solid #ccc;
            font-size: 1rem;
        }
        button {
            background: #2c3e50;
            color: white;
            border: none;
            padding: 15px;
            font-size: 1rem;
            border-radius: 5px;
            cursor: pointer;
        }
        button:hover {
            background: #1abc9c;
        }

        /* Footer */
        footer {
            background: #2c3e50;
            color: white;
            text-align: center;
            padding: 20px;
        }

        /* Responsive */
        @media (max-width: 768px) {
            nav a {
                margin: 10px;
            }
            header h1 {
                font-size: 2rem;
            }
        }
    </style>
</head>
<body>

<!-- Header -->
<header>
    <h1>Christ Evangelist Church</h1>
    <p>Faith • Hope • Love</p>
</header>

<!-- Navigation -->
<nav>
    <a href="#about">About</a>
    <a href="#services">Services</a>
    <a href="#ministries">Ministries</a>
    <a href="#events">Events</a>
    <a href="#media">Media</a>
    <a href="#contact">Contact</a>
</nav>

<!-- About Section -->
<section id="about">
    <h2>About Our Church</h2>
    <p>Christ Evangelist Church is a welcoming community sharing the love and message of Jesus Christ. We believe in nurturing faith, hope, and love through worship, prayer, and fellowship.</p>
</section>

<!-- Services Section -->
<section id="services">
    <h2>Service Times</h2>
    <ul>
        <li><strong>Sunday Worship:</strong> 9:00 AM & 11:00 AM</li>
        <li><strong>Wednesday Bible Study:</strong> 6:30 PM</li>
        <li><strong>Friday Prayer Meeting:</strong> 7:00 PM</li>
    </ul>
</section>

<!-- Ministries Section -->
<section id="ministries">
    <h2>Our Ministries</h2>
    <ul>
        <li>Youth Ministry</li>
        <li>Children’s Ministry</li>
        <li>Women’s Fellowship</li>
        <li>Men’s Fellowship</li>
        <li>Music & Choir</li>
        <li>Outreach & Charity</li>
    </ul>
</section>

<!-- Events Section -->
<section id="events">
    <h2>Upcoming Events</h2>
    <ul>
        <li>Community Outreach: January 20, 2026</li>
        <li>Youth Retreat: February 15-17, 2026</li>
        <li>Annual Church Anniversary: March 12, 2026</li>
    </ul>
</section>

<!-- Media Section -->
<section id="media">
    <h2>Latest Church Service</h2>
    <video controls>
        <source src="mg.mp4" type="video/mp4">
        Your browser does not support the video tag.
    </video>
    <p style="text-align:center;margin-top:10px;"><a href="https://www.youtube.com" target="_blank">Watch more services on YouTube</a></p>
</section>

<!-- Contact Section -->
<section id="contact">
    <h2>Contact Us</h2>
    <p><strong>Address:</strong> Nangili Corner</p>
    <p><strong>Phone:</strong> 0745165202</p>
    <p><strong>Email:</strong> info@church.com</p>

    <!-- Contact Form -->
    <form id="contactForm">
        <input type="text" id="name" placeholder="Your Name" required>
        <input type="email" id="email" placeholder="Your Email" required>
        <textarea id="message" rows="5" placeholder="Your Message" required></textarea>
        <button type="submit">Send Message</button>
    </form>
</section>

<!-- Footer -->
<footer>
    <p>&copy; 2026 Christ Evangelist Church | Follow us on 
        <a href="#" style="color:#1abc9c;">Facebook</a>, 
        <a href="#" style="color:#1abc9c;">Instagram</a>, 
        <a href="#" style="color:#1abc9c;">Twitter</a>
    </p>
</footer>

<!-- JavaScript -->
<script>
document.getElementById("contactForm").addEventListener("submit", function(e) {
    e.preventDefault();
    alert("Thank you! Your message has been sent.");
    document.getElementById("contactForm").reset();
});
</script>

</body>
</html>
