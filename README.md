# website-pertama
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Agnes 💗</title>

<link href="https://fonts.googleapis.com/css2?family=Quicksand:wght@400;600;700&family=Pacifico&display=swap" rel="stylesheet">

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow: hidden;
  font-family: 'Quicksand', sans-serif;
  background: linear-gradient(135deg,#ffc4df,#dfc4ff,#c5e5ff,#ffe0ed);
  background-size: 400% 400%;
  animation: bg 10s infinite alternate;
}

@keyframes bg {
  0% {background-position: 0% 50%}
  100% {background-position: 100% 50%}
}

.card {
  position: relative;
  z-index: 2;
  width: 90%;
  max-width: 400px;
  padding: 35px 25px;
  text-align: center;
  border-radius: 30px;
  background: #ffffffa6;
  backdrop-filter: blur(15px);
  border: 2px solid white;
  box-shadow: 0 15px 50px #bd83c755;
  animation: appear 1s ease;
}

@keyframes appear {
  from {opacity:0;transform:translateY(40px)}
  to {opacity:1;transform:translateY(0)}
}

.heart {
  font-size: 65px;
  animation: beat 1.2s infinite;
}

@keyframes beat {
  50% {transform:scale(1.2)}
}

h1 {
  font-family: 'Pacifico', cursive;
  color: #e65b9b;
  font-size: 29px;
  margin: 15px 0;
  text-shadow: 2px 3px 10px #ffadd5;
}

p {
  color: #87527d;
  font-weight: 600;
  line-height: 1.9;
  font-size: 15px;
}

.name {
  color: #df4797;
}

button {
  margin-top: 25px;
  padding: 14px 27px;
  border: none;
  border-radius: 50px;
  color: white;
  font-weight: bold;
  font-size: 15px;
  background: linear-gradient(45deg,#ff69a9,#b77cff);
  box-shadow: 0 5px 20px #e68bcf88;
  cursor: pointer;
  transition: .3s;
}

button:active {
  transform: scale(.95);
}

#extra {
  display: none;
  margin-top: 20px;
  color: #d34e9c;
  font-weight: bold;
  line-height: 2;
  animation: appear .7s ease;
}

.footer {
  margin-top: 25px;
  color: #aa77a9;
  font-size: 12px;
}

.floating {
  position: absolute;
  bottom: -40px;
  pointer-events: none;
  animation: floatUp linear forwards;
}

@keyframes floatUp {
  to {
    transform: translateY(-110vh) rotate(360deg);
    opacity: 0;
  }
}
</style>
</head>

<body>

<div class="card">

  <div class="heart">💗</div>

  <h1>I'm Sorryyy!</h1>

  <p>
    maaaff yaaaaa
    <span class="name">sayangggggcuuuuu Agnes</span> 🥺💗

    <br><br>

    akuuuu lupaaaa
    balessss chattttt 😭

    <br><br>

    bukannn berartiiii
    akuuuu nggaaaa peduliiii
    samaaa kamuuu yaaaaaa.

    <br><br>

    kamuuu tetep jadiii
    oranggg spesial buat akuuuu 💞

    <br><br>

    jangan marahhh lagiiii yaaaaa 🥹
  </p>

  <button onclick="showLove()">
    klik iniiii sayanggg 💌
  </button>

  <div id="extra">
    LOVE YOUUU AGNESSSS 💗<br>
    MAAFFFF YA SAYANGGGG 🥺<br>
    <span style="font-size:25px">💗💗💗</span>
  </div>

  <div class="footer">
    made with love ♡ just for Agnes
  </div>

</div>

<script>
function showLove() {
  document.getElementById("extra").style.display = "block";
}

const emojis = ["💗","💕","💖","🌸","✨","💞"];

function createHeart() {
  const heart = document.createElement("div");
  heart.className = "floating";
  heart.innerHTML = emojis[Math.floor(Math.random()*emojis.length)];

  heart.style.left = Math.random()*100 + "vw";
  heart.style.fontSize = (15+Math.random()*20) + "px";
  heart.style.animationDuration = (5+Math.random()*5) + "s";

  document.body.appendChild(heart);

  setTimeout(() => heart.remove(),10000);
}

setInterval(createHeart,400);
</script>

</body>
</html>
