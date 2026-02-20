<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Birthday Surprise 💖</title>

<style>
body {
    font-family: 'Segoe UI', sans-serif;
    text-align: center;
    background: linear-gradient(135deg, #ff758c, #ff7eb3, #ffb199);
    background-size: 400% 400%;
    animation: gradientMove 10s ease infinite;
    padding: 50px;
    overflow: hidden;
}

@keyframes gradientMove {
    0% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
    100% { background-position: 0% 50%; }
}

/* Container */
.container {
    position: relative;
    z-index: 10;
    background: rgba(255, 255, 255, 0.95);
    padding: 40px;
    border-radius: 20px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.2);
    display: inline-block;
}

/* Button */
#reveal-btn {
    background: linear-gradient(45deg, #ff4e91, #ff758c);
    color: white;
    padding: 15px 35px;
    border: none;
    border-radius: 50px;
    font-size: 20px;
    cursor: pointer;
    transition: all 0.3s ease;
    box-shadow: 0 0 15px rgba(255, 78, 145, 0.6);
}

#reveal-btn:hover {
    transform: scale(1.1);
    box-shadow: 0 0 25px rgba(255, 78, 145, 0.9);
}

/* Surprise */
#surprise-area {
    display: none;
    margin-top: 30px;
    animation: fadeIn 1.5s ease-in-out;
}

@keyframes fadeIn {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
}

/* Cinematic Image */
.image-wrapper {
    position: relative;
    display: inline-block;
    overflow: hidden;
    border-radius: 15px;
    margin-top: 20px;
}

.image-wrapper img {
    max-width: 100%;
    border-radius: 15px;
    transition: transform 0.8s ease;
    filter: brightness(90%) contrast(110%);
}

.image-wrapper:hover img {
    transform: scale(1.08);
}

.image-wrapper::after {
    content: "";
    position: absolute;
    inset: 0;
    background: linear-gradient(to top, rgba(0,0,0,0.5), transparent);
}

/* Floating Hearts */
.heart {
    position: fixed;
    bottom: -10px;
    font-size: 20px;
    animation: floatUp linear forwards;
}

@keyframes floatUp {
    from { transform: translateY(0); opacity: 1; }
    to { transform: translateY(-110vh); opacity: 0; }
}

/* Sparkles */
.sparkle {
    position: fixed;
    width: 6px;
    height: 6px;
    background: white;
    border-radius: 50%;
    box-shadow: 0 0 10px white;
    animation: sparkleAnim 2s linear forwards;
}

@keyframes sparkleAnim {
    from { opacity: 1; transform: scale(1); }
    to { opacity: 0; transform: scale(2); }
}

/* Love Letter Popup */
#love-letter {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.6);
    justify-content: center;
    align-items: center;
}

.letter-content {
    background: #fff0f5;
    padding: 30px;
    border-radius: 20px;
    width: 300px;
    text-align: center;
    animation: fadeIn 0.5s ease-in-out;
}

.close-btn {
    margin-top: 15px;
    padding: 8px 15px;
    border: none;
    background: #ff4e91;
    color: white;
    border-radius: 20px;
    cursor: pointer;
}

h1 { color: ; }
h2 { color: #ff4e91; }
p { color: #444; }
</style>
</head>

<body>

<div class="container">
    <h1>Dear, I have a surprise for you 💖</h1>
    <p>Click the button below to see your special message.</p>
    
    <button id="reveal-btn" onclick="startSurprise()">Click Here 🎂</button>

    <div id="surprise-area">
        <h2>Happy Birthday YK BOSS 🎉💞</h2>
        <p>MISS.360.</p>
        
        <div class="image-wrapper">
            <img src="https://i.ibb.co/cSWWtxWj/Whats-App-Image-2026-02-20-at-23-09-06.jpg">
        </div>

        <br><br>
        <button onclick="openLetter()">💌 Open Love Letter</button>
    </div>
</div>

<!-- Love Letter Modal -->
<div id="love-letter">
    <div class="letter-content">
        <h3>My Love 💖</h3>
        <p>
        On your special day, I just want to say...  
        may allah bless you with endless happiness, love, and success.  
        May your smile always shine brighter than the stars ✨  
        Happy Birthday ❤️
        </p>
        <button class="close-btn" onclick="closeLetter()">Close</button>
    </div>
</div>

<script>
function startSurprise() {
    document.getElementById("surprise-area").style.display = "block";
    document.getElementById("reveal-btn").disabled = true;
    document.getElementById("reveal-btn").innerHTML = "Happy Birthday 💖";

    setInterval(createHeart, 400);
    setInterval(createSparkle, 200);
}

function createHeart() {
    const heart = document.createElement("div");
    heart.classList.add("heart");
    heart.innerHTML = "💖";
    heart.style.left = Math.random() * 100 + "vw";
    heart.style.fontSize = Math.random() * 20 + 15 + "px";
    heart.style.animationDuration = Math.random() * 3 + 5 + "s";
    document.body.appendChild(heart);
    setTimeout(() => heart.remove(), 8000);
}

function createSparkle() {
    const sparkle = document.createElement("div");
    sparkle.classList.add("sparkle");
    sparkle.style.left = Math.random() * 100 + "vw";
    sparkle.style.top = Math.random() * 100 + "vh";
    document.body.appendChild(sparkle);
    setTimeout(() => sparkle.remove(), 2000);
}

function openLetter() {
    document.getElementById("love-letter").style.display = "flex";
}

function closeLetter() {
    document.getElementById("love-letter").style.display = "none";
}
</script>

</body>
</html># birthday-surprise