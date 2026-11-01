<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Landslide Detection App</title>
<style>
:root{--bg:#f6f5f1;--card:#fff;--ink:#1d1d1b;--mut:#6b6a64;--line:#e2e0d8;--c0:#2e8b57;--c1:#d9a400;--c2:#e8741a;--c3:#d32f2f;--btn:#1d1d1b;--btnt:#fff;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#161614;--card:#222220;--ink:#efede6;--mut:#a09e96;--line:#363633;--c0:#4cc38a;--c1:#f0c030;--c2:#ff9040;--c3:#ff5a5a;--btn:#efede6;--btnt:#161614}}
:root[data-theme="dark"]{--bg:#161614;--card:#222220;--ink:#efede6;--mut:#a09e96;--line:#363633;--c0:#4cc38a;--c1:#f0c030;--c2:#ff9040;--c3:#ff5a5a;--btn:#efede6;--btnt:#161614}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.45 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
.wrap{max-width:560px;margin:0 auto;padding:18px}
h1{font-size:22px;margin:6px 0 2px}
.sub{color:var(--mut);font-size:14px}
button{font:inherit;border-radius:12px;padding:14px 16px;border:1px solid var(--line);background:var(--card);color:var(--ink);cursor:pointer;width:100%}
button.main{background:var(--btn);color:var(--btnt);border:0;font-size:18px;padding:20px;margin-top:20px}
button.bt{margin-top:10px}
.card{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:14px;margin-top:14px}
.row{display:flex;justify-content:space-between;gap:10px;padding:5px 0;font-size:14px}
.row span:first-child{color:var(--mut)}
.ok{color:var(--c0)}.bad{color:var(--c3)}
.banner{border-radius:14px;padding:18px;color:#fff;margin-top:12px}
.banner b{font-size:26px;display:block}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:12px}
.grid .card{margin:0}
.big{font-size:26px;font-weight:600}
svg{width:100%;height:70px;display:block}
#log{font-size:13px;max-height:150px;overflow-y:auto}
#log div{padding:4px 0;border-bottom:1px solid var(--line)}
.hide{display:none}
.back{width:auto;padding:8px 12px;font-size:14px}
</style>
</head>
<body>
<div class="wrap">

<div id="home">
 <h1>Landslide Detection</h1>
 <div class="sub">Slope motion monitoring with an ESP32 sensor node</div>
 <button class="main" id="goMon">Landslide Monitor</button>
 <button class="bt" id="btnConnectHome">Connect ESP32 (Bluetooth)</button>
 <div class="card">
  <b>App self-test</b>
  <div class="row"><span>Secure page (HTTPS)</span><span id="t1"></span></div>
  <div class="row"><span>Bluetooth supported by this browser</span><span id="t2"></span></div>
  <div class="row"><span>ESP32 connection</span><span id="t3"></span></div>
  <div class="row"><span>Live data received</span><span id="t4"></span></div>
  <button class="bt" id="demoBtn">Run demo (no hardware needed)</button>
  <div class="sub" style="margin-top:8px">The demo sends fake sensor readings through the same code path as the ESP32. If the monitor reacts, the app works.</div>
 </div>
 <div class="sub" id="homeMsg" style="margin-top:10px"></div>
</div>

<div id="mon" class="hide">
 <button class="back" id="goHome">← Back</button>
 <h1>Landslide Monitor</h1>
 <div class="sub" id="conn">Not connected</div>
 <button class="bt" id="btnConnectMon">Connect ESP32 (Bluetooth)</button>
 <div class="banner" id="banner" style="background:var(--mut)"><b id="lvl">WAITING</b><span id="act">Connect the sensor or run the demo.</span></div>
 <div class="grid">
  <div class="card"><div class="sub">Tilt change</div><div class="big" id="vTilt">–</div></div>
  <div class="card"><div class="sub">Vibration</div><div class="big" id="vVib">–</div></div>
  <div class="card"><div class="sub">Motion events (10 s)</div><div class="big" id="vMot">0</div></div>
  <div class="card"><div class="sub">Readings received</div><div class="big" id="vCnt">0</div></div>
 </div>
 <div class="card"><div class="sub">Vibration history</div><svg viewBox="0 0 100 40" preserveAspectRatio="none" id="spark"></svg></div>
 <div class="card"><b>Event log</b><div id="log"></div></div>
 <button class="bt" id="rebase">Reset baseline (set current position as normal)</button>
</div>

</div>
<script>
const NUS="6e400001-b5a3-f393-e0a9-e50e24dcca9e",TXC="6e400003-b5a3-f393-e0a9-e50e24dcca9e";
const $=id=>document.getElementById(id);
const COL=["--c0","--c1","--c2","--c3"],NAME=["LOW","WATCH","WARNING","CRITICAL"],ACT=["Normal. Routine monitoring.","Slight movement. Inspect the slope.","Significant movement. Restrict access.","Major movement. Evacuate now."];
let base=null,buf="",count=0,hist=[],motion=[],lastLvl=-1,connected=false,demoTimer=null,lastData=0,dev=null;
const cl=(x,a,b)=>Math.min(b,Math.max(a,x));
function css(v){return getComputedStyle(document.documentElement).getPropertyValue(v)}
function log(m){const d=document.createElement("div");d.textContent=new Date().toLocaleTimeString()+" — "+m;$("log").prepend(d)}
function show(v){$("home").classList.toggle("hide",v!=="home");$("mon").classList.toggle("hide",v!=="mon")}
$("goMon").onclick=()=>show("mon");
$("goHome").onclick=()=>show("home");
$("rebase").onclick=()=>{base=null;log("Baseline reset")};

function tests(){
 const set=(id,ok,txt)=>{$(id).textContent=txt;$(id).className=ok?"ok":"bad"};
 set("t1",window.isSecureContext,window.isSecureContext?"Pass":"Fail");
 set("t2",!!navigator.bluetooth,navigator.bluetooth?"Pass":"No (use Chrome or Edge on Android or desktop)");
 set("t3",connected,connected?"Connected":"Not connected");
 const live=Date.now()-lastData<4000;
 set("t4",live,live?"Yes":"No");
 $("conn").textContent=connected?"Connected to "+(dev&&dev.name||"ESP32"):(demoTimer?"Demo mode running":"Not connected");
}
setInterval(tests,1000);tests();

function level(tilt,vib){
 const now=Date.now();motion=motion.filter(t=>now-t<10000);
 const m=motion.length;
 const a=tilt<2?0:tilt<4?1:tilt<7?2:3;
 const b=vib<0.05?0:vib<0.15?1:vib<0.3?2:3;
 const c=m<3?0:m<6?1:m<10?2:3;
 return Math.max(a,b,c);
}
function handleLine(line){
 const p=line.trim().split(",").map(Number);
 if(!p.length||p.some(isNaN))return;
 count++;lastData=Date.now();
 let tilt=+($("vTilt").dataset.v||0),vib=+($("vVib").dataset.v||0);
 if(p.length>=3){
  const [x,y,z]=p,mag=Math.hypot(x,y,z)||1;
  if(!base){base=[x,y,z];log("Baseline set")}
  const bm=Math.hypot(...base)||1;
  const dot=(x*base[0]+y*base[1]+z*base[2])/(mag*bm);
  tilt=Math.acos(cl(dot,-1,1))*180/Math.PI;
  vib=Math.abs(mag-1);
 }else if(p[0]>0){motion.push(Date.now())}
 $("vTilt").dataset.v=tilt;$("vVib").dataset.v=vib;
 hist.push(vib);if(hist.length>60)hist.shift();
 const l=level(tilt,vib);
 $("vTilt").textContent=tilt.toFixed(1)+"°";
 $("vVib").textContent=vib.toFixed(2)+" g";
 $("vMot").textContent=motion.length;
 $("vCnt").textContent=count;
 $("lvl").textContent=NAME[l];$("act").textContent=ACT[l];
 $("banner").style.background=css(COL[l]);
 if(l!==lastLvl){log("Level: "+NAME[l]);lastLvl=l}
 const pts=hist.map((v,i)=>(i/Math.max(hist.length-1,1)*100).toFixed(1)+","+(38-cl(v/0.5,0,1)*36).toFixed(1)).join(" ");
 $("spark").innerHTML='<polyline fill="none" stroke="'+css("--c2")+'" stroke-width="1.5" vector-effect="non-scaling-stroke" points="'+pts+'"/>';
}
function onData(text){
 buf+=text;let i;
 while((i=buf.indexOf("\n"))>=0){handleLine(buf.slice(0,i));buf=buf.slice(i+1)}
}

async function connectBle(){
 const msg=t=>{$("homeMsg").textContent=t;log(t)};
 if(!navigator.bluetooth){msg("This browser has no Web Bluetooth. Open the link in Chrome or Edge on Android or desktop.");return}
 try{
  dev=await navigator.bluetooth.requestDevice({acceptAllDevices:true,optionalServices:[NUS]});
  dev.addEventListener("gattserverdisconnected",()=>{connected=false;log("ESP32 disconnected");tests()});
  const srv=await dev.gatt.connect();
  const svc=await srv.getPrimaryService(NUS);
  const ch=await svc.getCharacteristic(TXC);
  await ch.startNotifications();
  const dec=new TextDecoder();
  ch.addEventListener("characteristicvaluechanged",e=>onData(dec.decode(e.target.value)));
  connected=true;stopDemo();base=null;
  msg("Connected to "+(dev.name||"ESP32"));show("mon");tests();
 }catch(e){
  msg("Could not connect: "+(e.message||e));
 }
}
$("btnConnectHome").onclick=connectBle;
$("btnConnectMon").onclick=connectBle;

function stopDemo(){if(demoTimer){clearInterval(demoTimer);demoTimer=null;$("demoBtn").textContent="Run demo (no hardware needed)"}}
$("demoBtn").onclick=()=>{
 if(demoTimer){stopDemo();return}
 base=null;let t=0;$("demoBtn").textContent="Stop demo";show("mon");log("Demo started");
 demoTimer=setInterval(()=>{
  t++;const n=()=>(Math.random()-.5);
  let s=t<15?0.01:t<30?0.08:t<45?0.25:0.5;
  const ang=t<15?0:(t-15)*0.25*Math.PI/180;
  const x=Math.sin(ang)+n()*s*0.4,y=n()*s*0.2,z=Math.cos(ang)+n()*s;
  onData(x.toFixed(2)+","+y.toFixed(2)+","+z.toFixed(2)+"\n");
  if(t>60)t=0;
 },300);
};
</script>
</body>
</html>