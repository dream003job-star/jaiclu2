# jaiclu2
project/
│
├── index.html
├── register.html
├── wallet.html
├── promotion.html
├── wingo-demo.html
│
├── css/
│   └── style.css
│
├── js/
│   └── app.js
│
└── assets/
<!DOCTYPE html>
<html>
<head>
  <title>Jai Club Demo</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>

<h1>Jai Club Demo</h1>

<a href="wingo-demo.html">
  <button>Play Demo Wingo</button>
</a>

<script src="js/app.js"></script>

</body>
</html>
<!DOCTYPE html>
<html>
<head>
  <title>Jai Club Demo</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>

<h1>Jai Club Demo</h1>

<a href="wingo-demo.html">
  <button>Play Demo Wingo</button>
</a>

<script src="js/app.js"></script>

</body>
</html>
body{
  background:#171738;
  color:white;
  font-family:Arial,sans-serif;
  text-align:center;
  padding:20px;
}

button{
  padding:12px 25px;
  border:none;
  border-radius:10px;
  background:linear-gradient(90deg,#ff8a65,#a855f7,#60a5fa);
  color:white;
  font-size:18px;
}
<!DOCTYPE html>
<html>
<head>
<title>Demo Wingo</title>
<link rel="stylesheet" href="css/style.css">
</head>
<body>

<h2>Virtual Balance:
<span id="balance">1000</span>
</h2>

<h2>Timer:
<span id="timer">30</span>
</h2>

<button onclick="bet('RED')">RED</button>
<button onclick="bet('GREEN')">GREEN</button>
<button onclick="bet('VIOLET')">VIOLET</button>

<h3 id="result"></h3>

<script src="js/app.js"></script>

</body>
</html>
let balance = 1000;
let selectedColor = null;
let timer = 30;

function bet(color){
    selectedColor = color;
    alert("Bet placed on " + color);
}

setInterval(()=>{
    timer--;
    const t = document.getElementById("timer");

    if(t) t.innerText = timer;

    if(timer === 0){

        const colors = ["RED","GREEN","VIOLET"];
        const result = colors[Math.floor(Math.random()*3)];

        const r = document.getElementById("result");

        if(r){
            r.innerHTML = "Result : " + result;
        }

        timer = 30;
    }

},1000);
