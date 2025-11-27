<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>Мини-игры (PC версия)</title>

<style>
    body {
        margin: 0;
        font-family: Arial, sans-serif;
        display: flex;
        height: 100vh;
        background: #e6e6e6;
    }

    /* Левое меню */
    #menu {
        width: 260px;
        background: #202020;
        color: white;
        padding: 20px;
        box-sizing: border-box;
    }
    #menu h2 { margin-top: 0; }
    #menu button {
        width: 100%;
        padding: 12px;
        font-size: 16px;
        background: #333;
        color: #fff;
        border: none;
        margin-top: 10px;
        border-radius: 6px;
        cursor: pointer;
    }
    #menu button:hover {
        background: #555;
    }

    /* Правая игровая зона */
    #game-container {
        flex: 1;
        padding: 25px;
        background: #fff;
        overflow-y: auto;
    }

    .hidden { display: none; }
    canvas {
        background: #f2f2f2;
        margin-top: 20px;
        border: 2px solid #ccc;
    }
</style>
</head>
<body>

<!-- Меню -->
<div id="menu">
    <h2>Игры</h2>
    <button onclick="show('home')">🏠 Главная</button>
    <button onclick="show('g1')">❌ Крестики-нолики</button>
    <button onclick="show('g2')">🃏 Пары</button>
    <button onclick="show('g3')">🐍 Змейка</button>
    <button onclick="show('g4')">⬇ Ловец</button>
    <button onclick="show('g5')">⚡ Реакция</button>
    <button onclick="location.reload()">🔄 Перезагрузка</button>
</div>

<!-- Игровая область -->
<div id="game-container">

    <!-- Главная -->
    <div id="home">
        <h1>Добро пожаловать!</h1>
        <p>Выберите игру из меню слева.</p>
    </div>

    <!-- 1. Крестики-нолики -->
    <div id="g1" class="hidden">
        <h2>Крестики-нолики</h2>
        <table id="xo" border="1" cellpadding="35" style="font-size:32px;text-align:center;">
            <tr>
                <td onclick="xoMove(this)"></td><td onclick="xoMove(this)"></td><td onclick="xoMove(this)"></td>
            </tr>
            <tr>
                <td onclick="xoMove(this)"></td><td onclick="xoMove(this)"></td><td onclick="xoMove(this)"></td>
            </tr>
            <tr>
                <td onclick="xoMove(this)"></td><td onclick="xoMove(this)"></td><td onclick="xoMove(this)"></td>
            </tr>
        </table>
        <p id="xo-info" style="font-size:20px;margin-top:15px"></p>
    </div>

    <!-- 2. Пары -->
    <div id="g2" class="hidden">
        <h2>Пары</h2>
        <button onclick="memStart()">Начать</button>
        <div id="mem-field" style="margin-top:20px;width:420px;display:flex;flex-wrap:wrap;"></div>
    </div>

    <!-- 3. Змейка -->
    <div id="g3" class="hidden">
        <h2>Змейка</h2>
        <button onclick="snakeStart()">Старт</button>
        <canvas id="snake" width="450" height="450"></canvas>
        <p>Управление: стрелки ← ↑ → ↓</p>
    </div>

    <!-- 4. Ловец -->
    <div id="g4" class="hidden">
        <h2>Ловец</h2>
        <button onclick="catchStart()">Старт</button>
        <canvas id="catcher" width="450" height="550"></canvas>
    </div>

    <!-- 5. Реакция -->
    <div id="g5" class="hidden">
        <h2>Реакция</h2>
        <div id="react" onclick="reactClick()" 
            style="width:350px;height:350px;background:red;margin-top:15px;cursor:pointer;border-radius:10px;">
        </div>
        <p id="reactText" style="font-size:20px;margin-top:15px"></p>
    </div>

</div>

<script>
/* --- переключение экранов --- */
function show(id){
    document.querySelectorAll("#game-container > div")
        .forEach(div => div.classList.add("hidden"));
    document.getElementById(id).classList.remove("hidden");
}

/* === 1. XO === */
let xoTurn = "X";
function xoMove(cell){
    if (cell.innerHTML !== "") return;
    cell.innerHTML = xoTurn;
    xoTurn = xoTurn === "X" ? "O" : "X";
    xoCheck();
}
function xoCheck(){
    let c = [...document.querySelectorAll("#xo td")].map(e=>e.innerHTML);
    let win = [
        [0,1,2],[3,4,5],[6,7,8],
        [0,3,6],[1,4,7],[2,5,8],
        [0,4,8],[2,4,6]
    ];
    for(let w of win){
        if(c[w[0]] && c[w[0]]===c[w[1]] && c[w[1]]===c[w[2]]){
            document.getElementById("xo-info").innerHTML = "Победил: "+c[w[0]];
        }
    }
}

/* === 2. Пары === */
function memStart(){
    let field = document.getElementById("mem-field");
    field.innerHTML = "";
    let cards = ["A","A","B","B","C","C","D","D","E","E","F","F"];
    cards.sort(()=>Math.random()-0.5);

    let opened = [];

    cards.forEach(c=>{
        let d = document.createElement("div");
        d.style.width="90px";
        d.style.height="90px";
        d.style.border="1px solid black";
        d.style.margin="5px";
        d.style.fontSize="40px";
        d.style.display="flex";
        d.style.justifyContent="center";
        d.style.alignItems="center";
        d.dataset.v = c;
        d.onclick = ()=>{
            if(d.innerHTML) return;
            d.innerHTML = c;
            opened.push(d);
            if(opened.length===2){
                if(opened[0].dataset.v!==opened[1].dataset.v){
                    setTimeout(()=>{
                        opened[0].innerHTML="";
                        opened[1].innerHTML="";
                        opened=[];
                    },600);
                } else opened=[];
            }
        };
        field.appendChild(d);
    });
}

/* === 3. Змейка === */
let snakeLoop;
function snakeStart(){
    let cvs = document.getElementById("snake");
    let ctx = cvs.getContext("2d");
    let box = 15;
    let snake = [{x:5,y:5}];
    let food = {x:10,y:10};
    let dx=1, dy=0;

    document.onkeydown = e=>{
        if(e.key==="ArrowUp" && dy===0){dx=0;dy=-1;}
        if(e.key==="ArrowDown" && dy===0){dx=0;dy=1;}
        if(e.key==="ArrowLeft" && dx===0){dx=-1;dy=0;}
        if(e.key==="ArrowRight" && dx===0){dx=1;dy=0;}
    };

    clearInterval(snakeLoop);
    snakeLoop = setInterval(()=>{
        let head = {x:snake[0].x+dx, y:snake[0].y+dy};

        if(head.x===food.x && head.y===food.y){
            food.x = Math.floor(Math.random()*30);
            food.y = Math.floor(Math.random()*30);
        } else snake.pop();

        snake.unshift(head);

        ctx.fillStyle="#eee";
        ctx.fillRect(0,0,450,450);

        ctx.fillStyle="green";
        snake.forEach(p=>ctx.fillRect(p.x*box,p.y*box,box,box));

        ctx.fillStyle="red";
        ctx.fillRect(food.x*box,food.y*box,box,box);
    },120);
}

/* === 4. Ловец === */
let catchLoop;
function catchStart(){
    let cvs = document.getElementById("catcher");
    let ctx = cvs.getContext("2d");

    let player = {x:200,y:500,w:70,h:20};
    let obj = {x:Math.random()*380, y:0};

    document.onmousemove = e=>{
        player.x = e.clientX - 260; // подходит для ноутбука
    };

    clearInterval(catchLoop);
    catchLoop = setInterval(()=>{
        ctx.clearRect(0,0,450,550);

        obj.y += 5;
        if(obj.y > 550){
            obj.y = 0;
            obj.x = Math.random()*380;
        }

        ctx.fillStyle="blue";
        ctx.fillRect(player.x,player.y,player.w,player.h);

        ctx.fillStyle="red";
        ctx.fillRect(obj.x,obj.y,25,25);

        if(obj.x > player.x && obj.x < player.x+player.w &&
           obj.y > player.y && obj.y < player.y+player.h){
            obj.y = 0;
            obj.x = Math.random()*380;
        }
    },30);
}

/* === 5. Реакция === */
let reacting = false, startTime;

function reactClick(){
    let box = document.getElementById("react");
    let text = document.getElementById("reactText");

    if(!reacting){
        reacting = true;
        box.style.background="yellow";
        text.innerHTML="Ждите...";

        setTimeout(()=>{
            box.style.background="green";
            startTime = Date.now();
        }, Math.random()*2000+600);
    } else {
        let ms = Date.now() - startTime;
        text.innerHTML="Результат: "+ms+" мс";
        reacting = false;
        box.style.background="red";
    }
}
</script>

</body>
</html>
