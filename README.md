<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
  <title>스네이크 게임 - 순간이동 포털</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      background-color: #1b262c;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      height: 100vh;
      overflow: hidden;
      font-family: sans-serif;
      color: white;
      user-select: none;
    }
    .score-board {
      display: flex;
      justify-content: space-between;
      width: 320px;
      margin-bottom: 10px;
      font-size: 18px;
      font-weight: bold;
      background: #0f4c75;
      padding: 8px 16px;
      border-radius: 10px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.3);
    }
    canvas {
      background-color: #222831;
      border: 4px solid #3282b8;
      border-radius: 12px;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.5);
    }
    .controls {
      margin-top: 16px;
      display: grid;
      grid-template-columns: repeat(3, 62px);
      grid-template-rows: repeat(2, 54px);
      gap: 8px;
    }
    .btn {
      background: #3282b8;
      border: none;
      border-radius: 12px;
      color: white;
      font-size: 24px;
      font-weight: bold;
      box-shadow: 0 4px 0 #1b4f72;
    }
    .btn:active {
      background: #bbe1fa;
      color: #1b262c;
      transform: translateY(3px);
      box-shadow: 0 1px 0 #1b4f72;
    }
    .up { grid-column: 2; grid-row: 1; }
    .left { grid-column: 1; grid-row: 2; }
    .down { grid-column: 2; grid-row: 2; }
    .right { grid-column: 3; grid-row: 2; }
    p { margin-top: 10px; font-size: 13px; color: #bbe1fa; }
  </style>
</head>
<body>

  <div class="score-board">
    <span>점수: <span id="score">0</span></span>
    <span>최고: <span id="highScore">0</span></span>
  </div>

  <canvas id="gameCanvas" width="320" height="320"></canvas>

  <div class="controls">
    <button class="btn up" onclick="setDirection('UP')">▲</button>
    <button class="btn left" onclick="setDirection('LEFT')">◀</button>
    <button class="btn down" onclick="setDirection('DOWN')">▼</button>
    <button class="btn right" onclick="setDirection('RIGHT')">▶</button>
  </div>
  <p>파란 포털과 주황 포털로 순간이동하세요!</p>

  <script>
    const canvas = document.getElementById("gameCanvas");
    const ctx = canvas.getContext("2d");
    const scoreEl = document.getElementById("score");
    const highScoreEl = document.getElementById("highScore");

    const gridSize = 20;
    const tileCount = canvas.width / gridSize;

    let snake = [];
    let food = { x: 10, y: 10 };
    let portalA = { x: 3, y: 3 };   // 파란 포털
    let portalB = { x: 12, y: 12 }; // 주황 포털
    let applesEaten = 0;

    let dx = 1;
    let dy = 0;
    let nextDx = 1;
    let nextDy = 0;
    let score = 0;
    let highScore = localStorage.getItem("snakeHighScore") || 0;
    let gameOver = false;
    let gameSpeed = 150;
    let gameLoop;
    let pulse = 0;

    highScoreEl.innerText = highScore;

    function initGame() {
      snake = [
        { x: 6, y: 8 },
        { x: 5, y: 8 },
        { x: 4, y: 8 }
      ];
      dx = 1;
      dy = 0;
      nextDx = 1;
      nextDy = 0;
      score = 0;
      applesEaten = 0;
      gameSpeed = 150;
      gameOver = false;
      scoreEl.innerText = score;

      spawnPortals();
      spawnFood();

      if (gameLoop) clearTimeout(gameLoop);
      runGame();
    }

    // 빈칸 찾기 도우미
    function getRandomEmptyTile() {
      let tile = { x: 0, y: 0 };
      let valid = false;
      while (!valid) {
        tile.x = Math.floor(Math.random() * (tileCount - 2)) + 1; // 벽 바로 앞은 피함
        tile.y = Math.floor(Math.random() * (tileCount - 2)) + 1;
        const onSnake = snake.some(part => part.x === tile.x && part.y === tile.y);
        const onFood = (food.x === tile.x && food.y === tile.y);
        const onPortalA = (portalA.x === tile.x && portalA.y === tile.y);
        const onPortalB = (portalB.x === tile.x && portalB.y === tile.y);
        valid = !onSnake && !onFood && !onPortalA && !onPortalB;
      }
      return tile;
    }

    function spawnPortals() {
      portalA = getRandomEmptyTile();
      portalB = getRandomEmptyTile();
    }

    function spawnFood() {
      food = getRandomEmptyTile();
    }

    function setDirection(dir) {
      if (gameOver) {
        initGame();
        return;
      }
      if (dir === "UP" && dy === 0) { nextDx = 0; nextDy = -1; }
      if (dir === "DOWN" && dy === 0) { nextDx = 0; nextDy = 1; }
      if (dir === "LEFT" && dx === 0) { nextDx = -1; nextDy = 0; }
      if (dir === "RIGHT" && dx === 0) { nextDx = 1; nextDy = 0; }
    }

    window.addEventListener("keydown", (e) => {
      if (e.key === "ArrowUp") setDirection("UP");
      if (e.key === "ArrowDown") setDirection("DOWN");
      if (e.key === "ArrowLeft") setDirection("LEFT");
      if (e.key === "ArrowRight") setDirection("RIGHT");
    });

    let touchStartX = 0;
    let touchStartY = 0;

    canvas.addEventListener("touchstart", (e) => {
      e.preventDefault();
      if (gameOver) {
        initGame();
        return;
      }
      touchStartX = e.touches[0].clientX;
      touchStartY = e.touches[0].clientY;
    }, { passive: false });

    canvas.addEventListener("touchend", (e) => {
      e.preventDefault();
      let touchEndX = e.changedTouches[0].clientX;
      let touchEndY = e.changedTouches[0].clientY;

      let diffX = touchEndX - touchStartX;
      let diffY = touchEndY - touchStartY;

      if (Math.abs(diffX) > Math.abs(diffY)) {
        if (diffX > 20) setDirection("RIGHT");
        else if (diffX < -20) setDirection("LEFT");
      } else {
        if (diffY > 20) setDirection("DOWN");
        else if (diffY < -20) setDirection("UP");
      }
    }, { passive: false });

    function drawBoard() {
      for (let r = 0; r < tileCount; r++) {
        for (let c = 0; c < tileCount; c++) {
          ctx.fillStyle = (r + c) % 2 === 0 ? "#263238" : "#2c393f";
          ctx.fillRect(c * gridSize, r * gridSize, gridSize, gridSize);
        }
      }
    }

    // 입체 순간이동 포털 그리기
    function drawPortal(portal, outerColor, innerColor) {
      const cx = portal.x * gridSize + gridSize / 2;
      const cy = portal.y * gridSize + gridSize / 2;
      const animRadius = 8 + Math.sin(pulse) * 1.5;

      // 바깥 빛나는 고리
      ctx.fillStyle = outerColor;
      ctx.beginPath();
      ctx.arc(cx, cy, animRadius, 0, Math.PI * 2);
      ctx.fill();

      // 안쪽 소용돌이
      ctx.fillStyle = innerColor;
      ctx.beginPath();
      ctx.arc(cx, cy, animRadius * 0.55, 0, Math.PI * 2);
      ctx.fill();

      // 중심 코어
      ctx.fillStyle = "#ffffff";
      ctx.beginPath();
      ctx.arc(cx, cy, 2, 0, Math.PI * 2);
      ctx.fill();
    }

    function drawFood() {
      const cx = food.x * gridSize + gridSize / 2;
      const cy = food.y * gridSize + gridSize / 2;

      ctx.fillStyle = "rgba(0,0,0,0.4)";
      ctx.beginPath();
      ctx.arc(cx + 2, cy + 3, 8, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = "#e53935";
      ctx.beginPath();
      ctx.arc(cx, cy + 1, 8, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = "#ff8a80";
      ctx.beginPath();
      ctx.arc(cx - 3, cy - 2, 2.5, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = "#66bb6a";
      ctx.beginPath();
      ctx.ellipse(cx + 2, cy - 8, 4, 2, -0.5, 0, Math.PI * 2);
      ctx.fill();
    }

    function drawSnake() {
      snake.forEach((part, index) => {
        const px = part.x * gridSize;
        const py = part.y * gridSize;

        ctx.fillStyle = "rgba(0,0,0,0.35)";
        ctx.fillRect(px + 3, py + 4, gridSize - 2, gridSize - 2);

        if (index === 0) {
          ctx.fillStyle = "#43a047";
          ctx.fillRect(px + 1, py + 1, gridSize - 2, gridSize - 2);
          ctx.fillStyle = "#81c784";
          ctx.fillRect(px + 2, py + 2, gridSize - 4, 5);

          ctx.fillStyle = "white";
          let eye1X = px + 4, eye1Y = py + 4, eye2X = px + 12, eye2Y = py + 4;
          if (dx === 1) { eye1X = px + 11; eye1Y = py + 4; eye2X = px + 11; eye2Y = py + 12; }
          if (dx === -1) { eye1X = px + 4; eye1Y = py + 4; eye2X = px + 4; eye2Y = py + 12; }
          if (dy === 1) { eye1X = px + 4; eye1Y = py + 11; eye2X = px + 12; eye2Y = py + 11; }

          ctx.fillRect(eye1X, eye1Y, 4, 4);
          ctx.fillRect(eye2X, eye2Y, 4, 4);

          ctx.fillStyle = "black";
          ctx.fillRect(eye1X + 1, eye1Y + 1, 2, 2);
          ctx.fillRect(eye2X + 1, eye2Y + 1, 2, 2);
        } else {
          ctx.fillStyle = index % 2 === 0 ? "#66bb6a" : "#4caf50";
          ctx.fillRect(px + 2, py + 2, gridSize - 4, gridSize - 4);
          ctx.fillStyle = "#a5d6a7";
          ctx.fillRect(px + 3, py + 3, gridSize - 6, 4);
        }
      });
    }

    function runGame() {
      pulse += 0.5;
      dx = nextDx;
      dy = nextDy;

      let head = { x: snake[0].x + dx, y: snake[0].y + dy };

      // 순간이동 포털 체크
      if (head.x === portalA.x && head.y === portalA.y) {
        head.x = portalB.x + dx;
        head.y = portalB.y + dy;
      } else if (head.x === portalB.x && head.y === portalB.y) {
        head.x = portalA.x + dx;
        head.y = portalA.y + dy;
      }

      // 벽 충돌 또는 자기 몸 충돌 체크
      if (
        head.x < 0 || head.x >= tileCount ||
        head.y < 0 || head.y >= tileCount ||
        snake.some(part => part.x === head.x && part.y === head.y)
      ) {
        gameOver = true;
        ctx.fillStyle = "rgba(0, 0, 0, 0.7)";
        ctx.fillRect(0, 0, canvas.width, canvas.height);
        ctx.fillStyle = "white";
        ctx.font = "bold 26px sans-serif";
        ctx.textAlign = "center";
        ctx.fillText("게임 오버!", canvas.width / 2, 140);
        ctx.font = "16px sans-serif";
        ctx.fillText("화면이나 버튼을 누르면 다시 시작", canvas.width / 2, 175);
        return;
      }

      snake.unshift(head);

      if (head.x === food.x && head.y === food.y) {
