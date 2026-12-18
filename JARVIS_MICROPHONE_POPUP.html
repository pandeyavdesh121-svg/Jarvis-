<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>JARVIS</title>
<meta name="claude:search" content="A voice-only JARVIS assistant in the style of Iron Man. Say Hey Jarvis to wake it, then speak commands like the time, jokes, math, web search or opening sites. Features an animated arc reactor that reacts to listening and speaking.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Rajdhani:wght@400;600&family=Orbitron:wght@500;800&display=swap">
<style>
:root{--bg:#04090f;--ink:#d8f6ff;--cy:#4fdcff;--gd:#ffb84a;--dim:#5b7d8a;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#04090f}}
*{box-sizing:border-box}
html,body{height:100%;margin:0;background:var(--bg);color:var(--ink);font-family:'Rajdhani',system-ui,sans-serif;overflow:hidden}
canvas{position:fixed;inset:0;width:100%;height:100%}
#ui{position:fixed;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:space-between;padding:calc(28px + env(safe-area-inset-top,0px)) 20px calc(32px + env(safe-area-inset-bottom,0px));text-align:center;pointer-events:none}
h1{font:800 22px 'Orbitron',sans-serif;letter-spacing:.5em;margin:0;color:var(--cy);text-indent:.5em}
#state{font-size:15px;color:var(--dim);letter-spacing:.12em;margin-top:6px}
#said{font-size:20px;min-height:28px;color:var(--gd)}
#reply{font-size:24px;font-weight:600;max-width:640px;min-height:64px;line-height:1.25}
#boot{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;background:rgba(1,7,18,.88);backdrop-filter:blur(12px);z-index:5;text-align:center;padding:24px}
#permissionCard{width:min(100%,390px);padding:30px 24px 26px;border:1px solid rgba(79,220,255,.45);border-radius:22px;background:linear-gradient(145deg,rgba(8,28,55,.97),rgba(3,10,24,.98));box-shadow:0 0 45px rgba(0,126,255,.2),inset 0 0 24px rgba(0,126,255,.07)}
#micIcon{width:72px;height:72px;margin:0 auto 18px;border:1px solid rgba(79,220,255,.65);border-radius:50%;display:grid;place-items:center;color:var(--cy);font-size:34px;box-shadow:0 0 25px rgba(79,220,255,.22)}
#permissionCard b{display:block;font:800 23px 'Orbitron',sans-serif;color:var(--cy);letter-spacing:.08em;margin-bottom:12px}
#permissionCard p{color:#b5d2e5;font-size:17px;line-height:1.45;margin:0 0 22px}
#allowMic{width:100%;border:0;border-radius:10px;padding:14px 18px;background:linear-gradient(90deg,#087bff,#22cfff);color:#001326;font:800 15px 'Orbitron',sans-serif;letter-spacing:.08em;cursor:pointer;box-shadow:0 0 22px rgba(0,145,255,.25)}
#allowMic:active{transform:scale(.98)}
#bootText{display:block;color:var(--dim);font-size:12px;margin-top:15px;letter-spacing:.12em}
#warn{display:block;color:var(--gd);font-size:13px;margin-top:10px}
#boot:focus-visible{outline:2px solid var(--gd);outline-offset:-8px}
.hide{display:none!important}
</style>
</head>
<body>
<canvas id="c"></canvas>
<div id="ui">
  <div><h1>JARVIS</h1><div id="state">OFFLINE</div></div>
  <div><div id="said"></div><div id="reply"></div></div>
</div>
<div id="boot">
  <div id="permissionCard">
    <div id="micIcon">🎙</div>
    <b>MICROPHONE ACCESS</b>
    <p>JARVIS needs microphone permission to hear your voice and respond to “Hey Jarvis”.</p>
    <button id="allowMic" type="button">ALLOW MICROPHONE</button>
    <span id="bootText">Your browser will ask for permission next.</span>
    <span id="warn">Microphone is used only for voice commands.</span>
  </div>
</div>
<script>
(function(){
var SR=window.SpeechRecognition||window.webkitSpeechRecognition,syn=window.speechSynthesis;
var $=function(i){return document.getElementById(i)};
var state='off',active=false,activeUntil=0,rec=null,voice=null,on=false,pending=null,welcomed=false,level=0,target=0,restartTimer=null;

/* ---------- voice ---------- */
function pickVoice(){
  var v=syn.getVoices(),best=null;
  var pref=[/Daniel/i,/Google UK English Male/i,/Arthur/i,/Oliver/i,/en-GB.*(male)/i,/en[-_]GB/i,/Alex/i,/en[-_]US/i,/^en/i];
  for(var i=0;i<pref.length&&!best;i++)best=v.filter(function(x){return pref[i].test(x.name+' '+x.lang)})[0];
  voice=best||v[0]||null;
}
if(syn){pickVoice();syn.onvoiceschanged=pickVoice}
function say(t,cb){
  $('reply').textContent=t;
  if(!syn){cb&&cb();return}
  try{rec&&rec.abort()}catch(e){}
  syn.cancel();
  var u=new SpeechSynthesisUtterance(t);
  if(voice)u.voice=voice;u.lang=voice?voice.lang:'en-GB';u.rate=.96;u.pitch=.72;u.volume=1;
  u.onstart=function(){set('speaking');target=1};
  var done=function(){target=0;set(active?'listening':'standby');cb&&cb();listen()};
  u.onend=done;u.onerror=function(e){if(e.error==='not-allowed'){pending=function(){say(t,cb)};$('state').textContent='TAP ANYWHERE ONCE TO ENABLE MY VOICE'}done()};
  syn.speak(u);
}
function set(s){state=s;$('state').textContent={off:'OFFLINE',standby:'STANDBY \u2013 SAY \u201CHEY JARVIS\u201D',listening:'LISTENING',speaking:'SPEAKING',thinking:'PROCESSING'}[s]||s}

/* ---------- listening ---------- */
function listen(){
  if(!SR||!on||state==='speaking'||rec)return;
  rec=new SR();rec.lang='en-IN';rec.continuous=true;rec.interimResults=false;
  rec.onresult=function(e){
    for(var i=e.resultIndex;i<e.results.length;i++){
      if(e.results[i].isFinal){var t=e.results[i][0].transcript.trim();if(t)heard(t)}
    }
  };
  rec.onend=function(){rec=null;if(on&&state!=='speaking'){clearTimeout(restartTimer);restartTimer=setTimeout(listen,450)}};
  rec.onerror=function(e){
    if(e.error==='not-allowed'||e.error==='service-not-allowed'){
      on=false;set('off');$('reply').textContent='Microphone permission denied. Allow microphone access in Chrome site settings, then reload.';
      $('boot').classList.remove('hide');$('bootText').textContent='TAP TO TRY AGAIN';
    }
  };
  try{rec.start()}catch(e){rec=null;clearTimeout(restartTimer);restartTimer=setTimeout(listen,700)}
}
function heard(t){
  var low=t.toLowerCase().replace(/[.,!?]/g,'');
  $('said').textContent='\u201C'+t+'\u201D';
  var m=low.match(/\b(?:(?:hey|hi|ok|okay)\s+)?(jarvis|jarvas|jarvus|travis)\b\s*(.*)$/);
  if(m){
    var rest=(m[2]||'').trim();
    active=true;activeUntil=Date.now()+9000;
    if(!welcomed){welcomed=true;return window.welcome()}
    if(rest)return run(rest);
    set('listening');target=.6;return say('Yes, sir?');
  }
  if(active&&Date.now()<activeUntil)run(low);
}

/* ---------- brain ---------- */
function open(u){try{window.open(u,'_blank','noopener')}catch(e){}}
var jokes=['I would tell you a UDP joke, sir, but you might not get it.','Why do programmers prefer dark mode? Because light attracts bugs.','I tried to write a joke about infinity, but it never ends.','Sir, I am not saying I am indispensable, but your suit has not once made coffee.'];
function run(c){
  set('thinking');active=false;var r,m;
  var go=function(t,cb){say(t,cb)};
  if(/\b(stop|sleep|standby|go to sleep|that.s all|dismiss)\b/.test(c))return go('Very good, sir. Standing by.');
  if(/\btime\b/.test(c))return go('It is '+new Date().toLocaleTimeString([], {hour:'numeric',minute:'2-digit'})+', sir.');
  if(/\b(date|day is it|today)\b/.test(c))return go('Today is '+new Date().toLocaleDateString([], {weekday:'long',month:'long',day:'numeric',year:'numeric'})+'.');
  if(/\bjoke\b/.test(c))return go(jokes[Math.floor(Math.random()*jokes.length)]);
  if(/who are you|your name|what are you/.test(c))return go('I am JARVIS, your personal assistant. Just a rather very intelligent system, sir.');
  if(/how are you/.test(c))return go('All systems nominal, sir. Thank you for asking.');
  if(/\b(hello|hi|hey)\b/.test(c)&&c.length<14)return go('At your service, sir.');
  if(/thank/.test(c))return go('Always a pleasure, sir.');
  if(m=c.match(/(?:play|youtube)\s+(.+)/)){go('Playing '+m[1]+' on YouTube.');return open('https://www.youtube.com/results?search_query='+encodeURIComponent(m[1]))}
  if(m=c.match(/open\s+(youtube|google|gmail|maps|instagram|twitter|github|netflix|whatsapp|spotify)/)){
    var sites={youtube:'youtube.com',google:'google.com',gmail:'mail.google.com',maps:'maps.google.com',instagram:'instagram.com',twitter:'x.com',github:'github.com',netflix:'netflix.com',whatsapp:'web.whatsapp.com',spotify:'open.spotify.com'};
    go('Opening '+m[1]+', sir.');return open('https://'+sites[m[1]]);
  }
  if(m=c.match(/(?:search|google|look up|find)(?: for)?\s+(.+)/)){go('Searching for '+m[1]+'.');return open('https://www.google.com/search?q='+encodeURIComponent(m[1]))}
  var q=c.replace(/what is|what's|calculate|compute/g,'').replace(/plus/g,'+').replace(/minus/g,'-').replace(/(multiplied by|times|into| x )/g,'*').replace(/(divided by|over)/g,'/').replace(/\bpoint\b/g,'.').replace(/to the power of/g,'**').trim();
  if(/^[\d\s+\-*/().%]+$/.test(q)&&/\d\s*(\*\*|[+\-*/%])\s*\d/.test(q)){
    try{r=Function('"use strict";return ('+q+')')();if(isFinite(r))return go('That comes to '+Math.round(r*1e6)/1e6+', sir.')}catch(e){}
  }
  go('My apologies, sir. I can tell the time, do math, play videos, open sites, search the web, or tell a joke.');
}

/* ---------- boot ---------- */
async function start(){
  if(on)return;
  if(!SR){$('bootText').textContent='UNSUPPORTED BROWSER';$('warn').textContent='Open this page in Google Chrome on Android.';$('reply').textContent='Voice recognition is not supported in this browser.';return;}
  if(!navigator.mediaDevices||!navigator.mediaDevices.getUserMedia){
    $('warn').textContent='Microphone permission requires HTTPS. Open this page in Chrome using a secure connection.';
    return;
  }
  $('allowMic').disabled=true;$('allowMic').textContent='REQUESTING ACCESS…';
  $('bootText').textContent='Please choose “Allow” in the browser popup.';
  try{
    var stream=await navigator.mediaDevices.getUserMedia({audio:true});
    stream.getTracks().forEach(function(track){track.stop()});
    on=true;$('boot').classList.add('hide');$('warn').textContent='';
    var h=new Date().getHours(),g=h<12?'Good morning':h<18?'Good afternoon':'Good evening';
    set('standby');$('reply').textContent='Microphone ready. Say “Hey Jarvis”.';
    window.welcome=function(){active=true;activeUntil=Date.now()+12000;set('speaking');target=1;say(g+', sir. Welcome back. JARVIS online and all systems are operational. How may I assist you?')};
    listen();
  }catch(err){
    $('allowMic').disabled=false;$('allowMic').textContent='TRY AGAIN';
    $('bootText').textContent='Microphone permission was not granted.';
    $('warn').textContent='Allow microphone access in your browser site settings, then try again.';
  }
}
function unlock(){if(pending){var p=pending;pending=null;p()}}
$('allowMic').addEventListener('click',start);

addEventListener('pointerdown',unlock);addEventListener('keydown',unlock);
if(!SR)$('warn').textContent='Voice recognition needs Google Chrome on Android.';

/* ---------- blue particle-ring animation ---------- */
var cv=$('c'),x=cv.getContext('2d'),W,H,dpr;
function size(){dpr=Math.min(devicePixelRatio||1,2);W=cv.width=innerWidth*dpr;H=cv.height=innerHeight*dpr}
addEventListener('resize',size);size();
var still=matchMedia('(prefers-reduced-motion:reduce)').matches;
var particles=[];
var particleCount=1650;
for(var pi=0;pi<particleCount;pi++){
  var a=Math.random()*Math.PI*2;
  particles.push({a:a,rad:(Math.random()*2-1),speed:(.035+Math.random()*.12)*(Math.random()<.5?-1:1),size:.45+Math.random()*1.35,alpha:.22+Math.random()*.72,phase:Math.random()*Math.PI*2,band:Math.random()});
}
function frame(t){
  var s=t/1000;level+=(target-level)*.06;
  var speaking=state==='speaking';
  var energy=speaking?.5+.5*Math.sin(s*10)*Math.sin(s*4.3):state==='listening'?.22:.08;
  var motion=still?0:1;
  var R=Math.min(W,H)*.285;
  var pulse=1+energy*.035*Math.sin(s*3.2);
  x.setTransform(1,0,0,1,0,0);x.clearRect(0,0,W,H);
  /* soft blue atmospheric glow */
  var bg=x.createRadialGradient(W/2,H/2,R*.08,W/2,H/2,R*2.0);
  bg.addColorStop(0,'rgba(0,105,255,'+(.12+energy*.12)+')');
  bg.addColorStop(.42,'rgba(0,48,160,.055)');
  bg.addColorStop(1,'rgba(0,0,0,0)');
  x.fillStyle=bg;x.fillRect(0,0,W,H);
  x.save();x.translate(W/2,H/2);x.scale(pulse,pulse);
  /* wide soft halo behind the particles */
  x.save();x.globalCompositeOperation='lighter';x.shadowColor='#087bff';x.shadowBlur=R*.22;
  x.strokeStyle='rgba(0,105,255,.16)';x.lineWidth=R*.22;x.beginPath();x.arc(0,0,R,0,Math.PI*2);x.stroke();x.restore();
  /* dense, flowing blue particles in a hollow donut */
  x.save();x.globalCompositeOperation='lighter';
  for(var i=0;i<particles.length;i++){
    var p=particles[i];
    p.a+=p.speed*.004*motion*(1+energy*1.8);
    var wave=Math.sin(p.a*5+s*1.7+p.phase)*R*.018;
    var ripple=Math.sin(p.a*13-s*2.4+p.phase)*R*.009;
    var rr=R+(p.rad*R*.31)+wave+ripple;
    var px=Math.cos(p.a)*rr,py=Math.sin(p.a)*rr;
    var twinkle=.55+.45*Math.sin(s*2.5+p.phase);
    var alpha=p.alpha*twinkle*(.72+energy*.45);
    var radius=p.size*dpr*(.7+energy*.3);
    x.fillStyle='rgba('+(70+Math.floor(55*twinkle))+','+(155+Math.floor(65*twinkle))+',255,'+alpha+')';
    x.beginPath();x.arc(px,py,radius,0,Math.PI*2);x.fill();
  }
  x.restore();
  /* electric-blue outer and inner edges */
  x.save();x.globalCompositeOperation='lighter';
  for(var edge=0;edge<2;edge++){
    var er=edge===0?R*.69:R*1.31;
    x.beginPath();
    for(var j=0;j<=240;j++){
      var ang=j/240*Math.PI*2;
      var jag=Math.sin(ang*37+s*5)*R*.006+Math.sin(ang*83-s*8)*R*.003;
      var rad=er+jag*(edge===0?1:.8);
      var xx=Math.cos(ang)*rad,yy=Math.sin(ang)*rad;
      if(j===0)x.moveTo(xx,yy);else x.lineTo(xx,yy);
    }
    x.closePath();x.strokeStyle=edge===0?'rgba(80,175,255,.78)':'rgba(30,125,255,.62)';
    x.lineWidth=(edge===0?1.35:1.1)*dpr;x.shadowColor='#168aff';x.shadowBlur=13*dpr;x.stroke();
  }
  x.restore();
  /* tiny bright sparks travelling around the ring */
  for(var z=0;z<24;z++){
    var sa=s*(.22+z*.001)+(z/24)*Math.PI*2;
    var sr=R+Math.sin(sa*7+s)*R*.08;
    x.fillStyle='rgba(190,225,255,'+(.25+.65*Math.abs(Math.sin(s*3+z)))+')';
    x.shadowColor='#48aaff';x.shadowBlur=9*dpr;
    x.beginPath();x.arc(Math.cos(sa)*sr,Math.sin(sa)*sr,1.1*dpr,0,Math.PI*2);x.fill();
  }
  x.restore();x.globalAlpha=1;x.shadowBlur=0;
  requestAnimationFrame(frame);
}
requestAnimationFrame(frame);
setInterval(function(){if(on&&(state==='standby'||state==='listening')){target=state==='listening'?.5:.12}},300);
setInterval(function(){if(active&&Date.now()>activeUntil){active=false;if(state==='listening')set('standby')}},500);
})();
</script>
</body>
</html>
