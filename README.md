<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>APEX FIT PRO</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react/18.2.0/umd/react.production.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react-dom/18.2.0/umd/react-dom.production.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/babel-standalone/7.23.2/babel.min.js"></script>
<link href="https://fonts.googleapis.com/css2?family=Rajdhani:wght@400;600;700&family=Barlow:wght@400;600;700;800&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{background:#0a0a0f;color:#f0f0f8;font-family:'Rajdhani','Barlow',sans-serif;min-height:100vh}
::-webkit-scrollbar{width:5px}
::-webkit-scrollbar-thumb{background:#222233;border-radius:3px}
input::placeholder,textarea::placeholder{color:#6b6b8a}
input:focus,select:focus,textarea:focus{border-color:#e8ff00!important;outline:none}
textarea{resize:vertical;font-family:inherit}
.nav-item{display:flex;align-items:center;gap:10px;padding:11px 20px;cursor:pointer;border-left:3px solid transparent;font-size:14px;font-weight:600;text-transform:uppercase;letter-spacing:.05em;color:#6b6b8a;transition:all .15s}
.nav-item:hover{background:#1a1a24;color:#f0f0f8}
.nav-item.active{border-left-color:#e8ff00;background:#1a1a24;color:#e8ff00}
.nav-item.teacher{color:#6b6b8a}
.nav-item.teacher.active{border-left-color:#3d8fff;color:#3d8fff}
.progress-bar{height:6px;border-radius:3px;background:#1a1a24;overflow:hidden;margin-top:6px}
.progress-fill{height:100%;border-radius:3px;transition:width .5s ease}
@keyframes fadeIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:translateY(0)}}
.fade-in{animation:fadeIn .2s ease forwards}
.table-row{border-bottom:1px solid #222233;transition:background .1s}
.table-row:hover{background:#1a1a24}
.badge{display:inline-flex;align-items:center;padding:2px 10px;border-radius:20px;font-size:11px;font-weight:700;text-transform:uppercase;letter-spacing:.05em}
.card{background:#111118;border:1px solid #222233;border-radius:12px;padding:22px;margin-bottom:18px}
.sensation-btn{padding:8px 16px;border-radius:8px;border:1px solid #222233;background:#1a1a24;color:#6b6b8a;cursor:pointer;font-family:inherit;font-weight:700;font-size:13px;transition:all .15s}
.sensation-btn.selected-facil{background:#00e5a022;border-color:#00e5a0;color:#00e5a0}
.sensation-btn.selected-medio{background:#e8ff0022;border-color:#e8ff00;color:#e8ff00}
.sensation-btn.selected-dificil{background:#ff3d3d22;border-color:#ff3d3d;color:#ff3d3d}
</style>
</head>
<body>
<div id="root"></div>
<script type="text/babel">
const {useState,useEffect,useRef}=React;

// ── THEME ──
const T={bg:"#0a0a0f",card:"#111118",elev:"#1a1a24",acc:"#e8ff00",red:"#ff3d3d",blue:"#3d8fff",green:"#00e5a0",purple:"#a855f7",orange:"#ff8c00",text:"#f0f0f8",muted:"#6b6b8a",border:"#222233"};

// ── STYLES ──
const S={
  input:{background:T.elev,border:`1px solid ${T.border}`,borderRadius:8,color:T.text,padding:"10px 14px",fontSize:15,fontFamily:"inherit",width:"100%"},
  select:{background:T.elev,border:`1px solid ${T.border}`,borderRadius:8,color:T.text,padding:"10px 14px",fontSize:15,fontFamily:"inherit",width:"100%",cursor:"pointer"},
  btnP:(c=T.acc)=>({background:c,color:c===T.acc?"#000":"#fff",border:"none",borderRadius:8,padding:"11px 22px",fontWeight:700,fontSize:14,cursor:"pointer",fontFamily:"inherit",textTransform:"uppercase",letterSpacing:".05em"}),
  btnS:(c=T.acc)=>({background:"transparent",color:c,border:`1px solid ${c}`,borderRadius:8,padding:"10px 20px",fontWeight:700,fontSize:13,cursor:"pointer",fontFamily:"inherit",textTransform:"uppercase"}),
  btnD:{background:"transparent",color:T.red,border:`1px solid ${T.red}`,borderRadius:8,padding:"7px 14px",fontWeight:700,fontSize:12,cursor:"pointer",fontFamily:"inherit"},
  label:{display:"block",fontSize:11,fontWeight:700,color:T.muted,textTransform:"uppercase",letterSpacing:".1em",marginBottom:5},
  title:{fontSize:26,fontWeight:800,letterSpacing:".04em",textTransform:"uppercase",marginBottom:4},
  sub:{color:T.muted,fontSize:14,marginBottom:24},
  tag:(c)=>({display:"inline-block",background:c+"22",color:c,border:`1px solid ${c}44`,borderRadius:20,padding:"2px 10px",fontSize:11,fontWeight:700,textTransform:"uppercase"}),
  row:{display:"flex",justifyContent:"space-between",alignItems:"center",padding:"10px 0",borderBottom:`1px solid ${T.border}`},
};

// ── STORAGE ──
const load=(k,def)=>{try{const v=localStorage.getItem(k);return v?JSON.parse(v):def}catch{return def}};
const save=(k,v)=>{try{localStorage.setItem(k,JSON.stringify(v))}catch{}};

// ── HELPERS ──
const calcIMC=(p,a)=>{if(!p||!a)return null;return(p/((a/100)**2)).toFixed(1)};
const calcTMB=(p,a,i,s)=>{if(!p||!a||!i)return null;return s==="M"?Math.round(88.362+13.397*p+4.799*a-5.677*i):Math.round(447.593+9.247*p+3.098*a-4.33*i)};
const FATOR={sedentario:1.2,leve:1.375,moderado:1.55,intenso:1.725,"muito-intenso":1.9};
const fmtDate=(d)=>new Date(d).toLocaleDateString("pt-BR");
const nowISO=()=>new Date().toISOString();
const MESES=["Jan","Fev","Mar","Abr","Mai","Jun","Jul","Ago","Set","Out","Nov","Dez"];

// ══════════════════════════════════════════════════════════
// LOGIN SCREEN
// ══════════════════════════════════════════════════════════
function LoginScreen({onLogin}){
  const [mode,setMode]=useState("choose"); // choose | login | register
  const [role,setRole]=useState("");
  const [form,setForm]=useState({nome:"",senha:"",confirmar:""});
  const [err,setErr]=useState("");

  const handleChoose=(r)=>{setRole(r);setMode("login");setErr("");setForm({nome:"",senha:"",confirmar:""})};

  const handleLogin=()=>{
    const users=load("apexUsers",[]);
    const u=users.find(u=>u.nome.toLowerCase()===form.nome.toLowerCase()&&u.senha===form.senha&&u.role===role);
    if(!u){setErr("Nome ou senha incorretos.");return}
    onLogin(u);
  };

  const handleRegister=()=>{
    if(!form.nome.trim()||!form.senha.trim()){setErr("Preencha nome e senha.");return}
    if(form.senha!==form.confirmar){setErr("Senhas não conferem.");return}
    const users=load("apexUsers",[]);
    if(users.find(u=>u.nome.toLowerCase()===form.nome.toLowerCase()&&u.role===role)){setErr("Usuário já existe.");return}
    const novo={id:Date.now(),nome:form.nome.trim(),senha:form.senha,role,criadoEm:nowISO()};
    save("apexUsers",[...users,novo]);
    onLogin(novo);
  };

  return(
    <div style={{minHeight:"100vh",display:"flex",flexDirection:"column",alignItems:"center",justifyContent:"center",background:T.bg,padding:24}}>
      <div style={{marginBottom:32,textAlign:"center"}}>
        <div style={{fontWeight:900,fontSize:36,color:T.acc,letterSpacing:".1em"}}>APEX<span style={{color:T.text}}> FIT</span></div>
        <div style={{fontSize:12,color:T.muted,letterSpacing:".15em",marginTop:4}}>PERFORMANCE TRACKER PRO</div>
      </div>

      {mode==="choose"&&(
        <div style={{width:"100%",maxWidth:400}}>
          <div style={{textAlign:"center",color:T.muted,fontSize:14,marginBottom:24}}>Selecione seu perfil de acesso</div>
          <div style={{display:"flex",flexDirection:"column",gap:14}}>
            <button style={{...S.btnP(T.blue),padding:"18px 24px",fontSize:16,borderRadius:12,display:"flex",alignItems:"center",gap:14}} onClick={()=>handleChoose("professor")}>
              <span style={{fontSize:28}}>👨‍🏫</span>
              <div style={{textAlign:"left"}}>
                <div>Professor / Personal</div>
                <div style={{fontSize:12,fontWeight:400,opacity:.8,textTransform:"none"}}>Gerenciar alunos e protocolos</div>
              </div>
            </button>
            <button style={{...S.btnP(T.acc),padding:"18px 24px",fontSize:16,borderRadius:12,display:"flex",alignItems:"center",gap:14}} onClick={()=>handleChoose("aluno")}>
              <span style={{fontSize:28}}>🏋️</span>
              <div style={{textAlign:"left"}}>
                <div style={{color:"#000"}}>Aluno / Usuário</div>
                <div style={{fontSize:12,fontWeight:400,opacity:.7,textTransform:"none",color:"#000"}}>Acompanhar treinos e evolução</div>
              </div>
            </button>
          </div>
        </div>
      )}

      {(mode==="login"||mode==="register")&&(
        <div style={{width:"100%",maxWidth:380,background:T.card,border:`1px solid ${T.border}`,borderRadius:14,padding:28}}>
          <div style={{display:"flex",alignItems:"center",gap:10,marginBottom:22}}>
            <button style={{background:"none",border:"none",color:T.muted,cursor:"pointer",fontSize:18}} onClick={()=>setMode("choose")}>←</button>
            <div>
              <div style={{fontWeight:800,fontSize:18,textTransform:"uppercase"}}>{mode==="login"?"Entrar":"Criar Conta"}</div>
              <div style={{fontSize:12,color:T.muted}}>{role==="professor"?"👨‍🏫 Professor":"🏋️ Aluno/Usuário"}</div>
            </div>
          </div>
          <div style={{display:"flex",flexDirection:"column",gap:14}}>
            <div><label style={S.label}>Nome</label><input style={S.input} placeholder="Seu nome" value={form.nome} onChange={e=>setForm(f=>({...f,nome:e.target.value}))}/></div>
            <div><label style={S.label}>Senha</label><input style={S.input} type="password" placeholder="Senha" value={form.senha} onChange={e=>setForm(f=>({...f,senha:e.target.value}))}/></div>
            {mode==="register"&&<div><label style={S.label}>Confirmar Senha</label><input style={S.input} type="password" placeholder="Repita a senha" value={form.confirmar} onChange={e=>setForm(f=>({...f,confirmar:e.target.value}))}/></div>}
            {err&&<div style={{color:T.red,fontSize:13,background:T.red+"11",border:`1px solid ${T.red}44`,borderRadius:8,padding:"8px 12px"}}>{err}</div>}
            <button style={{...S.btnP(role==="professor"?T.blue:T.acc),width:"100%",padding:14}} onClick={mode==="login"?handleLogin:handleRegister}>
              {mode==="login"?"Entrar":"Criar Conta"}
            </button>
            <button style={{background:"none",border:"none",color:T.muted,cursor:"pointer",fontSize:13,textDecoration:"underline"}} onClick={()=>{setMode(mode==="login"?"register":"login");setErr("")}}>
              {mode==="login"?"Não tem conta? Criar agora":"Já tem conta? Entrar"}
            </button>
          </div>
        </div>
      )}
    </div>
  );
}

// ══════════════════════════════════════════════════════════
// PROFESSOR APP
// ══════════════════════════════════════════════════════════
function ProfessorApp({user,onLogout}){
  const [aba,setAba]=useState("alunos");
  const [alunos,setAlunos]=useState(()=>load("apexUsers",[]).filter(u=>u.role==="aluno"));
  const [alunoSel,setAlunoSel]=useState(null);
  const [subAba,setSubAba]=useState("perfil");

  // Recarrega alunos sempre que muda aba
  useEffect(()=>{
    if(aba==="alunos") setAlunos(load("apexUsers",[]).filter(u=>u.role==="aluno"));
  },[aba]);

  const getAlunoData=(alunoId)=>load(`apexData_${alunoId}`,{
    perfil:{nome:"",peso:"",altura:"",idade:"",sexo:"M",objetivo:"hipertrofia",nivelAtividade:"moderado"},
    treinos:[],dieta:{refeicoes:[],calorias:0},suplementos:[],ergogenicos:[],
    sessoes:[],medicoesCorpo:[],eventos:{}
  });

  const saveAlunoData=(alunoId,data)=>save(`apexData_${alunoId}`,data);

  const NAVS=[
    {id:"alunos",label:"Alunos",emoji:"👥"},
    {id:"criar-treino",label:"Criar Treino",emoji:"📋"},
    {id:"criar-dieta",label:"Criar Dieta",emoji:"🥗"},
    {id:"relatorios",label:"Relatórios",emoji:"📊"},
  ];

  const renderConteudo=()=>{
    switch(aba){
      case"alunos": return <ProfAlunos alunos={alunos} onSelect={(a)=>{setAlunoSel(a);setAba("aluno-detalhe");setSubAba("perfil")}}/>;
      case"aluno-detalhe": return alunoSel?<ProfAlunoDetalhe aluno={alunoSel} subAba={subAba} setSubAba={setSubAba} getData={()=>getAlunoData(alunoSel.id)} saveData={(d)=>saveAlunoData(alunoSel.id,d)} onVoltar={()=>setAba("alunos")}/>:null;
      case"criar-treino": return <ProfCriarTreino alunos={alunos} getData={getAlunoData} saveData={saveAlunoData}/>;
      case"criar-dieta": return <ProfCriarDieta alunos={alunos} getData={getAlunoData} saveData={saveAlunoData}/>;
      case"relatorios": return <ProfRelatorios alunos={alunos} getData={getAlunoData}/>;
      default: return null;
    }
  };

  return(
    <div style={{display:"flex",minHeight:"100vh"}}>
      <div style={{width:210,background:T.card,borderRight:`1px solid ${T.border}`,display:"flex",flexDirection:"column",position:"fixed",top:0,left:0,height:"100vh",zIndex:100}}>
        <div style={{padding:"20px 20px 16px",borderBottom:`1px solid ${T.border}`}}>
          <div style={{fontWeight:900,fontSize:20,color:T.blue,letterSpacing:".08em"}}>APEX<span style={{color:T.text}}> FIT</span></div>
          <div style={{fontSize:10,color:T.muted,letterSpacing:".1em",marginTop:2}}>PROFESSOR</div>
        </div>
        <div style={{padding:"12px 16px",background:T.blue+"11",borderBottom:`1px solid ${T.border}`}}>
          <div style={{fontSize:13,fontWeight:700,color:T.blue}}>👨‍🏫 {user.nome}</div>
          <div style={{fontSize:11,color:T.muted}}>Professor</div>
        </div>
        <nav style={{flex:1,marginTop:8}}>
          {NAVS.map(n=>(
            <div key={n.id} className={`nav-item teacher${aba===n.id||aba==="aluno-detalhe"&&n.id==="alunos"?" active":""}`} onClick={()=>setAba(n.id)}>
              <span>{n.emoji}</span>{n.label}
            </div>
          ))}
        </nav>
        <div style={{padding:"12px 16px",borderTop:`1px solid ${T.border}`}}>
          <button style={{...S.btnS(T.red),width:"100%",fontSize:12}} onClick={onLogout}>Sair</button>
        </div>
      </div>
      <main style={{marginLeft:210,padding:"28px 32px",width:"100%",maxWidth:1100}}>{renderConteudo()}</main>
    </div>
  );
}

function ProfAlunos({alunos,onSelect}){
  return(
    <div className="fade-in">
      <div style={S.title}>Meus Alunos</div>
      <div style={S.sub}>{alunos.length} aluno(s) cadastrado(s)</div>
      {alunos.length===0&&<div style={{...S.card,textAlign:"center",padding:60} as any}><div style={{fontSize:48,marginBottom:12}}>👥</div><div style={{color:T.muted}}>Nenhum aluno cadastrado ainda.<br/>Peça para seus alunos criarem uma conta como "Aluno".</div></div>}
      <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:14}}>
        {alunos.map(a=>{
          const d=load(`apexData_${a.id}`,{});
          const p=d.perfil||{};
          const sess=d.sessoes||[];
          const ult=sess.length>0?fmtDate(sess[sess.length-1].data):"Nunca";
          return(
            <div key={a.id} className="card" style={{cursor:"pointer",borderLeft:`3px solid ${T.blue}`}} onClick={()=>onSelect(a)}>
              <div style={{display:"flex",justifyContent:"space-between",alignItems:"flex-start"}}>
                <div>
                  <div style={{fontWeight:800,fontSize:17,marginBottom:6}}>{a.nome}</div>
                  <div style={{display:"flex",gap:8,flexWrap:"wrap",marginBottom:8}}>
                    {p.objetivo&&<span style={S.tag(T.acc)}>{p.objetivo}</span>}
                    {p.peso&&<span style={S.tag(T.green)}>{p.peso}kg</span>}
                    {p.altura&&<span style={S.tag(T.blue)}>{p.altura}cm</span>}
                  </div>
                  <div style={{fontSize:12,color:T.muted}}>📅 Último treino: {ult}</div>
                  <div style={{fontSize:12,color:T.muted}}>🏋️ Sessões registradas: {sess.length}</div>
                </div>
                <span style={{...S.tag(T.blue),marginTop:4}}>Ver →</span>
              </div>
            </div>
          );
        })}
      </div>
    </div>
  );
}

function ProfAlunoDetalhe({aluno,subAba,setSubAba,getData,saveData,onVoltar}){
  const [data,setData]=useState(getData());
  const updateData=(fn)=>{const nd=fn(data);setData(nd);saveData(nd)};
  const ABAS=[{id:"perfil",l:"Perfil"},{id:"treinos",l:"Treinos"},{id:"sessoes",l:"Sessões"},{id:"medicoes",l:"Medições"},{id:"dieta",l:"Dieta"},{id:"suplementos",l:"Suplementos"}];
  return(
    <div className="fade-in">
      <div style={{display:"flex",alignItems:"center",gap:12,marginBottom:20}}>
        <button style={{...S.btnS(T.muted),padding:"8px 14px",fontSize:12}} onClick={onVoltar}>← Voltar</button>
        <div><div style={S.title}>{aluno.nome}</div></div>
      </div>
      <div style={{display:"flex",gap:8,marginBottom:24,flexWrap:"wrap"}}>
        {ABAS.map(a=><button key={a.id} style={{...S.btnS(subAba===a.id?T.blue:T.border),background:subAba===a.id?T.blue+"22":"transparent",fontSize:12,padding:"8px 16px"}} onClick={()=>setSubAba(a.id)}>{a.l}</button>)}
      </div>
      {subAba==="perfil"&&<PerfilView perfil={data.perfil} readOnly/>}
      {subAba==="treinos"&&<TreinosView treinos={data.treinos} readOnly/>}
      {subAba==="sessoes"&&<SessoesView sessoes={data.sessoes} treinos={data.treinos}/>}
      {subAba==="medicoes"&&<MedicoesView medicoes={data.medicoesCorpo} readOnly/>}
      {subAba==="dieta"&&<DietaView dieta={data.dieta} perfil={data.perfil} readOnly/>}
      {subAba==="suplementos"&&<SuplementosView suplementos={data.suplementos} readOnly/>}
    </div>
  );
}

function ProfCriarTreino({alunos,getData,saveData}){
  const [alunoId,setAlunoId]=useState("");
  const [form,setForm]=useState({nome:"",tipo:"A",dia:"Segunda",exercicios:[]});
  const [exF,setExF]=useState({nome:"",series:"4",reps:"12",carga:"",obs:""});
  const [ok,setOk]=useState(false);
  const DIAS=["Segunda","Terça","Quarta","Quinta","Sexta","Sábado","Domingo"];
  const addEx=()=>{if(!exF.nome.trim())return;setForm(f=>({...f,exercicios:[...f.exercicios,{...exF,id:Date.now()}]}));setExF({nome:"",series:"4",reps:"12",carga:"",obs:""})};
  const delEx=(id)=>setForm(f=>({...f,exercicios:f.exercicios.filter(e=>e.id!==id)}));
  const salvar=()=>{
    if(!alunoId||!form.nome.trim())return;
    const d=getData(alunoId);
    const nd={...d,treinos:[...d.treinos,{...form,id:Date.now()}]};
    saveData(alunoId,nd);setOk(true);setForm({nome:"",tipo:"A",dia:"Segunda",exercicios:[]});setTimeout(()=>setOk(false),2500);
  };
  return(
    <div className="fade-in">
      <div style={S.title}>Criar Treino para Aluno</div>
      <div style={S.sub}>Monte o protocolo e atribua ao aluno</div>
      <div className="card">
        <div style={{display:"grid",gridTemplateColumns:"1fr 1fr 1fr",gap:12,marginBottom:14}}>
          <div><label style={S.label}>Aluno</label><select style={S.select} value={alunoId} onChange={e=>setAlunoId(e.target.value)}><option value="">Selecionar aluno...</option>{alunos.map(a=><option key={a.id} value={a.id}>{a.nome}</option>)}</select></div>
          <div><label style={S.label}>Nome do Treino</label><input style={S.input} placeholder="Ex: Peito e Tríceps" value={form.nome} onChange={e=>setForm(f=>({...f,nome:e.target.value}))}/></div>
          <div><label style={S.label}>Dia</label><select style={S.select} value={form.dia} onChange={e=>setForm(f=>({...f,dia:e.target.value}))}>{DIAS.map(d=><option key={d}>{d}</option>)}</select></div>
        </div>
        <div style={{background:T.elev,borderRadius:10,padding:16,marginBottom:14}}>
          <div style={{fontWeight:700,fontSize:12,textTransform:"uppercase",color:T.muted,marginBottom:10}}>Exercícios</div>
          <div style={{display:"grid",gridTemplateColumns:"2fr 70px 80px 90px 1fr 36px",gap:8,marginBottom:8}}>
            {["Exercício","Séries","Reps","Carga kg","Obs",""].map(h=><div key={h} style={{fontSize:10,color:T.muted,fontWeight:700,textTransform:"uppercase"}}>{h}</div>)}
          </div>
          {form.exercicios.map(ex=>(
            <div key={ex.id} style={{display:"grid",gridTemplateColumns:"2fr 70px 80px 90px 1fr 36px",gap:8,alignItems:"center",padding:"6px 0",borderBottom:`1px solid ${T.border}`}}>
              <div style={{fontWeight:600,fontSize:14}}>{ex.nome}</div>
              <div style={{color:T.acc,fontWeight:700}}>{ex.series}x</div>
              <div>{ex.reps}</div>
              <div style={{color:T.blue,fontWeight:700}}>{ex.carga?`${ex.carga}kg`:"—"}</div>
              <div style={{fontSize:12,color:T.muted}}>{ex.obs}</div>
              <button style={{background:"none",border:"none",color:T.red,cursor:"pointer",fontSize:16}} onClick={()=>delEx(ex.id)}>✕</button>
            </div>
          ))}
          <div style={{display:"grid",gridTemplateColumns:"2fr 70px 80px 90px 1fr",gap:8,marginTop:12,marginBottom:10}}>
            <input style={S.input} placeholder="Nome do exercício" value={exF.nome} onChange={e=>setExF(f=>({...f,nome:e.target.value}))}/>
            <input style={S.input} placeholder="Séries" type="number" value={exF.series} onChange={e=>setExF(f=>({...f,series:e.target.value}))}/>
            <input style={S.input} placeholder="Reps" value={exF.reps} onChange={e=>setExF(f=>({...f,reps:e.target.value}))}/>
            <input style={S.input} placeholder="Carga" value={exF.carga} onChange={e=>setExF(f=>({...f,carga:e.target.value}))}/>
            <input style={S.input} placeholder="Observação" value={exF.obs} onChange={e=>setExF(f=>({...f,obs:e.target.value}))}/>
          </div>
          <button style={S.btnS(T.acc)} onClick={addEx}>+ Exercício</button>
        </div>
        <button style={{...S.btnP(T.blue),opacity:(!alunoId||!form.nome)?0.5:1}} onClick={salvar}>{ok?"✓ Treino Enviado!":"Salvar Treino para Aluno"}</button>
      </div>
    </div>
  );
}

function ProfCriarDieta({alunos,getData,saveData}){
  const [alunoId,setAlunoId]=useState("");
  const [form,setForm]=useState({nome:"",horario:"",alimentos:"",calorias:"",proteinas:"",carboidratos:"",gorduras:""});
  const [ok,setOk]=useState(false);
  const salvar=()=>{
    if(!alunoId||!form.nome.trim())return;
    const d=getData(alunoId);
    const nr=[...d.dieta.refeicoes,{...form,id:Date.now()}];
    const nd={...d,dieta:{...d.dieta,refeicoes:nr,calorias:nr.reduce((a,x)=>a+(parseInt(x.calorias)||0),0)}};
    saveData(alunoId,nd);setOk(true);setForm({nome:"",horario:"",alimentos:"",calorias:"",proteinas:"",carboidratos:"",gorduras:""});setTimeout(()=>setOk(false),2500);
  };
  return(
    <div className="fade-in">
      <div style={S.title}>Criar Plano Alimentar</div>
      <div style={S.sub}>Adicione refeições ao plano do aluno</div>
      <div className="card">
        <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:12,marginBottom:12}}>
          <div><label style={S.label}>Aluno</label><select style={S.select} value={alunoId} onChange={e=>setAlunoId(e.target.value)}><option value="">Selecionar aluno...</option>{alunos.map(a=><option key={a.id} value={a.id}>{a.nome}</option>)}</select></div>
          <div><label style={S.label}>Nome da Refeição</label><input style={S.input} placeholder="Ex: Café da manhã" value={form.nome} onChange={e=>setForm(f=>({...f,nome:e.target.value}))}/></div>
          <div><label style={S.label}>Horário</label><input style={S.input} placeholder="07:00" value={form.horario} onChange={e=>setForm(f=>({...f,horario:e.target.value}))}/></div>
          <div><label style={S.label}>Calorias</label><input style={S.input} type="number" placeholder="0" value={form.calorias} onChange={e=>setForm(f=>({...f,calorias:e.target.value}))}/></div>
        </div>
        <div style={{marginBottom:12}}><label style={S.label}>Alimentos</label><textarea style={{...S.input,minHeight:80}} placeholder="Descreva os alimentos e quantidades..." value={form.alimentos} onChange={e=>setForm(f=>({...f,alimentos:e.target.value}))}/></div>
        <div style={{display:"grid",gridTemplateColumns:"1fr 1fr 1fr",gap:12,marginBottom:16}}>
          <div><label style={S.label}>Proteínas (g)</label><input style={S.input} type="number" placeholder="0" value={form.proteinas} onChange={e=>setForm(f=>({...f,proteinas:e.target.value}))}/></div>
          <div><label style={S.label}>Carboidratos (g)</label><input style={S.input} type="number" placeholder="0" value={form.carboidratos} onChange={e=>setForm(f=>({...f,carboidratos:e.target.value}))}/></div>
          <div><label style={S.label}>Gorduras (g)</label><input style={S.input} type="number" placeholder="0" value={form.gorduras} onChange={e=>setForm(f=>({...f,gorduras:e.target.value}))}/></div>
        </div>
        <button style={{...S.btnP(T.blue),opacity:(!alunoId||!form.nome)?0.5:1}} onClick={salvar}>{ok?"✓ Refeição Adicionada!":"Adicionar ao Plano do Aluno"}</button>
      </div>
    </div>
  );
}

function ProfRelatorios({alunos,getData}){
  const [alunoId,setAlunoId]=useState(alunos[0]?.id||"");
  const data=alunoId?getData(alunoId):{sessoes:[],medicoesCorpo:[],treinos:[]};
  const sessoes=data.sessoes||[];
  const medicoes=data.medicoesCorpo||[];
  return(
    <div className="fade-in">
      <div style={S.title}>Relatórios</div>
      <div style={S.sub}>Acompanhe a evolução dos alunos</div>
      <div style={{marginBottom:20}}><label style={S.label}>Selecionar Aluno</label><select style={{...S.select,maxWidth:300}} value={alunoId} onChange={e=>setAlunoId(e.target.value)}>{alunos.map(a=><option key={a.id} value={a.id}>{a.nome}</option>)}</select></div>
      {alunoId&&<>
        <SessoesView sessoes={sessoes} treinos={data.treinos}/>
        <MedicoesView medicoes={medicoes} readOnly/>
      </>}
    </div>
  );
}

// ══════════════════════════════════════════════════════════
// ALUNO APP
// ══════════════════════════════════════════════════════════
function AlunoApp({user,onLogout}){
  const dataKey=`apexData_${user.id}`;
  const [data,setData]=useState(()=>load(dataKey,{
    perfil:{nome:user.nome,peso:"",altura:"",idade:"",sexo:"M",objetivo:"hipertrofia",nivelAtividade:"moderado"},
    treinos:[],dieta:{refeicoes:[],calorias:0},suplementos:[],ergogenicos:[],
    sessoes:[],medicoesCorpo:[],eventos:{}
  }));
  const [aba,setAba]=useState("dashboard");

  const updateData=(fn)=>{
    setData(prev=>{const nd=typeof fn==="function"?fn(prev):fn;save(dataKey,nd);return nd});
  };

  const NAVS=[
    {id:"dashboard",emoji:"📊",label:"Dashboard"},
    {id:"treinos",emoji:"🏋️",label:"Treinos"},
    {id:"sessao",emoji:"▶️",label:"Registrar Sessão"},
    {id:"medicoes",emoji:"📏",label:"Medições"},
    {id:"dieta",emoji:"🥗",label:"Dieta"},
    {id:"suplementos",emoji:"💊",label:"Suplementos"},
    {id:"ergogenicos",emoji:"💉",label:"Ergogênicos"},
    {id:"calendario",emoji:"📅",label:"Calendário"},
    {id:"perfil",emoji:"👤",label:"Perfil"},
  ];

  const render=()=>{
    const props={data,updateData};
    switch(aba){
      case"dashboard": return <AlunoDashboard {...props}/>;
      case"treinos": return <TreinosView treinos={data.treinos} readOnly={false} updateData={updateData} data={data}/>;
      case"sessao": return <RegistrarSessao {...props}/>;
      case"medicoes": return <MedicoesView medicoes={data.medicoesCorpo} readOnly={false} updateData={updateData}/>;
      case"dieta": return <DietaView dieta={data.dieta} perfil={data.perfil} readOnly={false} updateData={updateData}/>;
      case"suplementos": return <SuplementosView suplementos={data.suplementos} readOnly={false} updateData={updateData}/>;
      case"ergogenicos": return <ErgogenicosView data={data} updateData={updateData}/>;
      case"calendario": return <CalendarioView data={data} updateData={updateData}/>;
      case"perfil": return <PerfilView perfil={data.perfil} readOnly={false} updateData={updateData}/>;
      default: return null;
    }
  };

  return(
    <div style={{display:"flex",minHeight:"100vh"}}>
      <div style={{width:210,background:T.card,borderRight:`1px solid ${T.border}`,display:"flex",flexDirection:"column",position:"fixed",top:0,left:0,height:"100vh",zIndex:100,overflowY:"auto"}}>
        <div style={{padding:"20px 20px 16px",borderBottom:`1px solid ${T.border}`}}>
          <div style={{fontWeight:900,fontSize:20,color:T.acc,letterSpacing:".08em"}}>APEX<span style={{color:T.text}}> FIT</span></div>
          <div style={{fontSize:10,color:T.muted,letterSpacing:".1em",marginTop:2}}>PERFORMANCE TRACKER</div>
        </div>
        <div style={{padding:"12px 16px",background:T.acc+"11",borderBottom:`1px solid ${T.border}`}}>
          <div style={{fontSize:13,fontWeight:700,color:T.acc}}>🏋️ {user.nome}</div>
          <div style={{fontSize:11,color:T.muted}}>Aluno</div>
        </div>
        <nav style={{flex:1,marginTop:8}}>
          {NAVS.map(n=>(
            <div key={n.id} className={`nav-item${aba===n.id?" active":""}`} onClick={()=>setAba(n.id)}>
              <span>{n.emoji}</span>{n.label}
            </div>
          ))}
        </nav>
        <div style={{padding:"12px 16px",borderTop:`1px solid ${T.border}`}}>
          <button style={{...S.btnS(T.red),width:"100%",fontSize:12}} onClick={onLogout}>Sair</button>
        </div>
      </div>
      <main style={{marginLeft:210,padding:"28px 32px",width:"100%",maxWidth:1100}}>{render()}</main>
    </div>
  );
}

// ── DASHBOARD ALUNO ──
function AlunoDashboard({data}){
  const {perfil,treinos,sessoes=[],medicoesCorpo=[]}=data;
  const imc=calcIMC(perfil.peso,perfil.altura);
  const tmb=calcTMB(perfil.peso,perfil.altura,perfil.idade,perfil.sexo);
  const tdee=tmb?Math.round(tmb*(FATOR[perfil.nivelAtividade]||1.55)):null;
  const meta=perfil.objetivo==="emagrecimento"?(tdee?tdee-400:null):perfil.objetivo==="hipertrofia"?(tdee?tdee+400:null):tdee;
  const ultSessao=sessoes.length>0?sessoes[sessoes.length-1]:null;
  const ultMedicao=medicoesCorpo.length>0?medicoesCorpo[medicoesCorpo.length-1]:null;
  const primMedicao=medicoesCorpo.length>0?medicoesCorpo[0]:null;
  const difPeso=ultMedicao&&primMedicao?(parseFloat(ultMedicao.peso)-parseFloat(primMedicao.peso)).toFixed(1):null;

  return(
    <div className="fade-in">
      <div style={{color:T.acc,fontSize:11,fontWeight:700,letterSpacing:".1em",textTransform:"uppercase",marginBottom:6}}>Visão Geral</div>
      <div style={S.title}>{perfil.nome?`Olá, ${perfil.nome}`:"Bem-vindo"}</div>
      <div style={S.sub}>Seu painel de performance</div>

      <div style={{display:"flex",gap:12,marginBottom:20,flexWrap:"wrap"}}>
        {[
          {l:"Peso Atual",v:ultMedicao?.peso?`${ultMedicao.peso}kg`:perfil.peso?`${perfil.peso}kg`:"—",c:T.acc},
          {l:"IMC",v:imc||"—",c:T.green},
          {l:"TDEE",v:tdee?`${tdee}kcal`:"—",c:T.blue},
          {l:"Meta",v:meta?`${meta}kcal`:"—",c:T.purple},
          {l:"Sessões",v:sessoes.length,c:T.orange},
        ].map(m=>(
          <div key={m.l} style={{background:T.card,border:`1px solid ${T.border}`,borderRadius:12,padding:"16px 20px",flex:1,minWidth:110}}>
            <div style={{fontSize:24,fontWeight:800,color:m.c}}>{m.v}</div>
            <div style={{fontSize:11,color:T.muted,textTransform:"uppercase",letterSpacing:".08em",marginTop:3}}>{m.l}</div>
          </div>
        ))}
      </div>

      {difPeso!==null&&(
        <div className="card" style={{borderColor:(difPeso<0?T.green:difPeso>0?T.red:T.border)+"88",marginBottom:16}}>
          <div style={{fontWeight:700,fontSize:13,textTransform:"uppercase",color:T.muted,marginBottom:10}}>Evolução de Peso</div>
          <div style={{display:"flex",gap:24,alignItems:"center"}}>
            <div><div style={{fontSize:12,color:T.muted}}>Início</div><div style={{fontSize:22,fontWeight:800}}>{primMedicao.peso}kg</div></div>
            <div style={{fontSize:28,color:difPeso<0?T.green:T.red}}>{difPeso<0?"↓":"↑"}</div>
            <div><div style={{fontSize:12,color:T.muted}}>Atual</div><div style={{fontSize:22,fontWeight:800}}>{ultMedicao.peso}kg</div></div>
            <div style={{marginLeft:"auto",textAlign:"right"}}>
              <div style={{fontSize:28,fontWeight:800,color:difPeso<0?T.green:T.red}}>{difPeso>0?"+":""}{difPeso}kg</div>
              <div style={{fontSize:12,color:T.muted}}>{medicoesCorpo.length} medições</div>
            </div>
          </div>
        </div>
      )}

      {ultSessao&&(
        <div className="card">
          <div style={{fontWeight:700,fontSize:13,textTransform:"uppercase",color:T.muted,marginBottom:10}}>Última Sessão</div>
          <div style={{display:"flex",justifyContent:"space-between",alignItems:"center"}}>
            <div>
              <div style={{fontWeight:700,fontSize:16}}>{ultSessao.treinoNome||"Treino livre"}</div>
              <div style={{fontSize:13,color:T.muted}}>{fmtDate(ultSessao.data)} · {ultSessao.exercicios?.length||0} exercícios</div>
            </div>
            <span style={S.tag(ultSessao.sensacaoGeral==="facil"?T.green:ultSessao.sensacaoGeral==="dificil"?T.red:T.acc)}>
              {ultSessao.sensacaoGeral==="facil"?"Fácil":ultSessao.sensacaoGeral==="dificil"?"Difícil":"Médio"}
            </span>
          </div>
        </div>
      )}

      <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:14}}>
        <div className="card">
          <div style={{fontWeight:700,fontSize:12,textTransform:"uppercase",color:T.muted,marginBottom:8}}>Treinos Ativos</div>
          <div style={{fontSize:32,fontWeight:800,color:T.acc}}>{treinos.length}</div>
          <div style={{fontSize:12,color:T.muted,marginTop:4}}>{treinos.map(t=>t.nome).join(", ")||"Nenhum treino"}</div>
        </div>
        <div className="card">
          <div style={{fontWeight:700,fontSize:12,textTransform:"uppercase",color:T.muted,marginBottom:8}}>Medições Corporais</div>
          <div style={{fontSize:32,fontWeight:800,color:T.purple}}>{medicoesCorpo.length}</div>
          <div style={{fontSize:12,color:T.muted,marginTop:4}}>{ultMedicao?`Última: ${fmtDate(ultMedicao.data)}`:"Nenhuma medição"}</div>
        </div>
      </div>
    </div>
  );
}

// ── REGISTRAR SESSÃO ──
function RegistrarSessao({data,updateData}){
  const {treinos=[],sessoes=[]}=data;
  const [treinoId,setTreinoId]=useState("");
  const [execs,setExecs]=useState([]);
  const [sensGeral,setSensGeral]=useState("");
  const [obs,setObs]=useState("");
  const [saved,setSaved]=useState(false);

  const treino=treinos.find(t=>t.id==treinoId);

  useEffect(()=>{
    if(treino){
      setExecs(treino.exercicios.map(ex=>({...ex,cargaReal:ex.carga||"",repsReais:ex.reps,sensacao:""})));
    }else{setExecs([])}
  },[treinoId]);

  const updEx=(id,field,val)=>setExecs(e=>e.map(x=>x.id===id?{...x,[field]:val}:x));

  const salvar=()=>{
    if(!sensGeral)return;
    const sess={
      id:Date.now(),data:nowISO(),
      treinoId,treinoNome:treino?.nome||"Treino livre",
      exercicios:execs,sensacaoGeral:sensGeral,obs
    };
    updateData(d=>({...d,sessoes:[...d.sessoes,sess]}));
    setSaved(true);setExecs([]);setTreinoId("");setSensGeral("");setObs("");
    setTimeout(()=>setSaved(false),3000);
  };

  // Relatório de progressão por exercício
  const getHistorico=(exNome)=>{
    return sessoes.filter(s=>s.exercicios?.some(e=>e.nome===exNome)).map(s=>{
      const ex=s.exercicios.find(e=>e.nome===exNome);
      return{data:s.data,carga:ex?.cargaReal,reps:ex?.repsReais};
    }).slice(-5);
  };

  return(
    <div className="fade-in">
      <div style={S.title}>Registrar Sessão</div>
      <div style={S.sub}>Registre cargas, repetições e sensação do treino</div>

      {saved&&<div style={{background:T.green+"22",border:`1px solid ${T.green}44`,borderRadius:10,padding:"14px 18px",marginBottom:20,color:T.green,fontWeight:700}}>✓ Sessão registrada com sucesso!</div>}

      <div className="card">
        <label style={S.label}>Selecionar Treino</label>
        <select style={{...S.select,marginBottom:16}} value={treinoId} onChange={e=>setTreinoId(e.target.value)}>
          <option value="">Selecionar treino...</option>
          {treinos.map(t=><option key={t.id} value={t.id}>{t.nome} – {t.dia}</option>)}
        </select>

        {treino&&execs.length>0&&(
          <>
            <div style={{fontWeight:700,fontSize:13,textTransform:"uppercase",color:T.muted,marginBottom:12}}>Exercícios</div>
            {execs.map(ex=>{
              const hist=getHistorico(ex.nome);
              const ultCarga=hist.length>1?hist[hist.length-2]?.carga:null;
              return(
                <div key={ex.id} style={{background:T.elev,borderRadius:10,padding:16,marginBottom:12}}>
                  <div style={{display:"flex",justifyContent:"space-between",alignItems:"flex-start",marginBottom:10}}>
                    <div>
                      <div style={{fontWeight:700,fontSize:15}}>{ex.nome}</div>
                      <div style={{fontSize:12,color:T.muted}}>Prescrição: {ex.series}x {ex.reps} · {ex.carga?`${ex.carga}kg`:"sem carga"}</div>
                      {ultCarga&&<div style={{fontSize:11,color:T.acc}}>↑ Última sessão: {ultCarga}kg</div>}
                    </div>
                    <div style={{display:"flex",gap:6}}>
                      {["facil","medio","dificil"].map(s=>(
                        <button key={s} className={`sensation-btn${ex.sensacao===s?` selected-${s}`:""}`} onClick={()=>updEx(ex.id,"sensacao",s)}>
                          {s==="facil"?"😊":s==="medio"?"😐":"😤"}
                        </button>
                      ))}
                    </div>
                  </div>
                  <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:10}}>
                    <div><label style={S.label}>Carga Real (kg)</label><input style={S.input} type="number" step="0.5" placeholder={ex.carga||"0"} value={ex.cargaReal} onChange={e=>updEx(ex.id,"cargaReal",e.target.value)}/></div>
                    <div><label style={S.label}>Repetições Reais</label><input style={S.input} placeholder={ex.reps} value={ex.repsReais} onChange={e=>updEx(ex.id,"repsReais",e.target.value)}/></div>
                  </div>
                  {hist.length>1&&(
                    <div style={{marginTop:10}}>
                      <div style={{fontSize:11,color:T.muted,marginBottom:4,textTransform:"uppercase",letterSpacing:".05em"}}>Histórico de carga</div>
                      <div style={{display:"flex",gap:8,flexWrap:"wrap"}}>
                        {hist.map((h,i)=>(
                          <div key={i} style={{background:T.card,borderRadius:6,padding:"4px 10px",fontSize:12}}>
                            <div style={{color:T.muted,fontSize:10}}>{fmtDate(h.data)}</div>
                            <div style={{fontWeight:700,color:T.acc}}>{h.carga?`${h.carga}kg`:"—"}</div>
                          </div>
                        ))}
                      </div>
                    </div>
                  )}
                </div>
              );
            })}
          </>
        )}

        <div style={{marginBottom:14}}>
          <label style={S.label}>Sensação Geral do Treino</label>
          <div style={{display:"flex",gap:10,marginTop:6}}>
            {[{v:"facil",l:"😊 Fácil",c:T.green},{v:"medio",l:"😐 Médio",c:T.acc},{v:"dificil",l:"😤 Difícil",c:T.red}].map(s=>(
              <button key={s.v} className={`sensation-btn${sensGeral===s.v?` selected-${s.v}`:""}`} style={{flex:1,padding:"12px 8px"}} onClick={()=>setSensGeral(s.v)}>{s.l}</button>
            ))}
          </div>
        </div>
        <div style={{marginBottom:16}}>
          <label style={S.label}>Observações</label>
          <textarea style={{...S.input,minHeight:70}} placeholder="Como foi o treino? Alguma dor ou dificuldade?" value={obs} onChange={e=>setObs(e.target.value)}/>
        </div>
        <button style={{...S.btnP(),opacity:!sensGeral?0.5:1}} onClick={salvar}>💾 Salvar Sessão</button>
      </div>
    </div>
  );
}

// ── MEDIÇÕES CORPORAIS ──
function MedicoesView({medicoes=[],readOnly,updateData}){
  const [form,setForm]=useState({peso:"",gordura:"",braco:"",cintura:"",quadril:"",coxa:"",peitoral:"",obs:""});
  const [show,setShow]=useState(false);

  const add=()=>{
    if(!form.peso)return;
    const m={...form,id:Date.now(),data:nowISO()};
    updateData(d=>({...d,medicoesCorpo:[...d.medicoesCorpo,m]}));
    setForm({peso:"",gordura:"",braco:"",cintura:"",quadril:"",coxa:"",peitoral:"",obs:""});
    setShow(false);
  };
  const del=(id)=>updateData(d=>({...d,medicoesCorpo:d.medicoesCorpo.filter(m=>m.id!==id)}));

  const ultimas=medicoes.slice(-6);
  const primeira=medicoes[0];
  const ultima=medicoes[medicoes.length-1];

  return(
    <div className="fade-in">
      <div style={{display:"flex",justifyContent:"space-between",alignItems:"flex-start",marginBottom:24}}>
        <div><div style={S.title}>Medições Corporais</div><div style={S.sub}>Acompanhe sua evolução física</div></div>
        {!readOnly&&<button style={S.btnP()} onClick={()=>setShow(true)}>+ Nova Medição</button>}
      </div>

      {primeira&&ultima&&medicoes.length>1&&(
        <div className="card" style={{borderColor:T.green+"44",marginBottom:20}}>
          <div style={{fontWeight:700,fontSize:13,textTransform:"uppercase",color:T.muted,marginBottom:14}}>Evolução Total · {medicoes.length} medições</div>
          <div style={{display:"flex",gap:20,flexWrap:"wrap"}}>
            {[
              {l:"Peso",f:"peso",u:"kg",c:T.acc},
              {l:"Gordura",f:"gordura",u:"%",c:T.red},
              {l:"Braço",f:"braco",u:"cm",c:T.blue},
              {l:"Cintura",f:"cintura",u:"cm",c:T.purple},
              {l:"Quadril",f:"quadril",u:"cm",c:T.orange},
            ].map(({l,f,u,c})=>{
              const ini=parseFloat(primeira[f]);const atu=parseFloat(ultima[f]);
              if(!ini||!atu)return null;
              const dif=(atu-ini).toFixed(1);
              const bom=(f==="peso"||f==="gordura"||f==="cintura")?dif<0:dif>0;
              return(
                <div key={f} style={{flex:1,minWidth:100}}>
                  <div style={{fontSize:11,color:T.muted,textTransform:"uppercase",marginBottom:4}}>{l}</div>
                  <div style={{fontSize:20,fontWeight:800}}>{atu}{u}</div>
                  <div style={{fontSize:13,color:bom?T.green:T.red,fontWeight:700}}>{dif>0?"+":""}{dif}{u}</div>
                </div>
              );
            })}
          </div>
        </div>
      )}

      {show&&!readOnly&&(
        <div className="card" style={{borderColor:T.acc+"44",marginBottom:20}}>
          <div style={{fontWeight:700,fontSize:15,marginBottom:16,textTransform:"uppercase"}}>Nova Medição — {new Date().toLocaleDateString("pt-BR")}</div>
          <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:12,marginBottom:12}}>
            <div><label style={S.label}>Peso (kg) *</label><input style={S.input} type="number" step="0.1" placeholder="0.0" value={form.peso} onChange={e=>setForm(f=>({...f,peso:e.target.value}))}/></div>
            <div><label style={S.label}>% Gordura</label><input style={S.input} type="number" step="0.1" placeholder="0.0" value={form.gordura} onChange={e=>setForm(f=>({...f,gordura:e.target.value}))}/></div>
            <div><label style={S.label}>Braço (cm)</label><input style={S.input} type="number" step="0.1" placeholder="0.0" value={form.braco} onChange={e=>setForm(f=>({...f,braco:e.target.value}))}/></div>
            <div><label style={S.label}>Cintura (cm)</label><input style={S.input} type="number" step="0.1" placeholder="0.0" value={form.cintura} onChange={e=>setForm(f=>({...f,cintura:e.target.value}))}/></div>
            <div><label style={S.label}>Quadril (cm)</label><input style={S.input} type="number" step="0.1" placeholder="0.0" value={form.quadril} onChange={e=>setForm(f=>({...f,quadril:e.target.value}))}/></div>
            <div><label style={S.label}>Coxa (cm)</label><input style={S.input} type="number" step="0.1" placeholder="0.0" value={form.coxa} onChange={e=>setForm(f=>({...f,coxa:e.target.value}))}/></div>
            <div><label style={S.label}>Peitoral (cm)</label><input style={S.input} type="number" step="0.1" placeholder="0.0" value={form.peitoral} onChange={e=>setForm(f=>({...f,peitoral:e.target.value}))}/></div>
            <div><label style={S.label}>Observações</label><input style={S.input} placeholder="Notas..." value={form.obs} onChange={e=>setForm(f=>({...f,obs:e.target.value}))}/></div>
          </div>
          <div style={{display:"flex",gap:10}}>
            <button style={S.btnP()} onClick={add}>Salvar Medição</button>
            <button style={S.btnS()} onClick={()=>setShow(false)}>Cancelar</button>
          </div>
        </div>
      )}

      {medicoes.length===0&&<div className="card" style={{textAlign:"center",padding:50}}><div style={{fontSize:48,marginBottom:12}}>📏</div><div style={{color:T.muted}}>Nenhuma medição registrada.</div></div>}

      {[...medicoes].reverse().map((m,i)=>(
        <div key={m.id} className="card">
          <div style={{display:"flex",justifyContent:"space-between",alignItems:"flex-start",marginBottom:10}}>
            <div style={{fontWeight:700,fontSize:15}}>{fmtDate(m.data)}{i===0?<span style={{...S.tag(T.acc),marginLeft:10}}>Mais recente</span>:null}</div>
            {!readOnly&&<button style={S.btnD} onClick={()=>del(m.id)}>Excluir</button>}
          </div>
          <div style={{display:"flex",gap:16,flexWrap:"wrap"}}>
            {[{l:"Peso",v:m.peso,u:"kg",c:T.acc},{l:"Gordura",v:m.gordura,u:"%",c:T.red},{l:"Braço",v:m.braco,u:"cm",c:T.blue},{l:"Cintura",v:m.cintura,u:"cm",c:T.purple},{l:"Quadril",v:m.quadril,u:"cm",c:T.orange},{l:"Coxa",v:m.coxa,u:"cm"},{l:"Peitoral",v:m.peitoral,u:"cm"}].filter(x=>x.v).map(x=>(
              <div key={x.l} style={{minWidth:80}}>
                <div style={{fontSize:10,color:T.muted,textTransform:"uppercase"}}>{x.l}</div>
                <div style={{fontSize:18,fontWeight:800,color:x.c||T.text}}>{x.v}{x.u}</div>
              </div>
            ))}
          </div>
          {m.obs&&<div style={{fontSize:13,color:T.muted,marginTop:8}}>📝 {m.obs}</div>}
        </div>
      ))}
    </div>
  );
}

// ── SESSOES VIEW (relatório) ──
function SessoesView({sessoes=[],treinos=[]}){
  const [exFiltro,setExFiltro]=useState("");
  const todosEx=[...new Set(sessoes.flatMap(s=>s.exercicios?.map(e=>e.nome)||[]))];
  const exSel=exFiltro||todosEx[0]||"";
  const histEx=sessoes.filter(s=>s.exercicios?.some(e=>e.nome===exSel)).map(s=>{
    const ex=s.exercicios.find(e=>e.nome===exSel);
    return{data:s.data,carga:ex?.cargaReal||ex?.carga,reps:ex?.repsReais||ex?.reps,sens:ex?.sensacao};
  });
  const maxCarga=Math.max(...histEx.map(h=>parseFloat(h.carga)||0),1);

  return(
    <div className="fade-in">
      <div style={S.title}>Relatório de Treinos</div>
      <div style={S.sub}>Histórico de sessões e progressão de carga</div>

      {sessoes.length===0&&<div className="card" style={{textAlign:"center",padding:50}}><div style={{fontSize:48,marginBottom:12}}>📊</div><div style={{color:T.muted}}>Nenhuma sessão registrada ainda.</div></div>}

      {todosEx.length>0&&(
        <div className="card" style={{marginBottom:20}}>
          <div style={{fontWeight:700,fontSize:13,textTransform:"uppercase",color:T.muted,marginBottom:12}}>Progressão de Carga por Exercício</div>
          <div style={{marginBottom:14}}>
            <select style={{...S.select,maxWidth:300}} value={exSel} onChange={e=>setExFiltro(e.target.value)}>
              {todosEx.map(e=><option key={e}>{e}</option>)}
            </select>
          </div>
          {histEx.length>0?(
            <>
              <div style={{display:"flex",gap:8,alignItems:"flex-end",height:100,marginBottom:8}}>
                {histEx.map((h,i)=>{
                  const pct=((parseFloat(h.carga)||0)/maxCarga)*100;
                  const isLast=i===histEx.length-1;
                  return(
                    <div key={i} style={{flex:1,display:"flex",flexDirection:"column",alignItems:"center",gap:4}}>
                      <div style={{fontSize:11,fontWeight:700,color:isLast?T.acc:T.muted}}>{h.carga?`${h.carga}kg`:"—"}</div>
                      <div style={{width:"100%",background:isLast?T.acc:T.elev,borderRadius:"4px 4px 0 0",height:`${Math.max(pct,5)}%`,transition:"height .5s"}}/>
                      <div style={{fontSize:10,color:T.muted,textAlign:"center"}}>{MESES[new Date(h.data).getMonth()]}</div>
                    </div>
                  );
                })}
              </div>
              <div style={{display:"flex",gap:8,flexWrap:"wrap",marginTop:8}}>
                {histEx.map((h,i)=>(
                  <div key={i} style={{background:T.elev,borderRadius:8,padding:"8px 12px",fontSize:12}}>
                    <div style={{color:T.muted,fontSize:10}}>{fmtDate(h.data)}</div>
                    <div style={{fontWeight:700,color:T.acc}}>{h.carga?`${h.carga}kg`:"—"}</div>
                    <div style={{color:T.muted}}>{h.reps} reps</div>
                    {h.sens&&<div style={{color:h.sens==="facil"?T.green:h.sens==="dificil"?T.red:T.acc,fontSize:10}}>{h.sens==="facil"?"😊":h.sens==="dificil"?"😤":"😐"}</div>}
                  </div>
                ))}
              </div>
            </>
          ):<div style={{color:T.muted,fontSize:13}}>Nenhum dado para este exercício.</div>}
        </div>
      )}

      <div style={{fontWeight:700,fontSize:14,textTransform:"uppercase",color:T.muted,marginBottom:12}}>Histórico de Sessões</div>
      {[...sessoes].reverse().map(s=>(
        <div key={s.id} className="card">
          <div style={{display:"flex",justifyContent:"space-between",alignItems:"center",marginBottom:10}}>
            <div>
              <div style={{fontWeight:700,fontSize:15}}>{s.treinoNome||"Treino livre"}</div>
              <div style={{fontSize:12,color:T.muted}}>{fmtDate(s.data)}</div>
            </div>
            <span style={S.tag(s.sensacaoGeral==="facil"?T.green:s.sensacaoGeral==="dificil"?T.red:T.acc)}>
              {s.sensacaoGeral==="facil"?"😊 Fácil":s.sensacaoGeral==="dificil"?"😤 Difícil":"😐 Médio"}
            </span>
          </div>
          {s.exercicios?.length>0&&(
            <div>
              {s.exercicios.map((ex,i)=>(
                <div key={i} style={{display:"flex",justifyContent:"space-between",padding:"6px 0",borderBottom:`1px solid ${T.border}`,fontSize:13}}>
                  <span style={{fontWeight:600}}>{ex.nome}</span>
                  <div style={{display:"flex",gap:14}}>
                    <span style={{color:T.acc,fontWeight:700}}>{ex.cargaReal?`${ex.cargaReal}kg`:"—"}</span>
                    <span style={{color:T.muted}}>{ex.repsReais} reps</span>
                    <span>{ex.sensacao==="facil"?"😊":ex.sensacao==="dificil"?"😤":ex.sensacao==="medio"?"😐":""}</span>
                  </div>
                </div>
              ))}
            </div>
          )}
          {s.obs&&<div style={{fontSize:12,color:T.muted,marginTop:8}}>📝 {s.obs}</div>}
        </div>
      ))}
    </div>
  );
}

// ── TREINOS VIEW ──
function TreinosView({treinos=[],readOnly,updateData,data}){
  const [show,setShow]=useState(false);
  const [form,setForm]=useState({nome:"",tipo:"A",dia:"Segunda",exercicios:[]});
  const [exF,setExF]=useState({nome:"",series:"4",reps:"12",carga:"",obs:""});
  const [expand,setExpand]=useState(null);
  const DIAS=["Segunda","Terça","Quarta","Quinta","Sexta","Sábado","Domingo"];
  const addEx=()=>{if(!exF.nome.trim())return;setForm(f=>({...f,exercicios:[...f.exercicios,{...exF,id:Date.now()}]}));setExF({nome:"",series:"4",reps:"12",carga:"",obs:""})};
  const save2=()=>{if(!form.nome.trim())return;updateData(d=>({...d,treinos:[...d.treinos,{...form,id:Date.now()}]}));setForm({nome:"",tipo:"A",dia:"Segunda",exercicios:[]});setShow(false)};
  const del=(id)=>updateData(d=>({...d,treinos:d.treinos.filter(t=>t.id!==id)}));

  // Histórico de sessões por exercício
  const getUltCarga=(exNome)=>{
    const sess=data?.sessoes||[];
    for(let i=sess.length-1;i>=0;i--){
      const ex=sess[i].exercicios?.find(e=>e.nome===exNome);
      if(ex?.cargaReal) return ex.cargaReal;
    }
    return null;
  };

  return(
    <div className="fade-in">
      <div style={{display:"flex",justifyContent:"space-between",alignItems:"flex-start",marginBottom:24}}>
        <div><div style={S.title}>Treinos</div><div style={S.sub}>Seus protocolos de treinamento</div></div>
        {!readOnly&&<button style={S.btnP()} onClick={()=>setShow(true)}>+ Novo Treino</button>}
      </div>
      {show&&!readOnly&&(
        <div className="card" style={{borderColor:T.acc+"44",marginBottom:20}}>
          <div style={{fontWeight:700,fontSize:16,marginBottom:16,textTransform:"uppercase"}}>Novo Treino</div>
          <div style={{display:"grid",gridTemplateColumns:"1fr 1fr 1fr",gap:12,marginBottom:14}}>
            <div><label style={S.label}>Nome</label><input style={S.input} placeholder="Ex: Peito/Tríceps" value={form.nome} onChange={e=>setForm(f=>({...f,nome:e.target.value}))}/></div>
            <div><label style={S.label}>Dia</label><select style={S.select} value={form.dia} onChange={e=>setForm(f=>({...f,dia:e.target.value}))}>{DIAS.map(d=><option key={d}>{d}</option>)}</select></div>
            <div><label style={S.label}>Divisão</label><select style={S.select} value={form.tipo} onChange={e=>setForm(f=>({...f,tipo:e.target.value}))}>{["A","B","C","D","E"].map(t=><option key={t}>{t}</option>)}</select></div>
          </div>
          <div style={{background:T.elev,borderRadius:10,padding:14,marginBottom:14}}>
            <div style={{display:"grid",gridTemplateColumns:"2fr 70px 80px 80px 1fr",gap:8,marginBottom:8}}>
              <input style={S.input} placeholder="Exercício" value={exF.nome} onChange={e=>setExF(f=>({...f,nome:e.target.value}))}/>
              <input style={S.input} placeholder="Séries" type="number" value={exF.series} onChange={e=>setExF(f=>({...f,series:e.target.value}))}/>
              <input style={S.input} placeholder="Reps" value={exF.reps} onChange={e=>setExF(f=>({...f,reps:e.target.value}))}/>
              <input style={S.input} placeholder="Carga" value={exF.carga} onChange={e=>setExF(f=>({...f,carga:e.target.value}))}/>
              <input style={S.input} placeholder="Obs" value={exF.obs} onChange={e=>setExF(f=>({...f,obs:e.target.value}))}/>
            </div>
            <button style={S.btnS()} onClick={addEx}>+ Exercício</button>
            {form.exercicios.map(ex=>(
              <div key={ex.id} style={{display:"flex",justifyContent:"space-between",alignItems:"center",padding:"8px 0",borderTop:`1px solid ${T.border}`,marginTop:8}}>
                <span style={{fontWeight:600}}>{ex.nome}</span>
                <span style={{color:T.acc}}>{ex.series}x{ex.reps} {ex.carga?`· ${ex.carga}kg`:""}</span>
                <button style={{background:"none",border:"none",color:T.red,cursor:"pointer"}} onClick={()=>setForm(f=>({...f,exercicios:f.exercicios.filter(e=>e.id!==ex.id)}))}>✕</button>
              </div>
            ))}
          </div>
          <div style={{display:"flex",gap:10}}><button style={S.btnP()} onClick={save2}>Salvar</button><button style={S.btnS()} onClick={()=>setShow(false)}>Cancelar</button></div>
        </div>
      )}
      {treinos.length===0&&<div className="card" style={{textAlign:"center",padding:50}}><div style={{fontSize:48,marginBottom:12}}>🏋️</div><div style={{color:T.muted}}>Nenhum treino cadastrado.</div></div>}
      {treinos.map((t,i)=>(
        <div key={t.id} className="card">
          <div style={{display:"flex",justifyContent:"space-between",alignItems:"center",cursor:"pointer"}} onClick={()=>setExpand(expand===i?null:i)}>
            <div style={{display:"flex",alignItems:"center",gap:12}}>
              <div style={{background:T.acc+"22",border:`1px solid ${T.acc}44`,borderRadius:8,padding:"5px 12px",fontWeight:800,color:T.acc,fontSize:18}}>{t.tipo}</div>
              <div><div style={{fontWeight:700,fontSize:16}}>{t.nome}</div><div style={{fontSize:12,color:T.muted}}>{t.dia} · {t.exercicios?.length||0} exercícios</div></div>
            </div>
            <div style={{display:"flex",gap:8}}>
              {!readOnly&&<button style={S.btnD} onClick={e=>{e.stopPropagation();del(t.id)}}>Excluir</button>}
              <span style={{color:T.muted}}>{expand===i?"▲":"▼"}</span>
            </div>
          </div>
          {expand===i&&t.exercicios?.map(ex=>{
            const ult=data?getUltCarga(ex.nome):null;
            return(
              <div key={ex.id} style={{display:"grid",gridTemplateColumns:"1fr 80px 80px 100px",gap:10,padding:"10px 0",borderTop:`1px solid ${T.border}`,marginTop:10}}>
                <div><div style={{fontWeight:600}}>{ex.nome}</div>{ex.obs&&<div style={{fontSize:11,color:T.muted}}>{ex.obs}</div>}{ult&&<div style={{fontSize:11,color:T.acc}}>↑ Última carga: {ult}kg</div>}</div>
                <div style={{color:T.acc,fontWeight:700}}>{ex.series}x</div>
                <div>{ex.reps}</div>
                <div style={{color:T.blue,fontWeight:700}}>{ex.carga?`${ex.carga}kg`:"—"}</div>
              </div>
            );
          })}
        </div>
      ))}
    </div>
  );
}

// ── DIETA VIEW ──
function DietaView({dieta={refeicoes:[],calorias:0},perfil={},readOnly,updateData}){
  const tmb=calcTMB(perfil.peso,perfil.altura,perfil.idade,perfil.sexo);
  const tdee=tmb?Math.round(tmb*(FATOR[perfil.nivelAtividade]||1.55)):null;
  const meta=perfil.objetivo==="emagrecimento"?(tdee?tdee-400:null):perfil.objetivo==="hipertrofia"?(tdee?tdee+400:null):tdee;
  const [form,setForm]=useState({nome:"",horario:"",alimentos:"",calorias:"",proteinas:"",carboidratos:"",gorduras:""});
  const [show,setShow]=useState(false);
  const add=()=>{if(!form.nome.trim())return;const nr=[...dieta.refeicoes,{...form,id:Date.now()}];updateData(d=>({...d,dieta:{...d.dieta,refeicoes:nr,calorias:nr.reduce((a,x)=>a+(parseInt(x.calorias)||0),0)}}));setForm({nome:"",horario:"",alimentos:"",calorias:"",proteinas:"",carboidratos:"",gorduras:""});setShow(false)};
  const del=(id)=>{const nr=dieta.refeicoes.filter(r=>r.id!==id);updateData(d=>({...d,dieta:{...d.dieta,refeicoes:nr,calorias:nr.reduce((a,x)=>a+(parseInt(x.calorias)||0),0)}}))};
  return(
    <div className="fade-in">
      <div style={{display:"flex",justifyContent:"space-between",alignItems:"flex-start",marginBottom:24}}>
        <div><div style={S.title}>Plano Alimentar</div><div style={S.sub}>Dieta personalizada</div></div>
        {!readOnly&&<button style={S.btnP()} onClick={()=>setShow(true)}>+ Refeição</button>}
      </div>
      {meta&&<div className="card" style={{borderColor:T.acc+"44",marginBottom:20}}>
        <div style={{display:"flex",gap:24,flexWrap:"wrap",alignItems:"center"}}>
          <div><div style={{fontSize:11,color:T.muted,textTransform:"uppercase"}}>Meta Calórica</div><div style={{fontSize:32,fontWeight:800,color:T.acc}}>{meta} <span style={{fontSize:14}}>kcal</span></div></div>
          <span style={{...S.tag(T.green),marginLeft:"auto"}}>{perfil.objetivo==="emagrecimento"?"Déficit -400kcal":perfil.objetivo==="hipertrofia"?"Superávit +400kcal":"Manutenção"}</span>
        </div>
        {dieta.refeicoes.length>0&&<div style={{marginTop:12}}>
          <div style={{display:"flex",justifyContent:"space-between",fontSize:13,marginBottom:4}}><span style={{color:T.muted}}>Calorias planejadas</span><span style={{fontWeight:700,color:T.acc}}>{dieta.calorias}/{meta}kcal</span></div>
          <div className="progress-bar"><div className="progress-fill" style={{width:`${Math.min(100,(dieta.calorias/meta)*100)}%`,background:T.acc}}/></div>
        </div>}
      </div>}
      {show&&!readOnly&&<div className="card" style={{borderColor:T.acc+"44",marginBottom:20}}>
        <div style={{fontWeight:700,fontSize:15,marginBottom:16,textTransform:"uppercase"}}>Nova Refeição</div>
        <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:12,marginBottom:12}}>
          <div><label style={S.label}>Nome</label><input style={S.input} placeholder="Ex: Café da manhã" value={form.nome} onChange={e=>setForm(f=>({...f,nome:e.target.value}))}/></div>
          <div><label style={S.label}>Horário</label><input style={S.input} placeholder="07:00" value={form.horario} onChange={e=>setForm(f=>({...f,horario:e.target.value}))}/></div>
        </div>
        <div style={{marginBottom:12}}><label style={S.label}>Alimentos</label><textarea style={{...S.input,minHeight:70}} placeholder="Ex: 3 ovos, 2 fatias pão integral..." value={form.alimentos} onChange={e=>setForm(f=>({...f,alimentos:e.target.value}))}/></div>
        <div style={{display:"grid",gridTemplateColumns:"1fr 1fr 1fr 1fr",gap:10,marginBottom:14}}>
          <div><label style={S.label}>Kcal</label><input style={S.input} type="number" placeholder="0" value={form.calorias} onChange={e=>setForm(f=>({...f,calorias:e.target.value}))}/></div>
          <div><label style={S.label}>Prot (g)</label><input style={S.input} type="number" placeholder="0" value={form.proteinas} onChange={e=>setForm(f=>({...f,proteinas:e.target.value}))}/></div>
          <div><label style={S.label}>Carbs (g)</label><input style={S.input} type="number" placeholder="0" value={form.carboidratos} onChange={e=>setForm(f=>({...f,carboidratos:e.target.value}))}/></div>
          <div><label style={S.label}>Gord (g)</label><input style={S.input} type="number" placeholder="0" value={form.gorduras} onChange={e=>setForm(f=>({...f,gorduras:e.target.value}))}/></div>
        </div>
        <div style={{display:"flex",gap:10}}><button style={S.btnP()} onClick={add}>Salvar</button><button style={S.btnS()} onClick={()=>setShow(false)}>Cancelar</button></div>
      </div>}
      {dieta.refeicoes.length===0&&<div className="card" style={{textAlign:"center",padding:50}}><div style={{fontSize:48,marginBottom:12}}>🥗</div><div style={{color:T.muted}}>Nenhuma refeição no plano.</div></div>}
      {dieta.refeicoes.map(r=>(
        <div key={r.id} className="card">
          <div style={{display:"flex",justifyContent:"space-between",alignItems:"flex-start"}}>
            <div style={{flex:1}}>
              <div style={{display:"flex",alignItems:"center",gap:10,marginBottom:6,flexWrap:"wrap"}}>
                <span style={{fontWeight:700,fontSize:16}}>{r.nome}</span>
                {r.horario&&<span style={S.tag(T.blue)}>{r.horario}</span>}
                {r.calorias&&<span style={S.tag(T.acc)}>{r.calorias}kcal</span>}
              </div>
              {r.alimentos&&<div style={{color:T.muted,fontSize:13,lineHeight:1.6,marginBottom:8}}>{r.alimentos}</div>}
              <div style={{display:"flex",gap:14}}>
                {r.proteinas&&<span style={{fontSize:13,color:T.red,fontWeight:700}}>P:{r.proteinas}g</span>}
                {r.carboidratos&&<span style={{fontSize:13,color:T.blue,fontWeight:700}}>C:{r.carboidratos}g</span>}
                {r.gorduras&&<span style={{fontSize:13,color:T.acc,fontWeight:700}}>G:{r.gorduras}g</span>}
              </div>
            </div>
            {!readOnly&&<button style={S.btnD} onClick={()=>del(r.id)}>Excluir</button>}
          </div>
        </div>
      ))}
    </div>
  );
}

// ── SUPLEMENTOS VIEW ──
function SuplementosView({suplementos=[],readOnly,updateData}){
  const [form,setForm]=useState({nome:"",dose:"",horario:"",frequencia:"",objetivo:"",obs:""});
  const [show,setShow]=useState(false);
  const HORS=["Ao acordar","Pré-treino (30min)","Intra-treino","Pós-treino","Ao deitar","Com refeições"];
  const add=()=>{if(!form.nome.trim())return;updateData(d=>({...d,suplementos:[...d.suplementos,{...form,id:Date.now()}]}));setForm({nome:"",dose:"",horario:"",frequencia:"",objetivo:"",obs:""});setShow(false)};
  const del=(id)=>updateData(d=>({...d,suplementos:d.suplementos.filter(s=>s.id!==id)}));
  return(
    <div className="fade-in">
      <div style={{display:"flex",justifyContent:"space-between",alignItems:"flex-start",marginBottom:24}}>
        <div><div style={S.title}>Suplementação</div><div style={S.sub}>Controle de suplementos</div></div>
        {!readOnly&&<button style={S.btnP(T.green)} onClick={()=>setShow(true)}>+ Suplemento</button>}
      </div>
      {show&&!readOnly&&<div className="card" style={{borderColor:T.green+"44",marginBottom:20}}>
        <div style={{fontWeight:700,fontSize:15,marginBottom:16,textTransform:"uppercase"}}>Novo Suplemento</div>
        <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:12,marginBottom:12}}>
          <div><label style={S.label}>Nome</label><input style={S.input} placeholder="Ex: Whey Protein" value={form.nome} onChange={e=>setForm(f=>({...f,nome:e.target.value}))}/></div>
          <div><label style={S.label}>Dose</label><input style={S.input} placeholder="Ex: 30g" value={form.dose} onChange={e=>setForm(f=>({...f,dose:e.target.value}))}/></div>
          <div><label style={S.label}>Horário</label><select style={S.select} value={form.horario} onChange={e=>setForm(f=>({...f,horario:e.target.value}))}><option value="">Selecionar...</option>{HORS.map(h=><option key={h}>{h}</option>)}</select></div>
          <div><label style={S.label}>Frequência</label><input style={S.input} placeholder="Ex: Diário" value={form.frequencia} onChange={e=>setForm(f=>({...f,frequencia:e.target.value}))}/></div>
          <div><label style={S.label}>Objetivo</label><input style={S.input} placeholder="Ex: Hipertrofia" value={form.objetivo} onChange={e=>setForm(f=>({...f,objetivo:e.target.value}))}/></div>
          <div><label style={S.label}>Observação</label><input style={S.input} placeholder="Notas..." value={form.obs} onChange={e=>setForm(f=>({...f,obs:e.target.value}))}/></div>
        </div>
        <div style={{display:"flex",gap:10}}><button style={S.btnP(T.green)} onClick={add}>Salvar</button><button style={S.btnS()} onClick={()=>setShow(false)}>Cancelar</button></div>
      </div>}
      {suplementos.length===0&&<div className="card" style={{textAlign:"center",padding:50}}><div style={{fontSize:48,marginBottom:12}}>💊</div><div style={{color:T.muted}}>Nenhum suplemento.</div></div>}
      <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:14}}>
        {suplementos.map(s=>(
          <div key={s.id} className="card" style={{borderLeft:`3px solid ${T.green}`}}>
            <div style={{display:"flex",justifyContent:"space-between"}}>
              <div><div style={{fontWeight:700,fontSize:15,marginBottom:8}}>{s.nome}</div>
                <div style={{display:"flex",flexWrap:"wrap",gap:6,marginBottom:6}}>
                  {s.dose&&<span style={S.tag(T.green)}>{s.dose}</span>}
                  {s.horario&&<span style={S.tag(T.blue)}>{s.horario}</span>}
                  {s.objetivo&&<span style={S.tag(T.purple)}>{s.objetivo}</span>}
                </div>
                {s.frequencia&&<div style={{fontSize:12,color:T.muted}}>📅 {s.frequencia}</div>}
              </div>
              {!readOnly&&<button style={S.btnD} onClick={()=>del(s.id)}>✕</button>}
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}

// ── ERGOGÊNICOS VIEW ──
function ErgogenicosView({data,updateData}){
  const ergogenicos=data.ergogenicos||[];
  const [form,setForm]=useState({nome:"",via:"",dose:"",frequencia:"",duracao:"",protocolo:"",obs:""});
  const [show,setShow]=useState(false);
  const VIAS=["Oral","Intramuscular (IM)","Subcutâneo (SC)","Endovenoso (EV)","Tópica","Sublingual"];
  const add=()=>{if(!form.nome.trim())return;updateData(d=>({...d,ergogenicos:[...d.ergogenicos,{...form,id:Date.now()}]}));setForm({nome:"",via:"",dose:"",frequencia:"",duracao:"",protocolo:"",obs:""});setShow(false)};
  const del=(id)=>updateData(d=>({...d,ergogenicos:d.ergogenicos.filter(e=>e.id!==id)}));
  return(
    <div className="fade-in">
      <div style={{display:"flex",justifyContent:"space-between",alignItems:"flex-start",marginBottom:24}}>
        <div><div style={S.title}>Recursos Ergogênicos</div><div style={S.sub}>Protocolos avançados</div></div>
        <button style={{...S.btnP(T.red)}} onClick={()=>setShow(true)}>+ Adicionar</button>
      </div>
      <div className="card" style={{background:T.red+"11",borderColor:T.red+"44",marginBottom:20}}>
        <div style={{display:"flex",gap:10}}><span style={{fontSize:22}}>⚠️</span><div><div style={{fontWeight:700,color:T.red,marginBottom:3}}>AVISO IMPORTANTE</div><div style={{fontSize:13,color:T.muted,lineHeight:1.6}}>Use recursos ergogênicos somente sob orientação médica. Este app serve apenas como registro. Consulte sempre um profissional qualificado.</div></div></div>
      </div>
      {show&&<div className="card" style={{borderColor:T.red+"44",marginBottom:20}}>
        <div style={{fontWeight:700,fontSize:15,marginBottom:16,textTransform:"uppercase"}}>Novo Recurso</div>
        <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:12,marginBottom:12}}>
          <div><label style={S.label}>Nome / Substância</label><input style={S.input} placeholder="Ex: Testosterona Cipionato" value={form.nome} onChange={e=>setForm(f=>({...f,nome:e.target.value}))}/></div>
          <div><label style={S.label}>Via</label><select style={S.select} value={form.via} onChange={e=>setForm(f=>({...f,via:e.target.value}))}><option value="">Selecionar...</option>{VIAS.map(v=><option key={v}>{v}</option>)}</select></div>
          <div><label style={S.label}>Dose</label><input style={S.input} placeholder="Ex: 200mg" value={form.dose} onChange={e=>setForm(f=>({...f,dose:e.target.value}))}/></div>
          <div><label style={S.label}>Frequência</label><input style={S.input} placeholder="Ex: 1x/semana" value={form.frequencia} onChange={e=>setForm(f=>({...f,frequencia:e.target.value}))}/></div>
          <div><label style={S.label}>Duração</label><input style={S.input} placeholder="Ex: 12 semanas" value={form.duracao} onChange={e=>setForm(f=>({...f,duracao:e.target.value}))}/></div>
          <div><label style={S.label}>Protocolo</label><input style={S.input} placeholder="Ex: Ciclo de volume" value={form.protocolo} onChange={e=>setForm(f=>({...f,protocolo:e.target.value}))}/></div>
        </div>
        <div style={{marginBottom:12}}><label style={S.label}>Notas Clínicas</label><textarea style={{...S.input,minHeight:70}} placeholder="Exames, orientações..." value={form.obs} onChange={e=>setForm(f=>({...f,obs:e.target.value}))}/></div>
        <div style={{display:"flex",gap:10}}><button style={S.btnP(T.red)} onClick={add}>Salvar</button><button style={S.btnS()} onClick={()=>setShow(false)}>Cancelar</button></div>
      </div>}
      {ergogenicos.length===0&&!show&&<div className="card" style={{textAlign:"center",padding:50}}><div style={{fontSize:48,marginBottom:12}}>💉</div><div style={{color:T.muted}}>Nenhum recurso cadastrado.</div></div>}
      {ergogenicos.map(e=>(
        <div key={e.id} className="card" style={{borderLeft:`3px solid ${T.red}`}}>
          <div style={{display:"flex",justifyContent:"space-between"}}>
            <div style={{flex:1}}>
              <div style={{fontWeight:700,fontSize:16,marginBottom:8}}>{e.nome}</div>
              <div style={{display:"flex",flexWrap:"wrap",gap:8,marginBottom:8}}>
                {e.via&&<span style={S.tag(T.red)}>{e.via}</span>}
                {e.dose&&<span style={S.tag(T.acc)}>{e.dose}</span>}
                {e.frequencia&&<span style={S.tag(T.blue)}>{e.frequencia}</span>}
                {e.duracao&&<span style={S.tag(T.green)}>{e.duracao}</span>}
              </div>
              {e.protocolo&&<div style={{fontSize:13,color:T.muted}}>📋 {e.protocolo}</div>}
              {e.obs&&<div style={{background:T.elev,borderRadius:8,padding:"8px 12px",marginTop:8,fontSize:13,color:T.muted}}>📝 {e.obs}</div>}
            </div>
            <button style={S.btnD} onClick={()=>del(e.id)}>Excluir</button>
          </div>
        </div>
      ))}
    </div>
  );
}

// ── CALENDÁRIO VIEW ──
function CalendarioView({data,updateData}){
  const today=new Date();
  const [cur,setCur]=useState(new Date(today.getFullYear(),today.getMonth(),1));
  const [sel,setSel]=useState(null);
  const [evF,setEvF]=useState({titulo:"",tipo:"treino",hora:"",nota:""});
  const [showEv,setShowEv]=useState(false);
  const yr=cur.getFullYear(),mo=cur.getMonth();
  const firstDay=new Date(yr,mo,1).getDay();
  const days=new Date(yr,mo+1,0).getDate();
  const dk=(d)=>`${yr}-${String(mo+1).padStart(2,"0")}-${String(d).padStart(2,"0")}`;
  const todayK=`${today.getFullYear()}-${String(today.getMonth()+1).padStart(2,"0")}-${String(today.getDate()).padStart(2,"0")}`;
  const TC={treino:T.acc,dieta:T.green,aplicacao:T.red,suplemento:T.blue,consulta:T.purple};
  const TL={treino:"Treino",dieta:"Dieta",aplicacao:"Aplicação",suplemento:"Suplemento",consulta:"Consulta"};
  const eventos=data.eventos||{};
  const addEv=()=>{if(!evF.titulo.trim()||!sel)return;const k=dk(sel);updateData(d=>({...d,eventos:{...d.eventos,[k]:[...(d.eventos[k]||[]),{...evF,id:Date.now()}]}}));setEvF({titulo:"",tipo:"treino",hora:"",nota:""});setShowEv(false)};
  const delEv=(k,id)=>updateData(d=>{const u=(d.eventos[k]||[]).filter(e=>e.id!==id);const ev={...d.eventos};if(u.length===0)delete ev[k];else ev[k]=u;return{...d,eventos:ev}});
  const selK=sel?dk(sel):null;
  const selEvs=selK?(eventos[selK]||[]):[];
  const DIAS_SEM=["Dom","Seg","Ter","Qua","Qui","Sex","Sáb"];
  const MESES_FULL=["Janeiro","Fevereiro","Março","Abril","Maio","Junho","Julho","Agosto","Setembro","Outubro","Novembro","Dezembro"];
  return(
    <div className="fade-in">
      <div style={{marginBottom:24}}><div style={S.title}>Calendário</div><div style={S.sub}>Agendamento e controle</div></div>
      <div style={{display:"grid",gridTemplateColumns:"1fr 300px",gap:20}}>
        <div className="card">
          <div style={{display:"flex",justifyContent:"space-between",alignItems:"center",marginBottom:16}}>
            <button style={{...S.btnS(),padding:"7px 14px"}} onClick={()=>setCur(new Date(yr,mo-1,1))}>‹</button>
            <div style={{fontWeight:800,fontSize:17,textTransform:"uppercase"}}>{MESES_FULL[mo]} {yr}</div>
            <button style={{...S.btnS(),padding:"7px 14px"}} onClick={()=>setCur(new Date(yr,mo+1,1))}>›</button>
          </div>
          <div style={{display:"grid",gridTemplateColumns:"repeat(7,1fr)",gap:3,marginBottom:6}}>
            {DIAS_SEM.map(d=><div key={d} style={{textAlign:"center",fontSize:11,fontWeight:700,color:T.muted,padding:5,textTransform:"uppercase"}}>{d}</div>)}
          </div>
          <div style={{display:"grid",gridTemplateColumns:"repeat(7,1fr)",gap:3}}>
            {Array(firstDay).fill(null).map((_,i)=><div key={`e${i}`}/>)}
            {Array(days).fill(null).map((_,i)=>{
              const d=i+1,k=dk(d),isToday=k===todayK,isSel=sel===d,hasEv=!!(eventos[k]?.length);
              return(
                <div key={d} style={{aspectRatio:"1",display:"flex",flexDirection:"column",alignItems:"center",justifyContent:"center",borderRadius:8,cursor:"pointer",border:`1px solid ${isSel?T.acc:isToday?T.acc+"88":"transparent"}`,background:isSel?T.acc+"22":isToday?T.acc+"11":"transparent",color:isSel?T.acc:T.text,fontSize:14,fontWeight:600,position:"relative",transition:"all .15s"}} onClick={()=>{setSel(d);setShowEv(false)}}>
                  {d}
                  {hasEv&&<div style={{display:"flex",gap:2,position:"absolute",bottom:3}}>{eventos[k].map(ev=><div key={ev.id} style={{width:4,height:4,borderRadius:"50%",background:TC[ev.tipo]||T.acc}}/>)}</div>}
                </div>
              );
            })}
          </div>
        </div>
        <div>
          {sel?(
            <div className="card">
              <div style={{fontWeight:700,fontSize:15,marginBottom:14}}>{sel} de {MESES_FULL[mo]}</div>
              {showEv?(
                <div>
                  <div style={{marginBottom:10}}><label style={S.label}>Título</label><input style={S.input} placeholder="Ex: Aplicação" value={evF.titulo} onChange={e=>setEvF(f=>({...f,titulo:e.target.value}))}/></div>
                  <div style={{marginBottom:10}}><label style={S.label}>Tipo</label><select style={S.select} value={evF.tipo} onChange={e=>setEvF(f=>({...f,tipo:e.target.value}))}>{Object.entries(TL).map(([k,v])=><option key={k} value={k}>{v}</option>)}</select></div>
                  <div style={{marginBottom:10}}><label style={S.label}>Horário</label><input style={S.input} placeholder="08:00" value={evF.hora} onChange={e=>setEvF(f=>({...f,hora:e.target.value}))}/></div>
                  <div style={{marginBottom:14}}><label style={S.label}>Nota</label><input style={S.input} placeholder="Observações..." value={evF.nota} onChange={e=>setEvF(f=>({...f,nota:e.target.value}))}/></div>
                  <div style={{display:"flex",gap:8}}><button style={S.btnP()} onClick={addEv}>Salvar</button><button style={S.btnS()} onClick={()=>setShowEv(false)}>Cancelar</button></div>
                </div>
              ):(
                <>
                  <button style={{...S.btnS(),width:"100%",marginBottom:12}} onClick={()=>setShowEv(true)}>+ Adicionar Evento</button>
                  {selEvs.length===0?<div style={{color:T.muted,textAlign:"center",padding:16,fontSize:13}}>Nenhum evento</div>:selEvs.map(ev=>(
                    <div key={ev.id} style={{borderLeft:`3px solid ${TC[ev.tipo]}`,paddingLeft:10,marginBottom:10}}>
                      <div style={{display:"flex",justifyContent:"space-between"}}>
                        <div><div style={{fontWeight:700,fontSize:14}}>{ev.titulo}</div>
                          <div style={{display:"flex",gap:6,marginTop:3,alignItems:"center"}}>
                            <span style={S.tag(TC[ev.tipo])}>{TL[ev.tipo]}</span>
                            {ev.hora&&<span style={{fontSize:11,color:T.muted}}>{ev.hora}</span>}
                          </div>
                          {ev.nota&&<div style={{fontSize:11,color:T.muted,marginTop:3}}>{ev.nota}</div>}
                        </div>
                        <button style={{background:"none",border:"none",color:T.red,cursor:"pointer"}} onClick={()=>delEv(selK,ev.id)}>✕</button>
                      </div>
                    </div>
                  ))}
                </>
              )}
            </div>
          ):<div className="card" style={{textAlign:"center",padding:40,color:T.muted,fontSize:13}}>Toque em um dia para ver ou adicionar eventos.</div>}
        </div>
      </div>
    </div>
  );
}

// ── PERFIL VIEW ──
function PerfilView({perfil={},readOnly,updateData}){
  const [form,setForm]=useState({nome:"",peso:"",altura:"",idade:"",sexo:"M",objetivo:"hipertrofia",nivelAtividade:"moderado",...perfil});
  const [saved,setSaved]=useState(false);
  const save2=()=>{updateData(d=>({...d,perfil:form}));setSaved(true);setTimeout(()=>setSaved(false),2000)};
  const imc=calcIMC(form.peso,form.altura);
  const tmb=calcTMB(form.peso,form.altura,form.idade,form.sexo);
  const tdee=tmb?Math.round(tmb*(FATOR[form.nivelAtividade]||1.55)):null;
  const getIMCInfo=(v)=>{if(v<18.5)return{l:"Abaixo do peso",c:T.blue};if(v<25)return{l:"Peso normal",c:T.green};if(v<30)return{l:"Sobrepeso",c:T.acc};if(v<35)return{l:"Obesidade I",c:T.orange};return{l:"Obesidade II+",c:T.red}};
  const imcI=imc?getIMCInfo(parseFloat(imc)):null;
  return(
    <div className="fade-in">
      <div style={S.title}>Perfil</div><div style={S.sub}>Dados biométricos e objetivos</div>
      <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:20}}>
        <div className="card">
          <div style={{fontWeight:700,fontSize:12,textTransform:"uppercase",color:T.muted,marginBottom:16}}>Dados Pessoais</div>
          <div style={{display:"flex",flexDirection:"column",gap:12}}>
            <div><label style={S.label}>Nome</label><input style={S.input} placeholder="Seu nome" disabled={readOnly} value={form.nome} onChange={e=>setForm(f=>({...f,nome:e.target.value}))}/></div>
            <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:10}}>
              <div><label style={S.label}>Sexo</label><select style={S.select} disabled={readOnly} value={form.sexo} onChange={e=>setForm(f=>({...f,sexo:e.target.value}))}><option value="M">Masculino</option><option value="F">Feminino</option></select></div>
              <div><label style={S.label}>Idade</label><input style={S.input} type="number" placeholder="Anos" disabled={readOnly} value={form.idade} onChange={e=>setForm(f=>({...f,idade:e.target.value}))}/></div>
            </div>
            <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:10}}>
              <div><label style={S.label}>Peso (kg)</label><input style={S.input} type="number" step="0.1" disabled={readOnly} value={form.peso} onChange={e=>setForm(f=>({...f,peso:e.target.value}))}/></div>
              <div><label style={S.label}>Altura (cm)</label><input style={S.input} type="number" disabled={readOnly} value={form.altura} onChange={e=>setForm(f=>({...f,altura:e.target.value}))}/></div>
            </div>
            <div><label style={S.label}>Objetivo</label><select style={S.select} disabled={readOnly} value={form.objetivo} onChange={e=>setForm(f=>({...f,objetivo:e.target.value}))}><option value="emagrecimento">Emagrecimento</option><option value="manutencao">Manutenção</option><option value="hipertrofia">Hipertrofia</option></select></div>
            <div><label style={S.label}>Nível de Atividade</label><select style={S.select} disabled={readOnly} value={form.nivelAtividade} onChange={e=>setForm(f=>({...f,nivelAtividade:e.target.value}))}><option value="sedentario">Sedentário</option><option value="leve">Leve (1-3x/sem)</option><option value="moderado">Moderado (3-5x/sem)</option><option value="intenso">Intenso (6-7x/sem)</option><option value="muito-intenso">Muito Intenso</option></select></div>
            {!readOnly&&<button style={{...S.btnP(),...(saved?{background:T.green}:{})}} onClick={save2}>{saved?"✓ Salvo!":"Salvar Perfil"}</button>}
          </div>
        </div>
        <div>
          {(imc||tmb)&&<div className="card" style={{marginBottom:16}}>
            <div style={{fontWeight:700,fontSize:12,textTransform:"uppercase",color:T.muted,marginBottom:14}}>Resultados Calculados</div>
            {imc&&<div style={S.row}><div><div style={{fontWeight:700}}>IMC</div><div style={{fontSize:11,color:T.muted}}>Índice de Massa Corporal</div></div><div style={{textAlign:"right"}}><div style={{fontSize:22,fontWeight:800,color:imcI?.c}}>{imc}</div><span style={S.tag(imcI?.c||T.muted)}>{imcI?.l}</span></div></div>}
            {tmb&&<div style={S.row}><div><div style={{fontWeight:700}}>TMB</div><div style={{fontSize:11,color:T.muted}}>Taxa Metabólica Basal</div></div><div style={{fontSize:22,fontWeight:800,color:T.blue}}>{tmb}kcal</div></div>}
            {tdee&&<div style={S.row}><div><div style={{fontWeight:700}}>TDEE</div><div style={{fontSize:11,color:T.muted}}>Gasto Total Diário</div></div><div style={{fontSize:22,fontWeight:800,color:T.green}}>{tdee}kcal</div></div>}
            {tdee&&<div style={{...S.row,borderBottom:"none"}}><div><div style={{fontWeight:700}}>Meta Calórica</div><div style={{fontSize:11,color:T.muted}}>{form.objetivo==="emagrecimento"?"Déficit -400kcal":form.objetivo==="hipertrofia"?"Superávit +400kcal":"Manutenção"}</div></div><div style={{fontSize:22,fontWeight:800,color:T.acc}}>{form.objetivo==="emagrecimento"?tdee-400:form.objetivo==="hipertrofia"?tdee+400:tdee}kcal</div></div>}
          </div>}
          <div className="card">
            <div style={{fontWeight:700,fontSize:12,textTransform:"uppercase",color:T.muted,marginBottom:12}}>Hidratação</div>
            {form.peso?<div><div style={{fontSize:30,fontWeight:800,color:T.blue}}>{(form.peso*35/1000).toFixed(1)}<span style={{fontSize:16}}> L/dia</span></div><div style={{color:T.muted,fontSize:12,marginTop:4}}>35ml × kg de peso</div></div>:<div style={{color:T.muted}}>Informe seu peso.</div>}
          </div>
        </div>
      </div>
    </div>
  );
}

// ══════════════════════════════════════════════════════════
// ROOT APP
// ══════════════════════════════════════════════════════════
function Root(){
  const [user,setUser]=useState(()=>load("apexCurrentUser",null));
  const handleLogin=(u)=>{save("apexCurrentUser",u);setUser(u)};
  const handleLogout=()=>{save("apexCurrentUser",null);setUser(null)};
  if(!user) return <LoginScreen onLogin={handleLogin}/>;
  if(user.role==="professor") return <ProfessorApp user={user} onLogout={handleLogout}/>;
  return <AlunoApp user={user} onLogout={handleLogout}/>;
}

ReactDOM.createRoot(document.getElementById("root")).render(<Root/>);
</script>
</body>
</html>
# Apex-Fit-PRO-