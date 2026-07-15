# karinka
<!DOCTYPE html>
<html lang="cs">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tajný obsah</title>

<style>
body{
    font-family:Arial,sans-serif;
    background:#111;
    color:white;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    margin:0;
    text-align:center;
}
.box{
    background:#222;
    padding:30px;
    border-radius:15px;
    max-width:500px;
    width:90%;
}
input{
    padding:10px;
    font-size:16px;
    width:80%;
}
button{
    padding:10px 20px;
    margin-top:10px;
    font-size:16px;
    cursor:pointer;
}
#content, #longContent{
    display:none;
}
.small {
    font-size:0.9rem;
    color:#ccc;
}
#player { display:none; } /* iframe skryjeme (audio-only chování) */
</style>
</head>

<body>

<div class="box">

  <div id="login">
    <h2>Zadej heslo</h2>
    <input type="password" id="password" placeholder="Heslo"><br>
    <button onclick="login()">Odemknout</button>
    <p id="error" style="color:red;"></p>
  </div>

  <div id="countdown" style="display:none;">
    <h2>Obsah se odemkne za</h2>
    <h1 id="timer"></h1>
  </div>

  <!-- sekce pro zadání druhého hesla -->
  <div id="second" style="display:none; margin-top:12px;">
    <p class="small">Máš druhé tajné heslo? Zadej ho sem pro speciální odpočet 23 hodin.</p>
    <input type="password" id="secondPassword" placeholder="Druhé heslo"><br>
    <button onclick="enterSecondPassword()">Zadat druhé heslo</button>
    <p id="secondError" style="color:red;"></p>
  </div>

  <!-- sekundární odpočet -->
  <div id="countdownLong" style="display:none; margin-top:12px;">
    <h2>Speciální odpočet</h2>
    <h1 id="timerLong"></h1>
  </div>

  <div id="content">
    <h1>🎉 Překvapení! 🎉</h1>
    <p>Tady napiš jakýkoliv text.</p>
  </div>

  <div id="longContent">
    <h1>vracím se k tobě milujute</h1>
  </div>

  <!-- YouTube player (skrytý) -->
  <div id="player"></div>

</div>

<!-- YouTube IFrame API -->
<script src="https://www.youtube.com/iframe_api"></script>

<script>
const PASSWORD = "tajneheslo";
const SECOND_PASSWORD = "druheheslo"; // druhé heslo zůstává stejné
const UNLOCK_KEY = "unlockTime";       
const UNLOCK_KEY_LONG = "unlockTimeLong";

let player = null;
let intervalId = null;

// vytvoření YouTube playeru po načtení API
function onYouTubeIframeAPIReady() {
  player = new YT.Player('player', {
    height: '0',
    width: '0',
    videoId: 'xzi2vbGOJ7g',
    playerVars: {
      autoplay: 0,
      controls: 0,
      rel: 0,
      modestbranding: 1,
      playsinline: 1
    },
    events: {
      'onReady': onPlayerReady
    }
  });
}

function onPlayerReady(event){
  // přehrání spouštíme při login() (uživatelská interakce)
}

// přihlášení (první heslo)
function login(){
  const pass = document.getElementById("password").value;
  if(pass !== PASSWORD){
    document.getElementById("error").innerText = "Špatné heslo";
    return;
  }

  document.getElementById("login").style.display = "none";

  // spustíme video potichu (uživatelská interakce umožní přehrání)
  if (player && typeof player.setVolume === "function") {
    try {
      player.setVolume(10); // potichu (0-100)
      player.playVideo();
    } catch(e){
      console.warn("Nelze spustit video:", e);
    }
  }

  // zobrazíme možnost druhého hesla
  document.getElementById("second").style.display = "block";

  // krátký unlock (20 sekund) — pokud není nastaven, nastavíme
  let unlock = parseInt(localStorage.getItem(UNLOCK_KEY), 10);
  if (!unlock || isNaN(unlock)) {
    unlock = Date.now() + 20 * 1000; // 20 sekund
    localStorage.setItem(UNLOCK_KEY, String(unlock));
  }

  document.getElementById("countdown").style.display = "block";
  update();

  if (intervalId !== null) clearInterval(intervalId);
  intervalId = setInterval(update,1000);
}

// zadání druhého hesla — spustí 23hodinový odpočet
function enterSecondPassword(){
  const pass = document.getElementById("secondPassword").value;
  if(pass !== SECOND_PASSWORD){
    document.getElementById("secondError").innerText = "Špatné druhé heslo";
    return;
  }
  document.getElementById("secondError").innerText = "";

  let unlockLong = parseInt(localStorage.getItem(UNLOCK_KEY_LONG), 10);
  if (!unlockLong || isNaN(unlockLong)) {
    unlockLong = Date.now() + 23 * 3600 * 1000; // 23 hodin
    localStorage.setItem(UNLOCK_KEY_LONG, String(unlockLong));
  }

  document.getElementById("countdownLong").style.display = "block";
  // zajistíme spuštění update loopu pokud ještě neběží
  if (intervalId === null) {
    update();
    intervalId = setInterval(update, 1000);
  }
}

// univerzální update pro oba odpočty
function update(){
  // krátký odpočet (20 s)
  const unlock = parseInt(localStorage.getItem(UNLOCK_KEY), 10);
  const now = Date.now();
  const diff = (unlock || 0) - now;

  if (!isNaN(unlock) && diff <= 0 && unlock){
    // krátké odemknutí
    document.getElementById("countdown").style.display = "none";
    document.getElementById("content").style.display = "block";
    localStorage.removeItem(UNLOCK_KEY);
  } else if (!isNaN(unlock) && unlock){
    const d = Math.floor(diff / 86400000);
    const h = Math.floor((diff % 86400000) / 3600000);
    const m = Math.floor((diff % 3600000) / 60000);
    const s = Math.floor((diff % 60000) / 1000);
    document.getElementById("timer").innerText = `${d} dní ${h} h ${m} min ${s} s`;
  }

  // dlouhý odpočet (23 h)
  const unlockLong = parseInt(localStorage.getItem(UNLOCK_KEY_LONG), 10);
  const diffLong = (unlockLong || 0) - now;

  if (!isNaN(unlockLong) && diffLong <= 0 && unlockLong){
    document.getElementById("countdownLong").style.display = "none";
    document.getElementById("longContent").style.display = "block";
    localStorage.removeItem(UNLOCK_KEY_LONG);
  } else if (!isNaN(unlockLong) && unlockLong){
    document.getElementById("countdownLong").style.display = "block";
    const d = Math.floor(diffLong / 86400000);
    const h = Math.floor((diffLong % 86400000) / 3600000);
    const m = Math.floor((diffLong % 3600000) / 60000);
    const s = Math.floor((diffLong % 60000) / 1000);
    document.getElementById("timerLong").innerText = `${d} dní ${h} h ${m} min ${s} s`;
  }

  // pokud nejsou žádné aktivní časovače, ukončíme interval
  const anyActive = (
    (unlock && !isNaN(unlock) && (unlock - now) > 0) ||
    (unlockLong && !isNaN(unlockLong) && (unlockLong - now) > 0)
  );
  if (!anyActive && document.getElementById("content").style.display === "block" && document.getElementById("longContent").style.display === "block") {
    if (intervalId !== null) { clearInterval(intervalId); intervalId = null; }
  }
}
</script>

</body>
</html>
