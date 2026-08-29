<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>ABC Match 3</title>
<style>
body{margin:0;background:#f5f1df;font-family:Arial;text-align:center;color:#30432f}
h1{color:#47763b;margin:20px 0 5px}
.info{display:flex;justify-content:space-around;margin:10px}
.board{width:94%;max-width:500px;margin:auto;display:grid;grid-template-columns:repeat(6,1fr);gap:6px;background:#dce8d0;padding:9px;border-radius:20px}
.tile{aspect-ratio:1;border:0;border-radius:12px;background:white;font-size:32px;font-weight:bold;color:#47763b}
.selected{outline:4px solid orange}
button.new{margin:15px;padding:12px 25px;border:0;border-radius:12px;background:#47763b;color:white;font-size:17px}
</style>
</head>

<body>

<h1>ABC Match 3</h1>
<p>Learn • Match • Grow</p>

<div class="info">
<b>⭐ Score<br><span id="score">0</span></b>
<b>LEVEL<br><span id="level">1</span></b>
<b>❤️ Lives<br><span id="lives">3</span></b>
</div>

<div id="board" class="board"></div>

<p id="msg">3 letters match karo!</p>
<button class="new" onclick="newGame()">🔄 New Game</button>

<script>
const R=8,C=6,L=["A","B","C","D","E","F"];
let board=[],selected=null,score=0,level=1,lives=3;

function rand(){return L[Math.floor(Math.random()*L.length)]}

function newGame(){
 score=0;level=1;lives=3;selected=null;
 board=[];
 for(let r=0;r<R;r++){
  board[r]=[];
  for(let c=0;c<C;c++){
   let x;
   do{x=rand()}
   while((c>1&&board[r][c-1]==x&&board[r][c-2]==x)||
         (r>1&&board[r-1][c]==x&&board[r-2][c]==x));
   board[r][c]=x;
  }
 }
 draw();
}

function draw(){
 let b=document.getElementById("board");
 b.innerHTML="";
 for(let r=0;r<R;r++)for(let c=0;c<C;c++){
  let x=document.createElement("button");
  x.className="tile";
  if(selected&&selected.r==r&&selected.c==c)x.className+=" selected";
  x.textContent=board[r][c];
  x.onclick=()=>clickTile(r,c);
  b.appendChild(x);
 }
 document.getElementById("score").textContent=score;
 document.getElementById("level").textContent=level;
 document.getElementById("lives").textContent=lives;
}

function clickTile(r,c){
 if(!selected){
  selected={r:r,c:c};draw();return;
 }

 let a=selected;
 if(Math.abs(a.r-r)+Math.abs(a.c-c)!=1){
  selected={r:r,c:c};draw();return;
 }

 [board[a.r][a.c],board[r][c]]=[board[r][c],board[a.r][a.c]];
 selected=null;

 let m=findMatches();

 if(m.length==0){
  [board[a.r][a.c],board[r][c]]=[board[r][c],board[a.r][a.c]];
  lives--;
  document.getElementById("msg").textContent="❌ Match nahi hua!";
 }else{
  score+=m.length*10;
  document.getElementById("msg").textContent="🎉 Great! +"+m.length*10;
  remove(m);
 }
 draw();

 if(lives<=0){
  alert("Game Over! Score: "+score);
  newGame();
 }
}

function findMatches(){
 let m=[];
 for(let r=0;r<R;r++){
  for(let c=0;c<C;c++){
   if(c< C-2 && board[r][c]==board[r][c+1] &&
      board[r][c]==board[r][c+2])
    m.push([r,c],[r,c+1],[r,c+2]);

   if(r< R-2 && board[r][c]==board[r+1][c] &&
      board[r][c]==board[r+2][c])
    m.push([r,c],[r+1,c],[r+2,c]);
  }
 }
 return [...new Set(m.map(x=>x.join(",")))].map(x=>x.split(",").map(Number));
}

function remove(m){
 m.forEach(x=>board[x[0]][x[1]]=rand());
}

newGame();
</script>

</body>
</html>
