<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MINES SIGNAL PRO</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,sans-serif;
}

body{
    background:#050b09;
    color:white;
    min-height:100vh;
}

.container{
    width:92%;
    max-width:430px;
    margin:35px auto;
}

.card{
    background:#101b17;
    border:1px solid #164c34;
    border-radius:18px;
    padding:24px;
    box-shadow:0 0 25px #00ff6620;
}

.logo{
    text-align:center;
    font-size:27px;
    font-weight:bold;
    color:#00ff80;
    margin-bottom:8px;
}

.subtitle{
    text-align:center;
    color:#8da99b;
    margin-bottom:25px;
    font-size:12px;
}

input{
    width:100%;
    padding:15px;
    margin:9px 0;
    background:#07110d;
    border:1px solid #245b40;
    border-radius:10px;
    color:white;
    outline:none;
}

button{
    width:100%;
    padding:14px;
    background:#00d66b;
    color:#001b0c;
    font-weight:bold;
    border:none;
    border-radius:10px;
    margin-top:12px;
    cursor:pointer;
}

button:hover{
    background:#00ff80;
}

.switch{
    text-align:center;
    margin-top:18px;
    color:#00ff80;
    font-size:13px;
    cursor:pointer;
}

.hidden{
    display:none;
}

.header{
    display:flex;
    justify-content:space-between;
    align-items:center;
    margin-bottom:22px;
}

.header h2{
    color:#00ff80;
    font-size:20px;
}

.logout{
    width:auto;
    padding:9px 14px;
    margin:0;
    background:#b52a35;
    color:white;
}

.status{
    background:#071c12;
    border:1px solid #14683b;
    padding:13px;
    border-radius:10px;
    text-align:center;
    color:#00ff80;
    font-size:12px;
    margin-bottom:20px;
}

.grid{
    display:grid;
    grid-template-columns:repeat(5,1fr);
    gap:9px;
    margin:20px 0;
}

.tile{
    aspect-ratio:1;
    background:#172a21;
    border:1px solid #286344;
    border-radius:10px;
    display:flex;
    justify-content:center;
    align-items:center;
    font-size:23px;
    cursor:pointer;
}

.tile.safe{
    background:#006d3b;
    box-shadow:0 0 12px #00ff8050;
}

.label{
    color:#a5b9ae;
    font-size:13px;
    margin-top:15px;
}

select{
    width:100%;
    padding:14px;
    background:#07110d;
    color:white;
    border:1px solid #245b40;
    border-radius:10px;
    margin-top:10px;
}

.note{
    text-align:center;
    color:#75877e;
    font-size:11px;
    margin-top:20px;
    line-height:1.6;
}

h3{
    color:#00ff80;
    margin-bottom:12px;
}
</style>
</head>

<body>

<div class="container">

<!-- REGISTER -->

<div class="card" id="register">

<div class="logo">MINES SIGNAL</div>
<div class="subtitle">TECH PRO PREMIUM APPLICATION</div>

<h3>CREATE ACCOUNT</h3>

<input id="regPhone" placeholder="Enter phone number">

<input id="regPass" type="password"
placeholder="Create password">

<button onclick="registerUser()">REGISTER NOW</button>

<div class="switch" onclick="showLogin()">
Already have an account? LOGIN
</div>

</div>


<!-- LOGIN -->

<div class="card hidden" id="login">

<div class="logo">MINES SIGNAL</div>
<div class="subtitle">WELCOME BACK TO TECH PRO</div>

<h3>LOGIN ACCOUNT</h3>

<input id="loginPhone" placeholder="Phone number">

<input id="loginPass" type="password"
placeholder="Password">

<button onclick="loginUser()">LOGIN NOW</button>

<div class="switch" onclick="showRegister()">
Don't have an account? REGISTER
</div>

</div>


<!-- ACCESS CODE -->

<div class="card hidden" id="access">

<div class="logo">TECH PRO</div>
<div class="subtitle">PREMIUM ACCESS VERIFICATION</div>

<h3>ENTER ACCESS CODE</h3>

<input id="accessCode" type="password"
placeholder="Enter your access code">

<button onclick="verifyCode()">UNLOCK APP</button>

<div class="note">
Enter your authorized access code to continue.
</div>

</div>


<!-- MAIN APP -->

<div class="hidden" id="dashboard">

<div class="header">
<h2>MINES SIGNAL</h2>
<button class="logout" onclick="logout()">LOGOUT</button>
</div>

<div class="status">
● PREMIUM ACCESS ACTIVATED
</div>

<div class="card">

<h3>MINES SIGNAL GENERATOR</h3>

<p class="label">Select your game configuration</p>

<select id="mineCount">
<option value="3">3 MINES</option>
<option value="5">5 MINES</option>
<option value="7">7 MINES</option>
<option value="10">10 MINES</option>
<option value="15">15 MINES</option>
</select>

<p class="label">SELECT SIGNAL STRENGTH</p>

<select id="signalCount">
<option value="3">3 SIGNALS</option>
<option value="4">4 SIGNALS</option>
<option value="5">5 SIGNALS</option>
<option value="6">6 SIGNALS</option>
</select>

<div class="grid" id="grid"></div>

<button onclick="generateSignal()">
GENERATE SIGNAL
</button>

<button onclick="resetGrid()"
style="background:#263b30;color:white;">
RESET GRID
</button>

<div class="note" id="result">
WAITING FOR SIGNAL...
</div>

</div>

<div class="note">
TECH PRO © 2026<br>
MINES SIGNAL SIMULATOR<br>
Signals are random demonstrations, not real predictions.
</div>

</div>

</div>


<script>

function showLogin(){
document.getElementById("register").classList.add("hidden");
document.getElementById("login").classList.remove("hidden");
}

function showRegister(){
document.getElementById("login").classList.add("hidden");
document.getElementById("register").classList.remove("hidden");
}

function registerUser(){

let phone=document.getElementById("regPhone").value.trim();
let pass=document.getElementById("regPass").value;

if(phone.length<8 || pass.length<4){
alert("Enter a valid phone number and password!");
return;
}

if(localStorage.getItem("user_"+phone)){
alert("Account already exists!");
return;
}

localStorage.setItem("user_"+phone,pass);

alert("Registration successful!");

showLogin();

}

function loginUser(){

let phone=document.getElementById("loginPhone").value.trim();
let pass=document.getElementById("loginPass").value;

let saved=localStorage.getItem("user_"+phone);

if(saved && saved===pass){

localStorage.setItem("currentUser",phone);

document.getElementById("login").classList.add("hidden");
document.getElementById("register").classList.add("hidden");

if(localStorage.getItem("verified_"+phone)==="yes"){
document.getElementById("dashboard").classList.remove("hidden");
}else{
document.getElementById("access").classList.remove("hidden");
}

}else{
alert("Wrong phone number or password!");
}

}

function verifyCode(){

let code=document.getElementById("accessCode").value;

if(code==="techpro99"){

let phone=localStorage.getItem("currentUser");

localStorage.setItem("verified_"+phone,"yes");

document.getElementById("access").classList.add("hidden");
document.getElementById("dashboard").classList.remove("hidden");

}else{
alert("INVALID ACCESS CODE!");
}

}

function logout(){

localStorage.removeItem("currentUser");

location.reload();

}

function createGrid(){

let grid=document.getElementById("grid");

grid.innerHTML="";

for(let i=0;i<25;i++){

let tile=document.createElement("div");

tile.className="tile";
tile.id="tile"+i;
tile.innerHTML="✦";

grid.appendChild(tile);

}

}

function generateSignal(){

createGrid();

let count=parseInt(
document.getElementById("signalCount").value
);

let positions=[];

while(positions.length<count){

let random=Math.floor(Math.random()*25);

if(!positions.includes(random)){
positions.push(random);
}

}

positions.forEach((position,index)=>{

setTimeout(()=>{

let tile=document.getElementById("tile"+position);

tile.classList.add("safe");
tile.innerHTML="💎";

},index*300);

});

document.getElementById("result").innerHTML=
"DEMO SIGNAL GENERATED SUCCESSFULLY<br>"+
count+" RANDOM TILES SELECTED";

}

function resetGrid(){

createGrid();

document.getElementById("result").innerHTML=
"WAITING FOR SIGNAL...";

}

createGrid();

</script>

</body>
</html>
