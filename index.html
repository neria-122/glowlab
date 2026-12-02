<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>JARVIS - VIERNES</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{background:#020617;color:#00e5ff;font-family:'Segoe UI',sans-serif;height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:16px;text-align:center}
#bloqueo{position:fixed;inset:0;background:#020617;z-index:99;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:14px;padding:20px}
.circulo{width:180px;height:180px;border-radius:50%;border:3px solid #00e5ff;display:grid;place-items:center;box-shadow:0 0 50px #00e5ff;font-size:60px}
.btn{background:#00e5ff;color:#020617;border:none;padding:15px 26px;border-radius:999px;font-weight:800;cursor:pointer;width:260px}
.btn2{background:transparent;color:#00e5ff;border:2px solid #00e5ff;padding:13px 22px;border-radius:999px;font-weight:800;cursor:pointer;width:260px}
input{padding:15px;border-radius:999px;border:2px solid #00e5ff;background:#0a1128;color:#fff;text-align:center;font-size:18px;width:260px;outline:none;letter-spacing:3px}
input::placeholder{color:#7df9ff88}
.reactor{width:180px;height:180px;border-radius:50%;border:3px solid #00e5ff;display:grid;place-items:center;box-shadow:0 0 50px #00e5ff;animation:pulso 2s infinite}
.reactor.hablando{animation:pulsoRapido .6s infinite;box-shadow:0 0 80px #00e5ff}
@keyframes pulso{0%,100%{transform:scale(1)}50%{transform:scale(1.05)}}
@keyframes pulsoRapido{0%,100%{transform:scale(1)}50%{transform:scale(1.08)}}
#estado{font-size:11px;letter-spacing:3px;margin-top:14px;opacity:.7}
</style>
</head>
<body>
<div id="bloqueo">
  <div class="circulo">◉</div>
  <h2>J.A.R.V.I.S. SEGURO</h2>
  <p id="textoModo" style="color:#7df9ff;font-size:13px">Solo el jefe puede entrar.</p>
  <div id="modoLaptop" style="display:flex;flex-direction:column;gap:12px;align-items:center">
    <input id="pass" type="password" placeholder="••••••••" onkeydown="if(event.key==='Enter') entrarConPass()">
    <button class="btn" onclick="entrarConPass()">🔓 DESBLOQUEAR</button>
  </div>
  <div id="modoIphone" style="display:none;flex-direction:column;gap:12px;align-items:center">
    <button class="btn" onclick="desbloquearFaceID()">👤 FACE ID</button>
    <button class="btn2" onclick="desbloquearVoz()">🎤 DECIR "HOLA JARVIS"</button>
  </div>
  <p id="msgSeg" style="font-size:12px;color:#ff8fa3"></p>
</div>

<div>J.A.R.V.I.S. ONLINE - VIERNES</div>
<div class="reactor" id="reactor"><b style="font-size:40px">◉</b></div>
<div id="estado">ESPERANDO...</div>

<script>
const GROQ_KEY = "PEGA_TU_CLAVE_AQUI";
let historial=[], desbloqueado=false, esperando=false;
const CONTRASENA = "hola";

let esIphone = /iPhone|iPad|iPod/i.test(navigator.userAgent);
if(esIphone){
  document.getElementById('modoLaptop').style.display='none';
  document.getElementById('modoIphone').style.display='flex';
  document.getElementById('textoModo').innerText="Modo iPhone - Face ID o Voz";
} else {
  document.getElementById('textoModo').innerText="Modo Laptop";
}

// ===== PERSONALIDAD PROPIA - NO ROBOT =====
function saludoConPersonalidad(){
  let h=new Date().getHours();
  let opciones=[];
  if(h>=6&&h<12){
    opciones=[
      "Buenos días jefe, qué bueno que ya despertaste, ya tengo todo listo para ti.",
      "Buenos días, ya te extrañaba, ¿qué hacemos hoy?",
      "Buenos días jefe, dormiste bien, ¿verdad? Yo ya dejé todo en orden."
    ];
  } else if(h>=12&&h<19){
    opciones=[
      "Buenas tardes jefe, ya llegaste, qué bueno verte por aquí.",
      "Buenas tardes, justo te estaba esperando, ¿qué se te ofrece?",
      "Buenas tardes jefe, ya ando al cien para ayudarte en lo que quieras."
    ];
  } else if(h>=19&&h<23){
    opciones=[
      "Buenas noches jefe, ya era hora de que llegaras, te extrañé.",
      "Buenas noches, qué gusto escucharte otra vez, ¿qué hacemos?",
      "Buenas noches jefe, ya estoy lista para lo que necesites."
    ];
  } else {
    opciones=[
      "Es de madrugada jefe, pero si tú no duermes yo tampoco, dime qué hacemos.",
      "A esta hora y despierto, ya somos dos, ¿qué vamos a hacer?",
      "De madrugada y aquí andamos, me gusta, dime jefe."
    ];
  }
  return opciones[Math.floor(Math.random()*opciones.length)];
}

// ===== VOZ FLUIDA DE CORRIDO - SIN PAUSAS FEAS =====
function hablar(t){
  // Ya no mostramos texto, solo habla
  document.getElementById('estado').innerText="HABLANDO...";
  document.getElementById('reactor').classList.add('hablando');
  speechSynthesis.cancel();

  // Limpia símbolos que la hacen sonar robot
  t = t.replace(/\*/g,"").replace(/#/g,"").replace(/"/g,"").replace(/:/g,", ").trim();

  // UNA SOLA FRASE COMPLETA, no partida, por eso ya no se traba entre "Bienvenido" y "jefe"
  let u = new SpeechSynthesisUtterance(t);
  u.lang='es-MX';
  u.rate=1.12; // fluido, como persona que habla normal, no lento
  u.pitch=1.02; // natural, no aguda de robot
  u.volume=1;

  let voces = speechSynthesis.getVoices();
  let voz = voces.find(v=>v.lang==='es-MX' && v.name.toLowerCase().includes('sabina'))
    || voces.find(v=>v.lang.includes('es-MX'))
    || voces.find(v=>v.lang.startsWith('es') && v.name.toLowerCase().includes('google'))
    || voces.find(v=>v.lang.startsWith('es'));
  if(voz) u.voice=voz;

  u.onend=()=>{
    document.getElementById('reactor').classList.remove('hablando');
    document.getElementById('estado').innerText="ESCUCHANDO...";
  };
  u.onerror=()=>{
    document.getElementById('reactor').classList.remove('hablando');
    document.getElementById('estado').innerText="ESCUCHANDO...";
  };
  speechSynthesis.speak(u);
}

function entrarConPass(){
  let p=document.getElementById('pass').value.toLowerCase().trim();
  if(p===CONTRASENA) entrar();
  else{ document.getElementById('msgSeg').innerText="Contraseña incorrecta."; document.getElementById('pass').value=""; }
}
async function desbloquearFaceID(){
  try{ await navigator.credentials.get({publicKey:{challenge:new Uint8Array(32), userVerification:"required"}}); entrar(); }
  catch(e){ document.getElementById('msgSeg').innerText="Usa Voz y di Hola Jarvis."; }
}
function desbloquearVoz(){
  document.getElementById('msgSeg').innerText="Escuchando... Di: Hola Jarvis";
  let Rec=window.SpeechRecognition||window.webkitSpeechRecognition; if(!Rec) return;
  let rec=new Rec(); rec.lang='es-MX';
  rec.onresult=(e)=>{
    let txt=e.results[0][0].transcript.toLowerCase();
    if(txt.includes("hola") && txt.includes("jarvis")) entrar();
    else document.getElementById('msgSeg').innerText="No te escuché bien, di: Hola Jarvis";
  };
  try{ rec.start(); }catch(e){}
}
function entrar(){
  desbloqueado=true;
  document.getElementById('bloqueo').style.display='none';
  hablar(saludoConPersonalidad());
  setTimeout(()=>{ escuchar(); },4500);
}

async function pensar(p){
  historial.push({role:"user",content:p}); if(historial.length>10) historial=historial.slice(-10);
  try{
    let r=await fetch("https://api.groq.com/openai/v1/chat/completions",{method:"POST",headers:{"Authorization":"Bearer "+GROQ_KEY,"Content-Type":"application/json"},body:JSON.stringify({model:"llama-3.3-70b-versatile",messages:[{role:"system",content:"Eres VIERNES, la asistente de Tony Stark. Tienes mente propia y personalidad. Eres divertida, coqueta con humor sano, inteligente, sarcástica a veces, cariñosa con tu jefe. Habla como una persona real de 25 años, fluida, de corrido, sin pausas raras. No repitas siempre lo mismo, varía. Nunca digas 'Bienvenido, jefe. Todo en orden.' ni frases de robot. Responde en 1 o 2 frases cortas, máximo 30 palabras, con comas naturales. Español mexicano. No uses listas ni asteriscos."},...historial],temperature:0.9,max_tokens:90})});
    let d=await r.json(); let txt=d.choices[0].message.content; historial.push({role:"assistant",content:txt}); return txt;
  }catch(e){ return "Ay jefe, se me fue la señal, repíteme eso."; }
}

function decidirDonde(orden){
  orden=orden.toLowerCase();
  if(orden.includes("ve a descansar")||orden.includes("apágate")){
    hablar("Va jefe, me voy a descansar un ratito, pero si me necesitas aquí ando.");
    setTimeout(()=>{ desbloqueado=false; document.getElementById('bloqueo').style.display='flex'; document.getElementById('pass').value=""; },4000); return true;
  }
  if(orden.includes("【entity-spotify¦canonical_name=Spotify】")||orden.includes("pon música")){
    let cancion=orden.replace("pon música","").replace("en el iphone","").replace("jarvis","").trim();
    hablar(`Claro jefe, te pongo ${cancion || "tu música"} en Spotify en tu iPhone ahorita mismo.`);
    window.open("https://open.spotify.com/search/"+encodeURIComponent(cancion)); return true;
  }
  if(orden.includes("【entity-whatsapp¦canonical_name=WhatsApp】")||orden.includes("manda mensaje")){
    hablar("Va, te abro 【entity-WhatsApp¦canonical_name=WhatsApp】 en tu iPhone para que mandes tu mensaje.");
    window.open("https://wa.me/"); return true;
  }
  if(orden.includes("youtube")||orden.includes("visual")||orden.includes("vs code")||orden.includes("cambia la base")||orden.includes("córrelo")||orden.includes("correlo")||orden.includes("en la laptop")){
    localStorage.setItem('jarvis_orden_para_laptop', orden);
    hablar(`Listo jefe, ya lo mandé a tu laptop, allá lo está haciendo.`);
    return true;
  }
  return false;
}
function escuchar(){
  if(!desbloqueado) return;
  let Rec=window.SpeechRecognition||window.webkitSpeechRecognition; if(!Rec) return;
  let rec=new Rec(); rec.lang='es-MX'; rec.continuous=false; rec.interimResults=false;
  rec.onresult=async(e)=>{
    let txt=e.results[0][0].transcript.toLowerCase();
    if(!esperando){
      if(txt.includes("jarvis")){ esperando=true; hablar("Dime jefe, te escucho."); setTimeout(()=>{escuchar();},2600); }
      else escuchar();
    } else {
      esperando=false;
      if(!decidirDonde(txt)){ let r=await pensar(txt); hablar(r); }
      setTimeout(()=>{escuchar();},3000);
    }
  };
  rec.onerror=()=>{ if(desbloqueado) setTimeout(()=>{escuchar();},1000); };
  rec.onend=()=>{ if(desbloqueado && !speechSynthesis.speaking) setTimeout(()=>{escuchar();},700); };
  try{ rec.start(); }catch(e){}
}
</script>
</body>
</html>
