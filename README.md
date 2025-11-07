<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Jens’ Tennis Log 🎾</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root {
  --green:#347C4C; --offwhite:#FAFAFA; --gray:#1E2A3A; --border:#EAEAEA;
}
*{box-sizing:border-box;font-family:'Inter',sans-serif;margin:0;padding:0}
body{background:var(--offwhite);color:var(--gray);padding:0 0 80px}
header{position:sticky;top:0;background:var(--offwhite);padding:20px 16px;
display:flex;align-items:center;gap:10px;box-shadow:0 1px 3px rgba(0,0,0,.05);z-index:10}
.ball{width:18px;height:18px;border-radius:50%;background:var(--green);
position:relative}
.ball::before{content:"";position:absolute;width:8px;height:18px;
border-left:2px solid #fff;border-right:2px solid #fff;left:5px;top:0;border-radius:50%}
h1{font-family:'Playfair Display',serif;font-size:20px}
main{max-width:600px;margin:0 auto;padding:16px}
.card{background:#fff;border:1px solid var(--border);border-radius:12px;
box-shadow:0 1px 4px rgba(0,0,0,.04);padding:16px;margin-bottom:16px}
button{background:var(--green);color:#fff;border:none;border-radius:8px;
padding:10px 14px;font-weight:500;cursor:pointer}
button:hover{background:#2c633f}
input,select,textarea{width:100%;padding:8px 10px;border:1px solid var(--border);
border-radius:8px;font-size:15px}
label{font-weight:500;font-size:14px;margin-top:8px;display:block}
#summary{display:grid;grid-template-columns:repeat(2,1fr);gap:8px}
.summary-item{background:#fff;border:1px solid var(--border);border-radius:10px;
text-align:center;padding:10px}
.summary-item h2{color:var(--green);font-size:18px;margin-top:4px}
table{width:100%;border-collapse:collapse}
th,td{padding:8px;text-align:left;border-bottom:1px solid #f0f0f0;font-size:14px}
th{background:#f9f9f9;font-weight:600}
.action-btn{background:none;border:none;font-size:16px;cursor:pointer}
.toast{position:fixed;bottom:30px;left:50%;transform:translateX(-50%);
background:var(--green);color:#fff;padding:10px 18px;border-radius:30px;
opacity:0;transition:.4s ease;z-index:50}
.toast.show{opacity:1}
.menu{position:absolute;top:20px;right:16px}
.menu button{background:none;color:var(--gray);padding:0 8px}
@media(max-width:480px){h1{font-size:18px}input,select,textarea{font-size:14px}}
</style>
</head>
<body>
<header>
  <div class="ball"></div><h1>Jens’ Tennis Log</h1>
  <div class="menu"><button onclick="toggleMenu()">⋯</button></div>
</header>
<main>
  <section id="dashboard" class="card">
    <div id="summary">
      <div class="summary-item"><p>Total Lessons</p><h2 id="tTotal">0</h2></div>
      <div class="summary-item"><p>Completed</p><h2 id="tDone">0</h2></div>
      <div class="summary-item"><p>Remaining</p><h2 id="tLeft">0</h2></div>
      <div class="summary-item"><p>Total Fees (RM)</p><h2 id="tFees">0</h2></div>
    </div>
  </section>

  <section id="formBox" class="card">
    <h3 style="margin-bottom:8px">Add Session</h3>
    <form id="sessionForm">
      <label>Date<input type="date" id="date" required></label>
      <div style="display:flex;gap:8px">
        <label style="flex:1">Start<input type="time" id="start" required></label>
        <label style="flex:1">End<input type="time" id="end" required></label>
      </div>
      <label>Location<input type="text" id="location" placeholder="e.g. Desa ParkCity"></label>
      <label>Court Name<input type="text" id="court"></label>
      <label>Court Fee (RM)<input type="number" id="fee" step="0.01"></label>
      <label>Clocked By
        <select id="clockedBy"><option>Jens</option><option>Coach Leong</option></select>
      </label>
      <label>Notes<textarea id="notes" rows="2" placeholder="e.g. Focused on serve returns"></textarea></label>
      <button type="submit" style="margin-top:10px;width:100%">Save Session</button>
    </form>
  </section>

  <section class="card">
    <h3 style="margin-bottom:8px">Session Log</h3>
    <table>
      <thead><tr><th>Date</th><th>Time</th><th>Duration</th><th>Court</th>
        <th>Fee</th><th>By</th><th>Notes</th><th></th></tr></thead>
      <tbody id="log"></tbody>
    </table>
  </section>
</main>

<div id="toast" class="toast">✅ Saved successfully</div>

<script>
let sessions=JSON.parse(localStorage.getItem("tennis_sessions")||"[]");
let totalLessons=parseInt(localStorage.getItem("tennis_total")||"10");
const log=document.getElementById("log");
const tTotal=document.getElementById("tTotal"),
      tDone=document.getElementById("tDone"),
      tLeft=document.getElementById("tLeft"),
      tFees=document.getElementById("tFees"),
      toast=document.getElementById("toast");
function fmtTime(t){if(!t)return"";let [h,m]=t.split(":").map(Number);
let ampm=h>=12?"PM":"AM";h=h%12||12;return `${h}:${m.toString().padStart(2,"0")} ${ampm}`;}
function durationMins(s,e){
 let sM=+s.split(":")[0]*60+ +s.split(":")[1],
     eM=+e.split(":")[0]*60+ +e.split(":")[1];
 if(eM<sM)eM+=1440;let d=eM-sM;return `${Math.floor(d/60)}h ${d%60}m`;
}
function updateSummary(){
 let comp=sessions.length,rem=Math.max(totalLessons-comp,0),
 totalFees=sessions.reduce((a,s)=>a+(parseFloat(s.fee)||0),0);
 tTotal.textContent=totalLessons;tDone.textContent=comp;
 tLeft.textContent=rem;tFees.textContent=totalFees.toFixed(2);
}
function renderLogs(){
 log.innerHTML=sessions.map((s,i)=>`<tr>
 <td>${s.date}</td><td>${fmtTime(s.start)}–${fmtTime(s.end)}</td>
 <td>${durationMins(s.start,s.end)}</td><td>${s.court||""}</td>
 <td>${s.fee?parseFloat(s.fee).toFixed(2):""}</td><td>${s.clockedBy}</td>
 <td>${s.notes||""}</td>
 <td><button class='action-btn' onclick='editSession(${i})'>✏️</button>
 <button class='action-btn' onclick='deleteSession(${i})'>🗑️</button></td></tr>`).join("")||
 `<tr><td colspan='8' style='text-align:center;color:#aaa'>No sessions yet.</td></tr>`;
}
function saveAll(){localStorage.setItem("tennis_sessions",JSON.stringify(sessions));
 localStorage.setItem("tennis_total",totalLessons);}
function showToast(){toast.classList.add("show");
 setTimeout(()=>toast.classList.remove("show"),1800);}
document.getElementById("sessionForm").onsubmit=e=>{
 e.preventDefault();let f=e.target;
 let obj={date:f.date.value,start:f.start.value,end:f.end.value,
  location:f.location.value,court:f.court.value,fee:f.fee.value,
  notes:f.notes.value,clockedBy:f.clockedBy.value};
 sessions.push(obj);saveAll();renderLogs();updateSummary();
 f.reset();showToast();window.scrollTo({top:document.body.scrollHeight,behavior:"smooth"});
};
function deleteSession(i){if(confirm("Delete this session?")){sessions.splice(i,1);saveAll();renderLogs();updateSummary();}}
function editSession(i){
 let s=sessions[i];let f=document.getElementById("sessionForm");
 f.date.value=s.date;f.start.value=s.start;f.end.value=s.end;
 f.location.value=s.location;f.court.value=s.court;f.fee.value=s.fee;
 f.notes.value=s.notes;f.clockedBy.value=s.clockedBy;
 sessions.splice(i,1);saveAll();renderLogs();updateSummary();window.scrollTo({top:0,behavior:"smooth"});
}
function toggleMenu(){
 let opt=prompt("Type E to Export PDF or R to Reset All Data:");
 if(!opt)return;
 if(opt.toLowerCase()==="r"){if(confirm("Clear all sessions?")){sessions=[];saveAll();renderLogs();updateSummary();}}
 if(opt.toLowerCase()==="e"){exportPDF();}
}
function exportPDF(){
 let w=window.open("","_blank");w.document.write("<h2>Jens’ Tennis Log</h2>");
 sessions.forEach(s=>{
  w.document.write(`<p><b>${s.date}</b> | ${fmtTime(s.start)}–${fmtTime(s.end)} (${durationMins(s.start,s.end)})<br>
  Court: ${s.court||"-"} | Fee: RM ${s.fee||"0"} | By: ${s.clockedBy}<br>
  Notes: ${s.notes||""}</p><hr>`);
 });
 w.document.close();w.print();
}
updateSummary();renderLogs();
</script>
<footer style="text-align:center;font-size:12px;color:#999;margin-top:30px">
© 2025 Jens – Road to 3.0
</footer>
</body>
</html>
