<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#071426">
<title>SEYİRX — Film Dünyası</title>
<style>
:root{--bg:#071426;--panel:#0d2038;--panel2:#112b49;--blue:#2798f5;--text:#f3f7fc;--muted:#9db1c8}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--text);font-family:Arial,Helvetica,sans-serif}
header{position:sticky;top:0;z-index:5;background:rgba(7,20,38,.96);backdrop-filter:blur(12px);border-bottom:1px solid #183451;padding:15px clamp(16px,4vw,48px);display:flex;align-items:center;justify-content:space-between;gap:16px}
.logo{font-size:27px;font-weight:900;letter-spacing:1px}.logo span{color:var(--blue)}
nav{display:flex;gap:20px;color:#c4d5e7;font-size:14px}nav a{color:inherit;text-decoration:none}
.actions{display:flex;align-items:center;gap:10px}.btn{border:0;border-radius:10px;padding:10px 14px;font-weight:700;cursor:pointer}.primary{background:var(--blue);color:white}.ghost{background:#142d49;color:#dcecff}
main{max-width:1240px;margin:auto;padding:26px clamp(16px,4vw,48px) 60px}
.hero{border-radius:22px;min-height:280px;padding:clamp(24px,5vw,54px);display:flex;align-items:end;background:linear-gradient(90deg,rgba(4,15,30,.96),rgba(4,15,30,.58),rgba(4,15,30,.12)),url('https://images.unsplash.com/photo-1489599849927-2ee91cede3ba?auto=format&fit=crop&w=1600&q=85') center/cover;box-shadow:0 18px 50px #0005}
.eyebrow{color:#69baff;font-size:12px;font-weight:800;letter-spacing:2px}.hero h1{font-size:clamp(30px,5vw,52px);margin:10px 0}.hero p{max-width:520px;color:#d0dceb;line-height:1.6}.hero .btn{margin-top:8px}
.tools{display:flex;gap:12px;margin:25px 0 20px;flex-wrap:wrap}.search{flex:1;min-width:220px;background:#102742;border:1px solid #234566;border-radius:12px;padding:13px 15px;color:white;font-size:15px;outline:none}.search:focus{border-color:var(--blue)}
.filters{display:flex;gap:8px;overflow:auto;padding-bottom:8px}.chip{white-space:nowrap;border:1px solid #294866;background:#102742;color:#c9d9e9;border-radius:30px;padding:9px 15px;cursor:pointer}.chip.active{background:var(--blue);border-color:var(--blue);color:white}
.section-head{display:flex;justify-content:space-between;align-items:center;margin:25px 0 15px}.section-head h2{font-size:22px;margin:0}.section-head small{color:var(--muted)}
.grid{display:grid;grid-template-columns:repeat(5,minmax(0,1fr));gap:18px}.movie{min-width:0;cursor:pointer}.poster{position:relative;overflow:hidden;border-radius:13px;aspect-ratio:2/3;background:#132b45;box-shadow:0 8px 22px #0004}.poster img{width:100%;height:100%;object-fit:cover;display:block;transition:transform .25s}.movie:hover img{transform:scale(1.05)}.tag{position:absolute;top:9px;left:9px;background:#1688e6;color:white;font-size:10px;font-weight:800;padding:5px 8px;border-radius:6px}.movie h3{font-size:14px;margin:10px 0 5px}.meta{font-size:12px;color:var(--muted)}
footer{border-top:1px solid #183451;text-align:center;color:#8098b2;padding:25px;font-size:12px}
.modal{display:none;position:fixed;inset:0;background:#000b;z-index:10;align-items:center;justify-content:center;padding:18px}.modal.show{display:flex}.dialog{max-width:680px;width:100%;background:#0d2038;border:1px solid #254766;border-radius:18px;overflow:hidden}.dialog img{width:100%;height:230px;object-fit:cover}.dialog-content{padding:22px}.dialog p{color:#c0d0e0;line-height:1.6}.close{float:right;background:#1b3856;color:white;border:0;border-radius:8px;padding:8px 12px;cursor:pointer}
.empty{color:var(--muted);padding:30px;text-align:center;grid-column:1/-1}
@media(max-width:900px){.grid{grid-template-columns:repeat(4,minmax(0,1fr));gap:14px}nav{display:none}}
@media(max-width:620px){header{padding:13px 15px}.logo{font-size:23px}.actions .ghost{display:none}main{padding:17px 14px 40px}.hero{min-height:250px;border-radius:16px}.grid{grid-template-columns:repeat(2,minmax(0,1fr));gap:15px}.section-head h2{font-size:19px}.movie h3{font-size:13px}}
</style>
</head>
<body>
<header>
 <div class="logo">SEYİR<span>X</span></div>
 <nav><a href="#">Ana Sayfa</a><a href="#filmler">Filmler</a><a href="#kategoriler">Kategoriler</a></nav>
 <div class="actions"><button class="btn ghost" onclick="alert('Üyelik ekranı sonraki geliştirme aşamasında eklenecek.')">Giriş Yap</button><button class="btn primary" onclick="alert('SeyirX yakında!')">Ücretsiz Katıl</button></div>
</header>
<main>
 <section class="hero">
  <div><div class="eyebrow">SEYİRX ÖZEL • SİNEMA KEYFİ</div><h1>Her hikâyenin<br>bir seyircisi var.</h1><p>Kısa filmler, mini dramalar ve yepyeni hikâyeler. Aradığın eğlenceyi keşfet.</p><button class="btn primary" onclick="document.getElementById('filmler').scrollIntoView({behavior:'smooth'})">Filmleri Keşfet&nbsp; →</button></div>
 </section>
 <div class="tools"><input id="search" class="search" placeholder="Film veya kategori ara..." oninput="render()"></div>
 <div class="filters" id="kategoriler">
  <button class="chip active" data-cat="Tümü" onclick="setCat(this)">Tümü</button>
  <button class="chip" data-cat="Komedi" onclick="setCat(this)">Komedi</button>
  <button class="chip" data-cat="Dram" onclick="setCat(this)">Dram</button>
  <button class="chip" data-cat="Aksiyon" onclick="setCat(this)">Aksiyon</button>
  <button class="chip" data-cat="Gerilim" onclick="setCat(this)">Gerilim</button>
  <button class="chip" data-cat="Mini Drama" onclick="setCat(this)">Mini Drama</button>
 </div>
 <div class="section-head" id="filmler"><h2>Keşfet</h2><small>Örnek içerikler</small></div>
 <div class="grid" id="grid"></div>
</main>
<footer>© 2027 SEYİRX · Her hikâyenin bir seyircisi var.<br>Bu sayfa tasarım önizlemesidir; gerçek film yayını ve üyelik sistemi henüz bağlı değildir.</footer>
<div class="modal" id="modal" onclick="if(event.target===this)closeModal()"><div class="dialog"><img id="modalImg" alt=""><div class="dialog-content"><button class="close" onclick="closeModal()">Kapat ✕</button><div class="eyebrow">SEYİRX FİLM KATALOĞU</div><h2 id="modalTitle"></h2><div class="meta" id="modalMeta"></div><p id="modalDesc"></p><button class="btn primary" onclick="alert('Video oynatıcı, içerik yüklendiğinde etkinleştirilecek.')">▶ İzle</button></div></div></div>
<script>
const movies=[
 {title:"Son Perde",cat:"Dram",year:"2026",dur:"18 dk",img:"https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=700&q=85",desc:"Hayatın beklenmedik dönemeçlerinde verilen kararları anlatan etkileyici bir hikâye."},
 {title:"Bir Gün Daha",cat:"Komedi",year:"2026",dur:"12 dk",img:"https://images.unsplash.com/photo-1485846234645-a62644f84728?auto=format&fit=crop&w=700&q=85",desc:"Küçük bir yanlış anlaşılma, kahkaha dolu bir güne dönüşüyor."},
 {title:"Gece Yolculuğu",cat:"Gerilim",year:"2026",dur:"24 dk",img:"https://images.unsplash.com/photo-1519608487953-e999c86e7455?auto=format&fit=crop&w=700&q=85",desc:"Gece boyunca süren gizemli bir yolculuk ve cevap bekleyen sorular."},
 {title:"Son Durak",cat:"Aksiyon",year:"2026",dur:"16 dk",img:"https://images.unsplash.com/photo-1519608487953-e999c86e7455?auto=format&fit=crop&w=700&q=85",desc:"Her şeyin değiştiği o son karşılaşma."},
 {title:"Mahalle Hikâyesi",cat:"Komedi",year:"2026",dur:"10 dk",img:"https://images.unsplash.com/photo-1514525253161-7a46d19cd819?auto=format&fit=crop&w=700&q=85",desc:"Mahallenin renkli karakterleri yine birbirinden komik olayların içinde."},
 {title:"Kırık Zaman",cat:"Mini Drama",year:"2026",dur:"9 dk",img:"https://images.unsplash.com/photo-1478720568477-152d9b164e26?auto=format&fit=crop&w=700&q=85",desc:"Geçmişle bugün arasında sıkışıp kalan bir insanın öyküsü."},
 {title:"Mavi Gece",cat:"Dram",year:"2026",dur:"21 dk",img:"https://images.unsplash.com/photo-1519608487953-e999c86e7455?auto=format&fit=crop&w=700&q=85",desc:"Bir gecede değişen hayatlar ve yeni başlangıçlar."},
 {title:"Yanlış Anlama",cat:"Komedi",year:"2026",dur:"8 dk",img:"https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=700&q=85",desc:"Basit bir cümle, herkesi şaşırtan bir maceraya dönüşüyor."}
];
let category="Tümü";
function setCat(el){document.querySelectorAll('.chip').forEach(x=>x.classList.remove('active'));el.classList.add('active');category=el.dataset.cat;render()}
function render(){let q=document.getElementById('search').value.toLocaleLowerCase('tr');let list=movies.filter(m=>(category==="Tümü"||m.cat===category)&&(m.title.toLocaleLowerCase('tr').includes(q)||m.cat.toLocaleLowerCase('tr').includes(q)));let g=document.getElementById('grid');g.innerHTML=list.length?list.map((m)=>`<article class="movie" onclick="openMovie(${movies.indexOf(m)})"><div class="poster"><img loading="lazy" src="${m.img}" alt="${m.title}"><span class="tag">${m.cat}</span></div><h3>${m.title}</h3><div class="meta">${m.year} · ${m.dur}</div></article>`).join(''):'<div class="empty">Aramana uygun film bulunamadı.</div>'}
function openMovie(i){let m=movies[i];document.getElementById('modalImg').src=m.img;document.getElementById('modalTitle').textContent=m.title;document.getElementById('modalMeta').textContent=m.cat+' · '+m.year+' · '+m.dur;document.getElementById('modalDesc').textContent=m.desc;document.getElementById('modal').classList.add('show')}
function closeModal(){document.getElementById('modal').classList.remove('show')}
render();
</script>
</body></html>
