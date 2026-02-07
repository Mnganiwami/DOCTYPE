# DOCTYPE
Valentines
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Valentine Proposal</title>

<style>
    body {
        margin: 0;
        min-height: 100svh;
        font-family: Arial, sans-serif;
        text-align: center;
        background-image: url('https://i.postimg.cc/28tmLJVC/1770425261609.png');
        background-size: cover;
        background-position: center;
        overflow: hidden;
    }

    #content {
        padding-top: 100px;
        position: relative;
        z-index: 3;
    }

    h1 {
        color: #8b0000;
    }

    /* ROMANTIC PULSING VALENTINE TEXT */
    .valentine-text {
        font-style: italic;
        font-size: 42px;               
        font-weight: bold;
        color: #ffe6e6;
        margin-bottom: 35px;
        font-family: "Georgia", "Times New Roman", cursive;
        display: inline-block;
        padding: 15px 30px;
        border-radius: 25px;
        background: rgba(0, 0, 0, 0.35);
        text-align: center;
        text-shadow: 
            0 0 8px rgba(255,182,193,0.9),
            0 0 15px rgba(255,182,193,0.7),
            0 0 20px rgba(255,182,193,0.5);
        animation: pulseGlow 2.5s ease-in-out infinite;
    }

    @keyframes pulseGlow {
        0% {
            text-shadow: 
                0 0 8px rgba(255,182,193,0.9),
                0 0 15px rgba(255,182,193,0.7),
                0 0 20px rgba(255,182,193,0.5);
        }
        50% {
            text-shadow: 
                0 0 15px rgba(255,182,193,1),
                0 0 25px rgba(255,182,193,0.85),
                0 0 35px rgba(255,182,193,0.6);
        }
        100% {
            text-shadow: 
                0 0 8px rgba(255,182,193,0.9),
                0 0 15px rgba(255,182,193,0.7),
                0 0 20px rgba(255,182,193,0.5);
        }
    }

    .valentine-button {
        padding: 12px 28px;
        font-size: 18px;
        margin: 0 15px;
        cursor: pointer;
        border-radius: 12px;
        border: none;
        color: white;
    }

    .yes-button { background-color: red; }
    .no-button { background-color: darkred; }

    .hidden { display: none; }

    #loveMessage, #sadMessage {
        display: none;
        max-width: 820px;
        margin: 70px auto;
        padding: 40px 35px;
        font-size: 24px;
        line-height: 1.7;
        color: white;
        border-radius: 24px;
        background: rgba(255, 255, 255, 0.18);
        backdrop-filter: blur(12px);
        box-shadow: 0 20px 50px rgba(0,0,0,0.35);
        text-shadow: 1px 1px 6px rgba(0,0,0,0.6);
        white-space: pre-line;
        position: relative;
        z-index: 3;
        min-height: 140px;
    }

    #sadOverlay {
        position: fixed;
        inset: 0;
        backdrop-filter: blur(6px);
        background: rgba(0,0,0,0.45);
        opacity: 0;
        pointer-events: none;
        transition: opacity 1s ease;
        z-index: 1;
    }

    #sadOverlay.active {
        opacity: 1;
    }

    .heart, .cry {
        position: fixed;
        bottom: -30px;
        animation: floatUp 6s linear forwards;
        opacity: 0.9;
        z-index: 2;
    }

    @keyframes floatUp {
        from { transform: translateY(0); opacity: 1; }
        to { transform: translateY(-110vh); opacity: 0; }
    }

    .firework {
        position: fixed;
        width: 8px;
        height: 8px;
        border-radius: 50%;
        animation: explode 1s ease-out forwards;
        z-index: 2;
    }

    @keyframes explode {
        from { transform: scale(1); opacity: 1; }
        to { transform: scale(12); opacity: 0; }
    }
</style>

<script>
    const loveText = `Happy Valentine’s Day to the person who makes my life feel like a movie.
Every day with you is my favorite day, and I’m so incredibly lucky to have you by my side.
I love you more than words can say.

Yours sincerely,
David`;

    const sadText = "I’ll try harder next time to win your heart 😔💔";

    function disableButtons() {
        document.querySelectorAll("button").forEach(b => b.disabled = true);
    }

    function yesAnswer() {
        disableButtons();

        document.body.style.backgroundImage =
            "url('https://i.postimg.cc/vT89nCgt/IMG-20260207-WA0005.jpg')";

        document.getElementById("content").classList.add("hidden");

        const msg = document.getElementById("loveMessage");
        msg.style.display = "block";
        msg.textContent = "";

        typeMessage(msg, loveText, 50);

        document.getElementById("loveSong").volume = 0.7;
        document.getElementById("loveSong").play();

        startHearts();
        startFireworks();
    }

    function noAnswer() {
        disableButtons();

        document.getElementById("content").classList.add("hidden");

        const msg = document.getElementById("sadMessage");
        msg.style.display = "block";
        msg.textContent = "";

        typeMessage(msg, sadText, 70);

        document.getElementById("sadSong").volume = 0.8;
        document.getElementById("sadSong").play();

        document.getElementById("sadOverlay").classList.add("active");

        startCrying();
    }

    function typeMessage(el, text, speed) {
        let i = 0;
        const interval = setInterval(() => {
            el.textContent += text.charAt(i);
            i++;
            if (i >= text.length) clearInterval(interval);
        }, speed);
    }

    function startHearts() {
        setInterval(() => {
            const h = document.createElement("div");
            h.className = "heart";
            h.innerHTML = "❤️";
            h.style.left = Math.random() * 100 + "vw";
            h.style.fontSize = 20 + Math.random() * 30 + "px";
            document.body.appendChild(h);
            setTimeout(() => h.remove(), 6000);
        }, 300);
    }

    function startCrying() {
        setInterval(() => {
            const c = document.createElement("div");
            c.className = "cry";
            c.innerHTML = "😭";
            c.style.left = Math.random() * 100 + "vw";
            c.style.fontSize = 20 + Math.random() * 30 + "px";
            document.body.appendChild(c);
            setTimeout(() => c.remove(), 6000);
        }, 400);
    }

    function startFireworks() {
        setInterval(() => {
            const f = document.createElement("div");
            f.className = "firework";
            f.style.left = Math.random() * 100 + "vw";
            f.style.top = Math.random() * 60 + "vh";
            f.style.backgroundColor =
                ["red","pink","gold","white"][Math.floor(Math.random()*4)];
            document.body.appendChild(f);
            setTimeout(() => f.remove(), 1000);
        }, 700);
    }
</script>
</head>

<body>

<div id="sadOverlay"></div>

<div id="content">
    <h1>Emma 💐</h1>

    <div class="valentine-text">
        Emma, will you be my Valentine?
    </div>

    <button class="valentine-button yes-button" onclick="yesAnswer()">Yes ❤️</button>
    <button class="valentine-button no-button" onclick="noAnswer()">No 💔</button>
</div>

<div id="loveMessage"></div>
<div id="sadMessage"></div>

<audio id="loveSong" src="love-song.mp3" loop></audio>
<audio id="sadSong" src="sad-song.mp3"></audio>

</body>
</html>
