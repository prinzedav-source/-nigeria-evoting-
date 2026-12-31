<!DOCTYPE html>
<html><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Nigeria E-Voting V7</title>
<style>
body{font-family:Arial;background:#eef3ee;margin:0}
header{background:#008751;color:#fff;text-align:center;padding:18px}
.card{background:#fff;max-width:600px;margin:16px auto;padding:20px;border-radius:14px;box-shadow:0 2px 12px #0002}
h2{color:#008751;text-align:center}
input,select,button{width:100%;padding:13px;margin:6px 0;border-radius:8px;border:1px solid #ccc;box-sizing:border-box}
button{background:#008751;color:#fff;border:0;font-weight:bold}.blue{background:#124a8a}.dark{background:#333}.red{background:#c00}
.party{display:flex;gap:12px;align-items:center;border:2px solid #ddd;padding:13px;margin:8px 0;border-radius:12px}
.logo{width:52px;height:52px;border-radius:50%;color:#fff;display:flex;align-items:center;justify-content:center;font-weight:bold}
.sel{background:#e8f5ee;border-color:#008751}.hidden{display:none}
.row{display:flex;justify-content:space-between;padding:9px;border-bottom:1px solid #eee}
@media print{button,header{display:none}}
</style>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore-compat.js"></script>
</head><body>
<header><h1>🇳🇬 INEC E-Voting Portal</h1><p id="status">Loading election...</p></header>

<div class="card" id="home">
<input id="vin" placeholder="Registered VIN"><input id="phone" placeholder="Phone Number">
<select id="pu"><option>PU 001 - Ward A, Kaduna North</option><option>PU 002 - Ward A, Kaduna North</option><option>PU 003 - Ward B, Kaduna South</option></select>
<button onclick="sendOTP()">BVAS Accreditation & Send OTP</button>
<button class="blue" onclick="showSPO()">SPO Dashboard / EC8B</button>
<button class="dark" onclick="adminLogin()">Admin / EO Login</button>
</div>

<div class="card hidden" id="admin"><h2>Admin Online</h2>
<button id="toggleBtn" onclick="toggleElection()">Close / Open Election</button>
<h3>Register Voter</h3>
<input id="rVin" placeholder="VIN"><input id="rName" placeholder="Full Name">
<select id="rPu"><option>PU 001 - Ward A, Kaduna North</option><option>PU 002 - Ward A, Kaduna North</option><option>PU 003 - Ward B, Kaduna South</option></select>
<button onclick="registerVoter()">Register Voter Online</button>
<h3>Add Candidate</h3>
<select id="cElection"><option>Presidential</option><option>Senatorial</option><option>House of Reps</option></select>
<input id="cName" placeholder="Candidate Name"><input id="cParty" placeholder="Party e.g. APC">
<input id="cColor" type="color" value="#008751">
<button onclick="addCandidate()">Add Candidate & Save Online</button>
<div id="candList"></div>
<button class="blue" onclick="saveConfig()">Save Candidates Online</button>
<button onclick="location.reload()">Back</button></div>

<div class="card hidden" id="otpBox"><h2>Enter OTP</h2><p id="otpMsg"></p>
<input id="otp" placeholder="4-digit OTP"><button onclick="verifyOTP()">Verify OTP</button></div>

<div class="card hidden" id="ballot"><h2 id="title"></h2><div id="parties"></div>
<button onclick="next()">Thumbprint Confirm & Continue</button></div>

<div class="card hidden" id="result"><h2>EC8A Result</h2><p id="puName"></p><div id="res"></div>
<button class="dark" onclick="window.print()">Print EC8A</button><button onclick="location.reload()">Home</button></div>

<div class="card hidden" id="spo"><h2>SPO Dashboard</h2><div id="spoData"></div>
<h2>EC8B Ward Collation</h2><div id="ec8b"></div>
<button class="dark" onclick="window.print()">Print EC8B</button><button onclick="location.reload()">Home</button></div>

<script>
firebase.initializeApp({apiKey:"AIzaSyDU70YcphzWHcXjxw2v5z_YrFeVz6FH5yU",authDomain:"nigeria-evoting.firebaseapp.com",projectId:"nigeria-evoting",storageBucket:"nigeria-evoting.firebasestorage.app",messagingSenderId:"64445437175",appId:"1:64445437175:web:811f0a5eae0c1171826ff2"});
const db=firebase.firestore();
let data={"Presidential":[{name:"Tinubu",party:"APC",color:"#00a651"},{name:"Candidate B",party:"PDP",color:"#e30613"},{name:"Candidate C",party:"LP",color:"#f26522"},{name:"Abdullahi",party:"ADC",color:"#124a8a"}],
"Senatorial":[{name:"Senator A",party:"APC",color:"#00a651"},{name:"Senator B",party:"PDP",color:"#e30613"},{name:"Senator C",party:"LP",color:"#f26522"}],
"House of Reps":[{name:"HoR A",party:"APC",color:"#00a651"},{name:"HoR B",party:"PDP",color:"#e30613"},{name:"HoR C",party:"LP",color:"#f26522"}]};
let elections=Object.keys(data),electionOpen=true,step=0,selected=null,vin="",pu="",myOTP="",choices={};

async function loadConfig(){
 try{let d=await db.collection("settings").doc("config").get();
 if(d.exists){data=d.data().candidates;electionOpen=d.data().open;elections=Object.keys(data)}}catch(e){}
 document.getElementById("status").innerText=electionOpen?"Election OPEN ✅":"Election CLOSED ❌";
}
loadConfig();
function hideAll(){["home","admin","otpBox","ballot","result","spo"].forEach(i=>document.getElementById(i).classList.add("hidden"))}
function adminLogin(){if(prompt("Admin Password")!=="admin123")return alert("Wrong password");hideAll();admin.classList.remove("hidden");renderAdmin()}
function renderAdmin(){
 toggleBtn.innerText=electionOpen?"Close Election":"Open Election";
 candList.innerHTML=elections.map(e=>"<h4>"+e+"</h4>"+data[e].map((c,i)=>
 `<div class="row"><span><b>${c.party}</b> ${c.name}</span><button class="red" style="width:auto" onclick="delCand('${e}',${i})">Delete</button></div>`).join("")).join("");
}
async function saveConfig(){await db.collection("settings").doc("config").set({candidates:data,open:electionOpen});alert("Saved online ✅");loadConfig()}
async function toggleElection(){electionOpen=!electionOpen;await saveConfig();renderAdmin()}
async function addCandidate(){
 let e=cElection.value;data[e].push({name:cName.value,party:cParty.value.toUpperCase(),color:cColor.value});
 await saveConfig();renderAdmin();
}
async function delCand(e,i){data[e].splice(i,1);await saveConfig();renderAdmin()}
async function registerVoter(){
 if(!rVin.value||!rName.value)return alert("Enter VIN and Name");
 await db.collection("registered").doc(rVin.value.trim()).set({name:rName.value,pu:rPu.value});
 alert("Voter registered online ✅");
}
async function sendOTP(){
 if(!electionOpen)return alert("Election closed");
 vin=document.getElementById("vin").value.trim();pu=document.getElementById("pu").value;
 if(!vin||!phone.value)return alert("Enter VIN and Phone");
 let reg=await db.collection("registered").doc(vin).get();
 if(!reg.exists)return alert("VIN not registered. Contact Admin.");
 let voted=await db.collection("voters").doc(vin).get();
 if(voted.exists)return alert("Already voted. Double voting not allowed.");
 myOTP=Math.floor(1000+Math.random()*9000)+"";
 hideAll();otpBox.classList.remove("hidden");
 otpMsg.innerHTML="Welcome <b>"+reg.data().name+"</b><br>Demo OTP: <b>"+myOTP+"</b>";
}
function verifyOTP(){if(otp.value.trim()!=myOTP)return alert("Wrong OTP");step=0;choices={};hideAll();ballot.classList.remove("hidden");showBallot()}
function showBallot(){
 selected=null;let e=elections[step];title.innerText=e+" Ballot";
 parties.innerHTML=data[e].map(c=>`<div class="party" onclick="pick('${c.party}',this)">
 <div class="logo" style="background:${c.color}">${c.party}</div>
 <div><b>${c.party}</b><br>${c.name}<br><small>👆 Thumbprint here</small></div></div>`).join("");
}
function pick(p,el){selected=p;document.querySelectorAll(".party").forEach(x=>x.classList.remove("sel"));el.classList.add("sel")}
async function next(){
 if(!selected)return alert("Select candidate");
 choices[elections[step]]=selected;step++;if(step<3)return showBallot();
 await db.collection("voters").doc(vin).set({pu:pu,time:new Date()});
 await db.collection("votes").add({pu:pu,choices:choices,time:new Date()});
 hideAll();result.classList.remove("hidden");puName.innerText=pu;loadResults("res");
}
async function loadResults(id){
 let snap=await db.collection("votes").get(),counts={};
 elections.forEach(e=>{counts[e]={};data[e].forEach(c=>counts[e][c.party]=0)});
 snap.forEach(d=>elections.forEach(e=>{let p=d.data().choices[e];if(p)counts[e][p]=(counts[e][p]||0)+1}));
 document.getElementById(id).innerHTML=elections.map(e=>"<h3>"+e+"</h3>"+
 data[e].map(c=>`<div class="row"><span><b>${c.party}</b> ${c.name}</span><b>${counts[e][c.party]||0}</b></div>`).join("")).join("")+
 "<p><b>Total Votes:</b> "+snap.size+"</p>";
}
async function showSPO(){
 hideAll();spo.classList.remove("hidden");
 let reg=await db.collection("registered").get(),v=await db.collection("voters").get();
 spoData.innerHTML=`<div class="row"><span>Registered Voters</span><b>${reg.size}</b></div>
 <div class="row"><span>Accredited / Voted</span><b>${v.size}</b></div>`;
 loadResults("ec8b");
}
</script></body></html>
