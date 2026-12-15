<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Deep Roots</title>
<meta name="claude:search" content="Deep Roots, a farm-to-door grocery ordering app for fruits and vegetables. Customers browse produce, add to cart, choose a delivery date and pay by UPI or cash. The farm owner manages items, orders, sales and customers from an admin dashboard. Styled with a forest-green and gold premium theme, installable as an app.">
<meta name="theme-color" content="#1f4d36">
<meta name="description" content="Naturally grown fruits and vegetables, delivered from our farm to your door.">
<link rel="manifest" href="manifest.json">
<link rel="icon" href="icon-192.png">
<link rel="apple-touch-icon" href="icon-192.png">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="Deep Roots">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin><link rel="preconnect" href="https://www.gstatic.com" crossorigin><link rel="preconnect" href="https://firestore.googleapis.com" crossorigin><link rel="preconnect" href="https://identitytoolkit.googleapis.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,600&display=swap">
<style>
:root{--bg:#f6f2e9;--card:#fffdf8;--tx:#16261c;--mut:#6b786e;--pri:#1f4d36;--pri-tx:#f7f3ea;--acc:#e2572f;--acc-tx:#fff6ee;--gold:#b08a4e;--chip:#efece3;--bd:#e6dfcf;--warn:#f3e8cc;--warn-tx:#6b4e00;--sh:0 1px 2px rgba(22,38,28,.05),0 12px 28px -16px rgba(22,38,28,.22);--hero1:#357657;--hero2:#1f4d36;--hero3:#12301f;--serif:"Fraunces",Georgia,"Times New Roman",serif;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:light}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#13100c;--card:#1d1915;--tx:#eee7da;--mut:#a69d8c;--pri:#5fb865;--pri-tx:#0c1a0e;--acc:#ff7a52;--acc-tx:#2b1206;--gold:#d4b176;--chip:#262219;--bd:#322c22;--warn:#3a3112;--warn-tx:#f3d98a;--sh:0 12px 28px -16px #000;--hero1:#2b2520;--hero2:#1d1915;--hero3:#100d0a;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#13100c;--card:#1d1915;--tx:#eee7da;--mut:#a69d8c;--pri:#5fb865;--pri-tx:#0c1a0e;--acc:#ff7a52;--acc-tx:#2b1206;--gold:#d4b176;--chip:#262219;--bd:#322c22;--warn:#3a3112;--warn-tx:#f3d98a;--sh:0 12px 28px -16px #000;--hero1:#2b2520;--hero2:#1d1915;--hero3:#100d0a;color-scheme:dark}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font:16px/1.5 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;-webkit-font-smoothing:antialiased}
main{max-width:560px;margin:0 auto;padding:14px 16px 120px}
h1,h2{font-family:var(--serif);font-weight:600;letter-spacing:-.01em}
h1{font-size:26px;margin:4px 0 2px;line-height:1.15}h2{font-size:20px;margin:26px 0 10px}
.sub{color:var(--mut);font-size:14px;margin:0 0 12px}
.card{background:var(--card);border:1px solid var(--bd);border-radius:20px;padding:14px;margin:10px 0;box-shadow:var(--sh)}
.row{display:flex;align-items:center;gap:12px}.grow{flex:1;min-width:0}
.em{font-size:28px;width:48px;height:48px;flex:none;display:flex;align-items:center;justify-content:center;border-radius:14px;background:var(--chip);overflow:hidden}
.em img{width:48px!important;height:48px!important;border-radius:14px!important}
.nm{font-weight:600}.pr{color:var(--mut);font-size:14px}
input,select,textarea,button{font:inherit;color:inherit}
label{font-size:13px;color:var(--mut);font-weight:500}
input,select,textarea{width:100%;padding:12px 13px;border:1px solid var(--bd);border-radius:12px;background:var(--bg);margin:4px 0 10px;transition:border-color .15s,box-shadow .15s}
input:focus,select:focus,textarea:focus{outline:0;border-color:var(--gold);box-shadow:0 0 0 3px color-mix(in srgb,var(--gold) 25%,transparent)}
button{border:0;border-radius:14px;padding:13px 18px;background:var(--acc);color:var(--acc-tx);font-weight:600;letter-spacing:.2px;cursor:pointer;box-shadow:0 8px 18px -10px color-mix(in srgb,var(--acc) 90%,#000);transition:transform .12s,box-shadow .2s}
button:active{transform:scale(.98)}
button:focus-visible,a:focus-visible{outline:2px solid var(--gold);outline-offset:2px}
button.alt{background:transparent;color:var(--acc);border:1px solid color-mix(in srgb,var(--acc) 50%,transparent);box-shadow:none}
button.sm{padding:7px 14px;border-radius:12px;font-size:14px}
.qty{display:flex;align-items:center;gap:8px}.qty b{min-width:34px;text-align:center}
.qty button{width:36px;height:36px;padding:0;font-size:20px;border-radius:12px}
.bar{position:fixed;left:0;right:0;bottom:0;background:color-mix(in srgb,var(--card) 90%,transparent);backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);border-top:1px solid var(--bd);padding:10px 16px calc(10px + env(safe-area-inset-bottom,0px))}
.bar .in{max-width:560px;margin:0 auto}
.note{background:var(--warn);color:var(--warn-tx);border-radius:14px;padding:10px 14px;font-size:13px;margin:8px 0}
.tabs{display:flex;gap:8px;margin:10px 0}.tabs button{flex:1;font-size:14px;padding:10px 4px}
.slip{border:2px dashed var(--gold)}.slip table{width:100%;border-collapse:collapse;font-size:14px}
.slip td{padding:4px 0}.slip td:last-child{text-align:right}
.tot{border-top:1px solid var(--bd);font-weight:700}
.badge{font-size:12px;padding:3px 10px;border-radius:99px;background:var(--chip);color:var(--mut);font-weight:600}
.out{opacity:.5}.c{text-align:center}.mut{color:var(--mut);font-size:13px}
svg.qr{width:150px;height:150px;background:#fff;border-radius:10px;padding:6px}
.sw{display:flex;align-items:center;gap:6px;cursor:pointer;font-size:12px}.sw input{display:none}.sw .tr{width:42px;height:24px;border-radius:99px;background:#b33;position:relative;flex:none;transition:.2s}.sw .tr:after{content:"";position:absolute;top:3px;left:3px;width:18px;height:18px;border-radius:50%;background:#fff;transition:.2s}.sw input:checked+.tr{background:var(--pri)}.sw input:checked+.tr:after{left:21px}.sw .sl{width:72px}
.nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:color-mix(in srgb,var(--card) 90%,transparent);backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);border-top:1px solid var(--bd);padding:6px 4px calc(6px + env(safe-area-inset-bottom,0px));z-index:5}
.nav button{flex:1;background:transparent;color:var(--mut);padding:6px 4px;font-size:12px;font-weight:500;border-radius:12px;line-height:1.35;box-shadow:none}.nav button.on{color:var(--pri);font-weight:700}
.bar2{position:fixed;left:16px;right:16px;bottom:calc(66px + env(safe-area-inset-bottom,0px));z-index:4;max-width:528px;margin:0 auto}
.btnlink{display:inline-block;padding:13px 20px;border-radius:14px;background:var(--pri);color:var(--pri-tx);font-weight:600;text-decoration:none}
.top{display:flex;align-items:center;justify-content:space-between;padding:4px 2px 12px}
.logo{font-family:var(--serif);font-size:21px;font-weight:600;letter-spacing:-.01em}
.hero{position:relative;overflow:hidden;border-radius:28px;padding:36px 24px 28px;color:#f7f3ea;background:radial-gradient(120% 90% at 90% 0%,var(--hero1) 0,var(--hero2) 48%,var(--hero3) 100%);box-shadow:0 24px 40px -24px rgba(0,0,0,.6)}
.hero:after{content:"";position:absolute;right:-60px;bottom:-60px;width:220px;height:220px;border-radius:50%;border:1px solid #d4b17644;box-shadow:0 0 0 28px #d4b17612,0 0 0 56px #d4b1760b}
.hero>*{position:relative;z-index:1}
.hero .mark{font-size:30px;letter-spacing:6px;margin-bottom:14px}
.hero h1{font-size:38px;line-height:1.08;margin:0 0 12px;color:#fbf7ee}
.hero .sub{color:#cfdccf;font-size:16px;max-width:330px;margin:0 0 16px}
.hero .chips{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:22px}
.hero .badge{background:#ffffff1c;color:#f7f3ea;padding:6px 12px;font-size:13px;border:1px solid #ffffff22}
.hero .cta{display:flex;flex-wrap:wrap;gap:10px}
.hero button{background:#d4b176;color:#17261c;box-shadow:0 10px 20px -10px #000a;padding:14px 26px}
.hero button.ghost{background:transparent;color:#f7f3ea;border:1px solid #f7f3ea55;box-shadow:none}
@keyframes fadeUp{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}
@keyframes popIn{from{transform:scale(1.18)}to{transform:scale(1)}}
@keyframes slideDown{from{opacity:0;transform:translateY(-10px)}to{opacity:1;transform:none}}
main.enter>*{animation:fadeUp .4s cubic-bezier(.2,.7,.3,1) both}
main.enter>*:nth-child(1){animation-delay:0s}main.enter>*:nth-child(2){animation-delay:.04s}main.enter>*:nth-child(3){animation-delay:.08s}main.enter>*:nth-child(4){animation-delay:.12s}main.enter>*:nth-child(5){animation-delay:.16s}main.enter>*:nth-child(n+6){animation-delay:.2s}
.qty b{display:inline-block;animation:popIn .22s cubic-bezier(.2,.9,.3,1.4)}
.note{animation:slideDown .3s cubic-bezier(.2,.7,.3,1)}
@media(prefers-reduced-motion:reduce){*{transition:none!important;animation:none!important}}
</style>
</head>
<body>
<main id="app"></main>
<div id="splash" style="position:fixed;inset:0;z-index:50;display:flex;align-items:center;justify-content:center;flex-direction:column;background:var(--bg);transition:opacity .4s ease"><div style="font-size:52px">🌱</div><div style="font-family:'Fraunces',Georgia,serif;font-size:22px;font-weight:600;color:var(--pri);margin-top:10px">Deep Roots</div></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcode-generator/1.4.4/qrcode.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
<script>
window.fbAuth={isAdmin:()=>false,email:()=>"",signIn:async()=>{throw 1},reset:async()=>{},out:async()=>{}};
window.__impl={};window.__fbp=new Promise(r=>{window.__fbr=r});
window.claude={use:async n=>{await window.__fbp;return window.__impl[n]||null}};
setTimeout(()=>{if(!window.__impl.db&&!window.__fbErr)window.__fbErr="could not reach Firebase";window.__fbr()},8000);
</script>
<script type="module">
import {initializeApp} from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
import {getFirestore,doc,getDoc,setDoc,updateDoc,deleteDoc,onSnapshot,collection,query,where} from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";
import {getAuth,signInAnonymously,signInWithEmailAndPassword,signOut,onAuthStateChanged,sendPasswordResetEmail} from "https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js";
const firebaseConfig={apiKey:"AIzaSyB9I5YjB9335bSlomq80fY57HcriM8_e2w",authDomain:"deep-roots-8561e.firebaseapp.com",projectId:"deep-roots-8561e",storageBucket:"deep-roots-8561e.firebasestorage.app",messagingSenderId:"447431356505",appId:"1:447431356505:web:4ea09d08ae2f3ca0d00148"};
try{
  const app=initializeApp(firebaseConfig),fs=getFirestore(app),au=getAuth(app);
  await new Promise(r=>{const u=onAuthStateChanged(au,()=>{u();r()})});
  if(!au.currentUser)await signInAnonymously(au);
  const clean=d=>JSON.parse(JSON.stringify(d)),wS=s=>({exists:s.exists(),id:s.id,data:()=>s.data()}),wQ=s=>({docs:s.docs.map(d=>({id:d.id,exists:true,data:()=>d.data()})),size:s.size});
  const col=(c,cons=[])=>({where:(a,o,v)=>col(c,[...cons,where(a,o,v)]),onSnapshot:(cb,eb)=>onSnapshot(cons.length?query(collection(fs,c),...cons):collection(fs,c),s=>cb(wQ(s)),eb)});
  window.__impl.db={doc:p=>({id:p.split("/").pop(),get:async()=>wS(await getDoc(doc(fs,p))),set:d=>setDoc(doc(fs,p),clean(d)),update:d=>updateDoc(doc(fs,p),clean(d)),delete:()=>deleteDoc(doc(fs,p)),onSnapshot:(cb,eb)=>onSnapshot(doc(fs,p),s=>cb(wS(s)),eb)}),collection:c=>col(c)};
  window.__impl.user={isOwner:async()=>!!au.currentUser&&!au.currentUser.isAnonymous};
  Object.assign(window.fbAuth,{uid:()=>au.currentUser&&au.currentUser.uid,isAdmin:()=>!!au.currentUser&&!au.currentUser.isAnonymous,email:()=>(au.currentUser&&au.currentUser.email)||"",signIn:(e,p)=>signInWithEmailAndPassword(au,e,p),reset:e=>sendPasswordResetEmail(au,e),out:async()=>{await signOut(au);await signInAnonymously(au)}});
}catch(e){console.error(e);window.__fbErr=(e&&(e.code||e.message))||"connection error"}
window.__impl.downloads={save:async({filename,data})=>{const b=data instanceof Blob?data:new Blob([data],{type:"text/csv"}),a=document.createElement("a");a.href=URL.createObjectURL(b);a.download=filename;document.body.appendChild(a);a.click();a.remove();return{status:"saved"}}};
window.__fbr();
</script>
<script>
const DEFAULTS=[
{id:"pom",e:"🍎",n:"Pomegranate",p:200,u:"kg",t:"f",se:"Aug–Sep"},
{id:"pap",e:"🍈",n:"Papaya",p:50,u:"kg",t:"f"},
{id:"dra",e:"🐉",n:"Dragon fruit",p:150,u:"kg",t:"f",se:"Jul–Nov"},
{id:"gua",e:"🍐",n:"Guava",p:60,u:"kg",t:"f"},
{id:"mus",e:"🍈",n:"Muskmelon",p:40,u:"kg",t:"f"},
{id:"tom",e:"🍅",n:"Tomato",p:30,u:"kg",t:"v"},
{id:"bri",e:"🍆",n:"Brinjal",p:40,u:"kg",t:"v"},
{id:"chi",e:"🌶️",n:"Chilli",p:60,u:"kg",t:"v"},
{id:"cap",e:"🫑",n:"Capsicum",p:70,u:"kg",t:"v"},
{id:"okr",e:"🥬",n:"Okra (Bhindi)",p:50,u:"kg",t:"v"},
{id:"jam",e:"🍯",n:"Mixed fruit jam",p:180,u:"piece",t:"p"},
{id:"pic",e:"🥒",n:"Mango pickle",p:150,u:"piece",t:"p"},
{id:"squ",e:"🧃",n:"Fruit squash",p:220,u:"piece",t:"p"}];
const $=s=>document.querySelector(s),app=$("#app");
const esc=s=>String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
const ls={get(k,d){try{const v=localStorage.getItem(k);return v?JSON.parse(v):d}catch(e){return d}},set(k,v){try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}}};
let scr="home",at="orders",stock={},af="All",db=null,isOwner=false,shared=false,cfg={price:{},out:{}},orders=[],cart={},me=ls.get("me",null),view="shop",slip=null,adminMode=false;
const thumb=i=>i.img?`<img src="${i.img}" style="width:46px;height:46px;object-fit:cover;border-radius:10px">`:i.e;
const pf=i=>({n:i.n,p:i.p,u:i.u,t:i.t,se:i.se||"",img:i.img||"",soon:!!i.soon,e:i.e,qty:i.qty??null});
const items=incl=>{const m={};DEFAULTS.forEach(i=>m[i.id]={...i,p:cfg.price[i.id]??i.p,se:(cfg.se||{})[i.id]??i.se});Object.keys(prods).forEach(k=>{const v=prods[k];m[k]={...(m[k]||{id:k,e:"🥬",t:"v",u:"kg"}),...(v.f||{}),id:k,del:!!v.del}});return Object.values(m).filter(i=>incl||!i.del).map(i=>({...i,out:!!stock[i.id]}))};
const stepOf=id=>{const i=items().find(y=>y.id===id);if(!i)return 1;if(i.u==="kg")return .25;if(i.u==="g")return 50;return 1};
function lowStockNote(its){const low=its.filter(i=>i.qty!=null&&i.qty<=5&&i.qty>0),out2=its.filter(i=>i.qty!=null&&i.qty<=0);if(!low.length&&!out2.length)return"";return `<div class="note">⚠️ ${[out2.length?out2.length+" item(s) out of stock":"",low.length?low.length+" item(s) running low":""].filter(Boolean).join(" · ")}</div>`}
function emptyState(emoji,text){return `<div class="card c" style="padding:34px 16px"><div style="font-size:40px;opacity:.5">${emoji}</div><p class="sub" style="margin-top:8px">${text}</p></div>`}
function guestBanner(){return me&&me.guest?`<div class="note" style="display:flex;justify-content:space-between;align-items:center;gap:10px"><span>🙂 Shopping as guest</span><button class="sm" id="gaMake" style="padding:6px 12px">Create account</button></div>`:""}
function toast(m,ok){const n=document.createElement("div");n.className="note";n.textContent=m;n.style.cssText="position:fixed;top:calc(10px + env(safe-area-inset-top,0px));left:14px;right:14px;z-index:30;box-shadow:0 8px 20px -6px #0005"+(ok?";background:var(--pri);color:var(--pri-tx)":"");document.body.appendChild(n);setTimeout(()=>n.remove(),ok?2000:6000)}
function rr(){if(form||(adminMode&&(at==="items"||at==="sales")))return;const a=document.activeElement;if(a&&app.contains(a)&&/INPUT|SELECT|TEXTAREA/.test(a.tagName))return;render()}
const ymd=t=>{const d=new Date(t),p=n=>String(n).padStart(2,"0");return d.getFullYear()+"-"+p(d.getMonth()+1)+"-"+p(d.getDate())};let sd=ymd(Date.now());
const fq=(q,u)=>u==="kg"?(q<1?Math.round(q*1000)+" g":(+q.toFixed(2))+" kg"):q+" "+u;
const live=o=>(o.status||"New")!=="Cancelled";
const areas=()=>Array.isArray(S().areaList)?S().areaList.map(a=>({n:a.n,f:Number(a.f)||0,m:Number(a.m)||0,fr:Number(a.fr)||0})):String(S().areas||"").split("\n").map(l=>l.split(/[=:]/)).filter(a=>a[0].trim()).map(a=>({n:a[0].trim(),f:Number(a[1])||0,m:0,fr:0}));
const feeNow=t=>{const a=areas().find(x=>x.n===area);if(a)return a.fr>0&&t>=a.fr?0:a.f;return Number(S().free)>0&&t>=Number(S().free)?0:(Number(S().fee)||0)};
function mergeExps(ex,xd){const lx=ls.get("exps",{}),ld=ls.get("expd",{});Object.keys(lx).forEach(k=>{if(!ex[k])ex[k]=lx[k]});Object.keys(ld).forEach(k=>xd[k]=1);exps=Object.values(ex).filter(e=>!xd[e.eid])}
async function saveExp(note,amt,date){const ts=Date.now(),eid="x"+ts.toString(36),d={type:"exp",eid,ts,date,note,amt},lx=ls.get("exps",{});lx[eid]=d;ls.set("exps",lx);exps.push(d);if(shared){try{await db.doc("shop/exp_"+eid).set(d);toast("Expense saved ✓",1)}catch(e){toast("Saved on this phone only. Server refused: "+((e&&(e.code||e.message))||"error"))}}else toast("Expense saved ✓",1);render()}
async function delExp(eid){const ld=ls.get("expd",{});ld[eid]=1;ls.set("expd",ld);exps=exps.filter(e=>e.eid!==eid);if(shared){try{await db.doc("shop/expdel_"+eid).set({type:"expdel",eid,ts:Date.now()})}catch(e){}}render()}
function csvOf(m){const q=v=>'"'+String(v??"").replace(/"/g,'""')+'"',r=[["Date","Order","Customer","Phone","Items","Total","Paid","Status"].map(q).join(",")];
  orders.filter(o=>ymd(o.ts).slice(0,7)===m).sort((a,b)=>a.ts-b.ts).forEach(o=>r.push([ymd(o.ts),o.id,o.name,o.phone,o.items.map(i=>i.n+" "+fq(i.q,i.u)).join("; "),o.total,o.paid?"Yes":"No",o.status||"New"].map(q).join(",")));
  r.push("");r.push(["Expense date","Note","Amount"].map(q).join(","));exps.filter(e=>String(e.date).slice(0,7)===m).forEach(e=>r.push([e.date,e.note,e.amt].map(q).join(",")));return r.join("\n")}
function chartSvg(keys,vals){
  if(!keys.length)return `<p class="sub">No data this month.</p>`;
  const max=Math.max(...vals,1),bw=22,gap=12,W=Math.max(keys.length*(bw+gap)+gap,260),H=132,top=14,base=H-24;
  const bars=keys.map((d,i)=>{const h=Math.max(2,Math.round((vals[i]/max)*(base-top)));const x=gap+i*(bw+gap),y=base-h;
    return `<rect x="${x}" y="${y}" width="${bw}" height="${h}" rx="5" fill="var(--acc)"/><text x="${x+bw/2}" y="${H-6}" font-size="9" fill="var(--mut)" text-anchor="middle">${Number(d.slice(8))}</text>`}).join("");
  return `<svg viewBox="0 0 ${W} ${H}" width="100%" height="${H}" preserveAspectRatio="xMinYMid meet" style="display:block;overflow:visible">${bars}</svg>`;
}
function salesHtml(){
  const sum=a=>a.reduce((t,o)=>t+(o.total||0),0),pd=a=>a.filter(o=>o.paid),m=sd.slice(0,7);
  const dayO=orders.filter(o=>live(o)&&ymd(o.ts)===sd),monO=orders.filter(o=>live(o)&&ymd(o.ts).slice(0,7)===m),monE=exps.filter(e=>String(e.date).slice(0,7)===m).sort((a,b)=>String(b.date).localeCompare(String(a.date)));
  const exT=monE.reduce((t,e)=>t+(Number(e.amt)||0),0),days={};monO.forEach(o=>{const d=ymd(o.ts);(days[d]=days[d]||[]).push(o)});
  const mn=new Date(sd+"T12:00:00").toLocaleDateString("en-IN",{month:"long",year:"numeric"}),box=(a,b)=>`<div class="grow">${a}<br><b>${b}</b></div>`;
  return `<h2>📅 Pick a date</h2><div class="card"><input type="date" id="sd" value="${sd}" max="${ymd(Date.now())}"></div>
  <div class="card"><div class="nm">${dstr(sd+"T12:00:00")}</div><div class="row" style="margin-top:6px">${box("Orders",dayO.length)}${box("Sales",money(sum(dayO)))}${box("Received",money(sum(pd(dayO))))}</div></div>
  ${dayO.map(o=>`<div class="card"><div class="row"><div class="grow"><div class="nm">${esc(o.name)} · ${esc(o.phone)}</div><div class="mut">${o.items.map(i=>esc(i.n)+" "+fq(i.q,i.u)).join(", ")}</div><div class="mut">${esc(o.status||"New")} · ${o.paid?"Paid":"Not paid"}</div></div><b>${money(o.total)}</b></div></div>`).join("")||emptyState("📅","No orders on this date.")}
  <h2>?
