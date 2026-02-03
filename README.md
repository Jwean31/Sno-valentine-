# Sno-valentine-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For Sno🤍</title>
    <style>
        :root {
            --primary: #ff4d6d;
            --secondary: #ffccd5;
            --dark: #590d22;
            --glass: rgba(255, 255, 255, 0.85);
        }

        body {
            margin: 0; padding: 0;
            font-family: 'Georgia', serif;
            background: linear-gradient(135deg, #fff0f3 0%, #ffccd5 100%);
            display: flex; justify-content: center; align-items: center;
            height: 100vh; overflow: hidden;
        }

        /* Lock Screen */
        #lock-screen {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: var(--primary); display: flex; flex-direction: column;
            justify-content: center; align-items: center; z-index: 100;
            color: white; transition: 1s ease-in-out;
        }

        #pass {
            background: transparent; border: none; border-bottom: 2px solid white;
            color: white; font-size: 1.5rem; text-align: center; outline: none; padding: 10px;
        }

        /* Content Card */
        .glass-card {
            background: var(--glass);
            backdrop-filter: blur(10px);
            padding: 40px;
            border-radius: 30px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
            text-align: center;
            max-width: 450px;
            width: 90%;
            border: 1px solid rgba(255,255,255,0.3);
            display: none;
            animation: fadeIn 1s;
        }

        @keyframes fadeIn { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }

        h1, h2 { color: var(--dark); margin-bottom: 20px; }

        .btn-group { display: flex; flex-direction: column; gap: 15px; margin-top: 25px; }
        
        button {
            padding: 15px 25px; font-size: 1.1rem; cursor: pointer;
            border-radius: 50px; border: none; transition: 0.3s;
            font-family: 'Arial', sans-serif;
        }

        .primary-btn { background: var(--primary); color: white; box-shadow: 0 5px 15px rgba(255, 77, 109, 0.4); }
        .primary-btn:hover { transform: scale(1.05); background: #ff758f; }

        #no-btn { background: var(--dark); color: white; position: absolute; }

        .heart { position: absolute; color: var(--primary); animation: float 4s linear infinite; pointer-events: none; z-index: 1; }
        @keyframes float {
            0% { transform: translateY(100vh) scale(1); opacity: 1; }
            100% { transform: translateY(-10vh) scale(1.5); opacity: 0; }
        }
    </style>
</head>
<body>

    <div id="lock-screen">
        <h2 style="color: white; font-weight: 300;">Enter the Secret Code</h2>
        <input type="password" id="pass" placeholder="**-**">
        <button onclick="unlock()" style="margin-top:30px; background: white; color: var(--primary); font-weight: bold;">OPEN</button>
    </div>

    <div id="main-content" class="glass-card">
        <h1>Sno🤍 will you be my valentine?</h1>
        <div style="height: 180px; position: relative; margin-top: 20px;">
            <button id="yes-btn" class="primary-btn" onclick="startQuiz()" style="width: 100%;">Yes</button>
            <button id="no-btn" onmouseover="moveNo()" onclick="moveNo()">No</button>
        </div>
    </div>

    <div id="quiz-section" class="glass-card">
        <p id="q-counter" style="font-size: 0.8rem; color: var(--primary); letter-spacing: 2px;">1 / 11</p>
        <h2 id="question-text">Question</h2>
        <div class="btn-group">
            <button id="opt1" class="primary-btn" onclick="nextQuestion()"></button>
            <button id="opt2" class="primary-btn" onclick="nextQuestion()"></button>
        </div>
    </div>

    <script>
        const questions = [
            { q: "If we could be anywhere in the world right now, would it be in each other's arms?", a1: "Always.", a2: "Nowhere else." },
            { q: "Do you know that you're the first thing I think of when I wake up?", a1: "I hope so.", a2: "You're so sweet." },
            { q: "Is our love your favorite story?", a1: "The best one ever.", a2: "It's a masterpiece." },
            { q: "Can I be the one who protects your heart forever?", a1: "Only you.", a2: "It's already yours." },
            { q: "Do you feel the same spark every time we lock eyes?", a1: "Every single time.", a2: "It never fades." },
            { q: "On a scale of 1-10, how much do you want to kiss me right now?", a1: "100!", a2: "Can't even count!" },
            { q: "If I told you you looked incredibly hot today, what would you do?", a1: "Prove you right.", a2: "Blush like crazy." },
            { q: "Are you trying to make me fall in love with you even more?", a1: "Is it working?", a2: "Maybe just a little." },
            { q: "What’s the best part about being with me?", a1: "Your lips.", a2: "Everything." },
            { q: "Can I steal a kiss (or ten) tomorrow?", a1: "I'll be waiting.", a2: "Why stop at ten?" },
            // Final Date Question
            { q: "Sno🤍, would you like to come on a date with me?", a1: "I'd love to! ❤️", a2: "Yes, definitely! ✨" }
        ];

        let currentQ = 0;
        let noMsgIndex = 0;
        const noMessages = ["Plzz? 🥺", "Last chance!", "Try again!", "Wrong button!", "I'll cry!"];

        function unlock() {
            if(document.getElementById('pass').value === '14-10') {
                document.getElementById('lock-screen').style.opacity = '0';
                setTimeout(() => {
                    document.getElementById('lock-screen').style.display = 'none';
                    document.getElementById('main-content').style.display = 'block';
                }, 800);
            }
        }

        function moveNo() {
            const btn = document.getElementById('no-btn');
            btn.style.left = Math.random() * 70 + '%';
            btn.style.top = Math.random() * 70 + '%';
            btn.innerHTML = noMessages[noMsgIndex % noMessages.length];
            noMsgIndex++;
        }

        function startQuiz() {
            document.getElementById('main-content').style.display = 'none';
            document.getElementById('quiz-section').style.display = 'block';
            showQuestion();
            startHearts();
        }

        function showQuestion() {
            if(currentQ < questions.length) {
                const data = questions[currentQ];
                document.getElementById('q-counter').innerText = (currentQ + 1) + " / " + questions.length;
                document.getElementById('question-text').innerText = data.q;
                document.getElementById('opt1').innerText = data.a1;
                document.getElementById('opt2').innerText = data.a2;
            } else {
                document.getElementById('quiz-section').innerHTML = `
                    <h1 style="font-size: 2.5rem;">I love you Sno🤍!</h1>
                    <hr style="border:0; border-top:1px solid #ffccd5; margin: 20px 0;">
                    <p style="font-weight:bold; letter-spacing:1px; color:var(--dark);">See you tomorrow!</p>
                `;
            }
        }

        function nextQuestion() {
            currentQ++;
            showQuestion();
        }

        function startHearts() {
            setInterval(() => {
                const heart = document.createElement('div');
                heart.innerHTML = '❤️';
                heart.classList.add('heart');
                heart.style.left = Math.random() * 100 + 'vw';
                heart.style.fontSize = (Math.random() * 20 + 15) + 'px';
                document.body.appendChild(heart);
                setTimeout(() => heart.remove(), 4000);
            }, 300);
        }
    </script>
</body>
</html>
