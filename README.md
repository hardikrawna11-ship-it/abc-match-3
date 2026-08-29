<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">

<title>ABC Blast</title>

<style>
*{
  box-sizing:border-box;
  -webkit-tap-highlight-color:transparent;
}

body{
  margin:0;
  min-height:100vh;
  font-family:Arial,sans-serif;
  background:
    radial-gradient(circle at top,#596cff,#211653 55%,#09051d);
  color:white;
  display:flex;
  justify-content:center;
  align-items:center;
  padding:12px;
  overflow:hidden;
}

.app{
  width:100%;
  max-width:430px;
  min-height:96vh;
}

/* HOME */

.home{
  min-height:96vh;
  display:flex;
  flex-direction:column;
  justify-content:space-between;
  text-align:center;
  padding:25px 5px 15px;
}

.logo{
  margin-top:35px;
  font-size:72px;
  font-weight:1000;
  line-height:.8;
  color:#ffe12b;
  text-shadow:
    0 6px 0 #f06b17,
    0 10px 20px #0008;
}

.logo span{
  display:block;
  margin-top:15px;
  color:white;
  font-size:43px;
  letter-spacing:5px;
  text-shadow:0 5px 0 #762cff;
}

.tag{
  margin-top:25px;
  font-weight:bold;
  opacity:.9;
  letter-spacing:1px;
}

.demo{
  display:flex;
  justify-content:center;
  gap:9px;
  margin:30px 0;
}

.demoTile{
  width:54px;
  height:54px;
  border-radius:15px;
  display:grid;
  place-items:center;
  font-size:29px;
  font-weight:1000;
  box-shadow:
    inset 0 4px 7px #ffffff66,
    0 5px 8px #0008;
}

.card{
  background:#100b39aa;
  border:1px solid #ffffff22;
  border-radius:20px;
  padding:15px;
}

.statsHome{
  display:flex;
  justify-content:space-around;
}

.statsHome b{
  display:block;
  font-size:22px;
  margin-bottom:4px;
}

.statsHome span{
  font-size:11px;
  opacity:.7;
}

.play{
  width:94%;
  margin:auto;
  border:0;
  border-radius:27px;
  padding:19px;
  font-size:30px;
  font-weight:1000;
  background:linear-gradient(#fff45b,#ffae00);
  color:#3a175f;
  box-shadow:
    0 8px 0 #e66a00,
    0 15px 30px #0008;
}

.play:active{
  transform:translateY(5px);
  box-shadow:0 3px 0 #e66a00;
}

/* GAME */

.game{
  min-height:96vh;
  display:flex;
  flex-direction:column;
  padding-top:8px;
}

.hidden{
  display:none!important;
}

.topStats{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:7px;
  margin-bottom:8px;
}

.stat{
  background:#110b39bb;
  border:1px solid #ffffff22;
  border-radius:15px;
  padding:8px;
  text-align:center;
}

.stat b{
  display:block;
  font-size:20px;
}

.stat span{
  font-size:10px;
  opacity:.7;
}

.targetBox{
  background:#110b39bb;
  border-radius:15px;
  padding:9px 12px;
  margin-bottom:8px;
}

.targetLine{
  display:flex;
  justify-content:space-between;
  font-size:13px;
  font-weight:bold;
}

.bar{
  height:8px;
  background:#07051c;
  border-radius:20px;
  margin-top:7px;
  overflow:hidden;
}

.fill{
  height:100%;
  width:0%;
  background:linear-gradient(90deg,#ffe62d,#ff7b00);
  transition:.3s;
}

/* BOARD */

#board{
  width:100%;
  aspect-ratio:1;
  display:grid;
  grid-template-columns:repeat(8,1fr);
  gap:4px;
  padding:6px;
  border-radius:20px;
  background:#07051cbb;
  touch-action:none;
}

.tile{
  border:0;
  border-radius:11px;
  color:white;
  font-size:clamp(19px,7vw,31px);
  font-weight:1000;
  box-shadow:
    inset 0 4px 7px #ffffff66,
    0 3px 5px #0009;
  transition:transform .12s;
}

.tile:active{
  transform:scale(.86);
}

.pop{
  animation:pop .28s ease;
}

@keyframes pop{
  50%{
    transform:scale(1.35) rotate(8deg);
    opacity:.15;
  }
}

/* COLORS */

.c1{background:#ff3d67}
.c2{background:#18d66a}
.c3{background:#208cff}
.c4{background:#ff9f19}
.c5{background:#a846ff}
.c6{background:#11cbd0}

/* MESSAGE */

.message{
  text-align:center;
  min-height:36px;
  padding:8px;
  font-size:13px;
  font-weight:bold;
}

/* BUTTONS */

.buttons{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:8px;
}

.control{
  border:0;
  border-radius:15px;
  padding:13px 3px;
  font-size:13px;
  font-weight:1000;
  color:white;
  background:linear-gradient(#914cff,#5420c7);
  box-shadow:0 5px 0 #35128a;
}

.control:active{
  transform:translateY(4px);
  box-shadow:0 1px 0 #35128a;
}

.control:nth-child(2){
  background:linear-gradient(#ff4d9d,#d7196d);
  box-shadow:0 5px 0 #8b1045;
}

.control:nth-child(3){
  background:linear-gradient(#38e978,#0cae4d);
  box-shadow:0 5px 0 #087032;
}

/* LEVEL UP */

.overlay{
  position:fixed;
  inset:0;
  background:#070419dd;
  display:flex;
  justify-content:center;
  align-items:center;
  padding:20px;
  z-index:10;
}

.modal{
  width:100%;
  max-width:380px;
  background:linear-gradient(160deg,#321178,#102c7b);
  border:2px solid #ffffff33;
  border-radius:28px;
  padding:25px;
  text-align:center;
  box-shadow:0 20px 60px #000;
}

.crown{
  font-size:60px;
}

.modal h2{
  font-size:38px;
  margin:5px 0 12px;
  color:#ffe12b;
}

.continue{
  width:100%;
  border:0;
  border-radius:18px;
  padding:15px;
  font-size:20px;
  font-weight:1000;
  background:#42e85c;
  color:#123b1b;
}
</style>
</head>

<body>

<div class="app">

<!-- HOME SCREEN -->

<section id="home" class="home">

  <div>

    <div class="logo">
      ABC
      <span>BLAST</span>
    </div>

    <div class="tag">
      SWIPE • MATCH • BLAST 💥
    </div>

    <div class="demo">
      <div class="demoTile c1">A</div>
      <div class="demoTile c3">B</div>
      <div class="demoTile c2">C</div>
      <div class="demoTile c5">A</div>
    </div>

    <div class="card">

      <div class="statsHome">

        <div>
          <b id="best">0</b>
          <span>BEST</span>
        </div>

        <div>
          <b>30</b>
          <span>MOVES</span>
        </div>

        <div>
          <b>∞</b>
          <span>FUN</span>
        </div>

      </div>

    </div>

  </div>

  <button class="play" id="play">
    ▶ PLAY
  </button>

  <div class="tag">
    👆 One-hand swipe game
  </div>

</section>


<!-- GAME SCREEN -->

<section id="game" class="game hidden">

  <div class="topStats">

    <div class="stat">
      <b id="score">0</b>
      <span>SCORE</span>
    </div>

    <div class="stat">
      <b id="moves">30</b>
      <span>MOVES</span>
    </div>

    <div class="stat">
      <b id="level">1</b>
      <span>LEVEL</span>
    </div>

  </div>


  <div class="targetBox">

    <div class="targetLine">
      <span>
        🎯 TARGET
        <b id="target">500</b>
      </span>

      <span id="combo"></span>
    </div>

    <div class="bar">
      <div class="fill" id="fill"></div>
    </div>

  </div>


  <div id="board"></div>


  <div class="message" id="message">
    👆 Swipe any tile!
  </div>


  <div class="buttons">

    <button class="control" id="shuffle">
      🔀 Shuffle
    </button>

    <button class="control" id="homeBtn">
      🏠 Home
    </button>

    <button class="control" id="newGame">
      🔄 New
    </button>

  </div>

</section>


<!-- LEVEL UP -->

<div id="levelUp" class="overlay hidden">

  <div class="modal">

    <div class="crown">
      👑
    </div>

    <h2>LEVEL UP!</h2>

    <p id="levelText">
      New level unlocked!
    </p>

    <p>
      🎁 +100 Bonus
      <br>
      ⚡ +3 Moves
    </p>

    <button class="continue" id="continue">
      CONTINUE 🚀
    </button>

  </div>

</div>

</div>


<script>

const SIZE = 8;
const TYPES = 6;

const letters = [
  "A",
  "B",
  "C",
  "D",
  "E",
  "F"
];

let board = [];

let score = 0;
let moves = 30;
let level = 1;

let target = 500;

let busy = false;

let touchStart = null;


/* ELEMENTS */

const boardEl =
  document.getElementById("board");

const scoreEl =
  document.getElementById("score");

const movesEl =
  document.getElementById("moves");

const levelEl =
  document.getElementById("level");

const targetEl =
  document.getElementById("target");

const fillEl =
  document.getElementById("fill");

const messageEl =
  document.getElementById("message");

const comboEl =
  document.getElementById("combo");

const bestEl =
  document.getElementById("best");


/* RANDOM */

function randomTile(){

  return Math.floor(
    Math.random() * TYPES
  );

}


/* CREATE BOARD */

function createBoard(){

  board = [];

  for(let r=0;r<SIZE;r++){

    board[r] = [];

    for(let c=0;c<SIZE;c++){

      let value;

      do{

        value = randomTile();

      }
      while(

        c >= 2 &&

        board[r][c-1] === value &&

        board[r][c-2] === value

      );

      board[r][c] = value;

    }

  }

}


/* DRAW */

function drawBoard(){

  boardEl.innerHTML = "";

  for(let r=0;r<SIZE;r++){

    for(let c=0;c<SIZE;c++){

      const tile =
        document.createElement("button");

      tile.className =
        "tile c" + (board[r][c] + 1);

      tile.textContent =
        letters[board[r][c]];

      tile.dataset.row = r;
      tile.dataset.col = c;

      boardEl.appendChild(tile);

    }

  }

  updateStats();

}


/* STATS */

function updateStats(){

  scoreEl.textContent = score;

  movesEl.textContent = moves;

  levelEl.textContent = level;

  targetEl.textContent = target;

  const percent =
    Math.min(
      100,
      (score / target) * 100
    );

  fillEl.style.width =
    percent + "%";

  bestEl.textContent =
    localStorage.getItem("abcBest") || 0;

}


/* FIND MATCHES */

function findMatches(){

  const found = new Set();


  /* HORIZONTAL */

  for(let r=0;r<SIZE;r++){

    let start = 0;

    for(let c=1;c<=SIZE;c++){

      if(

        c < SIZE &&

        board[r][c] ===
        board[r][start]

      ){

        continue;

      }

      const length =
        c - start;

      if(length >= 3){

        for(
          let x=start;
          x<c;
          x++
        ){

          found.add(
            r + "," + x
          );

        }

      }

      start = c;

    }

  }


  /* VERTICAL */

  for(let c=0;c<SIZE;c++){

    let start = 0;

    for(let r=1;r<=SIZE;r++){

      if(

        r < SIZE &&

        board[r][c] ===
        board[start][c]

      ){

        continue;

      }

      const length =
        r - start;

      if(length >= 3){

        for(
          let x=start;
          x<r;
          x++
        ){

          found.add(
            x + "," + c
          );

        }

      }

      start = r;

    }

  }


  return [...found].map(item => {

    return item
      .split(",")
      .map(Number);

  });

}


/* SWAP */

function swap(
  r1,
  c1,
  r2,
  c2
){

  const temp =
    board[r1][c1];

  board[r1][c1] =
    board[r2][c2];

  board[r2][c2] =
    temp;

}


/* WAIT */

function wait(ms){

  return new Promise(
    resolve => setTimeout(
      resolve,
      ms
    )
  );

}


/* CLEAR */

async function clearMatches(){

  let combo = 0;

  while(true){

    const matches =
      findMatches();

    if(matches.length === 0){

      break;

    }

    combo++;

    score +=
      matches.length *
      10 *
      combo;


    comboEl.textContent =
      combo > 1
      ? "🔥 x" + combo
      : "";


    matches.forEach(
      ([r,c]) => {

        const tile =
          boardEl.children[
            r * SIZE + c
          ];

        if(tile){

          tile.classList.add(
            "pop"
          );

        }

      }
    );


    await wait(250);


    matches.forEach(
      ([r,c]) => {

        board[r][c] = null;

      }
    );


    dropTiles();

    fillEmpty();

    drawBoard();


    await wait(100);

  }

}


/* DROP */

function dropTiles(){

  for(let c=0;c<SIZE;c++){

    let write =
      SIZE - 1;

    for(
      let r=SIZE-1;
      r>=0;
      r--
    ){

      if(
        board[r][c] !== null
      ){

        board[write][c] =
          board[r][c];

        if(write !== r){

          board[r][c] = null;

        }

        write--;

      }

    }

    while(write >= 0){

      board[write][c] = null;

      write--;

    }

  }

}


/* FILL */

function fillEmpty(){

  for(let r=0;r<SIZE;r++){

    for(let c=0;c<SIZE;c++){

      if(
        board[r][c] === null
      ){

        board[r][c] =
          randomTile();

      }

    }

  }


  let safety = 0;

  while(

    findMatches().length > 0
    &&
    safety < 100

  ){

    const matches =
      findMatches();

    matches.forEach(
      ([r,c]) => {

        board[r][c] =
          randomTile();

      }
    );

    safety++;

  }

}


/* MOVE */

async function makeMove(
  r1,
  c1,
  r2,
  c2
){

  if(
    busy ||
    moves <= 0
  ){

    return;

  }


  if(
    r2 < 0 ||
    r2 >= SIZE ||
    c2 < 0 ||
    c2 >= SIZE
  ){

    return;

  }


  busy = true;


  swap(
    r1,
    c1,
    r2,
    c2
  );


  drawBoard();


  const matches =
    findMatches();


  /* NO MATCH */

  if(matches.length === 0){

    await wait(160);

    swap(
      r1,
      c1,
      r2,
      c2
    );

    drawBoard();

    messageEl.textContent =
      "❌ No match!";

    busy = false;

    return;

  }


  moves--;


  messageEl.textContent =
    "💥 BLAST!";


  await clearMatches();


  /* LEVEL UP */

  if(score >= target){

    level++;

    target =
      500 + level * 500;

    moves += 3;

    score += 100;


    document.getElementById(
      "levelText"
    ).textContent =
      "LEVEL " +
      level +
      " UNLOCKED!";


    document
      .getElementById("levelUp")
      .classList.remove("hidden");

  }


  if(moves <= 0){

    messageEl.textContent =
      "🎉 Game Over!";

  }
  else{

    messageEl.textContent =
      "🔥 Great! Swipe again!";

  }


  saveBest();

  updateStats();

  busy = false;

}


/* SAVE BEST */

function saveBest(){

  const best =
    Number(
      localStorage.getItem(
        "abcBest"
      ) || 0
    );


  if(score > best){

    localStorage.setItem(
      "abcBest",
      score
    );

  }

}


/* NEW GAME */

function newGame(){

  score = 0;

  moves = 30;

  level = 1;

  target = 500;

  busy = false;

  comboEl.textContent = "";

  createBoard();

  drawBoard();

  document
    .getElementById("home")
    .classList.add("hidden");

  document
    .getElementById("game")
    .classList.remove("hidden");

  messageEl.textContent =
    "👆 Swipe any tile!";

}


/* HOME */

function goHome(){

  busy = false;

  document
    .getElementById("game")
    .classList.add("hidden");

  document
    .getElementById("home")
    .classList.remove("hidden");

  updateStats();

}


/* SHUFFLE */

function shuffle(){

  if(
    busy ||
    moves <= 0
  ){

    return;

  }

  createBoard();

  moves--;

  drawBoard();

  messageEl.textContent =
    "🔀 Board shuffled!";

}


/* PLAY */

document
  .getElementById("play")
  .onclick =
  newGame;


/* NEW */

document
  .getElementById("newGame")
  .onclick =
  newGame;


/* HOME BUTTON */

document
  .getElementById("homeBtn")
  .onclick =
  goHome;


/* SHUFFLE */

document
  .getElementById("shuffle")
  .onclick =
  shuffle;


/* LEVEL CONTINUE */

document
  .getElementById("continue")
  .onclick =
  function(){

    document
      .getElementById("levelUp")
      .classList.add("hidden");

    updateStats();

  };


/* TOUCH START */

boardEl.addEventListener(
  "touchstart",
  function(e){

    if(
      busy ||
      e.touches.length !== 1
    ){

      return;

    }


    const touch =
      e.touches[0];


    const element =
      document.elementFromPoint(
        touch.clientX,
        touch.clientY
      );


    if(
      !element ||
      !element.classList.contains(
        "tile"
      )
    ){

      return;

    }


    touchStart = {

      x:touch.clientX,

      y:touch.clientY,

      row:Number(
        element.dataset.row
      ),

      col:Number(
        element.dataset.col
      )

    };

  },
  {
    passive:true
  }
);


/* TOUCH END */

boardEl.addEventListener(
  "touchend",
  function(e){

    if(
      !touchStart ||
      busy
    ){

      return;

    }


    const touch =
      e.changedTouches[0];


    const dx =
      touch.clientX -
      touchStart.x;


    const dy =
      touch.clientY -
      touchStart.y;


    const row =
      touchStart.row;


    const col =
      touchStart.col;


    touchStart = null;


    /* छोटा touch = ignore */

    if(
      Math.max(
        Math.abs(dx),
        Math.abs(dy)
      ) < 25
    ){

      return;

    }


    let newRow = row;

    let newCol = col;


    /* HORIZONTAL */

    if(
      Math.abs(dx) >
      Math.abs(dy)
    ){

      if(dx > 0){

        newCol++;

      }
      else{

        newCol--;

      }

    }

    /* VERTICAL */

    else{

      if(dy > 0){

        newRow++;

      }
      else{

        newRow--;

      }

    }


    makeMove(
      row,
      col,
      newRow,
      newCol
    );

  }
);


/* START */

createBoard();

drawBoard();

</script>

</body>
</html>
