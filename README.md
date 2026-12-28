<!doctype html><html lang="de"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Sturminsel</title>
<style>
html,body{margin:0;height:100%;overflow:hidden;background:#152238;font-family:system-ui,sans-serif;color:#fff}
canvas{display:block;touch-action:none}body{-webkit-user-select:none;user-select:none}.p{pointer-events:none;position:fixed;text-shadow:0 2px 3px #000}
#top{top:10px;left:12px;font-size:17px;font-weight:700}
#map{top:10px;right:10px;border:3px solid #fff;border-radius:6px}
#hp{left:12px;bottom:12px;width:240px}.b{height:14px;background:#0008;margin-top:4px}.b i{display:block;height:100%}
#bar{bottom:12px;right:12px;display:flex;gap:5px}.sort .s{pointer-events:auto;cursor:pointer}#bar.sort{right:50%;bottom:22%;transform:translateX(50%) scale(1.3)}.s.pick{box-shadow:0 0 14px 4px #35d6ff}
.s{position:relative;display:flex;flex-direction:column;justify-content:flex-end;align-items:center;border-radius:6px}.s b{position:absolute;left:3px;top:1px}.s svg{width:78px;height:39px;fill:#fff;filter:drop-shadow(1px 2px 0 #0008)}.s span{font-size:11px}.s i{font-style:normal;font-weight:700}
.s{width:88px;height:78px;background:#10203ab0;border:3px solid #fff4;font-size:12px;text-align:center;line-height:1.3}
.s.on{border-color:#fff;transform:translateY(-6px)}
#x{left:50%;top:50%;transform:translate(-50%,-50%);border:2px solid #fff;box-shadow:0 0 3px #000}
#ed{display:none;position:fixed;left:50%;top:50%;transform:translate(-50%,-50%);gap:4px;z-index:4}#ed button{min-height:54px}
#sc{display:none;position:fixed;inset:0;pointer-events:none;background:linear-gradient(#000,#000) center/1px 100% no-repeat,linear-gradient(#000,#000) center/100% 1px no-repeat,radial-gradient(circle,#0000 38vmin,#000 39vmin)}
#msg{left:0;right:0;top:62%;text-align:center;font-size:18px;font-weight:700}
#menu{position:fixed;inset:0;background:#152238e8;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:14px;text-align:center;padding:16px;z-index:5;overflow:auto}
h1{font-size:54px;margin:0;font-style:italic;color:#ffd23f;text-shadow:4px 4px 0 #c2410c}
button{font:700 16px system-ui;padding:10px 18px;border:3px solid transparent;border-radius:6px;background:#2f4a7a;color:#fff;cursor:pointer}
button.on{border-color:#ffd23f}#go{background:#ffd23f;color:#222;font-size:24px}
#opt,#res{display:none;position:fixed;inset:0;z-index:6;flex-direction:column;align-items:center;gap:12px;overflow:auto;padding:20px;background:#152238}
.keys{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:6px;width:min(760px,100%)}
#res{justify-content:center;background:#0b1224cc;font-size:22px}#res h1{font-size:min(17vw,110px)}#res.lose h1{color:#ff6b6b;text-shadow:4px 4px 0 #5b0f0f}
#feed{top:170px;right:12px;text-align:right;font-size:14px;font-weight:700}#comp{top:8px;left:50%;transform:translateX(-50%);white-space:nowrap;font-weight:800;word-spacing:12px}
.dmg{position:fixed;font:900 24px system-ui;pointer-events:none;text-shadow:0 2px 3px #000;animation:up .7s forwards}@keyframes up{to{transform:translateY(-45px);opacity:0}}
#menu{background:linear-gradient(90deg,#0b1030aa,#0000 30% 70%,#0b103066);align-items:flex-start;justify-content:flex-end;text-align:left;padding:18px;gap:8px}
#menu h1{position:absolute;top:12px;left:18px;font-size:44px}#cfg{position:absolute;top:14px;right:14px}#go{padding:16px 56px;font-size:30px}
#shop{max-height:75vh;overflow:auto}#shop,#mp{display:none;position:fixed;right:12px;top:70px;z-index:6;flex-direction:column;gap:10px;padding:16px;width:260px;background:#152238f5;border-radius:10px}#mpi{font:700 22px system-ui;text-align:center;text-transform:uppercase;padding:6px}
</style></head><body>
<div class="p" id="top"></div><canvas class="p" id="map" width="150" height="150"></canvas>
<div class="p" id="feed"></div><div class="p" id="comp"></div><div class="p" id="hp"></div><div class="p" id="bar"></div><div id="sc"></div><div id="ed"></div><div class="p" id="x"></div><div class="p" id="msg"></div>
<div id="res"><h1 id="rt"></h1><div id="rs"></div><button id="back">Zur Lobby</button></div><div id="opt"></div>
<div id="shop"></div><div id="mp"><h2>Raum</h2><button id="mpc">Raum erstellen</button><input id="mpi" maxlength="4" placeholder="Code"><button id="mpj">Beitreten</button><div id="mpt">Beide müssen das Spiel gleichzeitig offen haben.</div><button id="mps">1 gegen 1 starten</button><button id="mpx">Schließen</button></div>
<div id="menu"><h1>Sturminsel</h1><div id="info">Wähle deinen Skin. Sei der Letzte, der steht.</div>
<div id="stats"></div><button id="cfg">Einstellungen</button><button id="shopb">Shop</button><button id="mpb">Mit Freund spielen</button><button id="go">SPIELEN</button>
<div>Tasten und Empfindlichkeit findest du unter Einstellungen.<br>iPad: mit einem Finger ziehen zum Umsehen.</div></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const T=THREE,V=T.Vector3,R=Math.random,$=id=>document.getElementById(id);
const SKINS=[['Foto-Skin',0x26272c,0x1c1e25,0xdfae94,0x3b2c22],['Nachtpilot',0x27364f,0x141b28,0x9a6a48,0x111111],['Lavakriegerin',0xc0392b,0x3a1f1f,0xf0c4a0,0xf2b632],['Frostschrauber',0x49b6c9,0x26506b,0xc98f68,0xeeeeee],['Sonnenritter',0xe0a526,0x5a3d12,0xf0c4a0,0x8a2b12],['Tiefseetaucher',0x136f73,0x0b3134,0xd9a47e,0x222222],['Neonfuchs',0xff3fa4,0x2b1144,0xe8b48c,0x35e0ff],['Nachtgärtner',0x3b2f63,0x17122b,0x9a6a48,0xb7f26a]];
const GUN={pick:['Spitzhacke',20,.5,0,3.5],pistol:['Spatz',24,.35,12,90],smg:['Hornisse',17,.1,30,60],ar:['Falke',31,.18,30,130],shot:['Donnerrohr',11,.9,5,30],snip:['Adlerauge',105,1.6,1,300],bandage:['Verband'],shield:['Schildtrank'],ammo:['Munition'],pad:['Wurfmatte'],mat:['Material']};
const RAR=[['#aaa',1],['#3c3',1.05],['#39f',1.1],['#a4e',1.16],['#f93',1.23]];
let skin=0,renderer=new T.WebGLRenderer({antialias:true});
renderer.setPixelRatio(1);renderer.setSize(innerWidth,innerHeight);renderer.shadowMap.enabled=true;renderer.shadowMap.type=T.PCFShadowMap;document.body.prepend(renderer.domElement);
const scene=new T.Scene();scene.fog=new T.Fog(0xe9c3b0,70,250);
const cam=new T.PerspectiveCamera(70,innerWidth/innerHeight,.1,2500);
onresize=()=>{cam.aspect=innerWidth/innerHeight;cam.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight)};
scene.add(new T.HemisphereLight(0xffe6d6,0x4d6e36,.72));
const sun=new T.DirectionalLight(0xffd39a,1.15);sun.shadow.bias=-.0006;sun.castShadow=true;sun.shadow.mapSize.set(1024,1024);Object.assign(sun.shadow.camera,{left:-42,right:42,top:42,bottom:-42,far:250});scene.add(sun,sun.target);
const BOXES={},boxGeo=(w,h,d)=>BOXES[w+'_'+h+'_'+d]||(BOXES[w+'_'+h+'_'+d]=new T.BoxGeometry(w,h,d));const MATS={};const mat=c=>MATS[c]||(MATS[c]=new T.MeshStandardMaterial({color:c,roughness:.8,flatShading:true}));
function mesh(g,c,x,y,z,par=scene){const m=new T.Mesh(g,mat(c));m.position.set(x,y,z);m.castShadow=m.receiveShadow=true;par.add(m);return m}
const box=(w,h,d,c,x,y,z,p)=>mesh(boxGeo(w,h,d),c,x,y,z,p);
const ball=(r,c,x,y,z,p)=>mesh(new T.IcosahedronGeometry(r,1),c,x,y,z,p);
const cyl=(a,b,h,c,x,y,z,p,n=8)=>mesh(new T.CylinderGeometry(a,b,h,n),c,x,y,z,p);

/* Figur */
function human(s){const [,c1,c2,hc,hair]=SKINS[s],g=new T.Group();
 const limb=(x,y,c,len,r)=>{const j=new T.Group();j.position.set(x,y,0);g.add(j);cyl(r,r*.8,len,c,0,-len/2,0,j);box(r*2,r*1.3,r*2.8,0x222222,0,-len,r*.4,j);return j};
 g.hips=new T.Group();g.add(g.hips);
 g.legs=[-.2,.2].map(x=>{const j=new T.Group();j.position.set(x,.95,0);g.hips.add(j);cyl(.16,.13,.48,c2,0,-.22,0,j);const kn=new T.Group();kn.position.y=-.45;j.add(kn);j.knee=kn;cyl(.13,.11,.45,c2,0,-.2,0,kn);box(.3,.2,.42,0x222222,0,-.42,.06,kn);return j});
 cyl(.4,.28,.75,c1,0,1.32,0,g);box(.62,.14,.4,0x222222,0,.98,0,g);box(.5,.55,.25,c2,0,1.38,-.38,g);
 g.arms=[limb(-.5,1.62,c1,.7,.12),limb(.5,1.62,c1,.7,.12)];
 ball(.3,hc,0,1.98,0,g);ball(.32,hair,0,2.08,-.05,g);
 for(const x of[-.1,.1])box(.07,.07,.03,0x111111,x,1.99,.29,g);
 g.chute=new T.Group();g.add(g.chute);const cp=mesh(new T.SphereGeometry(1.8,10,5,0,7,0,1.3),c1,0,3.6,0,g.chute);cp.material.side=T.DoubleSide;for(const x of[-1.2,1.2])box(.03,2.4,.03,0xeeeeee,x*.7,2.8,0,g.chute).rotation.z=-x*.3;g.chute.visible=false;for(const x of[-.43,.43])ball(.19,c1,x,1.62,0,g);g.gun=new T.Group();g.gun.position.set(.3,1.3,.45);g.add(g.gun);g.torso=new T.Group();g.torso.position.y=.95;for(const c of g.children.filter(c=>c!==g.hips&&c!==g.chute&&c!==g.torso)){c.position.y-=.95;g.torso.add(c)}g.add(g.torso);g.scale.set(1.04,1.22,1.04);scene.add(g);return g}
const FACE=new T.TextureLoader().load('data:image/webp;base64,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');
function addFace(g){const geo=new T.PlaneGeometry(1.24,1.03,16,1),a=geo.attributes.position;for(let i=0;i<a.count;i++){const x=a.getX(i);a.setZ(i,.46-x*x*.35)}
 const m=new T.Mesh(geo,new T.MeshBasicMaterial({map:FACE,alphaTest:.5,fog:false}));m.position.y=1.9-.95;g.torso.add(m);return g}
/* Laufen: Hüfte dreht in die Laufrichtung, Knie beugen, Oberkörper wippt und neigt sich */
function anim(e,dx,dz,dt){const g=e.g,r=g.rotation.y,l=Math.hypot(dx,dz),f=dx*Math.sin(r)+dz*Math.cos(r),side=dz*Math.sin(r)-dx*Math.cos(r),k=Math.min(1,dt*12);
 let ang=l>.001?Math.atan2(side,f):0;const back=Math.abs(ang)>1.75;if(back)ang-=Math.sign(ang)*Math.PI;
 e.amp=(e.amp||0)+((l>.001&&e.on?Math.min(1,l/(dt||.016)/6):0)-(e.amp||0))*k;e.ph=(e.ph||0)+l*1.7*(back?-1:1);
 g.hips.rotation.y+=(-ang-g.hips.rotation.y)*k;
 g.legs.forEach((leg,i)=>{const p=e.ph+i*Math.PI;leg.rotation.x=e.on?-Math.sin(p)*.85*e.amp:(i?.25:-.7);leg.knee.rotation.x=e.on?Math.max(0,Math.cos(p))*1.3*e.amp:1});
 g.hips.position.y=0;g.torso.position.y=.95+Math.abs(Math.cos(e.ph))*.07*e.amp;g.torso.rotation.set(e.amp*(back?-.05:.12),-ang*.2*e.amp,side/(l||1)*.1*e.amp);if(e.crouch){g.hips.position.y=-.3;g.torso.position.y=.65;g.torso.rotation.x=.35;g.legs.forEach(leg=>{leg.rotation.x=leg.rotation.x*.5-.9;leg.knee.rotation.x=1.7})}}
function gunModel(g,k,r){g.clear();const c={pistol:0xcfd8e3,smg:0x8a4fd0,ar:0x5c8a32,shot:0xd9622b,snip:0x2b7fb8}[k];
 if(k=='pick'){const [shaft,head]=(g.mine&&ITEMS.find(q=>q[0]==shop.pick)?.[3])||[0x8a5a2b,0x9aa4ad];box(.08,.08,.9,shaft,0,0,.2,g);box(.08,.7,.12,head,0,0,.65,g)}
 else if(GUN[k]&&GUN[k][3]){const L={pistol:.35,smg:.55,ar:.9,shot:.8,snip:1.3}[k];box(.12,.17,L,c,0,0,L/2-.1,g);box(.07,.07,L*.6,0x222222,0,.04,L,g);box(.1,.25,.1,0x333333,0,-.17,.08,g);if(k!='pistol'){box(.1,.15,.28,0x6b4226,0,-.03,-.22,g);box(.08,.18,.09,0x222222,0,-.15,L*.55,g)}if(k=='ar')box(.05,.08,.18,0x111111,0,.13,.25,g);if(k=='shot')box(.13,.1,.25,0x6b4226,0,-.07,L*.7,g);if(k=='snip'){const t=cyl(.07,.07,.45,0x111111,0,.17,.3,g);t.rotation.x=Math.PI/2}if(k=='smg')box(.07,.34,.09,0x111111,0,-.22,L*.4,g);if(k=='shot')box(.1,.1,L*.75,0x222222,0,-.06,L*.85,g);if(k=='ar')box(.08,.26,.14,0x222222,0,-.19,L*.45,g).rotation.x=-.35;box(.15,.05,.16,new T.Color(RAR[r][0]).getHex(),0,.1,.05,g)}
 else if(k=='ammo'){box(.4,.25,.3,0x55662f,0,0,0,g);box(.42,.07,.32,0xffc629,0,.05,0,g)}
 else if(k=='mat'){for(let i=0;i<3;i++)box(.55,.1,.14,0xc28a4e,0,i*.11,(i%2)*.1,g)}
 else if(k=='pad'){cyl(.3,.33,.1,0x35d6c4,0,0,0,g);cyl(.12,.12,.14,0xffd23f,0,0,0,g)}
 else if(GUN[k])cyl(.14,.14,.3,k=='shield'?0x2288ff:0xeeeeee,0,0,.1,g)}

/* Grafik */
function canvasTex(n,paint,rx=1){const c=document.createElement('canvas');c.width=c.height=n;paint(c.getContext('2d'),n);const t=new T.CanvasTexture(c);t.wrapS=t.wrapT=T.RepeatWrapping;t.repeat.set(rx,rx);t.anisotropy=8;return t}
const pattern=k=>canvasTex(128,x=>{x.fillStyle='#fff';x.fillRect(0,0,128,128);for(let i=0;i<500;i++){x.fillStyle=`rgba(60,35,20,${R()*.12})`;x.fillRect(R()*128,R()*128,2+R()*(k=='wood'?18:5),2)}
 x.fillStyle='rgba(40,25,15,.38)';for(let j=0;j<6;j++){if(k=='metal')x.fillRect(j*22,0,5,128);else{x.fillRect(0,j*22,128,3);for(let i=0;i<(k=='stone'?4:1);i++)x.fillRect((i*34+j*19)%128,j*22,3,22)}}});
const PAT={wood:pattern('wood'),stone:pattern('stone'),metal:pattern('metal')},TEX={};
const tex=(c,k)=>TEX[c+k]||(TEX[c+k]=new T.MeshStandardMaterial({color:c,map:PAT[k],roughness:k=='metal'?.45:.85}));
const ripple=canvasTex(256,x=>{x.fillStyle='#9fc4d8';x.fillRect(0,0,256,256);for(let i=0;i<700;i++){x.fillStyle=R()<.5?'rgba(255,255,255,.35)':'rgba(30,70,120,.25)';x.beginPath();x.ellipse(R()*256,R()*256,4+R()*14,1+R()*2,0,0,7);x.fill()}},90);
const water=new T.MeshPhongMaterial({color:0x4a9fd0,map:ripple,specular:0xffd9a8,shininess:70});
const sky=new T.Mesh(new T.SphereGeometry(500,32,16),new T.ShaderMaterial({side:T.BackSide,depthWrite:false,uniforms:{t:{value:0}},
vertexShader:'varying vec3 p;void main(){p=position;gl_Position=projectionMatrix*modelViewMatrix*vec4(position,1.);}',
fragmentShader:`varying vec3 p;uniform float t;float h(vec2 a){return fract(sin(dot(a,vec2(12.9898,78.233)))*43758.5453);}
float n(vec2 a){vec2 i=floor(a),f=fract(a);f=f*f*(3.-2.*f);return mix(mix(h(i),h(i+vec2(1,0)),f.x),mix(h(i+vec2(0,1)),h(i+vec2(1,1)),f.x),f.y);}
void main(){vec3 d=normalize(p);float y=max(d.y,0.);vec3 c=mix(vec3(.92,.76,.69),vec3(.70,.64,.84),smoothstep(0.,.2,y));c=mix(c,vec3(.30,.52,.85),smoothstep(.15,.7,y));
vec2 u=d.xz/(y+.16)*2.+t*.008;float k=n(u)*.5+n(u*2.3)*.3+n(u*5.3)*.2;c=mix(c,mix(vec3(.82,.60,.70),vec3(1.,.90,.80),smoothstep(.55,.8,k)),smoothstep(.48,.72,k)*smoothstep(.02,.14,y));
float s=max(dot(d,normalize(vec3(.6,.42,.35))),0.);c+=vec3(1.,.72,.38)*(pow(s,9.)*.35+pow(s,700.)*1.2);gl_FragColor=vec4(c,1.);}`}));sky.renderOrder=-1;sky.material.depthTest=false;scene.add(sky);
function draw(){if(performance.now()>cullT){cullT=performance.now()+400;cull()}sky.position.copy(cam.position);sky.material.uniforms.t.value=performance.now()/1000;ripple.offset.x=performance.now()/90000;renderer.render(scene,cam)}
function merge(parts){const a=[],b=[],d=[];for(let [g,col,x,y,z] of parts){if(g.index)g=g.toNonIndexed();g.translate(x,y,z);const c=new T.Color(col);a.push(...g.attributes.position.array);b.push(...g.attributes.normal.array);for(let i=0;i<g.attributes.position.count;i++)d.push(c.r,c.g,c.b)}
 const o=new T.BufferGeometry();[['position',a],['normal',b],['color',d]].forEach(([n,v])=>o.setAttribute(n,new T.Float32BufferAttribute(v,3)));return o}
const trunk=()=>new T.CylinderGeometry(.25,.5,3.2,7),leaf=r=>new T.IcosahedronGeometry(r,1);
const TREES=[merge([[trunk(),0x6e4326,0,1.6,0],...[0,1,2,3,4,5].map(k=>[new T.ConeGeometry(2.3-k*.32,1.7,9).rotateY(k*.7),[0x1f5a37,0x296b3b,0x35803f,0x459245,0x5aa648,0x74b84c][k],0,2.5+k*.8,0])]),
 merge([[trunk(),0x7a4b2a,0,1.6,0],[leaf(1.9),0x4f8f35,0,4,0],[leaf(1.4),0x6aa83a,1.3,4.5,.3],[leaf(1.3),0x3f7d32,-1.2,4.2,-.5],[leaf(1.2),0x86bb42,.1,5.4,.4],[leaf(1.1),0x5d9c38,-.3,4.3,1.3]])];
const treeMat=new T.MeshStandardMaterial({vertexColors:true,flatShading:true,roughness:.9});
function tree(x,z,v,solidTree=true){const m=new T.Mesh(TREES[v],treeMat),k=1.7+R()*.8;m.position.set(x,volc(x,z),z);m.scale.setScalar(k);m.rotation.y=R()*7;m.castShadow=m.receiveShadow=true;scene.add(m);
 if(solidTree)solid(m,'wood',140,new T.Box3(new V(x-.8,m.position.y,z-.8),new V(x+.8,m.position.y+3.2*k,z+.8)))}

const grid=new Map(),G=16,key=(i,j)=>i*1000+j,at=(x,z)=>grid.get(key(Math.floor(x/G),Math.floor(z/G)))||[];
function gridAdd(o){const b=o.b;o.c=[];for(let i=Math.floor((b.min.x-.5)/G);i<=Math.floor((b.max.x+.5)/G);i++)for(let j=Math.floor((b.min.z-.5)/G);j<=Math.floor((b.max.z+.5)/G);j++){const k=key(i,j);if(!grid.has(k))grid.set(k,[]);grid.get(k).push(o);o.c.push(k)}}
function along(a,b){const set=new Set(),n=Math.ceil(a.distanceTo(b)/2)||1;let last;for(let i=0;i<=n;i++){const l=at(a.x+(b.x-a.x)*i/n,a.z+(b.z-a.z)*i/n);if(l!==last){last=l;for(const o of l)set.add(o)}}return[...set]}
const around=()=>along(ray.ray.origin,ray.ray.at(Math.min(ray.far,220),new V())).map(o=>o.m);

/* Welt */
const HALF=900;let solids=[],chests=[],bots=[],fx=[];
function solid(m,kind,hp,builtBox){m.updateMatrixWorld();const b=builtBox||new T.Box3().setFromObject(m);const o={m,b,kind,hp};m.userData.o=o;solids.push(o);gridAdd(o);return o}
const ground=mesh(new T.BoxGeometry(HALF*2,4,HALF*2),0x6ab04c,0,-2,0);
mesh(new T.PlaneGeometry(5000,5000).rotateX(-Math.PI/2),0x2a8fd0,0,-3,0).material=water;
const POI=[['Glutberg',0,-620,130],['Hochkant',520,-380,40],['Pfirsichhain',-560,-480,40],['Moosweiler',560,60,40],['Rostwerk',-520,380,40],['Silberteich',520,520,40],['Sandkuppe',0,650,40],['Sternplatz',0,0,75],['Nebelhof',-620,-40,40],['Kürbisfeld',-220,-300,40],['Tannengrund',260,-200,40],['Klippendorf',250,310,40],['Windau',-260,220,40],['Frostweiler',680,-640,40],['Hafenkante',-700,660,40],['Entenbach',-120,430,40]];
const cone=(x,z)=>{const d=Math.hypot(x,z+620);return d>120?0:d>75?(120-d)*32/45:d>30?32+(75-d)*28/45:d>22?46+(d-22)*14/8:46};
/* Gelände: Höhenkarte alle 6 m, um die Orte herum flach */
const HM=new Float32Array(301*301),MOUNT=[[-300,-480,150,55],[300,-560,130,45],[-420,130,140,50],[380,240,130,42],[130,-420,90,25],[-140,190,80,18],[730,-250,180,70],[-750,-330,170,65],[220,690,150,45],[-420,760,130,40]];
for(let j=0;j<301;j++)for(let i=0;i<301;i++){const x=i*6-900,z=j*6-900;let flat=1;for(const q of POI)flat=Math.min(flat,Math.max(0,(Math.hypot(x-q[1],z-q[2])-q[3]-6)/60));
 let h=9*Math.max(0,Math.sin(x*.024)*Math.cos(z*.019)+Math.sin((x+z)*.013)*.8);for(const [a,b,r,m] of MOUNT)h+=m*Math.max(0,1-Math.hypot(x-a,z-b)/r)**1.5;HM[j*301+i]=h*flat*flat*(3-2*flat)}
function hill(x,z){const u=Math.max(0,Math.min(299.999,(x+900)/6)),v=Math.max(0,Math.min(299.999,(z+900)/6)),i=u|0,j=v|0,a=u-i,b=v-j,k=j*301+i;return(HM[k]*(1-a)+HM[k+1]*a)*(1-b)+(HM[k+301]*(1-a)+HM[k+302]*a)*b}
const volc=(x,z)=>Math.max(cone(x,z),hill(x,z));
/* erster Treffer eines Strahls mit dem Gelände zwischen from und to */
function terrHit(o,d,from,to){for(let t=from;t<to;t+=1.2)if(o.y+d.y*t<volc(o.x+d.x*t,o.z+d.z*t))return t}
const volcano=mesh(new T.LatheGeometry([[120,0],[75,32],[30,60],[22,46],[0,46]].map(a=>new T.Vector2(...a)),48),0x5b4a44,0,0,-620);volcano.material.side=T.DoubleSide;
mesh(new T.CylinderGeometry(10,10,.2,24),0xff5a14,0,46.1,-620).material.emissive.set(0xc22d00);
const land=[];
function chest(x,y,z){const g=new T.Group();g.position.set(x,y,z);box(1.1,.6,.75,0x8a5a2b,0,.3,0,g);box(1.16,.25,.8,0xffc629,0,.7,0,g);box(.2,.3,.82,0xfff2a0,0,.5,0,g);scene.add(g);chests.push(g)}
function wall(x,y,z,w,h,d,c,kind='wood',hp=150){const m=box(w,h,d,c,x,y+h/2,z);m.material=tex(c,kind);return solid(m,kind,hp).m}
function ramp(x,y,z,dx,dz,c,w=5){const m=pieceMesh({ramp:[dx,dz],x,y:y+2,z},c);m.scale.x=w/5;m.traverse(n=>n.material&&(n.material=tex(c,'stone')));const a=dz?w/2:2.5,b=dx?w/2:2.5;solid(m,'wood',200,new T.Box3(new V(x-a,y,z-b),new V(x+a,y+4,z+b))).ramp=[dx,dz]}
/* Wand mit Fenster oder Tür */
function side(x,y,z,ax,c,door){const q=(off,len,y0,h)=>wall(ax?x+off:x,y+y0,ax?z:z+off,ax?len:.4,h,ax?.4:len,c);
 q(-3.25,3.5,0,4);q(3.25,3.5,0,4);const top=q(0,3,3.2,.8);box(ax?3.2:.55,.2,ax?.55:3.2,0xfff8e8,0,-.4,0,top);
 if(!door){const sill=q(0,3,0,1.2);box(ax?3.2:.7,.16,ax?.7:3.2,0xfff8e8,0,.6,0,sill);box(ax?.12:.16,2,ax?.16:.12,0xfff8e8,0,1.6,0,sill)}}
const gable=new T.ExtrudeGeometry(new T.Shape([[-5,0],[5,0],[0,4]].map(a=>new T.Vector2(...a))),{depth:.2,bevelEnabled:false}).rotateY(Math.PI/2);
function house(x,z,c,floors,flat){const roof=[0xa63d2f,0x3f5f8a,0x4d6b45][Math.abs(x|0)%3],top=floors*4;
 for(let f=0;f<floors;f++){const y=f*4,d=f%2?-1:1;
  side(x,y,z-5,1,c);side(x,y,z+5,1,c,!f);side(x-5,y,z,0,c);side(x+5,y,z,0,c);
  if(flat||f<floors-1){ramp(x+d*3.65,y,z,0,-d,0x8a5a2b,2.2);wall(x-d*1.25,y+3.7,z,7.5,.3,10,0xb58a5c);for(const e of[-3.75,3.75])wall(x+d*3.75,y+3.7,z+e,2.5,.3,2.5,0xb58a5c)}
  else wall(x,y+3.7,z,10,.3,10,0xb58a5c)}
 wall(x-2.4,0,z+2,1.6,.9,1.5,0x9a6b3f);wall(x-4,0,z-.2,1,.8,2.4,0x3f8f8a);wall(x+.5,0,z-4.3,2.4,2.4,.7,0x6e4a2a);
 chest(x-3.4,0,z-3.4);spots.push([x+1.8,0,z-1.2],[x,0,z+6.8]);if(floors>1){wall(x,4,z-3.6,2.4,.7,1.9,0xd9556b);chest(x,4,z+3.5)}
 box(5,.12,2.6,0x9a6b3f,x,.07,z+6.6);for(const e of[-2.3,2.3])box(.22,3.5,.22,0xfff8e8,x+e,1.75,z+7.8);box(5.6,.2,2.8,roof,x,3.6,z+6.6);
 if(flat){for(const e of[-5,5]){wall(x+e,top,z,.4,.7,10,0x666a70,'stone');wall(x,top,z+e,10,.7,.4,0x666a70,'stone')}chest(x,top,z+3.5)}
 else{for(const e of[-2.5,2.5]){ramp(x+e,top,z+2.5,0,-1,roof);ramp(x+e,top,z-2.5,0,1,roof)}for(const e of[-5,4.8])mesh(gable,c,x+e,top,z);box(1,2.6,1,0x8a4b3c,x+3,top+3,z-2);chest(x,top,z)}}
const spots=[];const COL=[0xe8d3a2,0x8fb8d8,0xd98e73,0xb7c98b,0xcfcfcf];
[2,3,4,5,6,8,9,10,11,12,13,14,15].forEach(i=>{const [,px,pz]=POI[i];[[-20,-14],[20,-14],[0,20],[-24,20],[24,18]].slice(0,i<7&&i%2==0?3:4+i%2).forEach(([a,b],k)=>house(px+a,pz+b,COL[(i+k)%5],k%3?1:2))});
[[-11,-11],[11,-11],[-11,11],[11,11]].forEach(([a,b],k)=>house(520+a,-380+b,[0x9aa7b8,0xc9785a,0x7d93a8,0xd6c7a8][k],5,true));
[-44,-22,0,22,44].forEach((a,i)=>[-44,-22,0,22,44].forEach((b,j)=>{if(a||b)house(a,b,COL[(i+j*2)%5],Math.abs(a)<30&&Math.abs(b)<30?6:3,true)}));
const disc=(r,c,x,y,z)=>mesh(new T.CylinderGeometry(r,r,.06,28),c,x,y,z);
disc(25,0xe2c27a,0,.02,650);{const m=water.clone();m.map=ripple.clone();m.map.repeat.set(2,2);m.map.needsUpdate=true;disc(8,0x2a8fd0,520,.05,520).material=m}for(let k=0;k<6;k++)box(2,.12,1,0x9a6b3f,520,.12,525+k*1.05);
for(let k=0;k<10;k++)solid(box(6,2.6,2.6,[0xb53b3b,0x3b6fb5,0xd8b13a][k%3],-520+(k%5)*7-14,1.3,380+(k<5?2:8)),'metal',300);
for(let k=0;k<8;k++){const x=R()*36-18,z=650+R()*14-10;if(Math.abs(x)<7){solid(cyl(.4,.45,3,0x3f8f4a,x,1.5,z),'wood',100)}}
for(const a of[0,2,4])chest(Math.sin(a)*16,46,-620+Math.cos(a)*16);
const clear=(x,z)=>POI.every(p=>Math.hypot(x-p[1],z-p[2])>(p[3]||30));
for(let i=0;i<2600;i++){const x=R()*1780-890,z=R()*1780-890;if(!clear(x,z))continue;
 if(i%5<3){tree(x,z,i%2)}
 else if(i%5==3){const s=1+R()*1.4;solid(ball(s,0x98a0a6,x,s*.5+volc(x,z),z),'stone',220)}
 else solid(box(3,1.6,1.8,[0xb53b3b,0x3b6fb5,0xd8b13a][i%3],x,.8+volc(x,z),z),'metal',260)}
for(let i=0;i<150;i++){const x=R()*1720-860,z=R()*1720-860;if(clear(x,z))chest(x,volc(x,z),z)}

/* Boden, Gras, Berge */
ground.position.y=-2.1;
const gmap=canvasTex(2048,(x,n)=>{const px=v=>(v+900)/1800*n,dot=(a,b,r,c)=>{x.fillStyle=c;x.beginPath();x.arc(a,b,r,0,7);x.fill()};
 x.fillStyle='#629f38';x.fillRect(0,0,n,n);for(let i=0;i<2600;i++)dot(R()*n,R()*n,10+R()*60,['#4f8c3226','#86b83f30','#a9b84a28','#3d7a3426'][i%4]);
 x.lineCap='round';for(const [c,w] of[['#9c8a4e',12],['#c2a46a',7]]){x.strokeStyle=c;x.lineWidth=w;for(const q of POI){x.beginPath();x.moveTo(px(0),px(5));x.quadraticCurveTo(px(q[1]/2+18),px(q[2]/2-12),px(q[1]),px(q[2]+(q[2]==-620?125:0)));x.stroke()}}
 for(const q of POI)for(let i=0;i<90;i++)dot(px(q[1]+R()*30-15),px(q[2]+R()*30-15),8+R()*30,'#b9975c22');
 for(const v of[-55,-33,-11,11,33,55]){x.fillStyle='#6d6a70';x.fillRect(px(v-3),px(-47),px(6)-px(0),px(47)-px(-47));x.fillRect(px(-47),px(v-3),px(47)-px(-47),px(6)-px(0));x.fillStyle='#e8d87a';for(let w=-42;w<42;w+=5){x.fillRect(px(v-.2),px(w),2,8);x.fillRect(px(w),px(v-.2),8,2)}}
 for(let i=0;i<60000;i++){x.fillStyle=['#2f6a2a55','#a6d24c55','#d9d06a40'][i%3];x.fillRect(R()*n,R()*n,2,3+R()*5)}});
const turf=new T.Mesh(new T.PlaneGeometry(1800,1800,300,300).rotateX(-Math.PI/2),new T.MeshStandardMaterial({map:gmap,roughness:1,vertexColors:true}));{const g=turf.geometry,a=g.attributes.position,col=[];for(let i=0;i<a.count;i++){const h=hill(a.getX(i),a.getZ(i));a.setY(i,h);const c=h>52?[1.5,1.5,1.6]:h>26?[1.05,.8,.75]:[1,1,1];col.push(...c)}g.setAttribute('color',new T.Float32BufferAttribute(col,3));g.computeVertexNormals()}turf.position.y=.015;turf.receiveShadow=true;scene.add(turf);
const CHUNKS=[];
function scatter(n,geo,cols,sm){const mt=sm||new T.MeshBasicMaterial({side:T.DoubleSide}),g=geo.clone();g.boundingSphere=new T.Sphere(new V(),230);
 for(let cx=-750;cx<=750;cx+=300)for(let cz=-750;cz<=750;cz+=300){const im=new T.InstancedMesh(g,mt,n),o=new T.Object3D(),c=new T.Color();im.position.set(cx,0,cz);
 for(let i=0;i<n;i++){let x,z,k=0;do{x=R()*300-150;z=R()*300-150}while(!clear(x+cx,z+cz)&&++k<9);o.position.set(x,k<9?volc(x+cx,z+cz):-9,z);o.rotation.y=R()*7;o.scale.setScalar(.6+R()*.8);o.updateMatrix();im.setMatrixAt(i,o.matrix);im.setColorAt(i,c.set(cols[i%cols.length]))}scene.add(im);CHUNKS.push(im)}}
const blades=new T.BufferGeometry();blades.setAttribute('position',new T.Float32BufferAttribute([-.2,0,0,-.08,0,0,-.3,.45,.05,-.05,0,0,.07,0,0,.02,.6,0,.1,0,0,.22,0,0,.32,.4,-.05],3));
scatter(3500,blades,[0x6da83a,0x86bd42,0x548f33,0x9cc24a]);
scatter(160,new T.OctahedronGeometry(.09).translate(0,.35,0),[0xffd83f,0xfff4e0,0xf58ac0]);
scatter(150,new T.IcosahedronGeometry(.75,0).translate(0,.4,0),[0x4f9a34,0x6cb23c,0x3d8430],new T.MeshLambertMaterial({flatShading:true}));
const peak=c=>new T.MeshBasicMaterial({color:c,fog:false});
for(let i=0;i<34;i++){const a=i/34*6.283,d=1350+R()*120,r=120+R()*100,h=90+R()*150,x=Math.cos(a)*d,z=Math.sin(a)*d;mesh(new T.ConeGeometry(r,h,7),[0x7d6f8e,0x6c7a86,0x8b7480][i%3],x,h/2-4,z).material=peak([0xa79ec4,0x93a8c2,0xb5a0b8][i%3]);if(h>160)mesh(new T.ConeGeometry(r*.3,h*.3,7),0xfbeee8,x,h*.85-4,z).material=peak(0xfbeee8)}
for(let i=0;i<900;i++){const t=R()*1800-900,e=(R()<.5?-1:1)*(882+R()*16);tree(i%2?t:e,i%2?e:t,i%5?0:1,false)}
for(const q of POI.slice(2,4))for(let k=-18;k<=18;k+=2.5)if(Math.abs(k)>4){box(.18,1,.18,0x8a5a34,q[1]+k,.5,q[2]+26);box(2.5,.12,.08,0x9a6b3f,q[1]+k,.75,q[2]+26)}

const STATIC=scene.children.filter(c=>c.isMesh&&!c.isInstancedMesh&&c!==sky&&c!==ground&&c!==volcano&&c.geometry.type!='PlaneGeometry'&&Math.hypot(c.position.x,c.position.z)<1200);for(const m of STATIC){m.updateMatrix();m.matrixAutoUpdate=false}
let cullT=0;function cull(){const p=cam.position,seen=o=>Math.hypot(o.position.x-p.x,o.position.z-p.z)<230;for(const m of STATIC)m.visible=seen(m);for(const c of chests)if(!c.userData.used)c.visible=seen(c);for(const l of loot)l.g.visible=seen(l.g);for(const b of bots)b.g.visible=!b.bus&&seen(b.g);for(const c of CHUNKS)c.visible=Math.hypot(c.position.x-p.x,c.position.z-p.z)<420}
for(const [x,z] of MOUNT){const y=hill(x,z);for(const a of[-2,2])for(const b of[-2,2])wall(x+a,y-2,z+b,.5,9,.5,0x7a5030);wall(x,y+7,z,6,.3,6,0x9a6b3f);mesh(new T.ConeGeometry(4.6,2.6,4).rotateY(Math.PI/4),0xa63d2f,x,y+11,z);for(const a of[-2,2])box(.3,4,.3,0x7a5030,x+a,y+9,z);chest(x,y,z)}
for(let i=0;i<900;i++){const x=R()*1700-850,z=R()*1700-850,h=hill(x,z);if(h>8&&clear(x,z)){const r=.8+R()*2.2;solid(ball(r,[0x8c8f99,0x75798a,0x9a9288][i%3],x,h+r*.2,z),'stone',220)}}
for(let i=0;i<60;i++){const g=new T.Group(),m=new T.MeshBasicMaterial({color:0xfff0e6,fog:false});for(let k=0;k<4;k++)ball(7+R()*7,0xffffff,k*11-16,R()*4,R()*6,g).material=m;g.scale.y=.45;g.position.set(R()*2000-1000,150+R()*70,R()*2000-1000);scene.add(g)}
renderer.domElement.style.filter='saturate(1.22) contrast(1.06)';
const WORLD=solids.slice();WORLD.forEach(o=>o.max=o.hp);

/* Spieler */
let P,keys={},yaw=0,pitch=-.15,state='menu',mouse=0,aim=0,cool=0,reload=0,build=0,piece=0,bm=0,zone,msgT=0,t0=0,drag=false;
const BM=[['wood','Holz',0xc28a4e,150],['stone','Stein',0x9b9b95,250],['metal','Metall',0x7f97a8,350]];
const say=s=>{$('msg').textContent=s;msgT=2};
let ac;function beep(f,d=.08,type='square',v=.05){if(!ac)return;const o=ac.createOscillator(),g=ac.createGain();o.type=type;o.frequency.value=f;g.gain.setValueAtTime(v*S.vol,ac.currentTime);g.gain.exponentialRampToValueAtTime(.001,ac.currentTime+d);o.connect(g).connect(ac.destination);o.start();o.stop(ac.currentTime+d)}

function floorAt(x,z,y){let h=Math.abs(x)<HALF&&Math.abs(z)<HALF?volc(x,z):-10;
 for(const o of at(x,z)){const b=o.b;if(x<b.min.x-.3||x>b.max.x+.3||z<b.min.z-.3||z>b.max.z+.3)continue;
  let top=b.max.y;if(o.ramp){const [dx,dz]=o.ramp,t=dx?(dx>0?x-b.min.x:b.max.x-x):(dz>0?z-b.min.z:b.max.z-z);top=b.min.y+Math.max(0,Math.min(1,t/5))*4}
  if(top<=y+.7&&top>h)h=top}return h}
function blocked(x,z,y){return at(x,z).some(o=>!o.ramp&&o.b.max.y>y+.7&&o.b.min.y<y+2&&x>o.b.min.x-.4&&x<o.b.max.x+.4&&z>o.b.min.z-.4&&z<o.b.max.z+.4)}
function move(e,dx,dz,dt){const p=e.g.position;if(e.kx||e.kz){dx+=e.kx*dt;dz+=e.kz*dt;const k=Math.exp(-.8*dt);e.kx*=k;e.kz*=k}if(!blocked(p.x+dx,p.z,p.y))p.x+=dx;if(!blocked(p.x,p.z+dz,p.y))p.z+=dz;
 const f=floorAt(p.x,p.z,p.y);e.vy-=25*dt;const fall=e.chute?-8:-24;if(e.glide&&e.vy<fall)e.vy=fall;p.y+=e.vy*dt;
 if(e.on&&!e.glide&&e.vy<=0&&p.y>f&&p.y-f<.8){p.y=f;e.vy=0}
 if(p.y<=f){if(e.vy<-19&&!e.glide)e.fall=(-e.vy-19)*6;p.y=f;e.vy=0;e.glide=e.chute=e.hop=false;e.kx=e.kz=0;e.on=true}else e.on=false;if(e.glide&&e.vy<0&&p.y-f<(e.hop?7:28))e.chute=true;e.g.chute.visible=!!(e.glide&&e.chute);
 anim(e,dx,dz,dt)}

let loot=[],busZ=0,pads=[];
const ammoBox=(x,y,z)=>drop(x,y,z,{k:'ammo',r:2,n:60});
function pad(x,y,z,placed){const g=new T.Group();g.position.set(x,y,z);cyl(1.3,1.4,.15,0x2b3a55,0,.08,0,g,16);cyl(.95,.95,.06,0x35d6c4,0,.18,0,g,16);cyl(.35,.35,.08,0xffd23f,0,.21,0,g,6);scene.add(g);pads.push({g,placed})}
let thrown=[];
const arc=new T.Line(new T.BufferGeometry(),new T.LineBasicMaterial({color:0x5ffff0}));arc.frustumCulled=false;scene.add(arc);
const hand=()=>P.g.position.clone().add(new V(0,2,0)),aimV=()=>{const a=pitch+.45;return new V(Math.sin(yaw)*Math.cos(a),Math.sin(a),Math.cos(yaw)*Math.cos(a)).multiplyScalar(18)};
/* ein Flugschritt: liefert die Bodenhöhe, sobald die Matte aufkommt */
function fly(q,v,dt){v.y-=22*dt;if(blocked(q.x+v.x*dt,q.z+v.z*dt,q.y))v.x=v.z=0;q.addScaledVector(v,dt);const f=floorAt(q.x,q.z,q.y);return q.y<=f+.1?f:null}
function throwPad(){const m=cyl(.4,.4,.14,0x35d6c4,0,0,0);m.position.copy(hand());thrown.push({m,v:aimV()});cool=.8;beep(420,.15,'sine',.12)}
function flights(dt){for(let i=thrown.length-1;i>=0;i--){const t=thrown[i],f=fly(t.m.position,t.v,dt);t.m.rotation.y+=9*dt;if(f!==null){pad(t.m.position.x,f,t.m.position.z);scene.remove(t.m);thrown.splice(i,1)}else if(t.m.position.y<-8){scene.remove(t.m);thrown.splice(i,1)}}
 arc.visible=!build&&!P.bus&&!P.glide&&P.inv[P.slot]?.k=='pad';if(!arc.visible)return;
 const q=hand(),v=aimV(),pts=[q.clone()];for(let i=0;i<50;i++){const f=fly(q,v,.06);pts.push(q.clone());if(f!==null)break}arc.geometry.dispose();arc.geometry=new T.BufferGeometry().setFromPoints(pts)}
function pickups(){for(const a of[P,...bots]){if(a.bus||a.glide||a.far)continue;const q=a.g.position;
 for(let i=loot.length-1;i>=0;i--){const l=loot[i];if(a!=P&&l.it.k=='pad'&&l.g.position.distanceTo(q)<1.8){a.pads=(a.pads||0)+l.it.n;unload(l);continue}if(l.it.k=='mat'&&l.g.position.distanceTo(q)<1.8){const t=l.it.t;a.res[t]=Math.min(999,a.res[t]+100);unload(l);if(a==P){say('+100 '+BM.find(m=>m[0]==t)[1]);beep(500,.08)}continue}if(l.it.k=='ammo'&&l.g.position.distanceTo(q)<1.8){a.ammo+=l.it.n;unload(l);if(a==P){say('+60 Munition');beep(700,.08)}}}
 if(a!=P&&a.pads&&a.on&&Math.hypot(q.x-zone.x,q.z-zone.z)>zone.r){a.pads--;pad(q.x,q.y,q.z)}
 if(pads.some(({g:{position:m}})=>Math.abs(q.x-m.x)<1.3&&Math.abs(q.z-m.z)<1.3&&Math.abs(q.y-m.y)<.6)){a.vy=27;a.glide=true;a.chute=false;a.hop=true;const d=a==P?yaw:a.g.rotation.y;a.kx=Math.sin(d)*13;a.kz=Math.cos(d)*13;q.y+=.3;if(a==P)beep(300,.4,'sine',.2)}}}
function item(){const r0=R(),r=r0<.45?0:r0<.72?1:r0<.88?2:r0<.97?3:4;if(R()<.13)return{k:'pad',r:3,n:2};if(R()<.22)return R()<.5?{k:'shield',r:2,n:1}:{k:'bandage',r:0,n:5};const k=['pistol','smg','ar','shot','snip','ar','shot'][R()*7|0];return{k,r,m:GUN[k][3]}}
function drop(x,y,z,it){const g=new T.Group();g.position.set(x,y+.6,z);gunModel(g,it.k,it.r);g.scale.setScalar(1.4);const ring=new T.Mesh(new T.TorusGeometry(.45,.05,6,20),new T.MeshBasicMaterial({color:RAR[it.r][0]}));ring.rotation.x=Math.PI/2;ring.position.y=-.3;g.add(ring);scene.add(g);loot.push({g,it})}
const unload=l=>{scene.remove(l.g);loot.splice(loot.indexOf(l),1)};
function start(){bots.forEach(b=>scene.remove(b.g));if(P)scene.remove(P.g);loot.forEach(l=>scene.remove(l.g));loot=[];fx.forEach(e=>scene.remove(e[0]));fx=[];
 solids.filter(o=>o.built).forEach(o=>scene.remove(o.m));solids=WORLD.slice();solids.forEach(o=>{o.hp=o.max;scene.add(o.m)});grid.clear();solids.forEach(gridAdd);chests.concat(drops).forEach(c=>c.userData.big&&scene.remove(c));chests=chests.filter(c=>!c.userData.big);drops=[];dropT=120;chests.forEach(c=>{c.visible=true;c.userData.used=false});
 for(let i=0;i<300;i++){const c=i<60,x=R()*(c?110:1700)-(c?55:850),z=R()*(c?110:1700)-(c?55:850);drop(x,volc(x,z),z,{k:'mat',r:0,n:100,t:['wood','stone','metal'][i%3]})}
 spots.forEach(p=>{drop(...p,item());ammoBox(p[0]+1.1,p[1],p[2]+.4)});for(let i=0;i<250;i++){const x=R()*1700-850,z=R()*1700-850;ammoBox(x,volc(x,z),z)}
 pads.forEach(m=>scene.remove(m.g));pads=[];thrown.forEach(t=>scene.remove(t.m));thrown=[];for(let i=0;i<250;i++){const x=R()*1700-850,z=R()*1700-850;drop(x,volc(x,z),z,item())}
 const base=()=>({hp:100,sh:0,vy:0,bus:true,kills:0,ammo:0,res:{wood:100,stone:0,metal:0}});
 P={...base(),g:outline(dress(skin?human(skin):addFace(human(0)))),slot:0,inv:[{k:'pick',r:0},null,null,null,null,null]};
 feed=[];$('feed').innerHTML='';bots=Array.from({length:99},(_,num)=>{const c=R()<.14?{x:R()*110-55,z:R()*110-55}:chests[R()*chests.length|0].position;return{...base(),name:'Bot '+(num+1),g:human(1+(R()*3|0)),jump:3+R()*35,w:null,heal:null,cd:0,think:R()*.3,react:0,bcd:0,stuck:0,side:1,tx:c.x,tz:c.z}});
 [P,...bots].forEach(a=>a.g.visible=false);busZ=R()*800-400;
 closeEdit();mine.clear();net.duel=false;sorting=null;zone={x:0,z:0,r:1300,nr:1300,t:360,phase:0,ox:0,oz:0};plan();t0=0;build=0;mouse=aim=0;state='play';equip(0);$('menu').style.display='none'}
function leave(a){a.bus=false;a.glide=true;a.chute=false;a.vy=0;a.g.visible=true;a.g.position.set(-900+t0*45,140,busZ)}
function plan(){const z=zone,r=[1300,700,420,250,130,60,1][Math.min(6,z.phase+1)],d=Math.max(0,z.nr-r)*.4,c=v=>Math.max(-600,Math.min(600,v));z.rr=r;z.nx=c(z.ox+(R()-.5)*d);z.nz=c(z.oz+(R()-.5)*d)}
function equip(i){P.slot=i;reload=0;const it=P.inv[i];gunModel(P.g.gun,it?it.k:'',it?it.r:0)}
function end(win){if(state!='play')return;state='menu';stats.g++;stats.k+=P.kills;if(win){stats.w++;shop.cba+=100;saveShop()}try{localStorage.setItem('sturm-stats',JSON.stringify(stats))}catch(_){}updStats();closeEdit();mouse=aim=0;keys={};document.exitPointerLock&&document.exitPointerLock();
 const r=$('res');r.className=win?'':'lose';r.style.display='flex';$('rt').textContent=win?'SIEG!':'VERLOREN';$('rs').textContent='Platz '+(win?1:bots.length+1)+', Abschüsse: '+P.kills+(win?' · +100 CBA':'');
 (win?[523,659,784,1047]:[392,330,262,196]).forEach((f,i)=>setTimeout(()=>beep(f,.35,'triangle',.15),i*180))}
function damage(v,n,by,storm){if(v.dead)return;if(v.remote){net.dmg+=n;return}if(!storm){const a=Math.min(v.sh,n);v.sh-=a;n-=a;v.foe=by;if(v==P)beep(110,.1,'sawtooth')}v.hp-=n;if(v.hp<=0)die(v,by)}
function pop(at,text,head){const v=at.clone().project(cam),d=document.createElement('div');d.className='dmg';d.textContent=text;d.style.left=(v.x+1)*innerWidth/2+'px';d.style.top=(1-v.y)*innerHeight/2+'px';d.style.color=head?'#ffd23f':'#fff';document.body.append(d);setTimeout(()=>d.remove(),700)}
let feed=[];
function die(v,by){if(net.duel){if(v==P){net.d++;newRound()}return}v.dead=true;feed=[...feed,(by==P?'Du':by?by.name:'Sturm / Sturz')+' ➜ '+(v==P?'Du':v.name)].slice(-4);$('feed').innerHTML=feed.join('<br>');const q=v.g.position;(v==P?v.inv.slice(1):[v.w,v.heal]).forEach((it,i)=>it&&drop(q.x+i*.8-1,q.y,q.z,it));
 if(v.ammo)ammoBox(q.x,q.y,q.z+1);
 if(by&&!by.dead){by.kills++;by.hp=Math.min(100,by.hp+20);by.sh=Math.min(100,by.sh+20);if(by==P){say('Gegner ausgeschaltet: +20 Leben, +20 Schild');beep(880,.2,'triangle')}}
 if(v==P){v.hp=0;return end(false)}scene.remove(v.g);bots.splice(bots.indexOf(v),1);if(!bots.length&&state=='play')end(true)}
const BG=new T.SphereGeometry(.07,8,6),BMAT=new T.MeshBasicMaterial({color:0xffc94a});
function tracer(a,b){const v=b.clone().sub(a),l=v.length()||1,m=new T.Mesh(BG,BMAT),fl=new T.Mesh(BG,BMAT);m.position.copy(a);m.scale.z=3;m.lookAt(b);fl.position.copy(a);fl.scale.setScalar(3);scene.add(m,fl);fx.push([m,l/110,v.multiplyScalar(110/l)],[fl,.04])}
/* Schüsse: Knall, Körper und Bass. d = Abstand zu dir (0 = eigener Schuss) */
let noise,bus_;const GUNSND={pistol:[.5,.16,3400,200],smg:[.38,.11,4200,230],ar:[.6,.22,2700,160],shot:[.85,.45,1600,95],snip:[.85,.7,2300,75]};
function shot(k,d=0,pan=0){if(!ac||!GUNSND[k]||d>90)return;const [v,len,cut,low]=GUNSND[k],a=v*S.vol*(d?S.other*.7*(1-d/90)**2:1);if(a<.005)return;
 if(!noise){noise=ac.createBuffer(1,ac.sampleRate,ac.sampleRate);const n=noise.getChannelData(0);for(let i=0;i<n.length;i++)n[i]=R()*2-1;bus_=ac.createDynamicsCompressor();bus_.connect(ac.destination)}
 const t=ac.currentTime,out=ac.createStereoPanner?ac.createStereoPanner():ac.createGain();if(out.pan)out.pan.value=pan;out.connect(bus_);
 const env=(src,vol,dur,node)=>{const g=ac.createGain();g.gain.setValueAtTime(vol,t);g.gain.exponentialRampToValueAtTime(.001,t+dur);(node?src.connect(node):src).connect(g).connect(out);src.start(t);src.stop(t+dur)};
 const hiss=(type,f,vol,dur)=>{const n=ac.createBufferSource(),q=ac.createBiquadFilter();n.buffer=noise;q.type=type;q.frequency.setValueAtTime(f,t);if(type=='lowpass')q.frequency.exponentialRampToValueAtTime(f*.2,t+dur);env(n,vol,dur,q)};
 if(d<30)hiss('highpass',2500,a*.7,.035);
 hiss('lowpass',cut*(1-d/110),a,len);
 const o=ac.createOscillator();o.frequency.setValueAtTime(low,t);o.frequency.exponentialRampToValueAtTime(low*.35,t+.14);env(o,a*.9,.16)}
function hear(k,q){const p=P.g.position,dx=q.x-p.x,dz=q.z-p.z,d=Math.hypot(dx,dz)||1;shot(k,d,Math.max(-.8,Math.min(.8,(Math.sin(yaw)*dz-Math.cos(yaw)*dx)/d)))}
const bars=[];
function showBar(o){const c=o.b.min.clone().add(o.b.max).multiplyScalar(.5);if(c.distanceTo(P.g.position)>60)return;
 if(!o.bar){o.bar=[0x111111,0x5ddc4a].map((col,i)=>{const sp=new T.Sprite(new T.SpriteMaterial({color:col,depthTest:false,fog:false}));sp.renderOrder=5+i;sp.position.copy(c);scene.add(sp);return sp});bars.push(o)}
 const f=Math.max(.001,Math.min(1,o.hp/(o.max||o.hp||1))),w=2.4*f;o.barT=2.5;o.bar[0].scale.set(2.55,.32,1);o.bar[1].scale.set(w,.2,1);o.bar[1].center.set(1.2/w,.5);o.bar[1].material.color.set(f>.6?0x5ddc4a:f>.3?0xffc629:0xff4d4d)}
function updBars(dt){for(let i=bars.length-1;i>=0;i--){const o=bars[i];o.barT-=dt;if(o.barT<=0||o.hp<=0||!solids.includes(o)){o.bar.forEach(x=>scene.remove(x));o.bar=null;bars.splice(i,1)}}}
function destroy(o){if(net.duel&&o.nk&&o.hp<=0)net.x=[...net.x,o.nk].slice(-10);scene.remove(o.m);const i=solids.indexOf(o);if(i<0)return;solids.splice(i,1);for(const k of o.c){const l=grid.get(k);l.splice(l.indexOf(o),1)}}

const ray=new T.Raycaster();
function cover(h){const from=P.g.position.clone();from.y+=P.crouch?1.6:2.1;const to=h?h.point:ray.ray.at(ray.far,new V()),w=los(from,to);if(!w||!w.m)return h;
 let n=h&&h.object;while(n){if(n==w.m)return h;n=n.parent}const d=to.clone().sub(from).normalize();R3.set(from,d);if(!R3.intersectBox(w.b,hitP))return h;const pt=hitP.clone();return pt.distanceTo(from)<to.distanceTo(from)-.3?{distance:pt.distanceTo(cam.position),point:pt,object:w.m}:h}
function fire(){const it=P.inv[P.slot];if(!it||cool>0||reload>0)return;const [name,dmg,rate,mag,range]=GUN[it.k];
 if(!rate){cool=1;if(it.k=='pad'){throwPad();if(!--it.n){P.inv[P.slot]=null;equip(0)}return}if(it.k=='bandage'){if(P.hp>=75)return say('Verband heilt nur bis 75');P.hp=Math.min(75,P.hp+15)}else{if(P.sh>=100)return say('Schild ist voll');P.sh=Math.min(100,P.sh+50)}beep(600,.3,'sine',.1);if(!--it.n){P.inv[P.slot]=null;equip(0)}return}
 if(mag&&!it.m)return doReload();
 cool=rate;if(mag){it.m--;shot(it.k)}
 const cd=cam.position.distanceTo(P.g.position);
 for(let i=0;i<(it.k=='shot'?8:1);i++){const sp=it.k=='shot'?(aim?.06:.09):aim||it.k=='snip'?.004:it.k=='pick'?0:.022;
  ray.setFromCamera({x:(R()-.5)*sp*(assist&&mag?.85:1)*(P.crouch?.6:1),y:(R()-.5)*sp*(assist&&mag?.85:1)},cam);ray.far=range+cd;
  const list=[...land,...around(),...bots.filter(b=>!b.bus).map(b=>b.g)],h0=ray.intersectObjects(list,true).find(h=>h.distance>cd-1.5),th=terrHit(ray.ray.origin,ray.ray.direction,Math.max(0,cd-1.5),h0?h0.distance:ray.far),h1=th!==undefined?{distance:th,point:ray.ray.at(th,new V()),object:null}:h0,h=cover(h1);
  if(mag)tracer(P.g.gun.getWorldPosition(new V()),h?h.point:ray.ray.at(range,new V()));
  if(!h)continue;let n=h.object,b,o;while(n&&!b&&!o){b=bots.find(q=>q.g==n);o=n.userData.o;n=n.parent}
  if(b){const head=h.point.y-b.g.position.y>2.13;const n=dmg*RAR[it.r][1]*(head&&mag?1.8:1);say((head?'Kopftreffer ':'Treffer ')+Math.round(n));pop(h.point,Math.round(n),head);damage(b,n,P)}
  else if(o&&solids.includes(o)){o.hp-=it.k=='pick'?50:dmg;showBar(o);burst(h.point,{wood:0xc28a4e,stone:0x9b9b95,metal:0xb8c8d8}[o.kind]);if(it.k=='pick'){P.res[o.kind]=Math.min(999,P.res[o.kind]+12);beep(160,.07,'triangle',.15)}if(o.hp<=0)destroy(o)}}}
function doReload(){const it=P.inv[P.slot];if(!it||!GUN[it.k][3]||it.m==GUN[it.k][3])return;if(!P.ammo)return say('Keine Munition');reload=1.6;say('Nachladen')}

/* Bauen: Raster 4 x 3 */
let rot=0,dropT=120,drops=[],bits=[];
function burst(p,col,n=6){for(let i=0;i<n;i++){const m=new T.Mesh(boxGeo(.16,.16,.16),mat(col));m.position.copy(p);scene.add(m);bits.push({m,v:new V(R()*5-2.5,R()*5,R()*5-2.5),t:.55})}}
function effects(dt){for(let i=bits.length-1;i>=0;i--){const b=bits[i];b.v.y-=16*dt;b.m.position.addScaledVector(b.v,dt);if((b.t-=dt)<=0){scene.remove(b.m);bits.splice(i,1)}}
 if((dropT-=dt)<=0){dropT=150;const s=Math.min(zone.r,250),x=zone.x+(R()-.5)*s,z=zone.z+(R()-.5)*s,g=new T.Group();box(2,1.5,2,0x7b3fc4,0,.75,0,g);box(2.1,.25,2.1,0xffd23f,0,1.6,0,g);ball(1.8,0xff9a3c,0,5.6,0,g);for(const a of[-.9,.9])box(.05,3,.05,0xeeeeee,a,3,0,g);g.position.set(x,volc(x,z)+90,z);g.userData.big=true;g.userData.used=true;scene.add(g);drops.push(g);say('Eine Versorgungskiste schwebt ein')}
 for(let i=drops.length-1;i>=0;i--){const g=drops[i],f=volc(g.position.x,g.position.z);g.position.y=Math.max(f,g.position.y-6*dt);if(g.position.y<=f){g.userData.used=false;chests.push(g);drops.splice(i,1)}}}
const growing=[];
function grow(key){for(const o of solids)if(o.key==key){o.full=o.hp;o.hp*=.4;o.age=0;growing.push(o)}}
function grows(dt){for(let i=growing.length-1;i>=0;i--){const o=growing[i];o.age+=dt;o.m.scale.y=Math.min(1,.15+o.age*5);o.hp=Math.min(o.full,o.hp+o.full*.15*dt);if(o.age>4||!solids.includes(o))growing.splice(i,1)}}
function spot(p=P.g.position,yw=yaw,pc=piece,up=pitch>.35,down=pitch<-.6,turn=rot){const d=Math.round(yw/(Math.PI/2)),dx=Math.round(Math.sin(d*Math.PI/2)),dz=Math.round(Math.cos(d*Math.PI/2)),g=volc(p.x,p.z),base=p.y-g<.6||p.anchor===undefined?(p.anchor=Math.round((p.y-g<.6?p.y:g)*10)/10):p.anchor,level=a=>base+(Math.floor((p.y+a-base)/4)+(up?1:0))*4,lv=level(.5),cx=Math.floor(p.x/5)*5+2.5,cz=Math.floor(p.z/5)*5+2.5;
 if(pc==0)return{w:dx?.35:5,h:4,d:dz?.35:5,x:cx+dx*2.5,y:lv+2,z:cz+dz*2.5};
 if(pc==1)return{w:5,h:.3,d:5,x:cx+dx*5,y:lv-.15,z:cz+dz*5};
 if(pc==2){const l=level(down?1:2.6);return{w:5,h:4,d:5,x:cx+(down?0:dx*5),y:l+2,z:cz+(down?0:dz*5),ramp:[[dx,dz],[dz,-dx],[-dx,-dz],[-dz,dx]][turn]}}
 return{w:5,h:.3,d:5,x:cx,y:lv+3.85,z:cz}}
function pieceMesh(s,c){if(s.ramp){const [dx,dz]=s.ramp,g=new T.Group();g.position.set(s.x,s.y,s.z);g.rotation.y=Math.atan2(dx,dz);const m=box(4.9,.25,6.4,c,0,0,0,g);m.rotation.x=-Math.atan2(4,5);scene.add(g);return g}return box(s.w,s.h,s.d,c,s.x,s.y,s.z)}
function place(){if(P.res[BM[bm][0]]<10)bm=Math.max(0,BM.findIndex(m=>P.res[m[0]]>=10));const [kind,,c,hp]=BM[bm];if(cool>0)return;if(P.res[kind]<10)return say('Zu wenig Material. Spitzhacke nutzen.');
 const s=spot();if(solids.some(o=>o.built&&o.key==JSON.stringify(s)))return;
 make(s,bm,0,JSON.stringify(s),hp);mine.add(JSON.stringify(s));grow(JSON.stringify(s));share(s,bm,0);burst(new V(s.x,s.y,s.z),0xd8c7a0,8);
 const p=P.g.position;if(s.ramp&&Math.abs(p.x-s.x)<2.5&&Math.abs(p.z-s.z)<2.5){const [a,b]=s.ramp,top=s.y-2+(a*(p.x-s.x)+b*(p.z-s.z)+2.5)/5*4;if(top>p.y&&top-p.y<4.1){p.y=top;P.vy=0}}P.res[kind]-=10;cool=.15;beep(330,.06)}
/* Bauteil erzeugen: mode = bearbeitete Form */
function make(s,bi,mode,key,hp){const [kind,,c]=BM[bi];
 const add=p=>{const o=solid(pieceMesh(p,c),kind,hp,new T.Box3().setFromCenterAndSize(new V(p.x,p.y,p.z),new V(p.w,p.h,p.d)));o.m.traverse(n=>n.material&&(n.material=tex(c,kind)));Object.assign(o,{max:BM[bi][3],built:1,key,s,bm:bi,mode,ramp:p.ramp})};
 if(s.ramp){let [a,b]=s.ramp;for(let i=0;i<mode;i++)[a,b]=[b,-a];add({...s,ramp:[a,b]})}
 else if(!mode)add(s)
 else if(s.h==4){const ax=s.w>1;for(let i=0;i<9;i++){if(mode>>i&1)continue;const col=i%3,len=col==1?2:1.5,off=(col-1)*1.75;add({x:s.x+(ax?off:0),z:s.z+(ax?0:off),y:s.y+1.338-(i/3|0)*4/3,w:ax?len:s.w,d:ax?s.d:len,h:4/3})}}
 else for(let i=0;i<4;i++)if(!(mode>>i&1))add({...s,w:2.5,d:2.5,x:s.x+(i&1?1.25:-1.25),z:s.z+(i&2?1.25:-1.25)})}
let ed=null,pick=0;const mine=new Set();
function rebuild(o,mask){if(net.duel)setTimeout(()=>share(o.s,o.bm,mask),0);const parts=solids.filter(q=>q.key==o.key);if(!parts.length)return;const hp=Math.min(...parts.map(q=>q.hp));parts.forEach(destroy);make(o.s,o.bm,mask,o.key,hp);beep(500,.1)}
function edit(quiet){if(P.bus||P.glide)return false;ray.setFromCamera({x:0,y:0},cam);const cd=cam.position.distanceTo(P.g.position);ray.far=cd+9;
 const h=ray.intersectObjects(around(),true).find(h=>h.distance>cd-1.5);let n=h&&h.object;while(n&&!n.userData.o)n=n.parent;
 const o=n&&n.userData.o;if(!o||!o.built||!mine.has(o.key)){if(!quiet)say('Nur eigene Bauteile lassen sich bearbeiten');return false}
 if(o.s.ramp){rebuild(o,(o.mode+1)%4);return true}
 const b=o.s,wallP=b.h==4,parts=solids.filter(q=>q.key==o.key);parts.forEach(q=>q.m.visible=false);
 const tiles=[...Array(wallP?9:4).keys()].map(i=>{const ax=b.w>1,col=i%3,len=col==1?2:1.5;
  const [w,h,d,x,y,z]=wallP?[ax?len:.5,4/3,ax?.5:len,b.x+(ax?(col-1)*1.75:0),b.y+1.338-(i/3|0)*4/3,b.z+(ax?0:(col-1)*1.75)]:[2.5,.4,2.5,b.x+(i&1?1.25:-1.25),b.y,b.z+(i&2?1.25:-1.25)];
  const t=new T.Mesh(new T.BoxGeometry(w*.92,h*.92,d*.92),new T.MeshBasicMaterial({transparent:true,depthWrite:false}));t.position.set(x,y,z);t.userData.i=i;t.add(new T.LineSegments(new T.EdgesGeometry(t.geometry),new T.LineBasicMaterial({color:0xe8f7ff})));scene.add(t);t.updateMatrixWorld();return t});
 ed={o,key:o.key,mask:o.mode,parts,tiles,paint:null};mouse=aim=0;return true}
function closeEdit(){if(!ed)return;ed.tiles.forEach(t=>scene.remove(t));ed.parts.forEach(q=>q.m.visible=true);ed=null}
function finishEdit(){const {o,mask,tiles}=ed;closeEdit();if(mask==(1<<tiles.length)-1)return say('Mindestens ein Feld muss bleiben');if(mask!=o.mode)rebuild(o,mask)}
/* Fadenkreuz über Felder ziehen, solange die Auswahltaste gehalten wird */
function editTick(){if(!ed)return;if(!solids.some(q=>q.key==ed.key)||ed.tiles[0].position.distanceTo(P.g.position)>15)return closeEdit();
 ray.setFromCamera({x:0,y:0},cam);ray.far=30;const h=ray.intersectObjects(ed.tiles)[0],i=h?h.object.userData.i:-1;
 if(!keys[K.select]&&!pick)ed.paint=null;else if(i>=0){if(ed.paint===null)ed.paint=ed.mask>>i&1^1;ed.mask=ed.paint?ed.mask|1<<i:ed.mask&~(1<<i)}
 ed.tiles.forEach((t,j)=>{const off=ed.mask>>j&1;t.material.color.set(off?0xbfe6ff:0x1e8fff);t.material.opacity=(off?.1:.55)+(j==i?.3:0)})}
const ghost=new T.Mesh(new T.BoxGeometry(1,1,1),new T.MeshBasicMaterial({color:0x55aaff,transparent:true,opacity:.35}));scene.add(ghost);
const storm=new T.Mesh(new T.CylinderGeometry(1,1,120,64,1,true),new T.MeshBasicMaterial({color:0x8a3df0,transparent:true,opacity:.35,side:T.DoubleSide,depthWrite:false}));scene.add(storm);
const bus=new T.Group();ball(5,0xffd23f,0,9,0,bus).scale.set(1.8,1,1);box(8,3,3,0x2563c9,0,0,0,bus);scene.add(bus);

const nearChest=(a=P)=>chests.find(c=>!c.userData.used&&c.position.distanceTo(a.g.position)<3);
const nearLoot=()=>loot.find(l=>l.it.k!='ammo'&&l.it.k!='mat'&&l.g.position.distanceTo(P.g.position)<2.2);
function openChest(c,a){c.visible=false;c.userData.used=true;const q=c.position;if(c.userData.big){drop(q.x-1.5,q.y,q.z,{k:'snip',r:4,m:1});drop(q.x+1.5,q.y,q.z-1,{k:'ar',r:4,m:30});a.res.stone+=100;a.res.metal+=100}let it=item();while(!GUN[it.k][3])it=item();drop(q.x+1,q.y,q.z+.6,it);drop(q.x-.2,q.y,q.z+1.2,R()<.5?{k:'shield',r:2,n:1}:{k:'bandage',r:0,n:5});a.ammo+=90;ammoBox(q.x-1,q.y,q.z+.4);a.res.wood+=30;if(a==P){beep(523,.15,'triangle',.15);setTimeout(()=>beep(784,.3,'triangle',.15),130)}}
function take(l){const it=l.it,same=!GUN[it.k][3]&&P.inv.find(x=>x&&x.k==it.k);unload(l);beep(700,.08);if(same){same.n+=it.n;return}
 let i=P.inv.indexOf(null);if(i<0){i=P.slot||1;const q=P.g.position;drop(q.x+2.5,q.y,q.z,P.inv[i])}P.inv[i]=it;if(GUN[it.k][3])P.ammo+=60;if(P.slot==0||P.slot==i)equip(i)}
function use(){if(P.bus||P.glide)return;const c=nearChest(),l=nearLoot();c?openChest(c,P):l&&take(l)}
const R3=new T.Ray(),hitP=new V();
function los(a,b){const d=b.clone().sub(a);let len=d.length(),best=null;for(let i=1,n=Math.ceil(len/4);i<n;i++){const t=i/n;if(volc(a.x+d.x*t,a.z+d.z*t)>a.y+d.y*t)return{}}
 R3.set(a,d.normalize());for(const o of along(a,b))if(R3.intersectBox(o.b,hitP)){let k=hitP.distanceTo(a);if(o.ramp)k=rampHit(o,a,R3.direction,len);if(k<len){len=k;best=o}}return best}
function rampHit(o,a,d,len){const b=o.b,[dx,dz]=o.ramp;for(let t=0;t<len;t+=.3){const x=a.x+d.x*t,y=a.y+d.y*t,z=a.z+d.z*t;if(x<b.min.x||x>b.max.x||z<b.min.z||z>b.max.z)continue;const u=dx?(dx>0?x-b.min.x:b.max.x-x):(dz>0?z-b.min.z:b.max.z-z);if(Math.abs(y-b.min.y-u/5*4)<.3)return t}return 1e9}
const chip=(o,n)=>{if(o&&solids.includes(o)){o.hp-=n;showBar(o);if(o.hp<=0)destroy(o)}};
const score=it=>it?GUN[it.k][1]*(it.k=='shot'?3:1)/GUN[it.k][2]*RAR[it.r][1]:0;
function botBuild(b,pc,yw){const mi=BM.findIndex(m=>b.res[m[0]]>=10);if(mi<0)return;const sp=spot(b.g.position,yw,pc,false,false,0),key=JSON.stringify(sp);if(solids.some(o=>o.built&&o.key==key))return;make(sp,mi,0,key,BM[mi][3]);b.res[BM[mi][0]]-=10;grow(key);return key}
function think(b){const q=b.g.position;let see=null,best=b.w?60:5;
 for(const a of[P,...bots]){if(a==b||a.bus||a.glide)continue;const d=q.distanceTo(a.g.position)*(a==b.foe?.6:1);if(d<best&&!los(q.clone().setY(q.y+1.5),a.g.position.clone().setY(a.g.position.y+1.3))){best=d;see=a}}
 if(!see&&b.foe&&!b.foe.dead&&b.editKey)see=b.foe;
 if(see&&see!=b.see)b.react=.5+R()*.5;b.see=see;b.goal=null;
 const near=(list,pos,max)=>{let r=null;for(const e of list){const d=q.distanceTo(pos(e));if(d<max){max=d;r=e}}return r};
 const l=near(loot.filter(l=>Math.abs(l.g.position.y-q.y)<2.5).filter(l=>l.it.k!='ammo'&&l.it.k!='pad'&&l.it.k!='mat').filter(l=>GUN[l.it.k][3]?score(l.it)>score(b.w):!b.heal),l=>l.g.position,b.w?25:90);
 if(l){b.goal=l.g.position;b.loot=l;return}b.loot=null;
 const c=near(chests.filter(c=>!c.userData.used&&Math.abs(c.position.y-q.y)<2),c=>c.position,b.w?30:60);if(c){b.goal=c.position;return}
 if(b.res.wood<150){const t=near(at(q.x,q.z).filter(o=>o.kind=='wood'&&!o.built),o=>o.m.position,14);if(t){b.goal=t.m.position;b.tree=t;return}}
 b.tree=null;if(Math.hypot(b.tx-q.x,b.tz-q.z)<3){b.tx=zone.x+(R()-.5)*Math.min(zone.r*1.3,1600);b.tz=zone.z+(R()-.5)*Math.min(zone.r*1.3,1600)}}
function drink(b){const h=b.heal;if(h.k=='shield')b.sh=Math.min(100,b.sh+50);else b.hp=Math.min(75,b.hp+15);b.cd=2;if(!--h.n)b.heal=null}
/* weit entfernte Gegner werden nur grob berechnet, das spart Leistung */
function farBot(b,dt,out){const q=b.g.position;b.wasFar=true;b.glide=false;if(!b.w&&t0>45){const k=['pistol','smg','ar','shot'][R()*4|0];b.w={k,r:R()*3|0,m:GUN[k][3]};b.ammo=90;gunModel(b.g.gun,k,b.w.r)}
 const spread=Math.min(zone.r*1.3,1600);if(out(q.x,q.z)){b.tx=zone.x;b.tz=zone.z}else if(Math.hypot(b.tx-q.x,b.tz-q.z)<5){b.tx=zone.x+(R()-.5)*spread;b.tz=zone.z+(R()-.5)*spread}
 const dx=b.tx-q.x,dz=b.tz-q.z,d=Math.hypot(dx,dz)||1;q.x+=dx/d*5*dt;q.z+=dz/d*5*dt;q.y=volc(q.x,q.z)}
/* Verlauf einer Runde: so viele Gegner sollen ungefähr noch leben */
function pace(){if(t0<60||state!='play')return;const C=[[60,95],[360,55],[900,25],[1500,8],[1800,3]];let want=3;for(let i=1;i<C.length;i++)if(t0<C[i][0]){const[a,x]=C[i-1],[c,y]=C[i];want=x+(y-x)*(t0-a)/(c-a);break}
 if(bots.length>want){const far=bots.filter(b=>b.far);if(far.length){const v=far[R()*far.length|0],by=bots[R()*bots.length|0];die(v,by==v?null:by)}}}
/* Mehrspieler: Raum mit Code, nur über presence (jeder sendet seinen ganzen Stand) */
const net={room:null,code:'',duel:false,go:0,seenGo:{},t:0};
const others=()=>net.room?net.room.peers().filter(q=>!q.sameTab&&q.kind=='viewer'):[];
function joinRoom(code){mpText('Der Online-Mehrspielermodus benötigt einen eigenen Server. Auf GitHub Pages läuft derzeit nur der Einzelspielermodus. Es werden keine kostenpflichtigen Cloud-Dienste aufgerufen.')}
function mpText(t){$('mpt').textContent=t}
const spawn=()=>{const q=P.g.position;q.set(net.side*30,200.5,net.side*8);q.anchor=200.5;yaw=-net.side*Math.PI/2;pitch=0;P.vy=0;P.hp=P.sh=100};
function clearBuilds(){closeEdit();for(const o of solids.filter(o=>o.built&&o.hp!==Infinity))destroy(o);net.b=[];net.x=[]}
function startDuel(){const me=net.room.peers().find(q=>q.sameTab),f=others()[0];if(!f)return;start();
 bots.forEach(b=>scene.remove(b.g));loot.forEach(l=>scene.remove(l.g));loot=[];dropT=1e9;zone.r=zone.nr=zone.rr=1e5;zone.t=1e9;
 const floor=(x,y,z,w,h,d,c)=>{const m=box(w,h,d,c,x,y,z);solid(m,'stone',Infinity).built=1};floor(0,200,0,80,1,60,0x6f9a55);for(const e of[-1,1]){floor(e*40,202,0,1,4,60,0x8a8f99);floor(0,202,e*30,80,4,1,0x8a8f99)}
 Object.assign(net,{duel:true,side:me.peer<f.peer?-1:1,dmg:0,d:0,foeDmg:0,foeD:0,b:[],x:[],peer:f.peer,gone:0});
 P.bus=false;P.glide=false;P.g.visible=true;P.inv=[{k:'pick',r:0},{k:'ar',r:3,m:30},{k:'shot',r:3,m:5},{k:'snip',r:3,m:1},{k:'pad',r:3,n:99},{k:'shield',r:2,n:99}];equip(1);spawn();
 const g=human(1+((+f.presence.sk|0)%3));net.foe={g,hp:100,sh:0,vy:0,remote:true,far:true,name:'Freund',res:{},kind:''};bots=[net.foe];say('1 gegen 1: wer zuerst 5 Punkte hat, gewinnt')}
function newRound(){clearBuilds();spawn();say('Stand '+net.foeD+' : '+net.d);if(net.d>=5)end(false);else if(net.foeD>=5)end(true)}
const num=a=>a.every(Number.isFinite);
function netTick(dt){if(!net.room)return;const f=others().find(q=>!net.duel||q.peer==net.peer),fp=f&&f.presence;
 if(state!='play'){const go=+fp?.go||0;if(f&&!(f.peer in net.seenGo))net.seenGo[f.peer]=go;const theirs=f&&go>net.seenGo[f.peer];if(theirs)net.seenGo[f.peer]=go;
  if(net.go||theirs){if(!theirs)net.room.presence({go:net.go,sk:skin});net.go=0;if(f){$('mp').style.display=$('res').style.display='none';$('menu').style.display='none';startDuel();return}}
  mpText('Raum '+net.code.toUpperCase()+': '+(net.room.connected?.()===false?'Verbindung wird aufgebaut':f?'Freund ist da, ihr könnt starten':'warte auf deinen Freund'));if(friend.visible!==!!f)friend.visible=!!f}
 if(!net.duel)return;
 if(state=='play'&&(net.gone=f?0:net.gone+dt)>8){state='menu';net.duel=false;mouse=aim=0;closeEdit();document.exitPointerLock&&document.exitPointerLock();$('menu').style.display=$('mp').style.display='flex';return}
 if((net.t-=dt)<=0){net.t=.1;const q=P.g.position,r=v=>Math.round(v*100)/100,it=P.inv[P.slot];net.room.presence({s:[r(q.x),r(q.y),r(q.z),r(yaw)],k:it?it.k:'',dmg:r(net.dmg),d:net.d,b:net.b,x:net.x,go:+net.room.peers().find(z=>z.sameTab)?.presence.go||0})}
 if(state!='play'||!fp?.s||!Array.isArray(fp.s)||!num(fp.s))return;const F=net.foe,[x,y,z,a]=fp.s,q=F.g.position,k=Math.min(1,dt*14),ox=q.x,oz=q.z;
 if(Math.hypot(x-q.x,z-q.z)>8)q.set(x,y,z);else{q.x+=(x-q.x)*k;q.y+=(y-q.y)*k;q.z+=(z-q.z)*k}F.g.rotation.y=a;F.on=true;anim(F,q.x-ox,q.z-oz,dt);
 if(F.kind!==fp.k&&Object.hasOwn(GUN,fp.k)){F.kind=fp.k;gunModel(F.g.gun,fp.k,3)}F.g.arms[0].rotation.x=F.g.arms[1].rotation.x=-1.2;
 const dmg=+fp.dmg||0,d=+fp.d||0;if(dmg<net.foeDmg)net.foeDmg=dmg;
 if(d>net.foeD){net.foeD=d;net.foeDmg=dmg;return newRound()}
 if(dmg>net.foeDmg){const n=Math.min(300,dmg-net.foeDmg);net.foeDmg=dmg;damage(P,n,F)}
 for(const e of Array.isArray(fp.b)?fp.b.slice(-24):[]){if(!Array.isArray(e)||!num(e))continue;const[bx,by,bz,w,h,dd,rx,rz,m,mode]=e,sp={x:bx,y:by,z:bz,w,h,d:dd};if(rx||rz)sp.ramp=[rx,rz];
  const key=JSON.stringify(e.slice(0,8)),old=solids.find(o=>o.nk==key);if(old&&old.mode==mode)continue;if(old)solids.filter(o=>o.nk==key).forEach(destroy);else if(F['h'+key])continue;F['h'+key]=1;
  const n0=solids.length;make(sp,m%3,mode,'f'+key,BM[m%3][3]);solids.slice(n0).forEach(o=>o.nk=key)}
 for(const key of Array.isArray(fp.x)?fp.x:[])solids.filter(o=>o.nk===key).forEach(destroy)}
/* eigenes Bauteil für den Freund merken */
function share(sp,bm,mode){if(!net.duel)return;const e=[sp.x,sp.y,sp.z,sp.w,sp.h,sp.d,sp.ramp?sp.ramp[0]:0,sp.ramp?sp.ramp[1]:0],key=JSON.stringify(e);net.b=[...net.b.filter(q=>JSON.stringify(q.slice(0,8))!=key),[...e,bm,mode]].slice(-24);for(const o of solids)if(o.key==JSON.stringify(sp))o.nk=key}
function botAI(b,dt,out){const q=b.g.position;
 if(b.bus){if(t0>b.jump)leave(b);return}
 if((b.think-=dt)<=0){b.think=.35;think(b)}
 b.cd-=dt;b.bcd-=dt;b.react-=dt;
 const e=b.see&&!b.see.dead&&!b.glide?b.see:null,outside=out(q.x,q.z);
 let gx=b.goal?b.goal.x:b.tx,gz=b.goal?b.goal.z:b.tz,mx,mz,face;
 if(outside){gx=zone.x;gz=zone.z}
 if(e){const p=e.g.position,dx=p.x-q.x,dz=p.z-q.z,d=Math.hypot(dx,dz)||1;face=Math.atan2(dx,dz);
  if(R()<dt)b.side*=-1;const f=d>18?1:d<5?-.6:0;mx=(dx*f+dz*b.side*.8)/d;mz=(dz*f-dx*b.side*.8)/d;
  if(b.editKey)mx=mz=0;else if(b.on&&R()<dt*.5)b.vy=9;
  if(b.foe==e&&b.bcd<=0){b.bcd=4.5;if(b.hp<40){botBuild(b,0,face+1.57);botBuild(b,0,face-1.57);botBuild(b,3,face)}if(d>15&&R()<.2)botBuild(b,2,face);b.editKey=botBuild(b,0,face);b.editT=.7;if(p.y>q.y+2)botBuild(b,2,face)}
  if(b.heal&&b.hp<45&&b.cd<=0){botBuild(b,0,face);drink(b)}
  if(b.react<=0&&b.cd<=0){const w=b.w;
   if(!w){if(d<3.5&&!los(q.clone().setY(q.y+1.5),p.clone().setY(p.y+1.3))){damage(e,e==P?10:20,b);b.cd=.5}}
   else if(!w.m){if(b.ammo){const n=Math.min(b.ammo,GUN[w.k][3]);w.m=n;b.ammo-=n}else b.w=null;b.cd=1.6}
   else if(!(w.k=='shot'&&d>25)){const [,dmg,rate]=GUN[w.k];w.m--;b.cd=Math.max(.2,rate*1.4);
    const from=q.clone().setY(q.y+1.5),to=p.clone().setY(p.y+1.3),wallHit=los(from,to),hit=!wallHit&&R()<Math.max(.07,.41-d/170);
    tracer(from,hit?to:to.clone().add(new V(R()*4-2,R()*2,R()*4-2)));hear(w.k,from);
    const n=dmg*RAR[w.r][1]*(w.k=='shot'?4:1)*(R()<.06?1.8:1)*(e==P?.6:.4);if(wallHit){if(!wallHit.key||wallHit.key!=b.editKey)chip(wallHit,n)}else if(hit)damage(e,n,b)}}
 }else{const dx=gx-q.x,dz=gz-q.z,d=Math.hypot(dx,dz);face=Math.atan2(dx,dz);if(d>1.3){mx=dx/d;mz=dz/d}
  if(b.loot&&loot.includes(b.loot)&&q.distanceTo(b.loot.g.position)<2.2){const it=b.loot.it;unload(b.loot);if(GUN[it.k][3]){if(b.w)drop(q.x,q.y,q.z,b.w);b.w=it;b.ammo+=60;gunModel(b.g.gun,it.k,it.r)}else b.heal=it;b.think=0}
  const c=nearChest(b);if(c)openChest(c,b);
  if(b.tree&&d<2.5&&b.cd<=0){chip(b.tree,50);b.res.wood+=12;b.cd=.5;if(!solids.includes(b.tree))b.tree=null}
  const h=b.heal;if(h&&b.cd<=0&&(h.k=='shield'?b.sh<100:b.hp<75))drink(b)}
 if(b.editKey&&(b.editT-=dt)<=0){const parts=solids.filter(o=>o.key==b.editKey),o=parts[0];if(o){const open=!o.mode;parts.forEach(destroy);make(o.s,o.bm,open?16:0,o.key,o.hp);if(open){b.editT=1.5;b.react=Math.min(b.react,.25)}else b.editKey=null}else b.editKey=null}
 if(b.glide){const dx=gx-q.x,dz=gz-q.z,d=Math.hypot(dx,dz)||1;mx=d>1?dx/d:0;mz=d>1?dz/d:0;face=Math.atan2(dx,dz)}
 b.g.rotation.y=face;b.g.arms[1].rotation.x=b.g.arms[0].rotation.x=-1.2;if(!b.w){const w=Math.sin(b.ph||0)*.9*(b.amp||0);b.g.arms[1].rotation.x=w;b.g.arms[0].rotation.x=-w}
 const v=(b.glide?30:6)*dt,ox=q.x,oz=q.z;move(b,(mx||0)*v,(mz||0)*v,dt);
 if((mx||mz)&&!b.glide&&Math.hypot(q.x-ox,q.z-oz)<v*.4){if((b.stuck+=dt)>.3&&b.on)b.vy=9;if(b.stuck>.8){const o=at(q.x+mx,q.z+mz).find(o=>!o.ramp&&o.b.distanceToPoint(hitP.set(q.x+mx,q.y+1,q.z+mz))<.6);if(o){chip(o,50);b.res[o.kind]+=12}b.stuck=.45}}else b.stuck=0}
const DEF={up:'KeyW',down:'KeyS',left:'KeyA',right:'KeyD',jump:'Space',sprint:'ShiftLeft',fire:'KeyF',dance:'KeyB',crouch:'KeyC',aim:'AltLeft',look:'Quote',use:'KeyE',edit:'KeyV',select:'KeyC',reload:'KeyR',sort:'KeyX',build:'KeyQ',mat:'KeyT',wall:'Digit1',floor:'Digit2',ramp:'Digit3',roof:'Digit4',s1:'Digit1',s2:'Digit2',s3:'Digit3',s4:'Digit4',s5:'Digit5',s6:'Digit6'},SENS={mouse:1,keys:1,touch:1,aim:1,vol:1,other:.7,edit:1.3};
const NAMES={up:'Vorwärts',down:'Zurück',left:'Links',right:'Rechts',jump:'Springen',sprint:'Sprinten',fire:'Schießen / Setzen',dance:'Tanzen (halten)',crouch:'Ducken (halten)',aim:'Zielen',look:'Von vorne ansehen (halten)',use:'Öffnen / Aufheben',edit:'Bearbeiten',select:'Felder wählen (halten)',reload:'Nachladen',sort:'Inventar sortieren',build:'Baumodus',mat:'Material wechseln',wall:'Wand',floor:'Boden',ramp:'Rampe (Dreieck)',roof:'Dach',s1:'Platz 1',s2:'Platz 2',s3:'Platz 3',s4:'Platz 4',s5:'Platz 5',s6:'Platz 6'};
let K={...DEF},S={...SENS},waiting=null;try{const o=JSON.parse(localStorage.getItem('sturm-opt'));Object.assign(K,o.K);Object.assign(S,o.S);if(o.v!=2&&(K.edit=='KeyG'||K.edit=='Digit5'))K.edit='KeyV';if(K.aim==K.edit)K.aim='AltLeft';if(K.look=='AltLeft'){K.look='Quote';K.aim='AltLeft'}}catch(_){}
skin=S.skin|0;
const save=()=>{try{localStorage.setItem('sturm-opt',JSON.stringify({K,S,v:2}))}catch(_){}};
const PIECES=['wall','floor','ramp','roof'],norm=c=>c.replace(/^Numpad(?=\d)/,'Digit').replace(/^(Alt|Shift|Control|Meta)Right$/,'$1Left'),bound=c=>Object.values(K).includes(c),withCmd=new Set();
const isFire=c=>c==K.fire||(!bound(c)&&(c=='MetaLeft'||c=='KeyX')),isAim=c=>c==K.aim||(!bound(c)&&c=='KeyV');
const label=c=>c.replace(/^(Key|Digit)/,'').replace(/^(Alt|Shift|Control|Meta)Left$/,'$1').replace('Space','Leertaste').replace('Quote','Ä');
function el(tag,par,text){const n=document.createElement(tag);if(text)n.textContent=text;par.append(n);return n}
function showOpt(){const o=$('opt');o.style.display='flex';o.innerHTML='';el('h2',o,'Einstellungen');el('div',o,'Skin auswählen');const sk=el('div',o);sk.className='keys';SKINS.forEach((q,i)=>{if(i>3&&!shop.own.includes(q[0]))return;const b=el('button',sk,q[0]);b.style.background='#'+q[1].toString(16).padStart(6,'0');if(i==skin)b.className='on';b.onclick=()=>{skin=i;S.skin=i;save();setPreview();showOpt()}});
 for(const [k,t,lo=.3,hi=2.5] of[['mouse','Empfindlichkeit Maus'],['keys','Empfindlichkeit Pfeiltasten'],['touch','Empfindlichkeit Touchpad / Finger'],['aim','Faktor beim Zielen'],['edit','Drehtempo beim Bearbeiten'],['vol','Lautstärke gesamt',0,1.5],['other','Lautstärke Gegner',0,1.5]]){const l=el('label',o),b=el('div',l,t+': '+S[k].toFixed(1)),r=el('input',l);Object.assign(r,{type:'range',min:lo,max:hi,step:.1,value:S[k]});r.oninput=()=>{S[k]=+r.value;b.textContent=t+': '+S[k].toFixed(1);save()}}
 const g=el('div',o);g.className='keys';for(const k in NAMES)el('button',g,NAMES[k]+': '+(waiting==k?'Taste drücken…':label(K[k]))).onclick=()=>{waiting=k;showOpt()};
 el('button',o,'Standard wiederherstellen').onclick=()=>{K={...DEF};S={...SENS};waiting=null;save();showOpt()};el('button',o,'Fertig').onclick=()=>{waiting=null;o.style.display='none'}}
const shared=(a,b)=>a=='edit'&&/^s\d/.test(b)||a=='crouch'&&b=='select';
function assign(c){const piece_=PIECES.includes(waiting);for(const k in K)if(k!=waiting&&K[k]==c&&PIECES.includes(k)==piece_&&!shared(k,waiting)&&!shared(waiting,k))K[k]=K[waiting];K[waiting]=c;save()}
onkeydown=e=>{const c=norm(e.code);if(waiting){e.preventDefault();if(c!='Escape')assign(c);waiting=null;return showOpt()}
 keys[c]=1;if(state!='play')return;if(c=='Space'||c.startsWith('Arrow')||c=='AltLeft'||e.altKey||e.metaKey)e.preventDefault();
 const n=+(c.match(/^Digit(\d)$/)||[])[1];
 if(ed){if(e.repeat)return;if(isFire(c)||c==K.edit)finishEdit();else if(c==K.reload)ed.mask=0;return}
 if(c==K.sort){if(!e.repeat){sorting=sorting===null?-1:null;cur=P.slot||1;build=0;mouse=0;keys={};if(sorting!==null&&document.exitPointerLock)document.exitPointerLock()}return}
 if(sorting!==null){const i=[1,2,3,4,5,6].findIndex(n=>K['s'+n]==c),step=c=='ArrowLeft'||c==K.left?-1:c=='ArrowRight'||c==K.right?1:0,ok=c=='Enter'||c=='NumpadEnter'||c==K.fire||c==K.jump||c==K.use;
  if(i>=0||step||ok){e.preventDefault();keys[c]=0;if(!e.repeat){if(step)cur=1+(cur-1+step+5)%5;else{if(i>=0)cur=i||cur;pickSlot(i>=0?i:cur)}hud()}return}}
 if(isFire(c)){mouse=1;return}
 if(isAim(c)){aim=1;return}
 if(e.metaKey)withCmd.add(c);
 if(e.repeat)return;
 if(c==K.jump){if(P.bus){if(t0>2)leave(P)}else if(P.glide)P.chute=true}
 if(c==K.build){build=!build;return}
 if(build&&c==K.reload){rot=(rot+1)%4;say('Rampe gedreht');return}
 const pc=PIECES.findIndex(p=>K[p]==c);
 if(build&&pc>=0){piece=pc;cool=0;if(!P.bus&&!P.glide)place();mouse=1;return}
 if(c==K.use)return use();if(c==K.edit&&edit(c.startsWith('Digit')))return;if(c==K.reload)return doReload();if(c==K.mat){bm=(bm+1)%3;return}
 const slot=[1,2,3,4,5,6].findIndex(i=>K['s'+i]==c);
 if(slot>=0){build=0;equip(slot)}else if(pc>=0){build=1;piece=pc}};
onkeyup=e=>{const c=norm(e.code);keys[c]=0;if(PIECES.some(p=>K[p]==c))mouse=0;if(isAim(c)){aim=0;e.preventDefault()}if(isFire(c)){mouse=0;if(c=='MetaLeft'){withCmd.forEach(k=>keys[k]=0);withCmd.clear()}}};
onblur=()=>{keys={};mouse=aim=0};
$('cfg').onclick=showOpt;$('shopb').onclick=showShop;$('mpb').onclick=()=>$('mp').style.display='flex';$('mpx').onclick=()=>$('mp').style.display='none';$('mpc').onclick=()=>{const c=Array.from({length:4},()=>'abcdefghjkmnpqrstuvwxyz23456789'[R()*31|0]).join('');$('mpi').value=c;joinRoom(c)};$('mpj').onclick=()=>joinRoom($('mpi').value);$('mps').onclick=()=>mpText('Online-Mehrspieler ist in dieser GitHub-Pages-Version nicht verfügbar. Der Einzelspielermodus funktioniert weiterhin.');$('back').onclick=()=>{$('res').style.display='none';$('menu').style.display='flex';$('go').textContent='Nochmal spielen'};
const cv=renderer.domElement;
cv.onmousedown=e=>{if(ed){pick=1;return}if(cv.requestPointerLock&&!document.pointerLockElement){try{const p=cv.requestPointerLock();p&&p.catch(()=>{})}catch(_){}}drag=true;moved=0;if(e.button==2)aim=1;else mouse=1};
onmouseup=e=>{drag=false;pick=0;if(e.button==2)aim=0;else mouse=0};oncontextmenu=e=>e.preventDefault();
onmousemove=e=>{if(!document.pointerLockElement&&!drag)return;const d=Math.abs(e.movementX)+Math.abs(e.movementY);if(d>3)assist=false;if(!document.pointerLockElement&&(moved+=d)>10)mouse=0;const s=(aim?.0012*S.aim:.0025)*S.mouse*(ed?S.edit:1);yaw-=e.movementX*s;pitch=Math.max(-1.45,Math.min(1.4,pitch-e.movementY*s))};
/* Lobby: eigene kleine Bühne bei Nacht */
const lobby=new T.Scene(),lcam=new T.PerspectiveCamera(42,1,.1,200);lobby.background=new T.Color(0x1d2a5c);
lobby.add(new T.HemisphereLight(0xbcd0ff,0x33204a,.9));{const l=new T.DirectionalLight(0xffd9a0,.9);l.position.set(3,6,5);lobby.add(l)}
cyl(1.5,1.75,.3,0x2b3a55,0,.15,0,lobby,40);cyl(1.3,1.3,.04,0xff9a3c,0,.32,0,lobby,40).material=new T.MeshBasicMaterial({color:0xff9a3c});cyl(1.1,1.1,.05,0x39486b,0,.34,0,lobby,40);
cyl(30,30,.2,0x2a2348,0,-.1,0,lobby,32);ball(2.2,0xfff1d0,9,9,-22,lobby).material=new T.MeshBasicMaterial({color:0xfff1d0});
for(let i=0;i<16;i++){const m=new T.Mesh(TREES[0],treeMat),x=(i<8?-1:1)*(4+(i%8)*1.7);m.position.set(x,0,-6-(i*5)%9);m.scale.setScalar(.6+(i%3)*.25);lobby.add(m)}
for(let i=0;i<5;i++)mesh(new T.ConeGeometry(7,5+i%3*3,5),0x3a3170,i*11-22,2,-32,lobby);
/* Shop: Währung CBA, Käufe werden in diesem Browser gespeichert */
const shop={cba:0,own:[],back:null,hat:null,pick:null};try{Object.assign(shop,JSON.parse(localStorage.getItem('sturm-shop')))}catch(_){}
const saveShop=()=>{try{localStorage.setItem('sturm-shop',JSON.stringify(shop))}catch(_){}};
const ITEMS=[...[4,5,6,7].map(i=>[SKINS[i][0],'skin',1000]),
['Kometenrucksack','back',300,t=>{box(.55,.65,.3,0xff7a2f,0,.45,-.55,t);ball(.17,0xffe066,0,.45,-.75,t)}],
['Libellenflügel','back',400,t=>{for(const e of[-1,1]){box(.8,.22,.04,0x8ff3ff,e*.55,.8,-.5,t).rotation.z=e*.5;box(.6,.18,.04,0xc59bff,e*.45,.4,-.5,t).rotation.z=-e*.4}}],
['Sternenkrone','hat',300,t=>{cyl(.26,.3,.14,0xffd23f,0,1.45,0,t);for(let a=0;a<5;a++)ball(.07,0xffd23f,Math.sin(a*1.26)*.24,1.58,Math.cos(a*1.26)*.24,t)}],
['Kopfhörer','hat',200,t=>{box(.72,.08,.1,0x222222,0,1.43,0,t);for(const e of[-.36,.36])ball(.14,0x35d6c4,e,1.08,0,t)}],
['Eisbrecher','pick',400,[0x1d4e89,0x8fe8ff]],['Goldschlägel','pick',500,[0x5a2d0c,0xffc629]]];
/* gekaufte Kosmetik anziehen */
function dress(g){g.gun.mine=true;for(const [n,type,,make_] of ITEMS)if((type=='back'||type=='hat')&&shop[type]==n)make_(g.torso);gunModel(g.gun,'pick',0);return g}
let armed=null,view='';
function showShop(){const o=$('shop');o.style.display='flex';o.innerHTML='';el('h2',o,'Shop · '+shop.cba+' CBA');el('div',o,'Ein Sieg bringt 100 CBA.');
 for(const [n,type,price] of ITEMS){const has=shop.own.includes(n),on=type=='skin'?SKINS[skin][0]==n:shop[type]==n;
  el('button',o,n+' ('+{skin:'Skin',back:'Rücken',hat:'Accessoire',pick:'Spitzhacke'}[type]+') · '+(on?'angelegt':has?'anlegen':armed==n?'nochmal klicken: kaufen':price+' CBA')).onclick=()=>{
   if(!has){if(shop.cba<price){armed=null;say('');showShop();el('div',o,'Dir fehlen '+(price-shop.cba)+' CBA für '+n);return}if(armed!=n){armed=n;return showShop()}shop.cba-=price;shop.own.push(n)}
   armed=null;if(type=='skin'){skin=SKINS.findIndex(q=>q[0]==n);S.skin=skin;save()}else shop[type]=has&&on?null:n;view=type;saveShop();updStats();setPreview();showShop()}}
 el('button',o,'Schließen').onclick=()=>{o.style.display='none';armed=null;view=''}}
let stats={g:0,w:0,k:0};try{Object.assign(stats,JSON.parse(localStorage.getItem('sturm-stats')))}catch(_){}
const updStats=()=>$('stats').textContent=shop.cba+' CBA · Runden '+stats.g+' · Siege '+stats.w+' · Abschüsse '+stats.k;updStats();
/* dunkle Konturen für einen kräftigen Comic-Look */
function outline(g){const m=new T.MeshBasicMaterial({color:0x14101a,side:T.BackSide}),l=[];g.traverse(o=>{if(o.isMesh&&o.geometry.type!='PlaneGeometry')l.push(o)});for(const o of l){const c=new T.Mesh(o.geometry,m);c.scale.setScalar(1.07);o.add(c)}return g}
let doll=null;const friend=human(1);scene.remove(friend);lobby.add(friend);friend.position.set(2.6,0,.5);friend.rotation.y=-.3;friend.visible=false;function setPreview(){if(doll)lobby.remove(doll);doll=human(skin);if(!skin)addFace(doll);dress(doll);outline(doll);scene.remove(doll);lobby.add(doll);doll.position.y=.36;doll.arms[0].rotation.z=-.22;doll.arms[1].rotation.z=.22}
setPreview();
$('go').onclick=()=>{try{ac=ac||new AudioContext();ac.resume()}catch(_){}start()};

let last=0,hudT=0,assist=false,held=0,swipe=0,finger=null,pivot=null,moved=0;
const tilt=v=>Math.max(-1.45,Math.min(1.4,v));
/* Zielhilfe: nur für Pfeiltasten und Zwei-Finger-Wischen, nur auf sichtbare Gegner */
function aimHelp(dt,turning){const k=P.inv[P.slot]?.k;if(!assist||build||ed||P.bus||!pivot||!k||!GUN[k][3]||!(mouse||aim||turning))return;
 let best,near=aim?.15:.11;for(const b of bots){if(b.bus)continue;const t=b.g.position.clone();t.y+=1.5;const v=t.clone().sub(pivot),l=v.length();if(l>100)continue;
  const y=Math.atan2(v.x,v.z)-yaw,dy=Math.atan2(Math.sin(y),Math.cos(y)),dp=Math.asin(v.y/l)-pitch,a=Math.hypot(dy,dp);if(a<near&&!los(pivot,t)){near=a;best=[dy,dp]}}
 if(best){const f=Math.min(1,(mouse?5:aim?4:2)*dt);yaw+=best[0]*f;pitch=tilt(pitch+best[1]*f)}}
addEventListener('wheel',e=>{if(state!='play')return;e.preventDefault();assist=true;swipe=.25;const k=(aim?.0016*S.aim:.004)*S.touch*(ed?S.edit:1);yaw+=e.deltaX*k;pitch=tilt(pitch+e.deltaY*k*.7)},{passive:false});
/* Finger auf dem Bildschirm (iPad): nur umsehen. preventDefault verhindert, dass ein Tippen als Mausklick schießt */
const screen3d=renderer.domElement,touch=(type,fn)=>screen3d.addEventListener(type,e=>{e.preventDefault();for(const t of e.changedTouches)fn(t)},{passive:false});
touch('touchstart',t=>{if(!finger)finger={id:t.identifier,x:t.clientX,y:t.clientY}});
touch('touchmove',t=>{if(!finger||t.identifier!==finger.id||state!='play')return;assist=true;swipe=.25;const k=(aim?.0025*S.aim:.006)*S.touch*(ed?S.edit:1);yaw-=(t.clientX-finger.x)*k;pitch=tilt(pitch-(t.clientY-finger.y)*k*.7);finger.x=t.clientX;finger.y=t.clientY});
for(const n of['touchend','touchcancel'])touch(n,t=>{if(finger&&t.identifier===finger.id)finger=null});
function loop(now){requestAnimationFrame(loop);const dt=Math.min(.05,(now-last)/1000);last=now;
 netTick(dt);if(state!='play'){lcam.aspect=cam.aspect;lcam.updateProjectionMatrix();lcam.position.set(0,2.5,8.5);lcam.lookAt(0,1.7,0);doll.rotation.y=Math.sin(now/1800)*.35+(view=='back'?Math.PI:0);{const w=now/160,d=now%12000>9000;doll.arms[0].rotation.x=d?Math.sin(w)*1.6-1:0;doll.arms[1].rotation.x=d?-Math.sin(w)*1.6-1:0;doll.position.y=.36+(d?Math.abs(Math.sin(w))*.2:Math.sin(now/600)*.02)}renderer.render(lobby,lcam);return}
 t0+=dt;cool-=dt;msgT-=dt;const p=P.g.position;
 const lr=(keys.ArrowLeft|0)-(keys.ArrowRight|0),ud=(keys.ArrowUp|0)-(keys.ArrowDown|0);if(lr||ud){assist=true;held+=dt}else held=0;
 const turn=(1.1+Math.min(1,held/(ed?.25:.45))*2)*(aim?.45*S.aim:1)*S.keys*(ed?S.edit:1)*dt;yaw+=lr*turn;pitch=tilt(pitch+ud*turn*.6);swipe-=dt;aimHelp(dt,lr||ud||swipe>0);
 const f=(keys[K.up]|0)-(keys[K.down]|0),s=(keys[K.right]|0)-(keys[K.left]|0),sp=(P.glide?30:P.crouch?3.2:keys[K.sprint]?9:6)*dt/(Math.hypot(f,s)||1),sin=Math.sin(yaw),cos=Math.cos(yaw);
 if(P.bus&&t0>40)leave(P);if(!P.bus){P.crouch=!!keys[K.crouch]&&P.on&&!ed;if(keys[K.jump]&&P.on)P.vy=9;
 move(P,(sin*f-cos*s)*sp,(cos*f+sin*s)*sp,dt);P.g.rotation.y=yaw;if(p.y<-5)damage(P,999,null,1)}else p.set(-900+t0*45,142,busZ);P.g.gun.position.y=aim?.65:.35;
 P.g.arms[1].rotation.x=mouse&&P.slot==0?-1.5+Math.sin(t0*14):-1.2;P.g.arms[0].rotation.x=-1;if(P.slot==0&&!mouse){const w=Math.sin(P.ph||0)*.9*(P.amp||0);P.g.arms[1].rotation.x=w;P.g.arms[0].rotation.x=-w}
 {const g=P.g,d=keys[K.dance]&&P.on&&!mouse,w=t0*9;g.arms[0].rotation.z=d?-1:0;g.arms[1].rotation.z=d?1:0;if(d){g.arms[0].rotation.x=Math.sin(w)*1.5-1;g.arms[1].rotation.x=-Math.sin(w)*1.5-1;g.torso.rotation.y=Math.sin(w/2)*.7;g.torso.position.y=.95+Math.abs(Math.sin(w))*.16}}
 if(reload>0){reload-=dt;if(reload<=0){const it=P.inv[P.slot],n=Math.min(P.ammo,GUN[it.k][3]-it.m);it.m+=n;P.ammo-=n}}
 if(mouse&&!keys[K.look]&&state=='play'&&!P.bus&&!P.glide&&!ed)build?place():fire();
 /* Sturm */
 zone.t-=dt;if(zone.t<=0&&zone.phase<6){zone.phase++;zone.nr=zone.rr;zone.ox=zone.nx;zone.oz=zone.nz;zone.t=[0,300,300,240,180,150,150][zone.phase];plan();say('Der Sturm zieht sich zusammen')}
 if(zone.r>zone.nr){const k=Math.min(1,dt*4/(zone.r-zone.nr));zone.x+=(zone.ox-zone.x)*k;zone.z+=(zone.oz-zone.z)*k;zone.r-=dt*4}
 storm.position.set(zone.x,50,zone.z);storm.scale.set(zone.r,1,zone.r);
 const out=(x,z)=>Math.hypot(x-zone.x,z-zone.z)>zone.r,dps=[1,1,1,2,5,10,10][zone.phase]/1.5;
 if(!P.bus&&out(p.x,p.z))damage(P,dps*dt,null,1);if(Math.hypot(p.x,p.z+620)<10&&p.y<46.6)damage(P,12*dt,null,1);
 for(const b of[...bots]){if(state!='play')break;if(b.dead||b.remote)continue;b.far=!b.bus&&b.g.position.distanceTo(P.g.position)>260;if(b.far){farBot(b,dt,out);continue}if(b.wasFar){b.wasFar=false;const q=b.g.position;q.y=floorAt(q.x,q.z,70)}botAI(b,dt,out);const q=b.g.position;if(!b.bus&&out(q.x,q.z))damage(b,dps*dt,null,1)}
 if(state=='play'){flights(dt);pickups()}loot.forEach(l=>l.g.rotation.y+=dt);for(const a of[P,...bots])if(a.fall){damage(a,a.fall,null,true);a.fall=0}grows(dt);updBars(dt);effects(dt);if(net.duel){P.ammo=999;for(const k in P.res)P.res[k]=999;for(const it of P.inv)if(it&&it.n)it.n=99}pace();
 fx.forEach(e=>e[2]&&e[0].position.addScaledVector(e[2],dt));fx=fx.filter(e=>(e[1]-=dt)>0||(scene.remove(e[0]),false));
 bus.visible=t0<42;bus.position.set(-900+t0*45,144,busZ);
 ghost.visible=!!build;if(build){const g=spot();ghost.position.set(g.x,g.y,g.z);ghost.scale.set(g.w,g.ramp?.3:g.h,g.d)}
 /* Kamera */
 const k=P.inv[P.slot]?.k,gun=!build&&k&&GUN[k][3],scope=aim&&k=='snip';cam.fov=aim&&gun?{pistol:55,smg:52,ar:42,shot:55,snip:18}[k]:70;cam.updateProjectionMatrix();
 $('sc').style.display=scope?'block':'none';const sz=(({pistol:16,smg:30,ar:22,shot:54,snip:6})[k]||10)*(aim?.6:1),cr=$('x').style;cr.width=cr.height=sz+'px';cr.borderRadius=k=='ar'?'0':'50%';
 const dir=new V(sin*Math.cos(pitch),Math.sin(pitch),cos*Math.cos(pitch)),head=p.clone().add(new V(0,P.crouch?2:2.6,0));
 const sv=new V(-cos,0,sin);ray.set(head,sv);ray.far=1.15;const sh=ray.intersectObjects(around(),true)[0];head.addScaledVector(sv,sh?Math.max(0,sh.distance-.25):1.15);
 ray.set(head,dir.clone().negate());ray.far=P.bus?18:scope?.6:aim?2.3:4.1;const hit=ray.intersectObjects([...land,...around()],true)[0];
 pivot=head.clone();cam.position.copy(head).addScaledVector(dir,-Math.max(.5,terrHit(ray.ray.origin,ray.ray.direction,.5,hit?hit.distance:ray.far)??(hit?hit.distance-.3:ray.far)));P.g.visible=!P.bus&&!scope&&cam.position.distanceTo(head)>1.3;cam.lookAt(head.addScaledVector(dir,10));
 const front=keys[K.look]&&!P.bus;P.g.gun.visible=!front;$('x').style.display=front?'none':'';
 if(front){P.g.visible=true;P.g.arms[0].rotation.x=P.g.arms[1].rotation.x=0;P.g.torso.rotation.set(0,0,0);cam.fov=40;cam.updateProjectionMatrix();cam.position.set(p.x+sin*3.6,p.y+2.2,p.z+cos*3.6);cam.lookAt(p.x,p.y+1.9,p.z)}
 sun.position.set(p.x+60,p.y+48,p.z+35);sun.target.position.copy(p);
 editTick();draw();if((hudT-=dt)<0){hudT=.1;hud()}}
/* eigene Symbole für die Leiste */
const ICON={pick:'<path d="M9 21L30 6l3 3L13 23z"/><path d="M22 2q14 0 20 14-9-8-18-7z"/>',
pistol:'<g fill="#e4ecf5"><path d="M12 5h25v7H26l-3 11h-9l3-11h-5z"/></g>',
smg:'<g fill="#c99bff"><path d="M8 5h28v8H8zM36 7h9v3h-9zM22 13h6v11h-6zM11 13h7l-3 8H9zM1 6h7v3H4v6H1z"/></g>',
ar:'<g fill="#a6e05e"><path d="M1 9h11V8h22v2h13v3H33v2H12l-9 5H1zM16 3h14v5h-3V5h-8v3h-3zM24 15h6q0 5 5 8l-6 1q-5-4-5-9zM14 15h5l-3 8h-4z"/></g>',
shot:'<path fill="#ff8a4c" d="M15 5h33v4H15zM15 11h29v4H15z"/><path fill="#d79a56" d="M0 12l9-6h8v10h-7l-9 6zM25 15h15v6H25z"/>',
snip:'<g fill="#62cdff"><path d="M0 13l9-3h18v2h21v2H25v2h-6l-2 7h-4l1-7-14 4zM10 3h22v5H10zM7 1h5v9H7zM30 1h5v9h-5zM18 8h6v2h-6z"/></g>',
bandage:'<path d="M10 6h28v12H10z"/><path fill="#d33" d="M22 8h4v3h3v3h-3v3h-4v-3h-3v-3h3z"/>',shield:'<path fill="#4db8ff" d="M20 2h8v5l6 6v6q0 4-4 4H18q-4 0-4-4v-6l6-6z"/>',pad:'<ellipse cx="24" cy="16" rx="19" ry="6" fill="#35d6c4"/><path fill="#ffd23f" d="M24 2l8 10H16z"/>'};
let sorting=null,cur=1;const TYP={pistol:'Pistole',smg:'MP',ar:'Gewehr',shot:'Pumpgun',snip:'Sniper'};
function pickSlot(i){if(i<1||i>5)return say('Die Spitzhacke bleibt auf Platz 1');if(sorting<0){sorting=i;beep(420,.08);return}[P.inv[sorting],P.inv[i]]=[P.inv[i],P.inv[sorting]];sorting=-1;equip(P.slot);beep(600,.1)}
$('bar').onpointerdown=e=>{const d=e.target.closest('.s');if(d&&sorting!==null&&!build){cur=+d.dataset.i||1;pickSlot(+d.dataset.i);hud()}};
function hud(){const p=P.g.position;
 $('top').innerHTML=`Am Leben: ${bots.length+1}<br>Abschüsse: ${P.kills}<br>Sturm: ${Math.max(0,zone.t|0)} s, Schaden ${[1,1,1,2,5,10,10][zone.phase]}`;
 $('hp').innerHTML=`Schild ${P.sh|0}<div class="b"><i style="width:${P.sh}%;background:#3ab0ff"></i></div>Leben ${Math.ceil(P.hp)}<div class="b"><i style="width:${P.hp}%;background:#5ddc4a"></i></div>Holz ${P.res.wood} / Stein ${P.res.stone} / Metall ${P.res.metal}<br>Munition ${P.ammo}`;
 $('bar').className='p'+(sorting!==null?' sort':'');
 $('bar').innerHTML=(build?['Wand','Boden','Rampe','Dach'].map((n,i)=>({n,on:i==piece,info:BM[bm][1],col:'#c28a4e',key:K[PIECES[i]]})):P.inv.map((it,i)=>({n:it?TYP[it.k]||GUN[it.k][0]:'',on:sorting!==null?i==cur:i==P.slot,pick:i==sorting,info:!it?'':GUN[it.k][3]?it.m+' | '+P.ammo:it.n?'x'+it.n:'',col:it&&i?RAR[it.r][0]:'#6b7a99',icon:it&&ICON[it.k],key:K['s'+(i+1)]})))
 .map((a,i)=>`<div class="s ${a.on?'on':''} ${a.pick?'pick':''}" data-i="${i}" style="border-color:${a.pick?'#35d6ff':a.on?(sorting!==null?'#ffd23f':'#fff'):a.col};background:${a.col}55"><b>${label(a.key)}</b>${a.icon?`<svg viewBox="0 0 48 24">${a.icon}</svg>`:''}<span>${a.n}</span><i>${a.info}</i></div>`).join('');
 const l=nearLoot();if(P.bus)$('msg').textContent=t0>2?label(K.jump)+': abspringen':'Gleich geht es los';else if(msgT<=0)$('msg').textContent=P.glide?(P.chute?'Fallschirm: mit WASD lenken':'Freier Fall, Leertaste öffnet den Schirm'):nearChest()?label(K.use)+': Truhe öffnen':l?label(K.use)+': '+GUN[l.it.k][0]+' aufheben':'';
 if(ed)$('msg').textContent='Felder wählen: '+label(K.select)+' oder Maustaste halten · '+label(K.edit)+': bestätigen · '+label(K.reload)+': zurücksetzen';
 if(sorting!==null)$('msg').textContent=(sorting<0?'Mit Pfeiltasten auf eine Waffe gehen, Enter: auswählen':'Auf den neuen Platz gehen, Enter: tauschen')+' · '+label(K.sort)+': schließen';
 const deg=(((180-yaw*180/Math.PI)%360)+360)%360;$('comp').textContent=[-45,-30,-15,0,15,30,45].map(o=>{const a=((Math.round((deg+o)/15)*15)%360+360)%360,n=a%45?a:['N','NO','O','SO','S','SW','W','NW'][a/45];return o?n:'['+n+']'}).join(' ');
 if(net.duel)$('top').textContent='1 gegen 1 · Du '+net.foeD+' : '+net.d+' Freund';
 const c=$('map').getContext('2d'),m=v=>75+v/12;c.fillStyle='#4f9a3f';c.fillRect(0,0,150,150);c.fillStyle='#fff';c.font='9px sans-serif';c.textAlign='center';
 c.fillStyle='#8a5a48';c.beginPath();c.arc(m(0),m(-620),10,0,7);c.fill();c.fillStyle='#fff';POI.forEach(q=>c.fillText(q[0],m(q[1]),m(q[2])));c.strokeStyle='#a04cff';c.lineWidth=3;c.beginPath();c.arc(m(zone.x),m(zone.z),zone.r/12,0,7);c.stroke();
 c.strokeStyle='#fff';c.lineWidth=1.5;c.beginPath();c.arc(m(zone.nx),m(zone.nz),zone.rr/12,0,7);c.stroke();
 c.fillStyle='#ffd23f';c.beginPath();c.arc(m(p.x),m(p.z),4,0,7);c.fill()}
requestAnimationFrame(loop);
</script></body></html>
