This is a selfie of me. I want an honest, specific and kind audit of how I look in THIS photo, shown as an animated face-scan app.
Work like three people in one: a portrait photographer, a grooming stylist and a skin-care consultant.

RULES
- Judge only what you can see in this photo. Say what the photo hides (glasses, hat, angle, light, low resolution).
- Do not guess my age, health, origin or anything medical. No surgery, no injections, no medication.
- Separate what I can change this week (grooming, light, angle, expression, skin care) from what is simply my face.
- Scores are your opinion of this one photo, 1 to 10 with one decimal. Do not flatter me and do not insult me.

STEP 1 - THE AUDIT (work it out, do not print it as a long text)
- map: four scores with one short line each (under 12 words), in this order: Symmetry, Eye area, Bone structure, Skin.
- six: six scores, in this order: Symmetry, Proportions, Bone structure, Eye area, Skin, Grooming.
- strengths: the 3 best things, each under 8 words.
- weaknesses: the 3 weakest things, each under 8 words.
- notes: Best feature (2 sentences), Quick win (2 sentences), Photo limits (1 sentence).
- fixes: 5 actions, biggest effect first, each under 10 words, all doable without a doctor.
- overall: one score out of 10 for this photo. verdict: 4 words or fewer.
- photo: the width and height of my photo in pixels (the ratio is what matters).
- outline: 16 points around the edge of my face, as percent of the image width (x) and height (y). Start at the top of the forehead at the hairline, go down the side that is on the LEFT of the image, reach the chin as point 9, and come back up the right side.
- lm: these points, also in percent, "L" = left side of the image: both pupils (pupL, pupR), outer and inner end of each eyebrow (browLo, browLi, browRi, browRo), nose bridge between the eyes (bridge), nose tip (tip), both nostril edges (nosL, nosR), both mouth corners (mouL, mouR), middle of the upper lip (lipU), middle of the lower lip (lipL), both jaw corners (jawL, jawR), both cheekbones (chkL, chkR), outer and inner corner of each eye (eyeLo, eyeLi, eyeRi, eyeRo). Look closely and place them on MY face, do not reuse the example numbers.

STEP 2 - THE APP
Make ONE artifact: a single HTML file.
If you can write files and run commands on my computer (Claude Code, Cowork): save it as face-scan.html next to my photo instead, set window.PHOTO to my photo as a base64 data URL (build the file with a command, do not type the base64 yourself), and open it in my browser. Copy the template below character for character. Change ONLY the value of window.DATA (the one long line), putting my audit from step 1 into the same keys and the same shapes. Do not restyle it, do not rename anything, do not add or remove code, do not "improve" it. Use the hyphen, never long dashes, in the texts.

TEMPLATE
<!doctype html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Face scan</title>
<style>
:root{--bg:#070a06;--lime:#c6f135;--lime2:#aef01a;--ink:#fff;--soft:#def66f;--panel:#0d130b;--line:#2f4a1c;--red:#ff3b30}
*{box-sizing:border-box;margin:0}
body{background:var(--bg);color:var(--ink);font:500 17px/1.45 "Plus Jakarta Sans",system-ui,-apple-system,"Segoe UI",sans-serif;-webkit-font-smoothing:antialiased;overflow-x:hidden}
.wrap{max-width:430px;margin:0 auto;padding:22px 18px 60px;position:relative}
.cone{position:fixed;inset:0;pointer-events:none;background:radial-gradient(60% 46% at 50% -6%,rgba(198,241,53,.34),rgba(198,241,53,.08) 48%,transparent 72%),radial-gradient(90% 30% at 50% 108%,rgba(174,240,26,.16),transparent 70%)}
.cap{font-weight:800;font-size:17px;letter-spacing:.06em;text-transform:uppercase;text-align:center;color:#fff}
.big{font-weight:800;font-size:44px;line-height:1;letter-spacing:-.01em;text-transform:uppercase;text-align:center;color:var(--lime);text-shadow:0 0 18px rgba(198,241,53,.75),0 0 60px rgba(174,240,26,.45);height:48px;white-space:nowrap}
.stage{position:relative;margin:18px auto 0;width:100%;aspect-ratio:var(--ar);border-radius:26px;background:#030502;box-shadow:0 0 0 1.5px var(--line),0 0 46px rgba(174,240,26,.22),inset 0 0 60px rgba(0,0,0,.9)}
.stage svg{position:absolute;inset:0;width:100%;height:100%;overflow:visible;border-radius:26px}
.clip{position:absolute;inset:0;border-radius:26px;overflow:hidden}
.plane{position:absolute;left:-4%;right:-4%;height:90px;top:-90px;background:linear-gradient(to bottom,transparent,rgba(198,241,53,.0) 10%,rgba(198,241,53,.28) 96%,#f4ffd0 97%,#f4ffd0 100%);box-shadow:0 6px 26px 2px rgba(198,241,53,.9);mix-blend-mode:screen}
.tag{position:absolute;display:flex;align-items:center;gap:8px;background:#fff;color:#0a0d08;border-radius:999px;padding:5px 6px 5px 9px;font-weight:800;font-size:13px;letter-spacing:.05em;text-transform:uppercase;white-space:nowrap;box-shadow:0 0 0 2px #0a0d08,0 0 22px rgba(198,241,53,.75),0 10px 22px rgba(0,0,0,.6)}
.tag i{width:10px;height:10px;border-radius:50%;background:#5c8a00;box-shadow:0 0 0 3px #d9f59a}
.tag b{font:800 15px/1 ui-monospace,"SF Mono",Menlo,monospace;background:#0a0d08;color:var(--lime);border-radius:999px;padding:5px 9px;letter-spacing:0}
.gauge{position:relative;margin:44px auto 0;width:300px;height:176px}
.gauge svg{position:absolute;inset:0;width:100%;height:100%;overflow:visible}
.num{position:absolute;left:0;right:0;top:52px;text-align:center;font-weight:800;font-size:92px;line-height:1;letter-spacing:-.03em;color:#fff;text-shadow:0 0 22px rgba(198,241,53,.9),0 0 70px rgba(174,240,26,.6)}
.num small{font-size:26px;letter-spacing:0;color:var(--soft);margin-left:4px;text-shadow:none}
.verdict{display:table;margin:14px auto 0;transform:rotate(-3deg);background:#fff;color:#0a0d08;border-radius:999px;padding:9px 20px;font-weight:800;font-size:17px;letter-spacing:.04em;text-transform:uppercase;box-shadow:0 0 0 2px #0a0d08,0 0 30px rgba(198,241,53,.8)}
.mod{margin-top:26px;background:linear-gradient(180deg,#10160c,#0a0f08);border-radius:22px;padding:20px 18px;box-shadow:0 0 0 1.5px var(--line),0 -1px 0 1.5px rgba(198,241,53,.55),0 18px 40px rgba(0,0,0,.6),0 0 34px rgba(174,240,26,.10)}
.mod h2{font-weight:800;font-size:26px;line-height:1.05;text-transform:uppercase;color:var(--lime);text-shadow:0 0 16px rgba(198,241,53,.6);margin:4px 0 14px}
.k{font:700 13px/1 ui-monospace,"SF Mono",Menlo,monospace;letter-spacing:.14em;text-transform:uppercase;color:var(--soft)}
.row{display:grid;grid-template-columns:1fr auto;gap:6px 10px;align-items:center;padding:10px 0}
.row span{font-weight:700;font-size:16px;text-transform:uppercase;letter-spacing:.04em}
.row b{font:800 19px/1 ui-monospace,"SF Mono",Menlo,monospace;color:var(--lime);text-shadow:0 0 12px rgba(198,241,53,.7)}
.cells{grid-column:1/-1;display:grid;grid-template-columns:repeat(10,1fr);gap:5px;padding:6px;border-radius:9px;background:#050804;box-shadow:inset 0 0 0 1.5px #1b2415}
.cells u{height:18px;border-radius:4px;background:#141c10;position:relative;overflow:hidden;text-decoration:none}
.cells u s{position:absolute;inset:0;transform-origin:0 50%;background:linear-gradient(180deg,#e6ff7a,var(--lime2));box-shadow:0 0 12px var(--lime);text-decoration:none}
.li{display:flex;gap:12px;align-items:center;padding:12px 14px;margin-top:10px;border-radius:14px;background:#0a1206;box-shadow:inset 0 0 0 1.5px var(--line);font-weight:600}
.li em{flex:none;width:30px;height:30px;border-radius:9px;display:grid;place-items:center;font:800 16px/1 ui-monospace,Menlo,monospace;font-style:normal;background:var(--lime);color:#0a0d08;box-shadow:0 0 16px rgba(198,241,53,.8)}
.bad{box-shadow:0 0 0 1.5px #5a1512,0 -1px 0 1.5px rgba(255,59,48,.8),0 18px 40px rgba(0,0,0,.6),0 0 34px rgba(255,59,48,.16)}
.bad h2{color:#fff;text-shadow:0 0 16px rgba(255,59,48,.95),0 0 44px rgba(255,59,48,.6)}
.bad .li{background:#140605;box-shadow:inset 0 0 0 1.5px #5a1512}.bad .li em{background:var(--red);color:#fff;box-shadow:0 0 16px rgba(255,59,48,.9)}
.note{padding:12px 0 12px 14px;border-left:3px solid var(--lime);margin-top:12px;box-shadow:-8px 0 18px -10px var(--lime)}.note p{margin-top:6px}
.mapl{padding:12px 0;border-top:1.5px solid #1b2415}.mapl:first-of-type{border-top:0}.mapl div{display:flex;justify-content:space-between;align-items:baseline;font-weight:800;text-transform:uppercase;letter-spacing:.04em}
.mapl b{font:800 19px/1 ui-monospace,Menlo,monospace;color:var(--lime)}
.ctl{display:flex;gap:10px;justify-content:center;margin-top:28px}
button,label.btn{cursor:pointer;font:800 16px/1 inherit;font-family:inherit;text-transform:uppercase;letter-spacing:.05em;border:0;border-radius:999px;padding:14px 20px;background:#141c10;color:#fff;box-shadow:inset 0 0 0 1.5px var(--line)}
button.go{background:var(--lime);color:#0a0d08;box-shadow:0 0 26px rgba(198,241,53,.7)}
.foot{margin-top:22px;text-align:center;font-size:16px;color:var(--soft)}
@media (prefers-reduced-motion:reduce){.plane{display:none}}
</style></head><body><div class="cone"></div><main class="wrap">
<div class="cap">Face scan</div><div class="big">Locking on</div>
<div class="stage"><svg id="fx"></svg><div class="clip"><div class="plane"></div></div></div>
<div class="gauge"><svg id="gauge" viewBox="0 0 300 176"></svg><div class="num"><span id="n">0.0</span><small>/10</small></div></div>
<div class="verdict"></div>
<div id="report"></div>
<div class="ctl"><label class="btn">Add your selfie<input id="pick" type="file" accept="image/*" hidden></label><button class="go" id="again">Scan again</button></div>
<p class="foot">An opinion about one photo, not a measurement.</p>
</main>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
<script>/* DATA: the only part that changes per person */
window.DATA={"photo":{"w":664,"h":798},"overall":7.1,"verdict":"Clean, calm, credible","map":[["Symmetry",7.6,"Features sit level, the head is turned slightly."],["Eye area",6.8,"Pleasant spacing, but glare and frames hide detail."],["Bone structure",7.2,"Defined jaw, softer cheekbones in this flat light."],["Skin",6.9,"Even tone with some shine, texture lost to bright light."]],"six":[["Symmetry",7.6],["Proportions",7.4],["Bone structure",7.2],["Eye area",6.8],["Skin",6.9],["Grooming",6.6]],"strengths":["Calm, balanced, evenly set eyes","Clean, defined jawline","Relaxed expression, natural closed smile"],"weaknesses":["Lens glare hides the eyes","Patchy grey stubble around the mouth","Flat, bright light washes out skin"],"notes":[["Best feature","Your jawline is the strongest thing in this photo. The line from ear to chin is clean and gives the whole face a steady, solid base."],["Quick win","Even out the stubble with a trimmer, either short and uniform or fully clean. It removes the patchy grey zone around the mouth and sharpens the lower face at once."],["Photo limits","Glasses, glare, flat bright light and a front-on angle at 664 px hide eye detail, true skin texture and real brow shape."]],"fixes":["Even out the stubble: one length or clean-shaven","Cut glare: clean lenses, lower your chin slightly","Face a window, light at 45 degrees","Raise the camera to eye level or above","Moisturize and use matte SPF to reduce shine"],"outline":[[49.7,18.8],[38.4,20.7],[29.4,26.9],[24.1,37.6],[21.1,50.1],[21.4,61.4],[24.8,72.1],[32.4,79.6],[52,83.7],[70.8,78.9],[77.6,70.8],[80.6,60.2],[81.3,48.9],[79.1,37.6],[73.8,26.9],[63.3,20.1]],"lm":{"pupL":[37.7,45.9],"pupR":[65.8,45.7],"browLo":[28.6,39.8],"browLi":[45.9,39.2],"browRi":[58,39.1],"browRo":[75.3,40.4],"bridge":[52,43.9],"tip":[52.7,58.6],"nosL":[45.9,58.9],"nosR":[59.5,58.6],"mouL":[39.5,66.4],"mouR":[65.1,66.4],"lipU":[52.3,65.4],"lipL":[52.3,67.7],"jawL":[30.1,74.9],"jawR":[74.1,73.7],"chkL":[22.6,58.9],"chkR":[78.6,57.9],"eyeLo":[30.1,46.6],"eyeLi":[45.5,45.9],"eyeRi":[58,45.6],"eyeRo":[73.8,46.1]}};
window.PHOTO="";
document.querySelector('.verdict').textContent=window.DATA.verdict;</script>
<script>
var D=window.DATA,W=1000,H=Math.round(1000*D.photo.h/D.photo.w),NS='http://www.w3.org/2000/svg';
function P(p){return [p[0]*W/100,p[1]*H/100]}
function $(s){return document.querySelector(s)}
function el(t,a,p){var e=document.createElementNS(NS,t);for(var k in a)e.setAttribute(k,a[k]);if(p)p.appendChild(e);return e}
function h(t,c,p,x){var e=document.createElement(t);if(c)e.className=c;if(x!=null)e.innerHTML=x;if(p)p.appendChild(e);return e}
function spline(pts,closed){var n=pts.length,d='M'+pts[0][0].toFixed(1)+' '+pts[0][1].toFixed(1),m=closed?n:n-1;
 for(var i=0;i<m;i++){var g=function(j){return closed?pts[(j+n)%n]:pts[Math.max(0,Math.min(n-1,j))]},a=g(i-1),b=g(i),c=g(i+1),e=g(i+2);
  d+='C'+(b[0]+(c[0]-a[0])/6).toFixed(1)+' '+(b[1]+(c[1]-a[1])/6).toFixed(1)+' '+(c[0]-(e[0]-b[0])/6).toFixed(1)+' '+(c[1]-(e[1]-b[1])/6).toFixed(1)+' '+c[0].toFixed(1)+' '+c[1].toFixed(1)}
 return d+(closed?'Z':'')}
function inside(p,poly){var c=false;for(var i=0,j=poly.length-1;i<poly.length;j=i++){var a=poly[i],b=poly[j];if((a[1]>p[1])!==(b[1]>p[1])&&p[0]<(b[0]-a[0])*(p[1]-a[1])/(b[1]-a[1])+a[0])c=!c}return c}
var OUT,L,cx,cy,gBr,revRect,mesh,pts,cons,axis,tags,imgA,imgB,URL0=window.PHOTO||'',REAL=null,stage=$('.stage'),svg=$('#fx');
function setPhoto(u){URL0=u;imgA.setAttribute('href',u);imgB.setAttribute('href',u)}
function cc(a,b,c){var d=2*(a[0]*(b[1]-c[1])+b[0]*(c[1]-a[1])+c[0]*(a[1]-b[1])),A=a[0]*a[0]+a[1]*a[1],B=b[0]*b[0]+b[1]*b[1],C=c[0]*c[0]+c[1]*c[1],x=(A*(b[1]-c[1])+B*(c[1]-a[1])+C*(a[1]-b[1]))/d,y=(A*(c[0]-b[0])+B*(a[0]-c[0])+C*(b[0]-a[0]))/d;return [x,y,(a[0]-x)*(a[0]-x)+(a[1]-y)*(a[1]-y)]}
function tri(p){var n=p.length,S=1e5,v=p.concat([[-S,-S],[S,-S],[0,S]]),T=[[n,n+1,n+2]];
 for(var i=0;i<n;i++){var bad=[],E={};T=T.filter(function(t){var c=cc(v[t[0]],v[t[1]],v[t[2]]),dx=v[i][0]-c[0],dy=v[i][1]-c[1];if(dx*dx+dy*dy<c[2]){bad.push(t);return false}return true});
  bad.forEach(function(t){[[t[0],t[1]],[t[1],t[2]],[t[2],t[0]]].forEach(function(e){var k=Math.min(e[0],e[1])+'_'+Math.max(e[0],e[1]);E[k]=E[k]?0:e})});
  for(var k in E)if(E[k])T.push([E[k][0],E[k][1],i])}
 return T.filter(function(t){return t[0]<n&&t[1]<n&&t[2]<n})}
/* optional upgrade: Google's MediaPipe face tracker, run in the browser on the picked photo. Blocked or offline = the estimate stays. */
async function real(u){try{var V='https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14',v=await import(V+'/vision_bundle.mjs'),fs=await v.FilesetResolver.forVisionTasks(V+'/wasm'),
 fl=await v.FaceLandmarker.createFromOptions(fs,{baseOptions:{modelAssetPath:'https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task'},runningMode:'IMAGE'}),
 im=new Image();im.src=u;await im.decode();var r=fl.detect(im).faceLandmarks[0];if(!r)return false;
 function q(i){return [r[i].x*100,r[i].y*100]}D.photo={w:im.naturalWidth,h:im.naturalHeight};H=Math.round(1000*D.photo.h/D.photo.w);
 D.outline=[10,67,54,162,234,132,172,150,152,379,397,361,454,389,284,297].map(q);
 var I={pupL:468,pupR:473,browLo:70,browLi:107,browRi:336,browRo:300,bridge:168,tip:4,nosL:129,nosR:358,mouL:61,mouR:291,lipU:13,lipL:14,jawL:172,jawR:397,chkL:116,chkR:345,eyeLo:33,eyeLi:133,eyeRi:362,eyeRo:263};
 for(var k in I)D.lm[k]=q(I[k]);
 REAL={p:r.map(function(o){return [o.x*W,o.y*H]}),e:v.FaceLandmarker.FACE_LANDMARKS_TESSELATION.map(function(c){return [c.start,c.end]})};return true}catch(e){return false}}
function scene(){
OUT=D.outline.map(P);L={};for(var k in D.lm)L[k]=P(D.lm[k]);
cx=0;cy=0;OUT.forEach(function(p){cx+=p[0]/OUT.length;cy+=p[1]/OUT.length});
stage.style.setProperty('--ar',D.photo.w+'/'+D.photo.h);
svg.innerHTML='';[].forEach.call(stage.querySelectorAll('.tag'),function(x){x.remove()});svg.setAttribute('viewBox','0 0 '+W+' '+H);
var defs=el('defs',{},svg);
var f=el('filter',{id:'soft',x:'-30%',y:'-30%',width:'160%',height:'160%'},defs);el('feGaussianBlur',{stdDeviation:34},f);
var gl=el('filter',{id:'glow',x:'-40%',y:'-40%',width:'180%',height:'180%'},defs);el('feGaussianBlur',{stdDeviation:7},gl);
var mk=el('mask',{id:'face'},defs);
el('path',{d:spline(OUT.map(function(p){return [cx+(p[0]-cx)*1.34,cy-H*.05+(p[1]-cy)*1.3]}),true),fill:'#fff',filter:'url(#soft)'},mk);
var rv=el('clipPath',{id:'rev'},defs);revRect=el('rect',{x:0,y:0,width:W,height:0},rv);
imgA=el('image',{x:0,y:0,width:W,height:H,preserveAspectRatio:'xMidYMid slice',style:'filter:grayscale(.85) brightness(.34) contrast(1.15)',mask:'url(#face)'},svg);
var gB=el('g',{'clip-path':'url(#rev)'},svg);
imgB=el('image',{x:0,y:0,width:W,height:H,preserveAspectRatio:'xMidYMid slice',style:'filter:contrast(1.08) saturate(.92)',mask:'url(#face)'},gB);
if(URL0)setPhoto(URL0);
/* face mesh: the real 478-point mesh when the face tracker loads, else triangles over Claude's points */
var MP,ED=[];
if(REAL){MP=REAL.p;ED=REAL.e}else{var c0=[(L.bridge[0]+L.tip[0])/2,(L.bridge[1]+L.tip[1])/2],A=OUT.concat(Object.keys(L).map(function(k){return L[k]}));
 [.76,.52,.28].forEach(function(s,r){OUT.forEach(function(p,i){if(r<2||i%2==0)A.push([c0[0]+(p[0]-c0[0])*s,c0[1]+(p[1]-c0[1])*s])})});
 MP=A.filter(function(p,i){for(var j=0;j<i;j++)if(Math.hypot(p[0]-A[j][0],p[1]-A[j][1])<W*.034)return false;return true});
 var seen={};tri(MP).forEach(function(t){if(!inside([(MP[t[0]][0]+MP[t[1]][0]+MP[t[2]][0])/3,(MP[t[0]][1]+MP[t[1]][1]+MP[t[2]][1])/3],OUT))return;
  [[t[0],t[1]],[t[1],t[2]],[t[2],t[0]]].forEach(function(e){var k=Math.min(e[0],e[1])+'_'+Math.max(e[0],e[1]);if(!seen[k]){seen[k]=1;ED.push(e)}})})}
var gM=el('g',{stroke:'#c6f135','stroke-width':REAL?1.5:2.6,'stroke-linecap':'round',style:'mix-blend-mode:screen;filter:drop-shadow(0 0 5px #aef01a)'},svg);
mesh=ED.map(function(e){var a=MP[e[0]],b=MP[e[1]];return el('line',{x1:a[0].toFixed(1),y1:a[1].toFixed(1),x2:b[0].toFixed(1),y2:b[1].toFixed(1),opacity:0,'data-y':(a[1]+b[1])/2},gM)});
/* contours: wide blurred pass under a crisp one */
var gGlow=el('g',{fill:'none',stroke:'#aef01a','stroke-width':13,'stroke-linecap':'round',filter:'url(#glow)',opacity:.85},svg);
var gLine=el('g',{fill:'none',stroke:'#f1ffc2','stroke-width':3.4,'stroke-linecap':'round','stroke-linejoin':'round'},svg);cons=[];
function con(d){[gGlow,gLine].forEach(function(g){cons.push(el('path',{d:d,pathLength:1,'stroke-dasharray':1,'stroke-dashoffset':1},g))})}
function arc(a,b,lift){return 'M'+a[0]+' '+a[1]+'Q'+(a[0]+b[0])/2+' '+((a[1]+b[1])/2+lift)+' '+b[0]+' '+b[1]}
con(spline(OUT,true));
con(arc(L.browLo,L.browLi,-H*.03));con(arc(L.browRi,L.browRo,-H*.03));
[[L.eyeLo,L.eyeLi],[L.eyeRi,L.eyeRo]].forEach(function(e){con(arc(e[0],e[1],-H*.034)+arc(e[1],e[0],H*.028).replace('M','L'))});
con('M'+L.bridge[0]+' '+L.bridge[1]+'L'+L.tip[0]+' '+(L.tip[1]-H*.02)+arc(L.nosL,L.nosR,H*.035).replace('M','M'));
con(arc(L.mouL,L.mouR,(L.lipU[1]-L.mouL[1])*2.2)+arc(L.mouR,L.mouL,(L.lipL[1]-L.mouL[1])*2.6).replace('M','L'));
axis=el('line',{x1:L.bridge[0],y1:OUT[0][1]-H*.05,x2:L.bridge[0],y2:OUT[8][1]+H*.05,stroke:'#fff','stroke-width':3,'stroke-dasharray':'14 10',pathLength:1,opacity:0},svg);
var gPt=el('g',{},svg);pts=[];Object.keys(L).map(function(k){return L[k]}).concat(OUT).sort(function(a,b){return a[1]-b[1]}).forEach(function(p){
 el('circle',{cx:p[0],cy:p[1],r:13,fill:'#aef01a',opacity:.5,filter:'url(#glow)'},gPt);pts.push(el('circle',{cx:p[0],cy:p[1],r:5.5,fill:'#fff',stroke:'#c6f135','stroke-width':3},gPt))});
pts=[].slice.call(gPt.children);
/* brackets */
gBr=el('g',{fill:'none',stroke:'#c6f135','stroke-width':7,'stroke-linecap':'round',style:'filter:drop-shadow(0 0 10px #aef01a)'},svg);var m=46,q=96;
[[m,m,1,1],[W-m,m,-1,1],[m,H-m,1,-1],[W-m,H-m,-1,-1]].forEach(function(b){el('path',{d:'M'+b[0]+' '+(b[1]+q*b[3])+'V'+(b[1]+26*b[3])+'Q'+b[0]+' '+b[1]+' '+(b[0]+26*b[2])+' '+b[1]+'H'+(b[0]+q*b[2])},gBr)});
/* tags with leader lines */
var gLd=el('g',{stroke:'#fff','stroke-width':3,fill:'#fff'},svg);
var TG=[[D.map[0],[L.bridge[0],OUT[0][1]+H*.07],-3,-3,-4],[D.map[1],L.pupR,58,13,4],[D.map[2],L.jawL,-4,88,3],[D.map[3],[L.chkR[0]-W*.07,L.chkR[1]+H*.03],60,97,-3]];tags=[];
TG.forEach(function(t){var a=h('div','tag',stage,'<i></i>'+t[0][0]+' <b>0.0</b>');a.style.left=t[2]+'%';a.style.top=t[3]+'%';a.style.transform='rotate('+t[4]+'deg)';
 var ln=el('line',{x1:t[1][0],y1:t[1][1],x2:t[1][0],y2:t[1][1],pathLength:1,'stroke-dasharray':1,'stroke-dashoffset':1},gLd),dot=el('circle',{cx:t[1][0],cy:t[1][1],r:9,opacity:0},gLd);
 tags.push({el:a,ln:ln,dot:dot,v:t[0][1],to:t[1]})});
}
function layout(){var s=W/stage.offsetWidth;tags.forEach(function(t){var e=t.el;t.ln.setAttribute('x1',(e.offsetLeft+e.offsetWidth/2)*s);t.ln.setAttribute('y1',(e.offsetTop+e.offsetHeight/2)*s)})}
scene();
/* gauge */
var gs=$('#gauge'),segs=[],N=41;for(var i=0;i<N;i++){var a=Math.PI*(1-i/(N-1)),x1=150+Math.cos(a)*138,y1=160-Math.sin(a)*138;
 segs.push(el('rect',{x:-4.5,y:-13,width:9,height:26,rx:3,fill:'#1b2415',transform:'translate('+x1.toFixed(1)+' '+y1.toFixed(1)+') rotate('+(90-a*180/Math.PI).toFixed(1)+')'},gs))}
/* report */
var R=$('#report');
function mod(k,t,c){var m=h('section','mod'+(c||''),R);h('div','k',m,k);h('h2','',m,t);return m}
var m1=mod('01 / Face map','Face map');D.map.forEach(function(r){var x=h('div','mapl',m1);h('div','',x,'<span>'+r[0]+'</span><b>'+r[1].toFixed(1)+'</b>');h('p','',x,r[2])});
var m2=mod('02 / Six scores','The breakdown');D.six.forEach(function(r){var x=h('div','row',m2,'<span>'+r[0]+'</span><b>0.0</b>'),c=h('div','cells',x);x._v=r[1];
 for(var i=0;i<10;i++){var u=h('u','',c),s=h('s','',u);s._f=Math.max(0,Math.min(1,r[1]-i))}});
var m3=mod('03 / What works','Strengths');D.strengths.forEach(function(s){h('div','li',m3,'<em>+</em>'+s)});
var m4=mod('04 / What does not','Weaknesses',' bad');D.weaknesses.forEach(function(s){h('div','li',m4,'<em>!</em>'+s)});
var m5=mod('05 / Honest notes','Honest notes');D.notes.forEach(function(n){var x=h('div','note',m5);h('div','k',x,n[0]);h('p','',x,n[1])});
var m6=mod('06 / Do this first','The fix list');D.fixes.forEach(function(s,i){h('div','li',m6,'<em>'+(i+1)+'</em>'+s)});
/* timeline */
var big=$('.big'),num=$('#n'),TL;
function say(tl,t,txt){tl.to(big,{duration:.16,filter:'blur(10px)',opacity:.2,onComplete:function(){big.textContent=txt}},t).to(big,{duration:.22,filter:'blur(0px)',opacity:1},t+.16)}
function cnt(tl,node,v,t,d){var o={v:0};tl.to(o,{v:v,duration:d,ease:'power2.out',onUpdate:function(){node.textContent=o.v.toFixed(1)}},t)}
function build(){layout();if(TL)TL.kill();var tl=TL=window.TL=gsap.timeline({paused:true});big.textContent='Locking on';num.textContent='0.0';gsap.set(segs,{fill:'#1b2415',filter:'none'});
 tl.fromTo(gBr.children,{scale:1.22,transformOrigin:'50% 50%',opacity:.4},{scale:1,opacity:1,duration:.5,ease:'back.out(2.4)',stagger:.05},0);
 tl.fromTo('.plane',{top:'-22%'},{top:'100%',duration:1.7,ease:'power1.inOut'},.35).fromTo(revRect,{attr:{height:0}},{attr:{height:H},duration:1.7,ease:'power1.inOut'},.35);
 mesh.forEach(function(r){var t=.35+1.7*(+r.getAttribute('data-y')/H)*.92+.1;tl.fromTo(r,{opacity:0},{opacity:1,duration:.08},t).to(r,{opacity:.55,duration:.7},t+.1)});
 say(tl,2.0,'Mapping');
 tl.fromTo(pts,{scale:0,transformOrigin:'50% 50%'},{scale:1,duration:.32,ease:'back.out(3)',stagger:.012},2.05);
 tl.to(cons,{strokeDashoffset:0,duration:1.1,ease:'power2.inOut',stagger:.06},2.6);
 say(tl,3.9,'Symmetry');tl.fromTo(axis,{opacity:1,attr:{y2:axis.getAttribute('y1')}},{attr:{y2:axis.getAttribute('y2')},duration:.6,ease:'power3.out'},4.0);
 say(tl,4.7,'Scoring');
 tags.forEach(function(t,i){var s=4.8+i*.42;tl.to(t.dot,{opacity:1,duration:.1},s).to(t.ln,{strokeDashoffset:0,duration:.25},s)
  .fromTo(t.el,{scale:0,opacity:0},{scale:1,opacity:1,duration:.45,ease:'back.out(2.6)'},s+.12);cnt(tl,t.el.querySelector('b'),t.v,s+.15,.6)});
 say(tl,6.6,'Scored');cnt(tl,num,D.overall,6.7,1.1);
 var lit=Math.round(D.overall/10*N);segs.forEach(function(sg,i){if(i<lit)tl.to(sg,{fill:'#c6f135',filter:'drop-shadow(0 0 6px #aef01a)',duration:.06},6.7+i*.03)});
 tl.fromTo('.verdict',{scale:0,opacity:0},{scale:1,opacity:1,duration:.5,ease:'back.out(2.6)'},7.9);
 return tl}
function reportIn(){[].forEach.call(R.children,function(m){if(m._tl)m._tl.kill();var tl=m._tl=gsap.timeline({paused:true});
 tl.fromTo(m,{y:40,opacity:0},{y:0,opacity:1,duration:.5,ease:'power3.out'},0);
 tl.fromTo(m.querySelectorAll('.li,.note,.mapl'),{x:-24,opacity:0},{x:0,opacity:1,duration:.4,ease:'back.out(1.6)',stagger:.14},.25);
 [].forEach.call(m.querySelectorAll('.row'),function(r,i){cnt(tl,r.querySelector('b'),r._v,.3+i*.12,.7);[].forEach.call(r.querySelectorAll('s'),function(s,j){tl.fromTo(s,{scaleX:0},{scaleX:s._f,duration:.09,ease:'none'},.3+i*.12+j*.06)})});
 new IntersectionObserver(function(e,o){if(e[0].isIntersecting){tl.play();o.disconnect()}},{threshold:.18}).observe(m)})}
function run(){build().play(0);reportIn()}
$('#again').onclick=function(){scrollTo({top:0});run()};
$('#pick').onchange=function(e){var f=e.target.files[0];if(!f)return;var r=new FileReader();r.onload=function(){setPhoto(r.result);run();real(r.result).then(function(ok){if(ok){scene();run()}})};r.readAsDataURL(f)};
addEventListener('load',function(){function go(){if(matchMedia('(prefers-reduced-motion: reduce)').matches){build().progress(1);reportIn()}else run()}
 if(URL0){build();real(URL0).then(function(ok){if(ok)scene();go()})}else go()});
</script></body></html>
After the artifact, write me four lines only: my overall score, my best feature, the first thing to fix, and, unless you put the photo in yourself, "Press Add your selfie and pick the same photo".
