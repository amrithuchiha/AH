<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>For Hasini ❤️</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<!-- Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Playfair+Display&display=swap" rel="stylesheet">

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: linear-gradient(#fde2e4, #fff6ea);
  font-family: 'Playfair Display', serif;
  color: #5a2a2a;
  overflow: hidden;
}

.page {
  width: 100vw;
  height: 100vh;
  display: none;
  padding: 40px;
  text-align: center;
}

.page.active {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

h1 {
  font-size: 2.2rem;
  margin-bottom: 25px;
}

button {
  padding: 12px 35px;
  border-radius: 30px;
  border: none;
  background: #f4a7b9;
  color: white;
  font-size: 1rem;
  cursor: pointer;
}

button:hover {
  background: #e38fa3;
}

/* Letter */
.letter {
  max-width: 750px;
  font-family: 'Great Vibes', cursive;
  font-size: 1.5rem;
  line-height: 1.8;
}

/* Page 3 */
.poem {
  max-width: 800px;
  font-size: 1.25rem;
  line-height: 2;
}

.emoji {
  font-size: 1.6rem;
}

/* Page 4 */
.surprises {
  display: flex;
  gap: 50px;
  margin: 30px 0;
}

.icon {
  font-size: 3.5rem;
  cursor: pointer;
  transition: transform 0.3s;
}

.icon:hover {
  transform: scale(1.2);
}

.hidden {
  display: none;
}

/* Petals */
.petal {
  position: fixed;
  top: -20px;
  font-size: 18px;
  opacity: 0.35;
  animation: fall linear infinite;
}

@keyframes fall {
  to {
    transform: translateY(110vh) translateX(40px);
  }
}
</style>
</head>

<body>

<!-- PAGE 1 -->
<div class="page active">
  <h1>THE MOST BEAUTIFUL GIRL I HAVE EVER MET</h1>
  <button onclick="nextPage()">SURPRISE</button>
</div>

<!-- PAGE 2 -->
<div class="page">
  <div class="letter">
    <p>Dear Hasini,</p><br>

    <p>Happy Valentine’s Day ❤️</p><br>

    <p>
      We may not get to meet every day, but somehow you live with me in every moment.
      No matter where I am or what I’m doing, my mind always finds its way back to you —
      like that’s exactly where it belongs.
    </p><br>

    <p>
      You are my better half, the calm version of me.
      When my thoughts are loud and life feels heavy,
      thinking of you makes everything softer.
    </p><br>

    <p>
      You are the light of my life, Hasini —
      not loud, not blinding,
      but warm, gentle, and safe.
    </p><br>

    <p>Yours,<br>Forever yours 💙</p>
  </div>

  <button onclick="nextPage()">Next</button>
</div>

<!-- PAGE 3 -->
<div class="page">
  <div class="poem">
    <p class="emoji">🌹 ❤️ 🌹</p>

    <p>
      You matter to me in ways words fail to explain.<br>
      You are the calm in my chaos,<br>
      the silence that steadies my heart.
    </p><br>

    <p>
      You are the better version of me,<br>
      the understanding soul,<br>
      the innocent smile that makes life gentle.
    </p><br>

    <p>
      In a world that rushes and roars,<br>
      you are my quiet peace.
    </p>

    <p class="emoji">❤️ 🌹 ❤️</p>
  </div>

  <button onclick="nextPage()">Next</button>
</div>

<!-- PAGE 4 -->
<div class="page" id="lastPage">
  <h1>Click to see the surprise</h1>

  <div class="surprises">
    <div class="icon" onclick="showSurprise('one')">🌹</div>
    <div class="icon" onclick="showSurprise('two')">🍫</div>
    <div class="icon" onclick="showSurprise('three')">💖</div>
  </div>

  <div id="one" class="hidden">
    <p>I LOVE YOU A LOT ❤️</p>
  </div>

  <div id="two" class="hidden">
    <p>These chocolates are for you 🍫</p>
  </div>

  <div id="three" class="hidden">
    <p>HAPPY VALENTINE’S DAY MY DEAR LOVE 💕</p>
    <small>
      Even though I could not wish you in real,<br>
      my love for you stays the same.
    </small>
  </div>

  <audio id="song">
    <source src="Un-Vizhigalil.mp3" type="audio/mpeg">
  </audio>
</div>

<script>
let current = 0;
const pages = document.querySelectorAll('.page');

function nextPage() {
  pages[current].classList.remove('active');
  current++;
  pages[current].classList.add('active');

  if (pages[current].id === "lastPage") {
    startPetals();
  }
}

function showSurprise(id) {
  document.querySelectorAll('#one, #two, #three')
    .forEach(e => e.classList.add('hidden'));

  document.getElementById(id).classList.remove('hidden');

  const audio = document.getElementById("song");
  if (audio.paused) {
    audio.currentTime = 60; // 1:00
    audio.volume = 0.6;
    audio.play();
    setTimeout(() => audio.pause(), 48000); // stop at 1:48
  }
}

function startPetals() {
  for (let i = 0; i < 20; i++) {
    const petal = document.createElement("div");
    petal.className = "petal";
    petal.innerText = "🌸";
    petal.style.left = Math.random() * 100 + "vw";
    petal.style.animationDuration = (6 + Math.random() * 6) + "s";
    document.body.appendChild(petal);
  }
}
</script>

</body>
</html>
