<!doctype html>
<html lang="sq"><head></head><body>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Gematri Shqip — Titull & Strofa (Pa Numra)</title>
<style>
:root{color-scheme:dark}
body{font-family:system-ui,-apple-system,Segoe UI,Roboto,Arial;background:#0f1724;color:#e6eef8;margin:0;padding:24px}
.card{max-width:980px;margin:16px auto;padding:20px;border-radius:12px;background:linear-gradient(180deg,rgba(255,255,255,0.02),rgba(255,255,255,0.01));box-shadow:0 6px 18px rgba(2,6,23,0.6)}
h1{font-size:20px;margin:0 0 12px}
label{display:block;margin:12px 0 6px;font-weight:600;color: #ffe066;}
textarea, input[type="text"]{width:100%;padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.06);background:#071029;color:#ffe066;font-size:15px}
textarea.box{border:1px solid #fff; background:#0f1724; color:#fff; font-weight:500;}
textarea#stanzas{background:#1a1a1a;}
.row{display:flex;gap:12px;flex-wrap:wrap;margin-top:12px;align-items:center}
button{background:#1f6feb;color:white;border:0;padding:10px 14px;border-radius:8px;font-weight:600;cursor:pointer}
.section{margin-top:14px;padding:12px;border-radius:10px;background:rgba(255,255,255,0.01)}
.resultline{margin-top:6px;font-size:14px;opacity:0.95}
footer{margin-top:14px;opacity:0.8;font-size:13px}
</style>

<div class="card">
<h1>Gematri Shqip — Titull & Strofa</h1>

<div class="muted">Shkruaj titullin, emrin dhe strofat — secila në kutinë e vet. Kalkulatori injoron numrat dhe simbolet.</div>

<label>Titulli</label>
<textarea id="title" class="box" placeholder="Lëri bosh..."></textarea>

<label>Emri</label>
<textarea id="name" class="box" placeholder="Lëri bosh..."></textarea>

<label>Strofat</label>
<textarea id="stanzas" class="box" placeholder="Lëri bosh..."></textarea>

<div class="row">
  <button id="calc">Llogarit</button>
  <button id="clear">Pastro</button>
  <button id="copytext">Kopjo Tekstin e Llogaritur</button>
  <div style="margin-left:auto"><button id="download">Shkarko HTML</button></div>
</div>

<div id="results" style="margin-top:16px"></div>

<label>Teksti i Llogaritur (Titull + Emri + Strofa + Totali)</label>
<textarea id="copiedText" readonly placeholder="Teksti i llogaritur do shfaqet këtu..."></textarea>

<footer>Version: Shqip 1–36 — Format klasik (fjalë / shkronja / vlera)</footer>
</div>

<script>
const mapping={'a':1,'b':2,'c':3,'ç':4,'d':5,'dh':6,'e':7,'ë':8,'f':9,'g':10,'gj':11,'h':12,'i':13,'j':14,'k':15,'l':16,'ll':17,'m':18,'n':19,'nj':20,'o':21,'p':22,'q':23,'r':24,'rr':25,'s':26,'sh':27,'t':28,'th':29,'u':30,'v':31,'x':32,'xh':33,'y':34,'z':35,'zh':36};
const digraphs=['dh','gj','ll','nj','rr','sh','th','xh','zh'];

function norm(s){return s.normalize('NFC').toLowerCase();}
function stripnums(s){return s.replace(/[0-9]/g,'');}

function lettersOf(s){
  s=norm(stripnums(s));
  let out=[];
  for(let i=0;i<s.length;){
    let two=s.slice(i,i+2);
    if(digraphs.includes(two)){out.push(two);i+=2;continue;}
    if(/[a-zçë]/.test(s[i])) out.push(s[i]);
    i++;
  }
  return out;
}

function compute(text){
  if(!text) return {w:0,l:0,v:0};
  let words=text.trim().split(/\s+/);
  let w=0,l=0,v=0;
  for(let t of words){
    let L=lettersOf(t);
    if(L.length===0) continue;
    w++; l+=L.length; for(let ch of L) v+=mapping[ch]||0;
  }
  return {w,l,v};
}

function escapeHtml(text){const map={'&':'&amp;','<':'&lt;','>':'&gt;'}; return String(text).replace(/[&<>]/g,m=>map[m]);}

function show(){
  let title=document.getElementById('title').value||'';
  let name=document.getElementById('name').value||'';
  let raw=document.getElementById('stanzas').value||'';
  let parts=raw.split(/\n\s*\n/).map(s=>s.trim()).filter(s=>s.length>0);

  localStorage.setItem('gematri_title', title);
  localStorage.setItem('gematri_name', name);
  localStorage.setItem('gematri_stanzas', raw);

  let res=document.getElementById('results'); res.innerHTML='';
  let totw=0,totl=0,totv=0;
  let lines=[];

  [title,name,...parts].forEach((text,idx)=>{
    if(!text) return;
    let s=compute(text);
    totw+=s.w; totl+=s.l; totv+=s.v;
    let div=document.createElement('div');
    div.className='section';
    div.style.border='1px solid #fff'; // vijë e hollë e bardhë rreth çdo kutie
    div.style.padding='8px';
    div.style.marginBottom='6px';
    div.innerHTML=`<strong>${escapeHtml(text)}</strong>
      <div class="resultline">fjalë ${s.w} shkronja ${s.l} vlera ${s.v}</div>`;
    res.appendChild(div);
    lines.push(`${text}\nfjalë ${s.w} shkronja ${s.l} vlera ${s.v}\n`);
  });

  let fin=document.createElement('div');
  fin.className='section';
  fin.innerHTML=`<strong>Totali</strong>
    <div class="resultline">fjalë totale ${totw} shkronja totale ${totl} vlera totale ${totv}</div>`;
  res.appendChild(fin);
  lines.push(`Totali\nfjalë totale ${totw}, shkronja totale ${totl}, vlera totale ${totv}`);

  document.getElementById('copiedText').value = lines.join('\n');
}

document.getElementById('calc').onclick=show;
document.getElementById('clear').onclick=()=>{
  document.getElementById('title').value='';
  document.getElementById('name').value='';
  document.getElementById('stanzas').value='';
  document.getElementById('results').innerHTML='';
  document.getElementById('copiedText').value='';
  localStorage.removeItem('gematri_title');
  localStorage.removeItem('gematri_name');
  localStorage.removeItem('gematri_stanzas');
};
document.getElementById('download').onclick=()=>{
  const doc='<!doctype html>\n'+document.documentElement.outerHTML;
  const blob=new Blob([doc],{type:'text/html'});
  const url=URL.createObjectURL(blob);
  const a=document.createElement('a');
  a.href=url; a.download='gematri_shqip_titull_strofe_pastruar.html';
  document.body.appendChild(a); a.click(); a.remove();
  URL.revokeObjectURL(url);
};
document.getElementById('title').addEventListener('input', show);
document.getElementById('name').addEventListener('input', show);
document.getElementById('stanzas').addEventListener('input', show);

const savedTitle = localStorage.getItem('gematri_title');
const savedName = localStorage.getItem('gematri_name');
const savedStanzas = localStorage.getItem('gematri_stanzas');
if(savedTitle) document.getElementById('title').value = savedTitle;
if(savedName) document.getElementById('name').value = savedName;
if(savedStanzas) document.getElementById('stanzas').value = savedStanzas;

show();

document.getElementById('copytext').onclick=()=>{
  const text = document.getElementById('copiedText').value;
  navigator.clipboard.writeText(text).then(()=>{ alert('Teksti i llogaritur u kopjua në clipboard!'); });
};
</script>
</body></html>
