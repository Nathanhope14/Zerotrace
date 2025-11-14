<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Zero Trace Cyber Legacy</title>

    <style>
        body {
            margin: 0;
            font-family: 'Arial', sans-serif;
            background: black;
            color: cyan;
            text-align: center;
            overflow-x: hidden;
        }

        /* Matrix background */
        .matrix {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            background: black;
            overflow: hidden;
        }

        canvas {
            width: 100%;
            height: 100%;
        }

        h1 {
            color: red;
            margin-top: 40px;
            font-size: 35px;
            letter-spacing: 3px;
        }

        .logo {
            width: 260px;
            margin-top: 20px;
            border-radius: 8px;
        }

        .section {
            padding: 40px 20px;
        }

        h2 {
            color: red;
            letter-spacing: 2px;
        }

        .quote {
            margin-top: 20px;
            font-size: 18px;
            color: white;
        }

        footer {
            margin-top: 40px;
            padding: 20px;
            background: #080808;
            color: gray;
            font-size: 14px;
        }
    </style>
</head>

<body>

    <div class="matrix">
        <canvas id="matrixCanvas"></canvas>
    </div>

    <h1>ZERO TRACE CYBER LEGACY</h1>
    <p><i>INSPIRE • BUILDING • SECURE</i></p>

    <img src="logo.png" class="logo" alt="Zero Trace Logo">

    <p class="quote">
        “I am not just learning cybersecurity — I am building a legacy that will inspire others.”
        <br>© Nathan Hope
    </p>

    <!-- ABOUT SECTION -->
    <div class="section">
        <h2>ABOUT</h2>
        <p>
            Zero Trace Cyber Legacy is a cybersecurity movement built to inspire, educate, and empower 
            the next generation of digital defenders.  
            Our mission is to create a community where security meets innovation.
        </p>
    </div>

    <!-- MISSION SECTION -->
    <div class="section">
        <h2>OUR MISSION</h2>
        <p>
            ✔ Promote cybersecurity awareness  
            ✔ Build strong cyber defense knowledge  
            ✔ Inspire new talents in ethical hacking  
            ✔ Create a future where security is a priority  
        </p>
    </div>

    <!-- CONTACT SECTION -->
    <div class="section">
        <h2>CONTACT</h2>
        <p>Email: <b>zerotracecyber@gmail.com</b></p>
        <p>Facebook: Zero Trace Cyber Legacy</p>
    </div>

    <footer>
        © 2025 Zero Trace Cyber Legacy — All Rights Reserved
    </footer>


    <!-- MATRIX ANIMATION SCRIPT -->
    <script>
        const canvas = document.getElementById("matrixCanvas");
        const ctx = canvas.getContext("2d");

        canvas.height = window.innerHeight;
        canvas.width = window.innerWidth;

        const letters = "01";
        const fontSize = 16;
        const columns = canvas.width / fontSize;
        const drops = [];

        for (let x = 0; x < columns; x++) {
            drops[x] = 1;
        }

        function drawMatrix() {
            ctx.fillStyle = "rgba(0, 0, 0, 0.05)";
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            ctx.fillStyle = "#00ffff";
            ctx.font = fontSize + "px monospace";

            for (let i = 0; i < drops.length; i++) {
                const text = letters.charAt(Math.floor(Math.random() * letters.length));
                ctx.fillText(text, i * fontSize, drops[i] * fontSize);

                if (drops[i] * fontSize > canvas.height && Math.random() > 0.95) {
                    drops[i] = 0;
                }
                drops[i]++;
            }
        }

        setInterval(drawMatrix, 30);
    </script>

</body>
</html>