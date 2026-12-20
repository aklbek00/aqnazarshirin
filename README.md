<!-- Музыка -->
<div id="music-player">
  <button id="musicBtn" onclick="toggleMusic()">
    ♫ Включить музыку
  </button>
</div>

<audio id="bgMusic" loop preload="auto">
  <source src="music.mp3" type="audio/mpeg">
</audio>

<style>
  #music-player {
    position: fixed;
    bottom: 20px;
    right: 20px;
    z-index: 9999;
  }

  #musicBtn {
    background: #29232e;
    color: #f2b8d5;
    border: 1px solid #a87999;
    border-radius: 25px;
    padding: 12px 18px;
    font-size: 14px;
    cursor: pointer;
  }
</style>

<script>
  const music = document.getElementById("bgMusic");
  const musicBtn = document.getElementById("musicBtn");

  async function toggleMusic() {
    if (music.paused) {
      try {
        await music.play();
        musicBtn.textContent = "♫ Выключить музыку";
      } catch (error) {
        musicBtn.textContent = "Не удалось включить";
      }
    } else {
      music.pause();
      musicBtn.textContent = "♫ Включить музыку";
    }
  }

  // Пробуем включить автоматически
  window.addEventListener("load", async () => {
    try {
      await music.play();
      musicBtn.textContent = "♫ Выключить музыку";
    } catch (error) {
      musicBtn.textContent = "♫ Включить музыку";
    }
  });
</script>
