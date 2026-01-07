<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Simple Pong</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <div class="container">
    <h1>Simple Pong</h1>
    <div class="scoreboard">
      <div id="leftScore" class="score">0</div>
      <div class="center-text">PONG</div>
      <div id="rightScore" class="score">0</div>
    </div>

    <canvas id="gameCanvas" width="900" height="500"></canvas>

    <div class="controls">
      <p>Controls: Move mouse over the game to control left paddle. Or use Up / Down arrow keys.</p>
      <button id="startBtn">Start</button>
      <button id="pauseBtn">Pause</button>
      <button id="resetBtn">Reset</button>
    </div>

    <footer>
      <small>Left: You · Right: Computer</small>
    </footer>
  </div>

  <script src="script.js"></script>
</body>
</html>

:root{
  --bg:#0e0f13;
  --panel:#111217;
  --accent:#9be7ff;
  --muted:#9aa3b2;
}

*{box-sizing:border-box;margin:0;padding:0}
html,body{height:100%}
body{
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
  background: linear-gradient(180deg,#071026 0%, #0e1530 100%);
  color: #e6eef8;
  display:flex;
  align-items:center;
  justify-content:center;
  padding:24px;
}

.container{
  width: 960px;
  max-width: 96vw;
  text-align:center;
}

h1{
  font-size:20px;
  margin-bottom:10px;
  color:var(--accent);
}

.scoreboard{
  display:flex;
  align-items:center;
  justify-content:space-between;
  margin-bottom:8px;
  gap:8px;
}

.score{
  width:80px;
  font-size:22px;
  font-weight:700;
  color:var(--accent);
  background:rgba(255,255,255,0.03);
  padding:8px 12px;
  border-radius:6px;
}

.center-text{
  flex:1;
  font-weight:600;
  color:var(--muted);
  text-align:center;
}

canvas{
  display:block;
  width:100%;
  height:auto;
  background:linear-gradient(180deg, rgba(255,255,255,0.01), rgba(0,0,0,0.05));
  border-radius:10px;
  box-shadow: 0 6px 30px rgba(2,6,23,0.6);
  cursor:crosshair;
}

.controls{
  margin-top:12px;
  color:var(--muted);
  display:flex;
  align-items:center;
  justify-content:center;
  gap:10px;
}

button{
  padding:8px 12px;
  border-radius:8px;
  border: none;
  background: rgba(155,231,255,0.12);
  color:var(--accent);
  cursor:pointer;
  
}
button:hover{background: rgba(155,231,255,0.18)}
footer{margin-top:10px; color:var(--muted)}

// Simple Pong game
// Left paddle = player (mouse + arrow keys). Right paddle = AI.

const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');

const leftScoreEl = document.getElementById('leftScore');
const rightScoreEl = document.getElementById('rightScore');
const startBtn = document.getElementById('startBtn');
const pauseBtn = document.getElementById('pauseBtn');
const resetBtn = document.getElementById('resetBtn');

const WIDTH = canvas.width;
const HEIGHT = canvas.height;

let running = false;
let lastTime = null;
let scoreLeft = 0;
let scoreRight = 0;

// Paddles
const PADDLE_WIDTH = 12;
const PADDLE_HEIGHT = 100;
const PADDLE_SPEED = 480; // px/s for keyboard movement

const leftPaddle = {
  x: 20,
  y: (HEIGHT - PADDLE_HEIGHT) / 2,
  width: PADDLE_WIDTH,
  height: PADDLE_HEIGHT,
  vy: 0,
};

const rightPaddle = {
  x: WIDTH - 20 - PADDLE_WIDTH,
  y: (HEIGHT - PADDLE_HEIGHT) / 2,
  width: PADDLE_WIDTH,
  height: PADDLE_HEIGHT,
  vy: 0,
  speed: 380, // AI max speed
};

// Ball
const BALL_RADIUS = 9;
let ball = {
  x: WIDTH / 2,
  y: HEIGHT / 2,
  vx: 0,
  vy: 0,
  speed: 420,
};

// Input state
const keys = {
  ArrowUp: false,
  ArrowDown: false,
};

function resetBall(servingToLeft = false) {
  ball.x = WIDTH / 2;
  ball.y = HEIGHT / 2;
  const angle = (Math.random() * Math.PI / 3) - (Math.PI / 6); // -30deg..+30deg
  const dir = servingToLeft ? -1 : 1;
  ball.speed = 420;
  ball.vx = dir * Math.cos(angle) * ball.speed;
  ball.vy = Math.sin(angle) * ball.speed;
}

// Start paused with ball in center
resetBall(Math.random() < 0.5);
updateScoreboard();

// Game loop
function gameLoop(ts) {
  if (!running) {
    lastTime = null;
    requestAnimationFrame(gameLoop);
    return;
  }
  if (!lastTime) lastTime = ts;
  const dt = (ts - lastTime) / 1000;
  lastTime = ts;

  update(dt);
  draw();

  requestAnimationFrame(gameLoop);
}

function update(dt) {
  // Update left paddle from keys
  leftPaddle.vy = 0;
  if (keys.ArrowUp) leftPaddle.vy = -PADDLE_SPEED;
  if (keys.ArrowDown) leftPaddle.vy = PADDLE_SPEED;
  leftPaddle.y += leftPaddle.vy * dt;
  clampPaddle(leftPaddle);

  // Right paddle AI: move toward ball with limited speed
  const targetY = ball.y - (rightPaddle.height / 2);
  const diff = targetY - rightPaddle.y;
  const maxMove = rightPaddle.speed * dt;
  if (Math.abs(diff) <= maxMove) {
    rightPaddle.y = targetY;
  } else {
    rightPaddle.y += Math.sign(diff) * maxMove;
  }
  clampPaddle(rightPaddle);

  // Move ball
  ball.x += ball.vx * dt;
  ball.y += ball.vy * dt;

  // Collide with top/bottom walls
  if (ball.y - BALL_RADIUS <= 0) {
    ball.y = BALL_RADIUS;
    ball.vy = -ball.vy;
  } else if (ball.y + BALL_RADIUS >= HEIGHT) {
    ball.y = HEIGHT - BALL_RADIUS;
    ball.vy = -ball.vy;
  }

  // Collide with paddles
  // Left paddle
  if (ball.x - BALL_RADIUS <= leftPaddle.x + leftPaddle.width) {
    if (ball.y >= leftPaddle.y && ball.y <= leftPaddle.y + leftPaddle.height) {
      // collision
      handlePaddleCollision(leftPaddle, true);
    }
  }

  // Right paddle
  if (ball.x + BALL_RADIUS >= rightPaddle.x) {
    if (ball.y >= rightPaddle.y && ball.y <= rightPaddle.y + rightPaddle.height) {
      handlePaddleCollision(rightPaddle, false);
    }
  }

  // Score
  if (ball.x < 0) {
    scoreRight += 1;
    updateScoreboard();
    running = false;
    setTimeout(() => { resetBall(true); running = true; }, 800);
  } else if (ball.x > WIDTH) {
    scoreLeft += 1;
    updateScoreboard();
    running = false;
    setTimeout(() => { resetBall(false); running = true; }, 800);
  }
}

function clampPaddle(p) {
  if (p.y < 0) p.y = 0;
  if (p.y + p.height > HEIGHT) p.y = HEIGHT - p.height;
}

function handlePaddleCollision(paddle, isLeft) {
  // Calculate where the ball hit the paddle (relative to center)
  const paddleCenter = paddle.y + paddle.height / 2;
  const relativeIntersectY = ball.y - paddleCenter;
  const normalized = relativeIntersectY / (paddle.height / 2);
  const maxBounceAngle = Math.PI / 3; // 60 degrees
  const bounceAngle = normalized * maxBounceAngle;

  // current speed magnitude
  let speed = Math.sqrt(ball.vx * ball.vx + ball.vy * ball.vy);
  // increase speed slightly each hit
  speed *= 1.05;
  const direction = isLeft ? 1 : -1;

  ball.vx = direction * Math.cos(bounceAngle) * speed;
  ball.vy = Math.sin(bounceAngle) * speed;

  // Move ball outside paddle to avoid repeated collisions
  if (isLeft) {
    ball.x = leftPaddle.x + leftPaddle.width + BALL_RADIUS + 0.1;
  } else {
    ball.x = rightPaddle.x - BALL_RADIUS - 0.1;
  }
}

function draw() {
  // Clear
  ctx.clearRect(0, 0, WIDTH, HEIGHT);

  // Middle dashed line
  ctx.fillStyle = 'rgba(255,255,255,0.06)';
  const dashH = 12;
  const gap = 10;
  ctx.save();
  ctx.translate(WIDTH / 2 - 1, 0);
  for (let y = 10; y < HEIGHT; y += dashH + gap) {
    ctx.fillRect(0, y, 2, dashH);
  }
  ctx.restore();

  // Paddles
  ctx.fillStyle = '#d6f7ff';
  roundRect(ctx, leftPaddle.x, leftPaddle.y, leftPaddle.width, leftPaddle.height, 6, true, false);
  roundRect(ctx, rightPaddle.x, rightPaddle.y, rightPaddle.width, rightPaddle.height, 6, true, false);

  // Ball
  ctx.beginPath();
  ctx.fillStyle = '#9be7ff';
  ctx.arc(ball.x, ball.y, BALL_RADIUS, 0, Math.PI * 2);
  ctx.fill();

  // Optionally draw a small glow
  ctx.beginPath();
  ctx.fillStyle = 'rgba(155,231,255,0.06)';
  ctx.arc(ball.x, ball.y, BALL_RADIUS * 2.6, 0, Math.PI * 2);
  ctx.fill();
}

function roundRect(ctx, x, y, w, h, r, fill, stroke) {
  if (typeof stroke === 'undefined') { stroke = true; }
  if (typeof r === 'undefined') { r = 5; }
  ctx.beginPath();
  ctx.moveTo(x + r, y);
  ctx.arcTo(x + w, y, x + w, y + h, r);
  ctx.arcTo(x + w, y + h, x, y + h, r);
  ctx.arcTo(x, y + h, x, y, r);
  ctx.arcTo(x, y, x + w, y, r);
  ctx.closePath();
  if (fill) ctx.fill();
  if (stroke) ctx.stroke();
}

function updateScoreboard() {
  leftScoreEl.textContent = String(scoreLeft);
  rightScoreEl.textContent = String(scoreRight);
}

// Input handlers
canvas.addEventListener('mousemove', (e) => {
  const rect = canvas.getBoundingClientRect();
  const scaleY = canvas.height / rect.height;
  const y = (e.clientY - rect.top) * scaleY;
  // center paddle on the mouse y
  leftPaddle.y = y - leftPaddle.height / 2;
  clampPaddle(leftPaddle);
});

window.addEventListener('keydown', (e) => {
  if (e.key === 'ArrowUp' || e.key === 'ArrowDown') {
    keys[e.key] = true;
    e.preventDefault();
  } else if (e.key === ' ' || e.key === 'Spacebar') {
    // space to toggle pause
    toggleRunning();
    e.preventDefault();
  }
});

window.addEventListener('keyup', (e) => {
  if (e.key === 'ArrowUp' || e.key === 'ArrowDown') {
    keys[e.key] = false;
    e.preventDefault();
  }
});

startBtn.addEventListener('click', () => { running = true; });
pauseBtn.addEventListener('click', () => { running = !running; pauseBtn.textContent = running ? 'Pause' : 'Resume'; });
resetBtn.addEventListener('click', () => {
  scoreLeft = 0; scoreRight = 0;
  updateScoreboard();
  resetBall(Math.random() < 0.5);
  running = false;
});

// Toggle running
function toggleRunning() {
  running = !running;
}

// Kick off loop
requestAnimationFrame(gameLoop);

// Allow canvas resize visually but keep internal canvas resolution
// (We set fixed internal resolution at top: canvas.width/height)
window.addEventListener('blur', () => { running = false; });

// Prevent text selection while clicking
canvas.addEventListener('mousedown', (e) => e.preventDefault());
