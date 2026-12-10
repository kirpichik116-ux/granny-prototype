<!doctype html>  
<html lang="ru">  
<head>  
  <meta charset="utf-8">  
  <meta name="viewport" content="width=device-width, initial-scale=1">  
  <title>Персонажи — игровой прототип</title>  
  <style>  
    * { box-sizing: border-box; }  
    body {  
      margin: 0;  
      color: #f4f4f5;  
      background: #171717;  
      font: 15px system-ui, sans-serif;  
    }  
    header { padding: 14px 18px; background: #242424; }  
    h1 { margin: 0; font-size: 20px; }  
    main {  
      display: grid;  
      grid-template-columns: minmax(0, 1fr) 280px;  
      gap: 14px;  
      padding: 14px;  
    }  
    canvas {  
      width: 100%;  
      height: min(72vh, 650px);  
      display: block;  
      border: 1px solid #555;  
      border-radius: 10px;  
      background: #29352d;  
    }  
    aside, .toolbar {  
      padding: 14px;  
      border: 1px solid #414141;  
      border-radius: 10px;  
      background: #242424;  
    }  
    .toolbar { margin-bottom: 12px; }  
    button, select, input {  
      width: 100%;  
      margin: 5px 0;  
      padding: 9px;  
      border: 1px solid #555;  
      border-radius: 7px;  
      color: inherit;  
      background: #333;  
    }  
    button { cursor: pointer; }  
    button:hover { background: #444; }  
    label { display: block; margin-top: 10px; }  
    .hint, #status { color: #c4c4c4; font-size: 13px; }  
    @media (max-width: 800px) {  
      main { grid-template-columns: 1fr; }  
      canvas { height: 55vh; }  
    }  
  </style>  
</head>  
<body>  
  <header><h1>Игровая площадка персонажей</h1></header>  
  
  <main>  
    <section>  
      <div class="toolbar">  
        <button id="spawn">Создать персонажа</button>  
        <button id="spawn100">Создать 100 персонажей</button>  
        <button id="dance">Танцевать / остановиться</button>  
        <button id="follow">Следовать за игроком</button>  
        <button id="gift">Дать предмет игроку</button>  
        <button id="remove">Убрать выбранного персонажа</button>  
        <button id="immortal">Бессмертие игрока: выкл.</button>  
        <label for="music">Музыка из файла:</label>  
        <input id="music" type="file" accept="audio/*">  
        <button id="stopMusic">Остановить музыку</button>  
        <p id="status">Выберите персонажа кликом по нему на поле.</p>  
      </div>  
      <canvas id="game" width="1000" height="650"></canvas>  
    </section>  
  
    <aside>  
      <strong>Настройки нового персонажа</strong>  
      <label for="kind">Тип:</label>  
      <select id="kind">  
        <option value="Бабушка">Бабушка</option>  
        <option value="Дедушка">Дедушка</option>  
        <option value="Сосед">Сосед</option>  
        <option value="Монстр">Монстр</option>  
        <option value="Помощник">Помощник</option>  
      </select>  
      <p class="hint">  
        Это прототип на Canvas без внешних изображений. Названия и внешний вид  
        персонажей можно заменить на собственные. Персонажи появляются рядом  
        с игроком; поле можно расширить, изменив размеры canvas.  
      </p>  
    </aside>  
  </main>  
  
  <audio id="audio" loop></audio>  
  
  <script>  
    const canvas = document.querySelector("#game");  
    const ctx = canvas.getContext("2d");  
    const statusEl = document.querySelector("#status");  
    const audio = document.querySelector("#audio");  
  
    const player = { x: 500, y: 330, r: 16, speed: 3.2, immortal: false, items: 0 };  
    const characters = [];  
    const keys = new Set();  
    let selected = null;  
    let nextId = 1;  
  
    const colors = {  
      "Бабушка": "#d99b72", "Дедушка": "#9eb2c7",  
      "Сосед": "#7abf8c", "Монстр": "#a477c9", "Помощник": "#e6c65c"  
    };  
  
    function addCharacter(kind = document.querySelector("#kind").value) {  
      if (characters.length >= 100) {  
        statusEl.textContent = "Достигнут лимит: 100 персонажей.";  
        return;  
      }  
      const angle = Math.random() * Math.PI * 2;  
      const distance = 55 + Math.random() * 150;  
      const c = {  
        id: nextId++, kind,  
        x: Math.max(25, Math.min(canvas.width - 25, player.x + Math.cos(angle) * distance)),  
        y: Math.max(25, Math.min(canvas.height - 25, player.y + Math.sin(angle) * distance)),  
        r: 14, dance: false, follow: false, phase: Math.random() * 6  
      };  
      characters.push(c);  
      selected = c;  
      updateStatus();  
    }  
  
    function updateStatus(message) {  
      statusEl.textContent = message ||  
        (selected  
          ? `Выбран: ${selected.kind} №${selected.id}. Персонажей: ${characters.length}.`  
          : `Персонажей: ${characters.length}. Кликните по персонажу, чтобы выбрать.`);  
    }  
  
    document.querySelector("#spawn").onclick = () => addCharacter();  
    document.querySelector("#spawn100").onclick = () => {  
      for (let i = 0; i < 100; i++) addCharacter();  
      updateStatus("Создано до 100 персонажей. Выберите одного кликом.");  
    };  
  
    document.querySelector("#dance").onclick = () => {  
      if (!selected) return updateStatus("Сначала выберите персонажа.");  
      selected.dance = !selected.dance;  
      updateStatus(selected.dance ? "Персонаж танцует." : "Персонаж остановил танец.");  
    };  
  
    document.querySelector("#follow").onclick = () => {  
      if (!selected) return updateStatus("Сначала выберите персонажа.");  
      selected.follow = !selected.follow;  
      updateStatus(selected.follow ? "Персонаж следует за игроком." : "Следование выключено.");  
    };  
  
    document.querySelector("#gift").onclick = () => {  
      if (!selected) return updateStatus("Сначала выберите персонажа.");  
      player.items++;  
      updateStatus(`${selected.kind} дал игроку предмет. Предметов у игрока: ${player.items}.`);  
    };  
  
    document.querySelector("#remove").onclick = () => {  
      if (!selected) return updateStatus("Сначала выберите персонажа.");  
      const id = selected.id;  
      const index = characters.indexOf(selected);  
      if (index >= 0) characters.splice(index, 1);  
      selected = null;  
      updateStatus(`Персонаж №${id} убран с поля.`);  
    };  
  
    document.querySelector("#immortal").onclick = (event) => {  
      player.immortal = !player.immortal;  
      event.currentTarget.textContent =  
        `Бессмертие игрока: ${player.immortal ? "вкл." : "выкл."}`;  
    };  
  
    document.querySelector("#music").onchange = (event) => {  
      const file = event.target.files[0];  
      if (!file) return;  
      audio.src = URL.createObjectURL(file);  
      audio.play().catch(() => updateStatus("Нажмите кнопку на странице, чтобы разрешить воспроизведение."));  
    };  
    document.querySelector("#stopMusic").onclick = () => {  
      audio.pause();  
      audio.currentTime = 0;  
    };  
  
    window.addEventListener("keydown", e => {  
      const key = e.key.toLowerCase();  
      if (["arrowup", "arrowdown", "arrowleft", "arrowright", " "].includes(key)) e.preventDefault();  
      keys.add(key);  
    });  
    window.addEventListener("keyup", e => keys.delete(e.key.toLowerCase()));  
  
    canvas.addEventListener("click", event => {  
      const rect = canvas.getBoundingClientRect();  
      const x = (event.clientX - rect.left) * canvas.width / rect.width;  
      const y = (event.clientY - rect.top) * canvas.height / rect.height;  
      selected = [...characters].reverse().find(c => Math.hypot(c.x - x, c.y - y) < 25) || null;  
      updateStatus();  
    });  
  
    function drawCharacter(c, time) {  
      const bob = c.dance ? Math.sin(time / 90 + c.phase) * 5 : 0;  
      ctx.save();  
      ctx.translate(c.x, c.y + bob);  
      if (c === selected) {  
        ctx.beginPath(); ctx.arc(0, 0, 23, 0, Math.PI * 2);  
        ctx.strokeStyle = "#fff"; ctx.lineWidth = 2; ctx.stroke();  
      }  
      ctx.fillStyle = colors[c.kind] || "#aaa";  
      ctx.beginPath(); ctx.arc(0, 0, c.r, 0, Math.PI * 2); ctx.fill();  
      ctx.fillStyle = "#171717";  
      ctx.beginPath(); ctx.arc(-5, -3, 2, 0, Math.PI * 2);  
      ctx.arc(5, -3, 2, 0, Math.PI * 2); ctx.fill();  
      ctx.fillStyle = "#fff";  
      ctx.font = "11px system-ui";  
      ctx.textAlign = "center";  
      ctx.fillText(`${c.kind} ${c.id}`, 0, 31);  
      if (c.dance) ctx.fillText("♪", 0, -23);  
      ctx.restore();  
    }  
  
    function frame(time) {  
      if (keys.has("w") || keys.has("arrowup")) player.y -= player.speed;  
      if (keys.has("s") || keys.has("arrowdown")) player.y += player.speed;  
      if (keys.has("a") || keys.has("arrowleft")) player.x -= player.speed;  
      if (keys.has("d") || keys.has("arrowright")) player.x += player.speed;  
  
      player.x = Math.max(player.r, Math.min(canvas.width - player.r, player.x));  
      player.y = Math.max(player.r, Math.min(canvas.height - player.r, player.y));  
  
      for (const c of characters) {  
        if (c.follow) {  
          const dx = player.x - c.x, dy = player.y - c.y;  
          const distance = Math.hypot(dx, dy);  
          if (distance > 42) {  
            c.x += dx / distance * 1.15;  
            c.y += dy / distance * 1.15;  
          }  
        }  
      }  
  
      ctx.clearRect(0, 0, canvas.width, canvas.height);  
      ctx.fillStyle = "#354536";  
      ctx.fillRect(0, 0, canvas.width, canvas.height);  
  
      // Простая разметка игрового поля  
      ctx.strokeStyle = "rgba(255,255,255,.06)";  
      for (let x = 0; x < canvas.width; x += 50) {  
        ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, canvas.height); ctx.stroke();  
      }  
      for (let y = 0; y < canvas.height; y += 50) {  
        ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(canvas.width, y); ctx.stroke();  
      }  
  
      for (const c of characters) drawCharacter(c, time);  
  
      ctx.fillStyle = player.immortal ? "#65d8ff" : "#f1f1f1";  
      ctx.beginPath(); ctx.arc(player.x, player.y, player.r, 0, Math.PI * 2); ctx.fill();  
      ctx.fillStyle = "#111";  
      ctx.font = "12px system-ui";  
      ctx.textAlign = "center";  
      ctx.fillText("Игрок", player.x, player.y - 23);  
      requestAnimationFrame(frame);  
    }  
  
    addCharacter();  
    requestAnimationFrame(frame);  
  </script>  
</body>  
</html  
