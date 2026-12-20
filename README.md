
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>aqnazar.and.shirin ♡</title>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  background: #101014;
  color: #eee9f0;
  font-family: Arial, sans-serif;
  overflow-x: hidden;
}

header {
  min-height: 90vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  padding: 25px;
  background:
    radial-gradient(circle at 20% 20%, #4a2944 0, transparent 35%),
    radial-gradient(circle at 80% 70%, #292448 0, transparent 35%),
    #101014;
}

.small {
  color: #d69abd;
  letter-spacing: 5px;
  font-size: 12px;
  margin-bottom: 25px;
}

h1 {
  font-size: clamp(38px, 9vw, 76px);
  letter-spacing: -3px;
  margin-bottom: 20px;
}

h1 span {
  color: #d99cbd;
}

header p {
  color: #aaa3b0;
  max-width: 450px;
  line-height: 1.7;
}

section {
  max-width: 850px;
  margin: auto;
  padding: 75px 22px;
}

h2 {
  font-size: 29px;
  margin-bottom: 25px;
  color: #e9b7d2;
}

.card {
  background: #1b1a21;
  border: 1px solid #35303b;
  border-radius: 20px;
  padding: 25px;
  margin: 18px 0;
  line-height: 1.8;
}

.card p {
  color: #c4bdc9;
}

.stickers {
  display: flex;
  flex-wrap: wrap;
  gap: 13px;
  font-size: 35px;
  margin-top: 20px;
}

.sticker {
  background: #24212b;
  border: 1px solid #514052;
  padding: 13px;
  border-radius: 15px;
}

.pink {
  color: #e6a7ca;
}

.music {
  text-align: center;
  background: linear-gradient(135deg, #29202d, #1c1b29);
  border-radius: 22px;
  padding: 35px 20px;
  border: 1px solid #574052;
}

button {
  background: #d99cbd;
  color: #17131a;
  border: none;
  padding: 14px 25px;
  border-radius: 30px;
  font-size: 15px;
  font-weight: bold;
  cursor: pointer;
  margin-top: 20px;
}

button:hover {
  background: #edbada;
}

footer {
  text-align: center;
  padding: 35px 15px;
  color: #817887;
  border-top: 1px solid #29242d;
}

.line {
  width: 60px;
  height: 2px;
  background: #d99cbd;
  margin: 20px 0;
}

.music-note {
  font-size: 45px;
  margin-bottom: 15px;
}

</style>
</head>

<body>

<header>
  <div class="small">A LITTLE STORY ABOUT US</div>
  <h1>aqnazar<span>.</span>and<span>.</span>shirin</h1>
  <p>
    Два человека, миллион приколов,
    бесконечные разговоры и своя маленькая вселенная.
  </p>
  <div class="stickers">
    <div class="sticker">♡</div>
    <div class="sticker">🫂</div>
    <div class="sticker">🎀</div>
    <div class="sticker">🪐</div>
  </div>
</header>

<section>
  <h2>01 — Наша история</h2>
  <div class="line"></div>
  <div class="card">
    <p>
      У каждой дружбы есть своя атмосфера.
      У нашей — странные шутки, случайные разговоры,
      смешные моменты и воспоминания, которые
      невозможно объяснить другим.
    </p>
    <br>
    <p class="pink">
      И пусть таких моментов будет ещё миллион.
    </p>
  </div>
</section>

<section>
  <h2>02 — Наш вайб</h2>
  <div class="card">
    <p>Когда говорим, что сегодня будем серьёзными:</p>
    <h2 style="margin-top:15px">через 5 минут: 🤡</h2>
  </div>

  <div class="card">
    <p>Когда кто-то говорит «я на минутку»:</p>
    <h2 style="margin-top:15px">3 часа разговора 💀</h2>
  </div>

  <div class="card">
    <p>Когда Ширин видит еду:</p>
    <h2 style="margin-top:15px">🍟🍔🍕🍰</h2>
    <p class="pink">Еда — это не слабость. Это любовь.</p>
  </div>
</section>

<section>
  <h2>03 — Стикеры нашего настроения</h2>
  <div class="stickers">
    <div class="sticker">😭</div>
    <div class="sticker">💗</div>
    <div class="sticker">🫠</div>
    <div class="sticker">🤨</div>
    <div class="sticker">🖕</div>
    <div class="sticker">😹</div>
    <div class="sticker">🎀</div>
    <div class="sticker">💀</div>
    <div class="sticker">🪩</div>
    <div class="sticker">🫶</div>
  </div>
</section>

<section>
  <h2>04 — Наш саундтрек</h2>
  <div class="music">
    <div class="music-note">♫</div>
    <h2>KhaliF — Мальвина</h2>
    <p>Музыка для нашей маленькой истории.</p>
    <button onclick="playMusic()">Включить музыку ♡</button>
    <p id="musicStatus" style="margin-top:15px;font-size:13px"></p>
  </div>
</section>

<section>
  <h2>05 — И напоследок</h2>
  <div class="card">
    <h2>♡</h2>
    <p>
      Неважно, сколько пройдёт времени,
      сколько появится новых историй и шуток.
      Некоторые люди просто становятся частью
      самых тёплых воспоминаний.
    </p>
    <br>
    <p class="pink">aqnazar.and.shirin — forever in our memories.</p>
  </div>
</section>

<footer>
  made with ♡ <br><br>
  aqnazar.and.shirin · 2026
</footer>

<audio id="song" loop preload="auto">
  <source src="music.mp3" type="audio/mpeg">
</audio>

<script>
const song = document.getElementById("song");
const statusText = document.getElementById("musicStatus");

async function playMusic() {
  try {
    await song.play();
    statusText.textContent = "♫ Музыка играет";
  } catch (e) {
    statusText.textContent = "Нажми ещё раз, чтобы включить музыку";
  }
}

window.addEventListener("load", () => {
  playMusic();
});
</script>

</body>
</html>
