# <!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>চাকরি সন্ধান BD – V13</title>
<style>
:root{--bg:#071827;--panel:#10283b;--panel2:#14344a;--text:#eef7fb;--muted:#a9c0ce;--teal:#21c7b7;--gold:#ffd166;--line:#25465a}
*{box-sizing:border-box}body{margin:0;background:linear-gradient(160deg,#071827,#0b2638 55%,#092032);color:var(--text);font-family:system-ui,-apple-system,"Noto Sans Bengali",sans-serif}
header{padding:24px 18px 18px;background:linear-gradient(120deg,#0e3b51,#087f79);border-radius:0 0 24px 24px}
h1{font-size:25px;margin:0 0 6px}header p{margin:0;color:#d8f5f1;font-size:13px}
.wrap{max-width:760px;margin:auto;padding:15px}
.search{display:flex;gap:8px;margin:15px 0}.search input,.search select{min-width:0;flex:1;background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:12px;color:var(--text);font-size:14px}
.tabs{display:flex;gap:8px;overflow:auto;margin:12px 0}.tab{border:1px solid var(--line);background:var(--panel);color:var(--muted);padding:9px 14px;border-radius:20px;white-space:nowrap;font-weight:600}.tab.active{background:var(--teal);color:#052b2a;border-color:var(--teal)}
.section-title{font-size:18px;margin:20px 2px 10px}.note{font-size:12px;color:var(--muted);line-height:1.6;background:#0c2232;border:1px solid var(--line);padding:11px;border-radius:12px}
.card{background:linear-gradient(145deg,var(--panel),#0c2233);border:1px solid var(--line);border-radius:16px;padding:15px;margin:10px 0;box-shadow:0 8px 20px #0002}
.top{display:flex;justify-content:space-between;gap:10px;align-items:flex-start}.org{color:var(--teal);font-size:12px;font-weight:700}.job{font-size:17px;font-weight:750;margin:4px 0}.tag{font-size:11px;background:#173e48;color:#7df0df;padding:5px 8px;border-radius:20px;white-space:nowrap}
.details{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin:12px 0}.detail{background:#0a2030;border-radius:10px;padding:9px;font-size:12px;color:var(--muted)}.detail b{display:block;color:var(--text);font-size:13px;margin-top:3px}
.actions{display:flex;gap:8px;flex-wrap:wrap}.btn{display:inline-block;text-decoration:none;text-align:center;background:var(--teal);color:#062c2b;font-weight:800;padding:10px 13px;border-radius:10px;font-size:13px;flex:1}.btn.secondary{background:#183b50;color:var(--text);border:1px solid var(--line)}
.empty{display:none;text-align:center;padding:24px;color:var(--muted)}footer{text-align:center;color:var(--muted);font-size:11px;padding:20px 8px}
a{color:inherit}
</style>
</head>
<body>
<header><h1>চাকরি সন্ধান BD</h1><p>বাংলাদেশ ও বিদেশের চাকরির তথ্য — সহজে খুঁজুন, বিজ্ঞপ্তি দেখে আবেদন করুন</p></header>
<main class="wrap">
<div class="search">
<input id="search" type="search" placeholder="পদের নাম বা প্রতিষ্ঠানের নাম লিখুন…" oninput="filterJobs()">
<select id="kind" onchange="filterJobs()"><option value="all">সব চাকরি</option><option value="bd">বাংলাদেশ</option><option value="abroad">বিদেশ</option></select>
</div>
<div class="tabs">
<button class="tab active" onclick="setTab('all',this)">সব চাকরি</button>
<button class="tab" onclick="setTab('bd',this)">বাংলাদেশ</button>
<button class="tab" onclick="setTab('abroad',this)">বিদেশ</button>
<button class="tab" onclick="setTab('sources',this)">চাকরির ওয়েবসাইট</button>
</div>
<div class="card" id="sheet-panel">
<div class="top"><div><div class="org">আপনার অনলাইন চাকরির তালিকা</div><div class="job">Google Sheets থেকে চাকরি দেখুন</div></div><span class="tag">সংযোগ পরীক্ষা</span></div>
<p class="note" id="sheet-status">আপনার Google Sheets-এর তথ্য এখানে দেখানোর চেষ্টা করা হবে। শিটে নতুন চাকরির সারি যোগ করে নিচের বাটনে চাপ দিন।</p>
<div class="actions"><button class="btn" type="button" onclick="loadSheetJobs()">শিট থেকে চাকরি আনুন</button></div>
<div id="sheet-jobs"></div>
</div>
<div id="jobs">
<h2 class="section-title">চলমান সরকারি চাকরি · বাংলাদেশ</h2>
<div class="card job-card" data-kind="bd" data-search="ধর্ম বিষয়ক মন্ত্রণালয় অফিস সহকারী mora ministry religious affairs">
<div class="top"><div><div class="org">ধর্ম বিষয়ক মন্ত্রণালয় (MORA)</div><div class="job">অফিস সহকারী</div></div><span class="tag">চলমান</span></div>
<div class="details"><div class="detail">পদসংখ্যা<b>৬টি</b></div><div class="detail">বেতন<b>মূল বিজ্ঞপ্তিতে দেখুন</b></div><div class="detail">আবেদনের শেষ তারিখ<b>১০ জানুয়ারি ২০২৭</b></div></div>
<div class="actions"><a class="btn" href="https://mora.teletalk.com.bd/" target="_blank" rel="noopener">বিজ্ঞপ্তি / আবেদন করুন</a><a class="btn secondary" href="https://alljobs.teletalk.com.bd/" target="_blank" rel="noopener">মূল নিয়োগ সাইট</a></div>
</div>
<div class="card job-card" data-kind="bd" data-search="দুর্নীতি দমন কমিশন acc anti corruption commission">
<div class="top"><div><div class="org">দুর্নীতি দমন কমিশন (ACC)</div><div class="job">বিভিন্ন পদে নিয়োগ</div></div><span class="tag">চলমান</span></div>
<div class="details"><div class="detail">বিজ্ঞপ্তি<b>১০ ডিসেম্বর ২০২৬</b></div><div class="detail">বেতন<b>মূল বিজ্ঞপ্তিতে দেখুন</b></div><div class="detail">আবেদনের শেষ তারিখ<b>১৪ জানুয়ারি ২০২৭</b></div></div>
<div class="actions"><a class="btn" href="https://acc.teletalk.com.bd/acc_2026/" target="_blank" rel="noopener">বিজ্ঞপ্তি / আবেদন করুন</a></div>
</div>
<div class="card job-card" data-kind="bd" data-search="সাধারণ বীমা কর্পোরেশন অফিস সহায়ক mlss sadharan bima corporation">
<div class="top"><div><div class="org">সাধারণ বীমা কর্পোরেশন (SBC)</div><div class="job">অফিস সহায়ক (M.L.S.S.)</div></div><span class="tag">চলমান</span></div>
<div class="details"><div class="detail">পদসংখ্যা<b>৬৫টি</b></div><div class="detail">বেতন<b>মূল বিজ্ঞপ্তিতে দেখুন</b></div><div class="detail">আবেদনের শেষ তারিখ<b>৫ জানুয়ারি ২০২৭</b></div></div>
<div class="actions"><a class="btn" href="https://sbc.teletalk.com.bd/" target="_blank" rel="noopener">বিজ্ঞপ্তি / আবেদন করুন</a></div>
</div>
<div class="card job-card" data-kind="bd" data-search="স্থানীয় সরকার প্রকৌশল অধিদপ্তর lged হিসাবরক্ষক accountant">
<div class="top"><div><div class="org">স্থানীয় সরকার প্রকৌশল অধিদপ্তর (LGED)</div><div class="job">হিসাবরক্ষক</div></div><span class="tag">চলমান</span></div>
<div class="details"><div class="detail">আবেদন শুরু<b>১৫ ডিসেম্বর ২০২৬</b></div><div class="detail">বেতন<b>মূল বিজ্ঞপ্তিতে দেখুন</b></div><div class="detail">আবেদনের শেষ তারিখ<b>১৪ জানুয়ারি ২০২৭</b></div></div>
<div class="actions"><a class="btn" href="https://lged.teletalk.com.bd/" target="_blank" rel="noopener">বিজ্ঞপ্তি / আবেদন করুন</a></div>
</div>
<div class="card job-card" data-kind="bd" data-search="ভূতাত্ত্বিক জরিপ অধিদপ্তর geological survey bangladesh welder">
<div class="top"><div><div class="org">ভূতাত্ত্বিক জরিপ অধিদপ্তর (GSB)</div><div class="job">ওয়েল্ডার</div></div><span class="tag">চলমান</span></div>
<div class="details"><div class="detail">পদসংখ্যা<b>২টি</b></div><div class="detail">বেতন<b>মূল বিজ্ঞপ্তিতে দেখুন</b></div><div class="detail">আবেদনের শেষ তারিখ<b>৬ জানুয়ারি ২০২৭</b></div></div>
<div class="actions"><a class="btn" href="https://gsb.teletalk.com.bd/" target="_blank" rel="noopener">বিজ্ঞপ্তি / আবেদন করুন</a></div>
</div>
<div class="card job-card" data-kind="abroad" data-search="বিদেশ overseas oep boesl saudi arabia malaysia qatar">
<div class="top"><div><div class="org">সরকারি Overseas Employment Platform (OEP)</div><div class="job">বিদেশের যাচাইকৃত চাকরির বিজ্ঞপ্তি</div></div><span class="tag">সাইট দেখুন</span></div>
<div class="details"><div class="detail">দেশ<b>বিভিন্ন দেশ</b></div><div class="detail">বেতন ও শেষ তারিখ<b>প্রতিটি বিজ্ঞপ্তিতে দেখুন</b></div></div>
<div class="actions"><a class="btn" href="https://www.oep.gov.bd/job-circulars" target="_blank" rel="noopener">চলমান বিদেশি চাকরি দেখুন</a><a class="btn secondary" href="https://brms.boesl.gov.bd/" target="_blank" rel="noopener">BOESL-এ আবেদন</a></div>
</div>
</div>
<div id="sources" style="display:none">
<h2 class="section-title">বিশ্বস্ত চাকরির ওয়েবসাইট</h2>
<div class="card"><div class="job">সরকারি চাকরি — Alljobs by Teletalk</div><p class="note">সরকারি নিয়োগ বিজ্ঞপ্তি, আবেদনের সময়সীমা ও আবেদন লিংক।</p><a class="btn" href="https://alljobs.teletalk.com.bd/" target="_blank" rel="noopener">ওয়েবসাইট খুলুন</a></div>
<div class="card"><div class="job">বিদেশের চাকরি — OEP</div><p class="note">সরকারি Overseas Employment Platform; বিজ্ঞপ্তির দেশ, বেতন ও মেয়াদ যাচাই করুন।</p><a class="btn" href="https://www.oep.gov.bd/job-circulars" target="_blank" rel="noopener">ওয়েবসাইট খুলুন</a></div>
<div class="card"><div class="job">BOESL</div><p class="note">সরকারি মাধ্যমে বিদেশে কর্মী নিয়োগ ও আবেদন।</p><a class="btn" href="https://brms.boesl.gov.bd/" target="_blank" rel="noopener">ওয়েবসাইট খুলুন</a></div>
<div class="card"><div class="job">BDJobs</div><p class="note">বেসরকারি চাকরির বিজ্ঞপ্তি খুঁজুন।</p><a class="btn" href="https://www.bdjobs.com/" target="_blank" rel="noopener">ওয়েবসাইট খুলুন</a></div>
</div>
<div id="empty" class="empty">কোনো চাকরি পাওয়া যায়নি। অন্য শব্দ দিয়ে খুঁজুন।</div>
<p class="note">গুরুত্বপূর্ণ: এই সংস্করণে ২৬ ডিসেম্বর ২০২৬ তারিখে যাচাই করা কিছু বিজ্ঞপ্তি যোগ করা হয়েছে। এটি এখনো ডেমো/স্ট্যাটিক ওয়েব অ্যাপ; চাকরির তালিকা নিজে থেকে আপডেট হয় না। বেতন, যোগ্যতা, বয়সসীমা, ফি ও শর্ত জানতে মূল বিজ্ঞপ্তি খুলে দেখুন। কোনো দালালকে টাকা দেবেন না।</p>
</main>
<footer>চাকরি সন্ধান BD · V13 · আবেদন করার আগে মূল বিজ্ঞপ্তি যাচাই করুন</footer>
<script>
const SHEET_ID = '17VzFuOvcoc0W8mIcUvEEYPoMZ_Y6zXaWi7xhyApNn0I';
const SHEET_TAB = 'chakri sondhan BD Jobs';
function loadSheetJobs(){
 const status=document.getElementById('sheet-status');
 const out=document.getElementById('sheet-jobs');
 status.textContent='Google Sheets থেকে তথ্য আনা হচ্ছে…'; out.innerHTML='';
 const script=document.createElement('script');
 let finished=false;
 const timer=setTimeout(()=>finish(new Error('timeout')),18000);
 function finish(err,data){
   if(finished)return; finished=true; clearTimeout(timer);
   script.remove();
   if(err || !data || data.status==='error'){
     status.textContent='সংযোগ হয়নি। শিটের Anyone with the link – Viewer অনুমতি এবং ইন্টারনেট সংযোগ পরীক্ষা করুন।';
     return;
   }
   const rows=(data.table&&data.table.rows)||[];
   let count=0;
   rows.forEach(row=>{
     const cells=(row.c||[]).map(c=>c&&c.v!=null?String(c.v):'');
     if(!cells.some(v=>v.trim())) return;
     const [job,org,country,posts,salary,deadline,link,kind,source,state]=cells;
     const card=document.createElement('div'); card.className='card job-card sheet-job-card';
     const normalizedCountry=(country||'').trim().toLowerCase();
     card.dataset.kind=(normalizedCountry==='বাংলাদেশ'||normalizedCountry==='bangladesh'||normalizedCountry==='bd')?'bd':'abroad';
     card.dataset.search=[job,org,country,kind,source].join(' ').toLowerCase();
     const title=document.createElement('div'); title.className='job'; title.textContent=job||'চাকরির বিস্তারিত'; card.appendChild(title);
     const orgline=document.createElement('div'); orgline.className='org'; orgline.textContent=org||''; card.appendChild(orgline);
     const details=document.createElement('div'); details.className='details';
     [['দেশ',country],['পদসংখ্যা',posts],['বেতন',salary],['শেষ তারিখ',deadline],['ধরন',kind],['অবস্থা',state]].forEach(([k,v])=>{
       if(v){const d=document.createElement('div');d.className='detail';d.textContent=k;const b=document.createElement('b');b.textContent=v;d.appendChild(b);details.appendChild(d);}
     });
     card.appendChild(details);
     if(link && /^https?:\/\//i.test(link)){const a=document.createElement('a');a.className='btn';a.href=link;a.target='_blank';a.rel='noopener';a.textContent='বিজ্ঞপ্তি / আবেদন করুন';card.appendChild(a);}
     if(source){const small=document.createElement('p');small.className='note';small.textContent='উৎস: '+source;card.appendChild(small);}
     out.appendChild(card); count++;
   });
   status.textContent=count?count+'টি চাকরির তথ্য শিট থেকে এসেছে।':'তথ্য পাওয়া গেছে, তবে চাকরির সারি খালি।';
   filterJobs();
 }
 // Google Visualization returns a script that calls google.visualization.Query.setResponse().
 window.google=window.google||{};
 window.google.visualization=window.google.visualization||{};
 window.google.visualization.Query=window.google.visualization.Query||{};
 window.google.visualization.Query.setResponse=data=>finish(null,data);
 script.onerror=()=>finish(new Error('script load failed'));
 script.src='https://docs.google.com/spreadsheets/d/'+SHEET_ID+'/gviz/tq?tqx=out:json&gid=0&headers=1';
 document.body.appendChild(script);
}
let currentTab='all';
function setTab(t,btn){currentTab=t;document.querySelectorAll('.tab').forEach(x=>x.classList.remove('active'));btn.classList.add('active');document.getElementById('jobs').style.display=t==='sources'?'none':'block';document.getElementById('sources').style.display=t==='sources'?'block':'none';document.getElementById('kind').value=t==='bd'?'bd':t==='abroad'?'abroad':'all';filterJobs();}
function filterJobs(){let q=document.getElementById('search').value.toLowerCase();let k=document.getElementById('kind').value;let count=0;document.querySelectorAll('.job-card').forEach(c=>{let ok=(k==='all'||c.dataset.kind===k)&&c.dataset.search.includes(q);c.style.display=ok?'block':'none';if(ok)count++;});document.getElementById('empty').style.display=(count===0&&document.getElementById('sources').style.display==='none')?'block':'none';}
</script>
</body></html>