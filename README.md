!doctype html>
<html lang="fa" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#087f82">
<link rel="manifest" href="manifest.webmanifest">
<title>راه‌نگار | مشاور تحصیلی</title>
<style>
:root{--teal:#087f82;--ink:#183638;--muted:#607779;--bg:#f2f8f7;--line:#dce9e7}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font-family:Tahoma,Arial,sans-serif;line-height:1.8}
header{background:linear-gradient(130deg,#087f82,#22a6a0);color:white;padding:28px 18px 34px;border-radius:0 0 26px 26px}
header h1{margin:0;font-size:26px}header p{margin:5px 0 0;opacity:.92}
main{max-width:850px;margin:18px auto;padding:0 14px}.card{background:white;border:1px solid var(--line);border-radius:18px;padding:18px;margin:14px 0;box-shadow:0 5px 18px #174b4b0b}
h2{font-size:18px;margin:0 0 12px;color:var(--teal)}.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:12px}
label{display:block;font-size:13px;color:var(--muted);margin-bottom:4px}input,select,textarea{width:100%;border:1px solid #cbdcda;border-radius:10px;padding:11px;font:inherit;background:#fff;color:var(--ink)}
button{border:0;border-radius:12px;background:var(--teal);color:white;padding:11px 16px;font:inherit;cursor:pointer;margin:5px 3px 0 0}button.secondary{background:#e5f2f0;color:var(--teal)}button.danger{background:#a94444}
.small{font-size:12px;color:var(--muted)}.result{background:#edf8f6;border-radius:12px;padding:14px;white-space:pre-line}.hidden{display:none}
table{width:100%;border-collapse:collapse;font-size:13px}td,th{padding:8px;border-bottom:1px solid var(--line);text-align:right}
canvas{width:100%;height:220px;border:1px solid var(--line);border-radius:12px}
</style>
</head>
<body>
<header><h1>راه‌نگار</h1><p>همراه دانش‌آموز برای شناخت مسیر پیشرفت تحصیلی</p></header>
<main>
<section class="card">
<h2>پرونده دانش‌آموز</h2>
<div class="grid">
<div><label>نام یا کد ناشناس دانش‌آموز</label><input id="name" placeholder="مثلاً دانش‌آموز ۰۱"></div>
<div><label>پایه تحصیلی</label><select id="grade"><option>هفتم</option><option>هشتم</option><option>نهم</option><option>دهم</option><option>یازدهم</option><option>دوازدهم</option></select></div>
<div><label>درس</label><input id="subject" placeholder="مثلاً ریاضی"></div>
<div><label>نمره قبلی (از ۲۰)</label><input id="previous" type="number" min="0" max="20" step=".25"></div>
<div><label>ساعت مطالعه هفتگی</label><input id="study" type="number" min="0" max="80" step=".5"></div>
<div><label>ساعت کلاس خصوصی هفتگی</label><input id="tutor" type="number" min="0" max="40" step=".5"></div>
<div><label>مشارکت کلاسی</label><select id="participation"><option value="1">کم</option><option value="2" selected>متوسط</option><option value="3">زیاد</option></select></div>
<div><label>تسلط بر مطالب</label><select id="mastery"><option value="1">نیازمند تمرین</option><option value="2" selected>در حال یادگیری</option><option value="3">خوب</option></select></div>
<div><label>ساعت فعالیت خارج از درس در هفته</label><input id="activities" type="number" min="0" max="80" step=".5" value="0"></div>
<div><label>نوع فعالیت خارج از درس</label><input id="activityType" placeholder="ورزش، هنر، فعالیت فرهنگی..."></div>
</div>
<p class="small">معدل کل دریافت نمی‌شود. اطلاعات را با رضایت و ترجیحاً به‌صورت ناشناس وارد کنید.</p>
<button onclick="analyze()">تحلیل وضعیت</button>
<button class="secondary" onclick="saveRecord()">ذخیره پرونده</button>
<div id="result" class="result hidden" aria-live="polite"></div>
</section>
<section class="card">
<h2>پنل مشاور</h2>
<div class="grid">
<div><label>جست‌وجوی دانش‌آموز</label><input id="search" placeholder="نام یا کد" oninput="renderRecords()"></div>
<div><label>عملیات</label><button class="secondary" onclick="exportCSV()">خروجی CSV</button><button class="secondary" onclick="window.print()">چاپ / ذخیره PDF</button></div>
</div>
<div style="overflow:auto"><table><thead><tr><th>دانش‌آموز</th><th>پایه</th><th>درس</th><th>نمره قبلی</th><th>پیش‌بینی آزمایشی</th><th></th></tr></thead><tbody id="records"></tbody></table></div>
</section>
<section class="card">
<h2>روند نمرات ثبت‌شده</h2>
<canvas id="chart" width="800" height="220"></canvas>
<p class="small">نمودار بر اساس نمره‌های قبلی پرونده‌های ذخیره‌شده رسم می‌شود.</p>
</section>
<section class="card">
<h2>درباره راه‌نگار</h2>
<p>راه‌نگار یک نمونه اولیه مشاوره تحصیلی است. برآورد نمره آن ساده و آزمایشی است، اعتبارسنجی علمی نشده و جایگزین نظر معلم یا مشاور نیست. برای ارزیابی پژوهشی، پیش‌بینی‌ها را پیش از امتحان ثبت و بعد با نمره واقعی مقایسه کنید.</p>
<p class="small">داده‌ها فقط در حافظه محلی همین مرورگر ذخیره می‌شوند؛ پاک‌کردن داده‌های مرورگر ممکن است آن‌ها را حذف کند. این نسخه حساب کاربری، ورود امن یا سرور مرکزی ندارد.</p>
<button class="danger" onclick="clearAll()">پاک‌کردن همه پرونده‌های این مرورگر</button>
</section>
</main>
<script>
let last=null;
const $=id=>document.getElementById(id);
function val(id){return $(id).value}
function estimate(){
 const p=Number(val('previous')), s=Number(val('study')), t=Number(val('tutor'));
 const part=Number(val('participation')), mast=Number(val('mastery')), a=Number(val('activities'));
 if(!Number.isFinite(p)||p<0||p>20||s<0||t<0||a<0){alert('لطفاً مقدارهای معتبر وارد کنید.');return null}
 // برآورد ساده و آزمایشی؛ محدود به بازه ۰ تا ۲۰
 const raw=p + Math.min(1.2,s*.10) + Math.min(.5,t*.08) + (part-2)*.25 + (mast-2)*.45 - Math.max(0,a-12)*.025;
 return Math.max(0,Math.min(20,Math.round(raw*10)/10));
}
function analyze(){
 const e=estimate();if(e===null)return;
 const p=Number(val('previous'));
 let trend=e>p+.3?'احتمال بهبود محدود':e<p-.3?'نیاز به توجه و برنامه‌ریزی':'احتمال ثبات نسبی';
 const txt=`برآورد آزمایشی نمره: ${e} از ۲۰\\n${trend}.\\nپیشنهاد: مرور منظم، تمرین نمونه‌سؤال و بررسی نقاط ضعف با معلم یا مشاور می‌تواند به برنامه‌ریزی بهتر کمک کند.\\nاین عدد قطعی نیست و بر اساس یک فرمول ساده محاسبه شده است.`;
 $('result').textContent=txt;$('result').classList.remove('hidden');
 last={name:val('name'),grade:val('grade'),subject:val('subject'),previous:p,predicted:e,study:Number(val('study')),tutor:Number(val('tutor')),participation:val('participation'),mastery:val('mastery'),activities:Number(val('activities')),activityType:val('activityType'),date:new Date().toLocaleDateString('fa-IR')};
}
function getRecords(){try{return JSON.parse(localStorage.getItem('rahnegar_records')||'[]')}catch{return []}}
function saveRecord(){if(!last)analyze();if(!last)return;const arr=getRecords();arr.push(last);localStorage.setItem('rahnegar_records',JSON.stringify(arr));renderRecords();drawChart();alert('پرونده در همین مرورگر ذخیره شد.')}
function renderRecords(){
 const q=($('search').value||'').trim();const arr=getRecords().filter(x=>(x.name||'').includes(q));
 $('records').innerHTML=arr.map((x,i)=>`<tr><td>${esc(x.name)}</td><td>${esc(x.grade)}</td><td>${esc(x.subject)}</td><td>${x.previous}</td><td>${x.predicted}</td><td><button class="danger" onclick="removeRecord(${getRecords().indexOf(x)})">حذف</button></td></tr>`).join('');
}
function esc(s){return String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function removeRecord(i){const a=getRecords();a.splice(i,1);localStorage.setItem('rahnegar_records',JSON.stringify(a));renderRecords();drawChart()}
function clearAll(){if(confirm('همه پرونده‌های ذخیره‌شده در این مرورگر پاک شوند؟')){localStorage.removeItem('rahnegar_records');renderRecords();drawChart()}}
function exportCSV(){const a=getRecords();if(!a.length){alert('پرونده‌ای برای خروجی وجود ندارد.');return}const keys=['name','grade','subject','previous','predicted','study','tutor','participation','mastery','activities','activityType','date'];const rows=[keys.join(','),...a.map(x=>keys.map(k=>'"'+String(x[k]??'').replace(/"/g,'""')+'"').join(','))];const blob=new Blob(['\\ufeff'+rows.join('\\n')],{type:'text/csv;charset=utf-8'});const url=URL.createObjectURL(blob);const link=document.createElement('a');link.href=url;link.download='rahnegar-records.csv';link.click();URL.revokeObjectURL(url)}
function drawChart(){const c=$('chart'),ctx=c.getContext('2d');ctx.clearRect(0,0,c.width,c.height);const a=getRecords().slice(-12);ctx.strokeStyle='#dce9e7';ctx.beginPath();ctx.moveTo(40,15);ctx.lineTo(40,195);ctx.lineTo(780,195);ctx.stroke();for(let n=0;n<=20;n+=5){let y=195-n*8;ctx.fillStyle='#607779';ctx.font='12px Tahoma';ctx.fillText(n,12,y+4);ctx.strokeStyle='#edf2f1';ctx.beginPath();ctx.moveTo(40,y);ctx.lineTo(780,y);ctx.stroke()}if(a.length){ctx.strokeStyle='#087f82';ctx.lineWidth=3;ctx.beginPath();a.forEach((x,i)=>{let px=55+i*(710/Math.max(1,a.length-1)),py=195-x.previous*8;i?ctx.lineTo(px,py):ctx.moveTo(px,py)});ctx.stroke();a.forEach((x,i)=>{let px=55+i*(710/Math.max(1,a.length-1)),py=195-x.previous*8;ctx.fillStyle='#087f82';ctx.beginPath();ctx.arc(px,py,5,0,Math.PI*2);ctx.fill()})}}
renderRecords();drawChart();
if('serviceWorker' in navigator && location.protocol.startsWith('http'))navigator.serviceWorker.register('./sw.js').catch(()=>{});
</script>
</body></html>