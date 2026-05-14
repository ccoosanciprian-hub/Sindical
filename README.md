import { useState, useEffect, useRef, useCallback } from "react";

const DEFAULT_CATEGORIES = [
  { id:"c1", name:"Convenios", icon:"📋", neon:"#00FFD1", description:"Acuerdos y convenios laborales", items:[
    {id:"i1",name:"Convenio General Industria",url:"https://www.ccoo.es"},
    {id:"i2",name:"Convenio Hostelería 2024",url:"https://www.ccoo.es"},
  ]},
  { id:"c2", name:"Calendario", icon:"📅", neon:"#FF2D78", description:"Festivos y jornadas laborales", items:[
    {id:"i3",name:"Calendario 2025 Madrid",url:"https://www.ccoo.es"},
    {id:"i4",name:"Calendario 2025 Cataluña",url:"https://www.ccoo.es"},
  ]},
  { id:"c3", name:"Derechos", icon:"⚖️", neon:"#A855F7", description:"Guías y normativa laboral", items:[
    {id:"i5",name:"Estatuto de los Trabajadores",url:"https://www.ccoo.es"},
    {id:"i6",name:"Ley de Igualdad",url:"https://www.ccoo.es"},
  ]},
  { id:"c4", name:"Formación", icon:"🎓", neon:"#FACC15", description:"Cursos y recursos formativos", items:[
    {id:"i7",name:"Catálogo de Cursos 2025",url:"https://www.ccoo.es"},
  ]},
  { id:"c5", name:"Noticias", icon:"📰", neon:"#38BDF8", description:"Actualidad del sindicato", items:[]},
  { id:"c6", name:"Delegados", icon:"🤝", neon:"#FB923C", description:"Directorio de delegados", items:[]},
  { id:"c7", name:"Salud Laboral", icon:"🏥", neon:"#4ADE80", description:"Prevención de riesgos", items:[]},
  { id:"c8", name:"Asesoría", icon:"🔒", neon:"#F472B6", description:"Consultas y asesoramiento legal", items:[]},
];

const ADMIN_PASSWORD = "ccoo2025";
const STORAGE_KEY = "ccoo_neon_v1";
const ICONS = ["📋","📅","⚖️","🎓","📰","🤝","🏥","🔒","📊","💼","🔧","🗂️","📢","🏛️","💡","📝","🔔","🌍","💰","✊"];
const NEONS = ["#00FFD1","#FF2D78","#A855F7","#FACC15","#38BDF8","#FB923C","#4ADE80","#F472B6","#60A5FA","#E879F9"];

function uid(){ return Math.random().toString(36).slice(2,10); }

const css = `
@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Rajdhani:wght@400;500;600;700&display=swap');

*,*::before,*::after{box-sizing:border-box;margin:0;padding:0;}

:root{
  --bg:#060610;
  --bg2:#0D0D1F;
  --bg3:#111128;
  --card:#0A0A1E;
  --border:rgba(255,255,255,0.07);
  --text:#E8E8FF;
  --sub:#6B6B99;
  --font-head:'Orbitron',sans-serif;
  --font-body:'Rajdhani',sans-serif;
}

body{
  font-family:var(--font-body);
  background:var(--bg);
  color:var(--text);
  min-height:100vh;
  -webkit-font-smoothing:antialiased;
}

.app{
  max-width:430px;
  margin:0 auto;
  min-height:100vh;
  display:flex;
  flex-direction:column;
  background:var(--bg);
  overflow-x:hidden;
  position:relative;
}

/* ambient glow bg */
.app::before{
  content:'';
  position:fixed;
  top:-20%;left:50%;
  transform:translateX(-50%);
  width:500px;height:500px;
  background:radial-gradient(ellipse,rgba(168,85,247,0.12) 0%,transparent 70%);
  pointer-events:none;
  z-index:0;
}

/* ── HEADER ── */
.header{
  background:rgba(6,6,16,0.92);
  backdrop-filter:blur(20px);
  border-bottom:1px solid rgba(0,255,209,0.15);
  padding:0 16px;
  display:flex;
  align-items:center;
  justify-content:space-between;
  height:64px;
  position:sticky;
  top:0;
  z-index:100;
}

.header-logo{
  display:flex;
  align-items:center;
  gap:10px;
  cursor:pointer;
  user-select:none;
}

.logo-emblem{
  width:42px;height:42px;
  border-radius:12px;
  background:var(--card);
  border:1.5px solid #00FFD1;
  display:flex;
  align-items:center;
  justify-content:center;
  font-family:var(--font-head);
  font-weight:900;
  font-size:11px;
  color:#00FFD1;
  letter-spacing:0px;
  text-align:center;
  line-height:1.1;
  box-shadow:0 0 12px rgba(0,255,209,0.4), inset 0 0 8px rgba(0,255,209,0.08);
  transition:transform 0.15s,box-shadow 0.15s;
  flex-shrink:0;
}

.logo-emblem:hover{
  box-shadow:0 0 20px rgba(0,255,209,0.7), inset 0 0 12px rgba(0,255,209,0.15);
}

.logo-text-wrap{}
.logo-text{
  font-family:var(--font-head);
  font-size:16px;
  font-weight:700;
  color:#00FFD1;
  letter-spacing:2px;
  text-shadow:0 0 10px rgba(0,255,209,0.6);
  line-height:1;
}
.logo-sub{
  font-size:10px;
  color:var(--sub);
  letter-spacing:1px;
  margin-top:2px;
  font-family:var(--font-body);
  font-weight:500;
}

.btn-icon{
  width:40px;height:40px;
  border:1px solid rgba(255,255,255,0.1);
  border-radius:10px;
  background:rgba(255,255,255,0.05);
  color:var(--text);
  font-size:16px;
  cursor:pointer;
  display:flex;align-items:center;justify-content:center;
  transition:all 0.15s;
}
.btn-icon:active{transform:scale(0.9);border-color:rgba(0,255,209,0.5);}

.admin-pill{
  font-family:var(--font-head);
  font-size:8px;
  letter-spacing:1px;
  color:#00FFD1;
  border:1px solid #00FFD1;
  border-radius:4px;
  padding:2px 6px;
  box-shadow:0 0 8px rgba(0,255,209,0.4);
}

/* ── BACK BAR ── */
.back-bar{
  display:flex;
  align-items:center;
  gap:8px;
  padding:12px 16px;
  background:rgba(10,10,30,0.8);
  border-bottom:1px solid var(--border);
  cursor:pointer;
  font-family:var(--font-head);
  font-size:12px;
  letter-spacing:1px;
  color:var(--sub);
  transition:color 0.15s;
  backdrop-filter:blur(10px);
}
.back-bar:active{color:var(--text);}
.back-arrow{font-size:18px;color:#00FFD1;}

/* ── MAIN ── */
.main{
  flex:1;
  padding:16px;
  padding-bottom:90px;
  position:relative;
  z-index:1;
}

.section-title{
  font-family:var(--font-head);
  font-size:18px;
  font-weight:700;
  color:var(--text);
  letter-spacing:2px;
  margin-bottom:2px;
}
.section-sub{
  font-size:13px;
  color:var(--sub);
  margin-bottom:18px;
  font-weight:500;
  letter-spacing:0.5px;
}

/* ── GRID ── */
.dashboard-grid{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:12px;
}

/* ── NEON CARD ── */
.neon-card{
  background:var(--card);
  border-radius:20px;
  padding:18px 14px;
  cursor:pointer;
  position:relative;
  overflow:hidden;
  display:flex;
  flex-direction:column;
  gap:10px;
  min-height:130px;
  border:1px solid var(--border);
  transition:transform 0.15s, box-shadow 0.2s;
}

.neon-card::before{
  content:'';
  position:absolute;
  inset:0;
  border-radius:20px;
  padding:1px;
  background:linear-gradient(135deg,var(--nc) 0%,transparent 60%);
  -webkit-mask:linear-gradient(#fff 0 0) content-box,linear-gradient(#fff 0 0);
  -webkit-mask-composite:xor;
  mask-composite:exclude;
  opacity:0.6;
}

.neon-card::after{
  content:'';
  position:absolute;
  bottom:0;right:0;
  width:80px;height:80px;
  background:radial-gradient(circle,var(--nc) 0%,transparent 70%);
  opacity:0.08;
  border-radius:50%;
}

.neon-card:active{
  transform:scale(0.96);
  box-shadow:0 0 20px var(--nc-shadow,rgba(0,255,209,0.2));
}

/* ICON WRAPPER — dark pill like the screenshot */
.card-icon-wrap{
  width:52px;height:52px;
  border-radius:14px;
  background:#111128;
  border:1px solid var(--nc);
  display:flex;
  align-items:center;
  justify-content:center;
  font-size:24px;
  box-shadow:0 0 10px var(--nc-shadow,rgba(0,255,209,0.3)), inset 0 0 6px rgba(255,255,255,0.03);
  position:relative;
  z-index:1;
  flex-shrink:0;
}

.card-name{
  font-family:var(--font-head);
  font-size:12px;
  font-weight:700;
  letter-spacing:1px;
  color:var(--text);
  line-height:1.3;
  position:relative;
  z-index:1;
}

.card-count{
  font-size:11px;
  color:var(--nc);
  font-weight:600;
  letter-spacing:0.5px;
  margin-top:auto;
  position:relative;
  z-index:1;
  text-shadow:0 0 8px var(--nc);
}

.card-edit-btn{
  position:absolute;
  top:10px;right:10px;
  width:26px;height:26px;
  border-radius:8px;
  border:1px solid rgba(255,255,255,0.1);
  background:rgba(255,255,255,0.05);
  color:var(--sub);
  font-size:11px;
  cursor:pointer;
  display:flex;align-items:center;justify-content:center;
  z-index:2;
}

/* ── CATEGORY VIEW ── */
.cat-header{
  background:var(--bg3);
  border-radius:18px;
  padding:20px;
  margin-bottom:14px;
  display:flex;
  align-items:center;
  gap:16px;
  border:1px solid var(--border);
  position:relative;
  overflow:hidden;
}

.cat-header::after{
  content:'';
  position:absolute;
  right:-20px;top:-20px;
  width:100px;height:100px;
  background:radial-gradient(circle,var(--nc) 0%,transparent 70%);
  opacity:0.07;
  border-radius:50%;
}

.cat-icon-xl{
  width:60px;height:60px;
  border-radius:16px;
  background:#0A0A1E;
  border:1.5px solid var(--nc);
  display:flex;align-items:center;justify-content:center;
  font-size:28px;
  box-shadow:0 0 16px var(--nc-shadow,rgba(0,255,209,0.3));
  flex-shrink:0;
}

.cat-name-xl{
  font-family:var(--font-head);
  font-size:18px;
  font-weight:700;
  letter-spacing:1px;
  color:var(--nc);
  text-shadow:0 0 10px var(--nc-shadow);
}

.cat-desc{
  font-size:13px;
  color:var(--sub);
  margin-top:3px;
  font-weight:500;
  letter-spacing:0.3px;
}

/* ── ITEMS ── */
.items-list{
  display:flex;
  flex-direction:column;
  gap:10px;
}

.item-card{
  background:var(--bg3);
  border-radius:14px;
  padding:14px;
  display:flex;
  align-items:center;
  gap:12px;
  border:1px solid var(--border);
  cursor:pointer;
  text-decoration:none;
  color:inherit;
  transition:border-color 0.15s, transform 0.12s;
  position:relative;
  overflow:hidden;
}

.item-card:active{transform:scale(0.98);border-color:var(--nc);}

.item-icon-pill{
  width:42px;height:42px;
  border-radius:12px;
  background:#0A0A1E;
  border:1px solid var(--nc);
  display:flex;align-items:center;justify-content:center;
  font-size:18px;
  box-shadow:0 0 8px var(--nc-shadow,rgba(0,255,209,0.2));
  flex-shrink:0;
}

.item-info{flex:1;min-width:0;}
.item-name{
  font-weight:600;
  font-size:14px;
  color:var(--text);
  letter-spacing:0.3px;
  white-space:nowrap;overflow:hidden;text-overflow:ellipsis;
}
.item-url{font-size:11px;color:var(--sub);margin-top:2px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;}

.item-arrow{font-size:18px;color:var(--nc);text-shadow:0 0 6px var(--nc);}
.item-del{
  width:28px;height:28px;border:none;
  background:rgba(255,45,120,0.1);border-radius:8px;
  color:#FF2D78;font-size:12px;cursor:pointer;
  display:flex;align-items:center;justify-content:center;
  border:1px solid rgba(255,45,120,0.2);
}

/* ── EMPTY ── */
.empty-state{
  text-align:center;padding:48px 20px;color:var(--sub);
}
.empty-icon{font-size:48px;margin-bottom:14px;opacity:0.5;}
.empty-state p{font-size:13px;line-height:1.6;letter-spacing:0.5px;}

/* ── ADD ITEM FORM ── */
.add-form{
  background:var(--bg3);
  border-radius:16px;
  padding:18px;
  margin-top:12px;
  border:1px dashed rgba(0,255,209,0.3);
}

.form-title{
  font-family:var(--font-head);
  font-size:13px;
  letter-spacing:1px;
  color:#00FFD1;
  margin-bottom:14px;
}

.form-field{display:flex;flex-direction:column;gap:5px;margin-bottom:12px;}
.form-label{font-size:11px;font-weight:700;color:var(--sub);text-transform:uppercase;letter-spacing:1px;}

.form-input{
  width:100%;
  background:rgba(255,255,255,0.04);
  border:1px solid rgba(255,255,255,0.1);
  border-radius:10px;
  padding:10px 12px;
  font-family:var(--font-body);
  font-size:14px;
  color:var(--text);
  outline:none;
  transition:border-color 0.15s;
}
.form-input:focus{border-color:rgba(0,255,209,0.5);background:rgba(0,255,209,0.03);}
.form-input::placeholder{color:var(--sub);}

textarea.form-input{resize:vertical;min-height:80px;}

.form-actions{display:flex;gap:8px;}

/* ── BUTTONS ── */
.btn{
  border:none;
  border-radius:10px;
  padding:11px 18px;
  font-family:var(--font-head);
  font-size:12px;
  font-weight:700;
  letter-spacing:1px;
  cursor:pointer;
  display:flex;align-items:center;justify-content:center;gap:8px;
  transition:transform 0.12s,opacity 0.15s;
}
.btn:active{transform:scale(0.95);}

.btn-primary{
  background:linear-gradient(135deg,#00FFD1,#00B894);
  color:#060610;
  flex:1;
}
.btn-secondary{
  background:rgba(255,255,255,0.07);
  color:var(--sub);
  border:1px solid var(--border);
}
.btn-ghost{
  background:transparent;
  color:#00FFD1;
  border:1px solid rgba(0,255,209,0.4);
  width:100%;
  margin-top:10px;
}
.btn-danger{
  background:rgba(255,45,120,0.1);
  color:#FF2D78;
  border:1px solid rgba(255,45,120,0.3);
}

/* ── FAB ── */
.fab{
  position:fixed;
  bottom:84px;right:20px;
  width:54px;height:54px;
  background:linear-gradient(135deg,#00FFD1,#00B894);
  color:#060610;
  border-radius:16px;
  border:none;
  font-size:24px;
  cursor:pointer;
  box-shadow:0 4px 20px rgba(0,255,209,0.4);
  display:flex;align-items:center;justify-content:center;
  z-index:90;
  transition:transform 0.15s,box-shadow 0.15s;
}
.fab:active{transform:scale(0.9);}

/* ── FOOTER ── */
.footer{
  position:fixed;
  bottom:0;left:50%;transform:translateX(-50%);
  width:100%;max-width:430px;
  background:rgba(6,6,16,0.95);
  backdrop-filter:blur(20px);
  border-top:1px solid rgba(0,255,209,0.1);
  display:flex;
  align-items:center;
  justify-content:space-around;
  height:68px;
  z-index:100;
  padding:0 8px;
}

.footer-btn{
  flex:1;height:100%;
  border:none;background:transparent;
  display:flex;flex-direction:column;align-items:center;justify-content:center;
  gap:3px;cursor:pointer;
  color:var(--sub);
  font-size:10px;
  font-family:var(--font-head);
  font-weight:700;
  letter-spacing:0.8px;
  transition:color 0.15s;
}
.footer-btn.active{color:#00FFD1;text-shadow:0 0 10px rgba(0,255,209,0.6);}
.footer-btn.active .ficon{filter:drop-shadow(0 0 6px rgba(0,255,209,0.8));}
.ficon{font-size:22px;transition:filter 0.15s;}

/* ── OVERLAY / SHEET ── */
.overlay{
  position:fixed;inset:0;
  background:rgba(0,0,0,0.75);
  backdrop-filter:blur(6px);
  z-index:200;
  display:flex;
  align-items:flex-end;
  animation:fadeIn 0.2s ease;
}
@keyframes fadeIn{from{opacity:0}to{opacity:1}}

.sheet{
  background:var(--bg2);
  width:100%;
  border-radius:24px 24px 0 0;
  padding:24px;
  animation:slideUp 0.25s cubic-bezier(0.32,0.72,0,1);
  max-height:88vh;
  overflow-y:auto;
  border-top:1px solid rgba(0,255,209,0.2);
}
@keyframes slideUp{from{transform:translateY(100%)}to{transform:translateY(0)}}

.sheet-handle{
  width:40px;height:4px;
  background:rgba(255,255,255,0.1);
  border-radius:2px;
  margin:0 auto 20px;
}
.sheet-title{
  font-family:var(--font-head);
  font-size:16px;
  font-weight:700;
  letter-spacing:1.5px;
  color:var(--text);
  margin-bottom:20px;
}

/* ── ICON PICKER ── */
.icon-grid{
  display:grid;
  grid-template-columns:repeat(5,1fr);
  gap:8px;
  margin-top:8px;
}
.icon-btn{
  aspect-ratio:1;
  background:rgba(255,255,255,0.04);
  border:1px solid rgba(255,255,255,0.08);
  border-radius:12px;
  font-size:22px;
  cursor:pointer;
  display:flex;align-items:center;justify-content:center;
  transition:all 0.12s;
}
.icon-btn.selected{
  border-color:#00FFD1;
  background:rgba(0,255,209,0.08);
  box-shadow:0 0 8px rgba(0,255,209,0.3);
}

.neon-dots{
  display:flex;flex-wrap:wrap;gap:8px;margin-top:8px;
}
.neon-dot{
  width:30px;height:30px;
  border-radius:50%;
  border:2px solid transparent;
  cursor:pointer;
  transition:transform 0.12s;
  position:relative;
}
.neon-dot.selected{
  transform:scale(1.2);
  border-color:white;
  box-shadow:0 0 10px currentColor;
}

/* ── TOAST ── */
.toast{
  position:fixed;
  top:76px;left:50%;transform:translateX(-50%);
  background:var(--bg3);
  border:1px solid rgba(0,255,209,0.3);
  color:#00FFD1;
  padding:10px 20px;
  border-radius:50px;
  font-size:13px;
  font-weight:600;
  font-family:var(--font-head);
  letter-spacing:0.5px;
  z-index:300;
  white-space:nowrap;
  box-shadow:0 0 20px rgba(0,255,209,0.2);
  animation:toastIn 0.2s ease, toastOut 0.2s ease 2.3s forwards;
}
@keyframes toastIn{from{opacity:0;transform:translateX(-50%) translateY(-8px)}to{opacity:1;transform:translateX(-50%) translateY(0)}}
@keyframes toastOut{to{opacity:0;transform:translateX(-50%) translateY(-8px)}}

/* ── ADMIN ── */
.admin-card{
  background:var(--bg3);
  border-radius:16px;
  padding:18px;
  margin-bottom:12px;
  border:1px solid rgba(0,255,209,0.2);
}
.admin-action{
  width:100%;
  display:flex;align-items:center;gap:14px;
  padding:14px;
  background:rgba(255,255,255,0.03);
  border:1px solid rgba(255,255,255,0.07);
  border-radius:12px;
  cursor:pointer;
  text-align:left;
  color:var(--text);
  margin-bottom:8px;
  transition:border-color 0.15s,background 0.15s;
  font-family:var(--font-body);
}
.admin-action:active{border-color:rgba(0,255,209,0.4);background:rgba(0,255,209,0.04);}
.aicon{font-size:22px;}
.alabel{font-size:14px;font-weight:600;letter-spacing:0.3px;}
.adesc{font-size:11px;color:var(--sub);margin-top:1px;letter-spacing:0.3px;}

.divider{height:1px;background:rgba(255,255,255,0.06);margin:16px 0;}
.info-box{
  background:rgba(0,255,209,0.04);
  border-left:2px solid #00FFD1;
  border-radius:8px;
  padding:12px;
  font-size:12px;
  color:var(--sub);
  line-height:1.6;
  letter-spacing:0.3px;
}

.edit-inline{
  background:rgba(0,255,209,0.04);
  border:1px dashed rgba(0,255,209,0.3);
  border-radius:16px;
  padding:14px;
  margin-bottom:12px;
  grid-column:1/-1;
}

::-webkit-scrollbar{width:3px;}
::-webkit-scrollbar-track{background:transparent;}
::-webkit-scrollbar-thumb{background:rgba(0,255,209,0.2);border-radius:4px;}
`;

function Toast({msg,onDone}){
  useEffect(()=>{const t=setTimeout(onDone,2600);return()=>clearTimeout(t);},[onDone]);
  return <div className="toast">{msg}</div>;
}

export default function App(){
  const [cats,setCats]=useState(DEFAULT_CATEGORIES);
  const [view,setView]=useState("dashboard");
  const [sel,setSel]=useState(null);
  const [isAdmin,setIsAdmin]=useState(false);
  const [showLogin,setShowLogin]=useState(false);
  const [showAddCat,setShowAddCat]=useState(false);
  const [showAddItem,setShowAddItem]=useState(false);
  const [editId,setEditId]=useState(null);
  const [editData,setEditData]=useState({});
  const [toast,setToast]=useState(null);
  const [pw,setPw]=useState("");
  const [pwErr,setPwErr]=useState(false);
  const [importTxt,setImportTxt]=useState("");
  const [showImport,setShowImport]=useState(false);
  const [newCat,setNewCat]=useState({name:"",icon:"📋",neon:"#00FFD1",description:""});
  const [newItem,setNewItem]=useState({name:"",url:""});
  const lpTimer=useRef(null);

  useEffect(()=>{
    (async()=>{try{const s=await window.storage.get(STORAGE_KEY);if(s?.value){const p=JSON.parse(s.value);if(p?.categories)setCats(p.categories);}}catch(_){}})();
  },[]);

  const save=useCallback(async(c)=>{try{await window.storage.set(STORAGE_KEY,JSON.stringify({categories:c}));}catch(_){}},[]);
  const update=useCallback((c)=>{setCats(c);save(c);},[save]);

  useEffect(()=>{if(sel){const u=cats.find(c=>c.id===sel.id);if(u)setSel(u);}},[cats]);

  const showT=(m)=>{setToast(null);setTimeout(()=>setToast(m),10);};

  const handleShare=async()=>{
    if(navigator.share)try{await navigator.share({title:"CCOO Portal",url:window.location.href});}catch(_){}
    else{try{await navigator.clipboard.writeText(window.location.href);showT("✅ ENLACE COPIADO");}catch(_){}}
  };

  const onLogoDown=()=>{lpTimer.current=setTimeout(()=>setShowLogin(true),800);};
  const onLogoUp=()=>clearTimeout(lpTimer.current);

  const doLogin=()=>{
    if(pw===ADMIN_PASSWORD){setIsAdmin(true);setShowLogin(false);setPw("");setPwErr(false);showT("🔓 MODO EDITOR");}
    else setPwErr(true);
  };

  const doLogout=()=>{setIsAdmin(false);if(view==="admin")setView("dashboard");showT("🔒 SESIÓN CERRADA");};

  const doExport=()=>{
    const b=new Blob([JSON.stringify({categories:cats},null,2)],{type:"application/json"});
    const a=document.createElement("a");a.href=URL.createObjectURL(b);a.download="ccoo-neon.json";a.click();
    showT("📦 EXPORTADO");
  };

  const doImport=()=>{
    try{const p=JSON.parse(importTxt);if(p?.categories){update(p.categories);setShowImport(false);setImportTxt("");showT("✅ IMPORTADO");}else showT("❌ JSON INVÁLIDO");}
    catch{showT("❌ ERROR JSON");}
  };

  const doReset=()=>{update(DEFAULT_CATEGORIES);showT("♻️ RESTAURADO");};

  const addCat=()=>{
    if(!newCat.name.trim())return;
    update([...cats,{id:uid(),name:newCat.name.trim(),icon:newCat.icon,neon:newCat.neon,color:newCat.neon,description:newCat.description.trim(),items:[]}]);
    setNewCat({name:"",icon:"📋",neon:"#00FFD1",description:""});
    setShowAddCat(false);showT("✅ CATEGORÍA AÑADIDA");
  };

  const delCat=(id)=>{update(cats.filter(c=>c.id!==id));showT("🗑️ ELIMINADA");};

  const startEdit=(cat)=>{setEditId(cat.id);setEditData({name:cat.name,icon:cat.icon,neon:cat.neon||"#00FFD1",description:cat.description});};
  const saveEdit=()=>{update(cats.map(c=>c.id===editId?{...c,...editData}:c));setEditId(null);showT("✅ ACTUALIZADA");};

  const addItem=()=>{
    if(!newItem.name.trim())return;
    const item={id:uid(),name:newItem.name.trim(),url:newItem.url.trim()};
    update(cats.map(c=>c.id===sel.id?{...c,items:[...c.items,item]}:c));
    setNewItem({name:"",url:""});setShowAddItem(false);showT("✅ AÑADIDO");
  };

  const delItem=(iid)=>{
    update(cats.map(c=>c.id===sel.id?{...c,items:c.items.filter(i=>i.id!==iid)}:c));
    showT("🗑️ ELIMINADO");
  };

  const nc=(cat)=>cat?.neon||cat?.color||"#00FFD1";
  const ncShadow=(cat)=>{const c=nc(cat);return c+"55";};

  /* ─ VIEWS ─ */
  const Dashboard=()=>(
    <div className="main">
      <p className="section-title">PORTAL SINDICAL</p>
      <p className="section-sub">Selecciona una categoría</p>
      <div className="dashboard-grid">
        {cats.map(cat=>
          editId===cat.id?(
            <div key={cat.id} className="edit-inline">
              <p className="form-title">✏ EDITAR</p>
              <div className="icon-grid" style={{marginBottom:10}}>
                {ICONS.map(ic=>(
                  <button key={ic} className={`icon-btn${editData.icon===ic?" selected":""}`}
                    onClick={()=>setEditData(d=>({...d,icon:ic}))}>{ic}</button>
                ))}
              </div>
              <p className="form-label" style={{marginBottom:6}}>COLOR NEÓN</p>
              <div className="neon-dots" style={{marginBottom:10}}>
                {NEONS.map(n=>(
                  <div key={n} className={`neon-dot${editData.neon===n?" selected":""}`}
                    style={{background:n,boxShadow:`0 0 8px ${n}`}}
                    onClick={()=>setEditData(d=>({...d,neon:n}))} />
                ))}
              </div>
              <input className="form-input" placeholder="Nombre" value={editData.name}
                onChange={e=>setEditData(d=>({...d,name:e.target.value}))} style={{marginBottom:8}} />
              <input className="form-input" placeholder="Descripción" value={editData.description}
                onChange={e=>setEditData(d=>({...d,description:e.target.value}))} style={{marginBottom:12}} />
              <div className="form-actions">
                <button className="btn btn-secondary" onClick={()=>setEditId(null)}>Cancel</button>
                <button className="btn btn-primary" onClick={saveEdit}>Guardar</button>
                <button className="btn btn-danger" onClick={()=>{delCat(cat.id);setEditId(null);}}>🗑️</button>
              </div>
            </div>
          ):(
            <div key={cat.id} className="neon-card"
              style={{"--nc":nc(cat),"--nc-shadow":ncShadow(cat)}}
              onClick={()=>{setSel(cat);setView("category");}}>
              <div className="card-icon-wrap"><span>{cat.icon}</span></div>
              <div className="card-name">{cat.name.toUpperCase()}</div>
              <div className="card-count">{cat.items.length} docs</div>
              {isAdmin&&(
                <button className="card-edit-btn"
                  onClick={e=>{e.stopPropagation();startEdit(cat);}}>✏️</button>
              )}
            </div>
          )
        )}
      </div>
      {isAdmin&&(
        <button className="btn btn-ghost" onClick={()=>setShowAddCat(true)}>
          + NUEVA CATEGORÍA
        </button>
      )}
    </div>
  );

  const CatView=()=>{
    const cat=sel;if(!cat)return null;
    const color=nc(cat);const shadow=ncShadow(cat);
    return(
      <div className="main">
        <div className="cat-header" style={{"--nc":color,"--nc-shadow":shadow}}>
          <div className="cat-icon-xl">{cat.icon}</div>
          <div>
            <div className="cat-name-xl" style={{color,textShadow:`0 0 12px ${shadow}`}}>
              {cat.name.toUpperCase()}
            </div>
            {cat.description&&<div className="cat-desc">{cat.description}</div>}
          </div>
        </div>

        <div className="items-list">
          {cat.items.length===0?(
            <div className="empty-state">
              <div className="empty-icon">📂</div>
              <p>SIN DOCUMENTOS AÚN<br />{isAdmin?"Pulsa + para añadir uno":"El administrador añadirá contenido"}</p>
            </div>
          ):cat.items.map(item=>(
            <a key={item.id} className="item-card"
              style={{"--nc":color,"--nc-shadow":shadow}}
              href={item.url||"#"} target={item.url?"_blank":"_self"} rel="noopener noreferrer"
              onClick={e=>{if(!item.url)e.preventDefault();}}>
              <div className="item-icon-pill">📄</div>
              <div className="item-info">
                <div className="item-name">{item.name}</div>
                {item.url&&<div className="item-url">{item.url}</div>}
              </div>
              {isAdmin?(
                <button className="item-del" onClick={e=>{e.preventDefault();delItem(item.id);}}>🗑️</button>
              ):(
                <span className="item-arrow">›</span>
              )}
            </a>
          ))}
        </div>

        {isAdmin&&(
          showAddItem?(
            <div className="add-form">
              <p className="form-title">+ NUEVO DOCUMENTO</p>
              <div className="form-field">
                <label className="form-label">Nombre</label>
                <input className="form-input" placeholder="Nombre del documento"
                  value={newItem.name} onChange={e=>setNewItem(d=>({...d,name:e.target.value}))} />
              </div>
              <div className="form-field">
                <label className="form-label">URL</label>
                <input className="form-input" placeholder="https://..." type="url"
                  value={newItem.url} onChange={e=>setNewItem(d=>({...d,url:e.target.value}))} />
              </div>
              <div className="form-actions">
                <button className="btn btn-secondary" onClick={()=>setShowAddItem(false)}>Cancelar</button>
                <button className="btn btn-primary" onClick={addItem}>Añadir</button>
              </div>
            </div>
          ):(
            <button className="btn btn-ghost" style={{marginTop:12}} onClick={()=>setShowAddItem(true)}>
              + AÑADIR DOCUMENTO
            </button>
          )
        )}
      </div>
    );
  };

  const AdminView=()=>(
    <div className="main">
      <div className="admin-card">
        <p className="form-title" style={{marginBottom:16}}>⚡ PANEL DE CONTROL</p>
        <button className="admin-action" onClick={doExport}>
          <span className="aicon">📦</span>
          <div><div className="alabel">Exportar configuración</div><div className="adesc">Descarga JSON con la config actual</div></div>
        </button>
        <button className="admin-action" onClick={()=>setShowImport(true)}>
          <span className="aicon">📥</span>
          <div><div className="alabel">Importar configuración</div><div className="adesc">Pega un JSON para restaurar</div></div>
        </button>
        <button className="admin-action" onClick={()=>setShowAddCat(true)}>
          <span className="aicon">➕</span>
          <div><div className="alabel">Nueva categoría</div><div className="adesc">Añade una sección al dashboard</div></div>
        </button>
        <button className="admin-action" onClick={doReset}>
          <span className="aicon">♻️</span>
          <div><div className="alabel">Restaurar valores por defecto</div><div className="adesc">Borra cambios y restaura el estado inicial</div></div>
        </button>
        <button className="admin-action" onClick={doLogout}
          style={{borderColor:"rgba(255,45,120,0.3)",background:"rgba(255,45,120,0.05)"}}>
          <span className="aicon">🔒</span>
          <div><div className="alabel" style={{color:"#FF2D78"}}>Cerrar sesión</div><div className="adesc">Desactiva el Modo Editor</div></div>
        </button>
      </div>

      {showImport&&(
        <div className="admin-card">
          <p className="form-title">📥 IMPORTAR JSON</p>
          <div className="form-field">
            <label className="form-label">Pega el JSON aquí</label>
            <textarea className="form-input" value={importTxt}
              onChange={e=>setImportTxt(e.target.value)} placeholder={'{\n  "categories": [...]\n}'} />
          </div>
          <div className="form-actions">
            <button className="btn btn-secondary" onClick={()=>{setShowImport(false);setImportTxt("");}}>Cancelar</button>
            <button className="btn btn-primary" onClick={doImport}>Importar</button>
          </div>
        </div>
      )}

      <div className="divider"/>
      <div className="info-box">
        💡 Ve al Dashboard y pulsa ✏️ en cualquier tarjeta para editar. Entra en cada categoría para gestionar sus documentos.
      </div>
    </div>
  );

  return(
    <>
      <style>{css}</style>
      <div className="app">

        <header className="header">
          <div className="header-logo"
            onPointerDown={onLogoDown} onPointerUp={onLogoUp} onPointerLeave={onLogoUp}
            onClick={()=>{setView("dashboard");setSel(null);}}>
            <div className="logo-emblem">CC<br/>OO</div>
            <div className="logo-text-wrap">
              <div className="logo-text">CCOO</div>
              <div className="logo-sub">PORTAL SINDICAL</div>
            </div>
          </div>
          <div style={{display:"flex",alignItems:"center",gap:8}}>
            {isAdmin&&<span className="admin-pill">EDITOR</span>}
            <button className="btn-icon" onClick={handleShare}>📤</button>
          </div>
        </header>

        {view==="category"&&(
          <div className="back-bar" onClick={()=>{setView("dashboard");setSel(null);setShowAddItem(false);}}>
            <span className="back-arrow">‹</span> VOLVER
          </div>
        )}

        {view==="dashboard"&&<Dashboard/>}
        {view==="category"&&<CatView/>}
        {view==="admin"&&<AdminView/>}

        <footer className="footer">
          <button className={`footer-btn${view==="dashboard"?" active":""}`}
            onClick={()=>{setView("dashboard");setSel(null);}}>
            <span className="ficon">🏠</span>INICIO
          </button>
          <button className={`footer-btn${view==="admin"?" active":""}`}
            onClick={()=>{if(!isAdmin)setShowLogin(true);else setView("admin");}}>
            <span className="ficon">{isAdmin?"🔓":"🔒"}</span>ADMIN
          </button>
          <button className="footer-btn" onClick={handleShare}>
            <span className="ficon">📤</span>COMPARTIR
          </button>
        </footer>

        {/* Login sheet */}
        {showLogin&&(
          <div className="overlay" onClick={e=>{if(e.target===e.currentTarget){setShowLogin(false);setPw("");setPwErr(false);}}}>
            <div className="sheet">
              <div className="sheet-handle"/>
              <p className="sheet-title">🔒 ACCESO ADMINISTRADOR</p>
              <div className="form-field">
                <label className="form-label">Contraseña</label>
                <input className="form-input" type="password" placeholder="Introduce la contraseña"
                  value={pw} onChange={e=>{setPw(e.target.value);setPwErr(false);}}
                  onKeyDown={e=>e.key==="Enter"&&doLogin()}
                  style={pwErr?{borderColor:"#FF2D78"}:{}} autoFocus/>
                {pwErr&&<p style={{color:"#FF2D78",fontSize:11,marginTop:4,letterSpacing:0.5}}>CONTRASEÑA INCORRECTA</p>}
              </div>
              <p style={{fontSize:12,color:"var(--sub)",marginBottom:16,letterSpacing:0.3}}>
                💡 Mantén pulsado el logo CCOO para abrir esta ventana
              </p>
              <button className="btn btn-primary" style={{width:"100%",marginBottom:8}} onClick={doLogin}>ENTRAR</button>
              <button className="btn btn-secondary" style={{width:"100%"}} onClick={()=>{setShowLogin(false);setPw("");setPwErr(false);}}>CANCELAR</button>
            </div>
          </div>
        )}

        {/* Add cat sheet */}
        {showAddCat&&(
          <div className="overlay" onClick={e=>{if(e.target===e.currentTarget)setShowAddCat(false);}}>
            <div className="sheet">
              <div className="sheet-handle"/>
              <p className="sheet-title">➕ NUEVA CATEGORÍA</p>
              <div className="form-field">
                <label className="form-label">Icono</label>
                <div className="icon-grid">
                  {ICONS.map(ic=>(
                    <button key={ic} className={`icon-btn${newCat.icon===ic?" selected":""}`}
                      onClick={()=>setNewCat(d=>({...d,icon:ic}))}>{ic}</button>
                  ))}
                </div>
              </div>
              <div className="form-field" style={{marginTop:12}}>
                <label className="form-label">Color Neón</label>
                <div className="neon-dots">
                  {NEONS.map(n=>(
                    <div key={n} className={`neon-dot${newCat.neon===n?" selected":""}`}
                      style={{background:n,boxShadow:`0 0 8px ${n}`}}
                      onClick={()=>setNewCat(d=>({...d,neon:n}))} />
                  ))}
                </div>
              </div>
              <div className="form-field" style={{marginTop:12}}>
                <label className="form-label">Nombre</label>
                <input className="form-input" placeholder="Nombre de la categoría"
                  value={newCat.name} onChange={e=>setNewCat(d=>({...d,name:e.target.value}))} />
              </div>
              <div className="form-field">
                <label className="form-label">Descripción (opcional)</label>
                <input className="form-input" placeholder="Breve descripción"
                  value={newCat.description} onChange={e=>setNewCat(d=>({...d,description:e.target.value}))} />
              </div>
              <div className="form-actions" style={{marginTop:16}}>
                <button className="btn btn-secondary" onClick={()=>setShowAddCat(false)}>Cancelar</button>
                <button className="btn btn-primary" onClick={addCat}>CREAR</button>
              </div>
            </div>
          </div>
        )}

        {toast&&<Toast key={toast+Date.now()} msg={toast} onDone={()=>setToast(null)}/>}
      </div>
    </>
  );
}
