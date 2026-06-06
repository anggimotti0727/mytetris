# mytetris
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>전체화면 꽉 찬 테트리스</title>
    <style>
        body {
            background-color: #111;
            color: white;
            font-family: Arial, sans-serif;
            text-align: center;
            margin: 0;
            padding: 0;
            overflow: hidden;
            position: fixed;
            width: 100%;
            height: 100%;
        }
        
        /* 전체화면 모드일 때 컨테이너 자체를 꽉 채우기 위함 */
        #game-container {
            width: 100%;
            height: 100%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            background-color: #111;
        }

        h1 { margin: 5px 0; font-size: 1.4rem; color: #00ffcc; text-shadow: 0 0 10px #00ffcc; }
        
        #info-board {
            display: flex;
            justify-content: center;
            gap: 20px;
            font-size: 1.1rem;
            margin-bottom: 5px;
            font-weight: bold;
        }
        #score { color: #ffcc00; }

        /* 🎚️ 속도 조절 & 전체화면 버튼 레이아웃 */
        .top-controls {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            margin-bottom: 8px;
            width: 90%;
            max-width: 320px;
        }
        .speed-controller {
            background: #222;
            padding: 6px 12px;
            border-radius: 8px;
            border: 1px solid #444;
            font-size: 0.85rem;
            flex-grow: 1;
        }
        .speed-controller input {
            width: 60%;
            vertical-align: middle;
        }

        /* 🖵 전체화면 버튼 스타일 */
        .fullscreen-btn {
            background: #00ffcc;
            color: #111;
            border: none;
            border-radius: 8px;
            padding: 8px 12px;
            font-size: 0.85rem;
            font-weight: bold;
            cursor: pointer;
            box-shadow: 0 2px #009977;
        }
        .fullscreen-btn:active {
            transform: translateY(1px);
            box-shadow: none;
        }
        
        canvas {
            background: #1a1a1a;
            border: 4px solid #444;
            display: block;
            max-height: 50vh;
        }

        .controls {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
            padding: 15px;
            width: 90%;
            max-width: 360px;
            margin-top: 5px;
        }
        .btn {
            background: #333;
            color: white;
            border: none;
            border-radius: 10px;
            padding: 15px 0;
            font-size: 1.2rem;
            font-weight: bold;
            touch-action: none;
            box-shadow: 0 4px #000;
        }
        .btn:active {
            background: #555;
            transform: translateY(2px);
            box-shadow: 0 2px #000;
        }
    </style>
</head>
<body>

    <div id="game-container">
        <h1>FX SPEED TETRIS</h1>
        
        <div id="info-board">
            <div id="score">SCORE: 0</div>
        </div>

        <div class="top-controls">
            <div class="speed-controller">
                <span>속도: </span>
                <input type="range" id="speedSlider" min="1" max="10" value="5">
                <span id="speedValue">5</span>
            </div>
            <button class="fullscreen-btn" onclick="toggleFullscreen()">전체화면 🖵</button>
        </div>
        
        <canvas id="tetris" width="240" height="480"></canvas>

        <div class="controls">
            <button class="btn" onclick="moveLeft()">◀</button>
            <button class="btn" onclick="rotatePiece()">↻</button>
            <button class="btn" onclick="moveRight()">▶</button>
            <button class="btn" onclick="dropPiece()">▼</button>
        </div>
    </div>

<script>
const canvas = document.getElementById('tetris');
const context = canvas.getContext('2d');
const grid = 24;

const SHAPES = {
    'I': [[1,1,1,1]], 'J': [[1,0,0],[1,1,1]], 'L': [[0,0,1],[1,1,1]],
    'O': [[1,1],[1,1]], 'S': [[0,1,1],[1,1,0]], 'Z': [[1,1,0],[0,1,1]],
    'T': [[0,1,0],[1,1,1]]
};

const COLORS = {
    'I': '#00f0f0', 'J': '#0000f0', 'L': '#f0a000',
    'O': '#f0f000', 'S': '#00f000', 'Z': '#f00000', 'T': '#a000f0'
};

const arena = Array.from({length: 20}, () => Array(10).fill(0));

const player = {
    pos: {x: 0, y: 0},
    matrix: null,
    color: ''
};

let score = 0;
let dropCounter = 0;
let lastTime = 0;

let flashRows = [];
let flashTimer = 0;
const FLASH_DURATION = 200;
let isFlashing = false;

const speedSlider = document.getElementById('speedSlider');
const speedValue = document.getElementById('speedValue');

function getDropInterval() {
    const sliderVal = parseInt(speedSlider.value);
    return 1050 - (sliderVal * 98);
}

speedSlider.addEventListener('input', () => {
    speedValue.innerText = speedSlider.value;
});

// 🖵 [핵심 기능] 전체화면 토글 함수 (iOS 사파리/안드로이드 크롬 크로스브라우징 대응)
function toggleFullscreen() {
    const container = document.getElementById('game-container');
    
    if (!document.fullscreenElement && 
        !document.webkitFullscreenElement && 
        !document.mozFullScreenElement && 
        !document.msFullscreenElement) {
        // 전체화면 진입
        if (container.requestFullscreen) {
            container.requestFullscreen();
        } else if (container.webkitRequestFullscreen) { /* 사파리 대응 */
            container.webkitRequestFullscreen();
        } else if (container.mozRequestFullScreen) {
            container.mozRequestFullScreen();
        } else if (container.msRequestFullscreen) {
            container.msRequestFullscreen();
        }
    } else {
        // 전체화면 해제
        if (document.exitFullscreen) {
            document.exitFullscreen();
        } else if (document.webkitExitFullscreen) {
            document.webkitExitFullscreen();
        } else if (document.mozCancelFullScreen) {
            document.mozCancelFullScreen();
        } else if (document.msExitFullscreen) {
            document.msExitFullscreen();
        }
    }
}

function createPiece(type) {
    player.matrix = SHAPES[type];
    player.color = COLORS[type];
    player.pos.y = 0;
    player.pos.x = Math.floor(arena[0].length / 2) - Math.floor(player.matrix[0].length / 2);
    
    if (collide(arena, player)) {
        arena.forEach(row => row.fill(0));
        score = 0;
        updateUI();
    }
}

function collide(arena, player) {
    const [m, o] = [player.matrix, player.pos];
    for (let y = 0; y < m.length; ++y) {
        for (let x = 0; x < m[y].length; ++x) {
            if (m[y][x] !== 0 && (arena[y + o.y] && arena[y + o.y][x + o.x]) !== 0) {
                return true;
            }
        }
    }
    return false;
}

function merge(arena, player) {
    player.matrix.forEach((row, y) => {
        row.forEach((value, x) => {
            if (value !== 0) {
                arena[y + player.pos.y][x + player.pos.x] = player.color;
            }
        });
    });
}

function checkLines() {
    flashRows = [];
    outer: for (let y = arena.length - 1; y >= 0; --y) {
        for (let x = 0; x < arena[y].length; ++x) {
            if (arena[y][x] === 0) {
                continue outer;
            }
        }
        flashRows.push(y);
    }

    if (flashRows.length > 0) {
        isFlashing = true;
        flashTimer = 0;
    } else {
        resetPlayer();
    }
}

function clearFilledLines() {
    flashRows.sort((a, b) => a - b).forEach(y => {
        const row = arena.splice(y, 1)[0].fill(0);
        arena.unshift(row);
        score += 10;
    });
    updateUI();
    flashRows = [];
    isFlashing = false;
    resetPlayer();
}

function playerDrop() {
    if (isFlashing) return;
    player.pos.y++;
    if (collide(arena, player)) {
        player.pos.y--;
        merge(arena, player);
        checkLines();
    }
    dropCounter = 0;
}

function resetPlayer() {
    const pieces = 'ILJOSZT';
    createPiece(pieces[Math.floor(Math.random() * pieces.length)]);
}

function rotate(matrix) {
    const n = matrix.length;
    const m = matrix[0].length;
    const res = Array.from({length: m}, () => Array(n).fill(0));
    for (let y = 0; y < n; y++) {
        for (let x = 0; x < m; x++) {
            res[x][n - 1 - y] = matrix[y][x];
        }
    }
    return res;
}

function moveLeft() { if(!isFlashing) { player.pos.x--; if (collide(arena, player)) player.pos.x++; } }
function moveRight() { if(!isFlashing) { player.pos.x++; if (collide(arena, player)) player.pos.x--; } }
function dropPiece() { playerDrop(); }

function rotatePiece() {
    if(isFlashing) return;
    const pos = player.pos.x;
    let offset = 1;
    const oldMatrix = player.matrix;
    player.matrix = rotate(player.matrix);
    
    while (collide(arena, player)) {
        player.pos.x += offset;
        offset = -(offset + (offset > 0 ? 1 : -1));
        if (offset > player.matrix[0].length) {
            player.matrix = oldMatrix;
            player.pos.x = pos;
            return;
        }
    }
}

function draw() {
    context.clearRect(0, 0, canvas.width, canvas.height);
    
    arena.forEach((row, y) => {
        row.forEach((value, x) => {
            if (value !== 0) {
                context.fillStyle = value;
                context.fillRect(x * grid, y * grid, grid - 1, grid - 1);
            }
        });
    });
    
    if (isFlashing) {
        flashRows.forEach(y => {
            if (Math.floor(flashTimer / 50) % 2 === 0) {
                context.fillStyle = 'rgba(255, 255, 255, 0.9)';
            } else {
                context.fillStyle = 'rgba(255, 215, 0, 0.4)';
            }
            context.fillRect(0, y * grid, canvas.width, grid);
        });
    }
    
    if (!isFlashing) {
        player.matrix.forEach((row, y) => {
            row.forEach((value, x) => {
                if (value !== 0) {
                    context.fillStyle = player.color;
                    context.fillRect((player.pos.x + x) * grid, (player.pos.y + y) * grid, grid - 1, grid - 1);
                }
            });
        });
    }
}

function updateUI() {
    document.getElementById('score').innerText = `SCORE: ${score}`;
}

function update(time = 0) {
    const deltaTime = time - lastTime;
    lastTime = time;
    
    if (isFlashing) {
        flashTimer += deltaTime;
        if (flashTimer >= FLASH_DURATION) {
            clearFilledLines();
        }
    } else {
        dropCounter += deltaTime;
        if (dropCounter > getDropInterval()) {
            playerDrop();
        }
    }
    
    draw();
    requestAnimationFrame(update);
}

resetPlayer();
updateUI();
update();
</script>
</body>
</html>
