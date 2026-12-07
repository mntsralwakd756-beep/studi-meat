# studi-meat
 study planner for school students


<!DOCTYPE html>

<html lang="ar" dir="rtl">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>StudyMate | مساعدك الدراسي</title>

<style>

*{box-sizing:border-box}

body{

 margin:0;font-family:Arial,sans-serif;

 background:#f6f4ff;color:#25213b;

}

header{

 background:linear-gradient(120deg,#7048e8,#bb64e9);

 color:white;padding:38px 20px;border-radius:0 0 30px 30px;

 text-align:center;

}

header h1{font-size:35px;margin:10px}

header p{line-height:1.8}

main{max-width:650px;margin:25px auto;padding:15px}

.card{

 background:white;border-radius:20px;padding:22px;

 margin-bottom:18px;box-shadow:0 5px 20px #ddd5f5;

}

h2{color:#7048e8;font-size:21px}

label{display:block;margin:15px 0 7px;font-weight:bold}

input,select{

 width:100%;padding:13px;border:1px solid #ddd;

 border-radius:10px;font-size:15px;background:white;

}

button{

 background:#7048e8;color:white;border:0;

 border-radius:12px;padding:15px;width:100%;

 font-size:17px;font-weight:bold;cursor:pointer;

 margin-top:15px;

}

button:hover{background:#5732c5}

.task{

 background:#f3efff;border-right:5px solid #8a62ed;

 border-radius:10px;padding:13px;margin:10px 0;

}

.task strong{display:block;margin-bottom:7px}

.small{color:#777;font-size:13px}

.hidden{display:none}

footer{text-align:center;color:#888;padding:25px}

</style>

</head>

<body>

<header>

 <div style="font-size:45px">📚</div>

 <h1>StudyMate</h1>

 <p>حياتك لها نظامها، ودراستك لازم تناسبها.<br>

 مساعدك الذكي لتنظيم وقتك وتحقيق أهدافك.</p>

</header>

<main>

<section id="form">

 <div class="card">

  <h2>🌞 أولاً: روتين حياتك</h2>

  <label>متى تستيقظ؟</label>

  <input type="time" id="wake" value="07:00">

  <label>متى تنام؟</label>

  <input type="time" id="sleep" value="23:00">

  <label>متى تبدأ المدرسة؟</label>

  <input type="time" id="schoolStart" value="08:00">

  <label>متى تنتهي المدرسة؟</label>

  <input type="time" id="schoolEnd" value="14:00">

  <label>كم وقتاً تريد للعائلة؟</label>

  <select id="family">

   <option value="30">نصف ساعة</option>

   <option value="60" selected>ساعة</option>

   <option value="120">ساعتان</option>

   <option value="180">3 ساعات</option>

  </select>

 </div>

 <div class="card">

  <h2>🧠 ثانياً: شخصيتك الدراسية</h2>

  <label>متى يكون تركيزك أفضل؟</label>

  <select id="focus">

   <option value="morning">الصباح</option>

   <option value="afternoon">بعد الظهر</option>

   <option value="evening" selected>المساء</option>

  </select>

  <label>مدة جلسة الدراسة المفضلة</label>

  <select id="session">

   <option value="25">25 دقيقة</option>

   <option value="45" selected>45 دقيقة</option>

   <option value="60">ساعة</option>

   <option value="90">ساعة ونصف</option>

  </select>

  <label>كم ساعة تريد أن تدرس يومياً؟</label>

  <select id="hours">

   <option value="2">ساعتان</option>

   <option value="3" selected>3 ساعات</option>

   <option value="4">4 ساعات</option>

   <option value="5">5 ساعات</option>

  </select>

  <label>هل تريد وقتاً للرياضة؟</label>

  <select id="sport">

   <option value="yes">نعم</option>

   <option value="no">لا</option>

  </select>

 </div>

 <div class="card">

  <h2>📱 ثالثاً: مشتتاتك وموادك</h2>

  <label>ما أكثر تطبيق يشتتك؟</label>

  <select id="distraction">

   <option>TikTok</option>

   <option>Instagram</option>

   <option>YouTube</option>

   <option>Snapchat</option>

   <option>الألعاب</option>

   <option>لا يوجد</option>

  </select>

  <label>اكتب موادك الدراسية (افصل بينها بفاصلة)</label>

  <input id="subjects"

   value="الرياضيات، العربي، الإنجليزي، التاريخ">

  <label>ما أصعب مادة بالنسبة لك؟</label>

  <input id="hard" value="الرياضيات">

  <label>ما هدفك الدراسي؟</label>

  <select id="goal">

   <option>تحسين علاماتي</option>

   <option>الحصول على معدل مرتفع</option>

   <option>الالتزام بالدراسة يومياً</option>

   <option>الاستعداد للامتحانات</option>

  </select>

 </div>

 <button onclick="generate()">✨ أنشئ جدولي الدراسي</button>

</section>

<section id="result" class="hidden">

 <div class="card" style="text-align:center">

  <div style="font-size:45px">🎉</div>

  <h2>جدولك جاهز!</h2>

  <p>هذا الجدول صُمم وفق إجاباتك وروتين حياتك.</p>

 </div>

 <div class="card">

  <h2>📅 جدولك اليومي</h2>

  <div id="schedule"></div>

 </div>

 <div class="card">

  <h2>💡 نصائح StudyMate</h2>

  <div id="tips"></div>

 </div>

 <button onclick="window.print()">🖨️ طباعة الجدول</button>

 <button onclick="location.reload()">إعادة بناء الجدول</button>

</section>

</main>

<footer>

 StudyMate © 2026<br>

 Your Life. Your Study. Your Success. 💜

</footer>

<script>

function generate(){

 const $=id=>document.getElementById(id);

 const time=id=>{

  let [h,m]=$(id).value.split(':').map(Number);

  return h*60+m;

 };

 const fmt=m=>{

  m=((m%1440)+1440)%1440;

  return String(Math.floor(m/60)).padStart(2,'0')

  +':'+String(m%60).padStart(2,'0');

 };

 const wake=time('wake');

 let sleep=time('sleep');

 if(sleep<=wake)sleep+=1440;

 const schoolStart=time('schoolStart');

 let schoolEnd=time('schoolEnd');

 if(schoolEnd<=schoolStart){

  alert('تأكد من أوقات المدرسة');

  return;

 }

 const hours=Number($('hours').value);

 const session=Number($('session').value);

 const family=Number($('family').value);

 const focus=$('focus').value;

 const subjects=$('subjects').value.split(/[،,]/)

  .map(s=>s.trim()).filter(Boolean);

 const hard=$('hard').value.trim();

 if(!subjects.length || !hard){

  alert('أدخل موادك وأصعب مادة لديك');

  return;

 }

 let cursor=Math.max(wake,schoolEnd)+45;

 if(focus==='evening')cursor=Math.max(cursor,17*60);

 if(focus==='afternoon')cursor=Math.max(cursor,15*60);

 let tasks=[];

 let remaining=hours*60;

 let index=0;

 while(remaining>0){

  let duration=Math.min(session,remaining);

  let subject=index===0?hard:subjects[index%subjects.length];

  tasks.push({

   name:'📖 دراسة '+subject,

   duration:duration

  });

  remaining-=duration;

  index++;

  if(remaining>0){

   tasks.push({name:'☕ استراحة',duration:10});

  }

 }

 if($('sport').value==='yes'){

  tasks.push({name:'⚽ رياضة ونشاط',duration:45});

 }

 tasks.push({name:'👨‍👩‍👦 وقت العائلة',duration:family});

 tasks.push({name:'📝 تجهيز لليوم التالي',duration:15});

 let total=tasks.reduce((a,t)=>a+t.duration,0);

 if(cursor+total>sleep){

  alert('جدولك مزدحم! قلل ساعات الدراسة أو عدّل أوقاتك.');

  return;

 }

 const output=$('schedule');

 output.innerHTML='';

 function add(name,duration){

  let div=document.createElement('div');

  div.className='task';

  let strong=document.createElement('strong');

  strong.textContent=fmt(cursor)+' — '+name;

  let small=document.createElement('div');

  small.className='small';

  small.textContent=duration+' دقيقة';

  div.append(strong,small);

  output.append(div);

  cursor+=duration;

 }

 add('🏫 المدرسة',schoolEnd-schoolStart);

 if(cursor<schoolEnd+45){

  cursor=schoolEnd+45;

 }

 tasks.forEach(t=>add(t.name,t.duration));

 const tips=$('tips');

 tips.innerHTML='';

 [

  'ابدأ بأصعب مادة عندما يكون تركيزك مرتفعاً.',

  'أبعد هاتفك أثناء جلسات الدراسة.',

  'لا تهمل النوم والراحة.',

  'هدفك: الاستمرارية وليس الكمال.',

  'هدفك الدراسي: '+$('goal').value,

  'التطبيق الذي يشتتك: '+$('distraction').value

 ].forEach(t=>{

  let p=document.createElement('p');

  p.textContent='✨ '+t;

  tips.append(p);

 });

 $('form').classList.add('hidden');

 $('result').classList.remove('hidden');

 window.scrollTo({top:0,behavior:'smooth'});

}

</script>

</body>

</html>