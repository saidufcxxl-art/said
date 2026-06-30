# said
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<title>China Interview Trainer</title>
<style>
*{box-sizing:border-box}body{margin:0;font-family:Arial;background:linear-gradient(135deg,#020617,#1e293b);color:white;padding:15px}
.app{max-width:600px;margin:auto}h1{text-align:center;font-size:24px}.card{background:rgba(255,255,255,.08);border:1px solid rgba(255,255,255,.15);border-radius:22px;padding:16px;margin:14px 0}
.label{font-size:13px;color:#fde68a;margin-top:10px}.big{font-size:22px;font-weight:bold}.line{background:#020617;border-radius:14px;padding:12px;margin:7px 0;line-height:1.4}
.read{color:#93c5fd}.ru{color:#fca5a5}.tj{color:#86efac}
button{width:100%;border:0;border-radius:15px;padding:14px;margin-top:9px;font-size:16px;font-weight:bold;color:white;background:#2563eb}
.green{background:#16a34a}.gray{background:#475569}.red{background:#dc2626}
.score{display:grid;grid-template-columns:1fr 1fr;gap:9px}.score div{background:#111827;border-radius:14px;padding:12px;text-align:center}
.good{color:#86efac}.bad{color:#fca5a5}.small{font-size:14px;color:#cbd5e1}
</style>
</head>
<body>

<div class="app">
<h1>🎓 China Interview Trainer</h1>

<div class="card">
<div class="label">Question <span id="num"></span></div>

<div class="label">🇬🇧 English</div>
<div class="big" id="q"></div>

<div class="label">🔤 Как читать</div>
<div class="line read" id="qr"></div>

<div class="label">🇷🇺 Русский</div>
<div class="line ru" id="ru"></div>

<div class="label">🇹🇯 Тоҷикӣ</div>
<div class="line tj" id="tj"></div>

<button onclick="speak(data[i].q)">🔊 Послушать вопрос</button>
<button class="green" onclick="record()">🎤 Ответить голосом</button>
<button class="gray" onclick="next()">➡️ Следующий вопрос</button>
</div>

<div class="card">
<b>🎤 Твой ответ:</b>
<div class="line" id="answer">Пока ответа нет...</div>
</div>

<div class="card">
<b>✅ Правильный ответ</b>

<div class="label">🇬🇧 English</div>
<div class="line" id="se"></div>

<div class="label">🔤 Как читать</div>
<div class="line read" id="sr"></div>

<div class="label">🇷🇺 Русский</div>
<div class="line ru" id="sru"></div>

<div class="label">🇹🇯 Тоҷикӣ</div>
<div class="line tj" id="stj"></div>

<button onclick="speak(data[i].se)">🔊 Послушать правильный ответ</button>
</div>

<div class="card">
<b>📊 Проверка</b>
<div class="score">
<div>Grammar<br><b id="g">0%</b></div>
<div>Pronunciation<br><b id="p">0%</b></div>
<div>Vocabulary<br><b id="v">0%</b></div>
<div>Fluency<br><b id="f">0%</b></div>
</div>
<div id="fb"></div>
</div>
</div>

<script>
const data=[
{
q:"Tell me about yourself.",
qr:"Тел ми эбаут ёрселф.",
ru:"Расскажите о себе.",
tj:"Дар бораи худатон нақл кунед.",
se:"Hello. My name is Said. I am from Tajikistan. I graduated from secondary school in my country. I want to study in China because Chinese universities provide high-quality education and many opportunities for international students. I believe studying in China will help me build a successful career in the future.",
sr:"Хэлоу. Май нейм из Саид. Ай эм фром Таджикистан. Ай грэджуэйтид фром сэкэндэри скул ин май кантри. Ай уонт ту стади ин Чайна бикоз Чайниз юниверситиз провайд хай куолити эджукейшн энд мэни опортюнитиз фор интернэшнл стьюдентс. Ай билив стадийинг ин Чайна вил хэлп ми билд э саксэсфул кэрир ин зэ фьючер.",
sru:"Здравствуйте. Меня зовут Саид. Я из Таджикистана. Я окончил среднюю школу у себя на родине. Я хочу учиться в Китае, потому что китайские университеты дают качественное образование и много возможностей для иностранных студентов. Я уверен, что обучение в Китае поможет мне построить успешную карьеру.",
stj:"Салом. Номи ман Саид аст. Ман аз Тоҷикистон ҳастам. Ман мактаби миёнаро дар кишвари худ хатм кардам. Ман мехоҳам дар Чин таҳсил кунам, зеро донишгоҳҳои Чин таҳсилоти босифат ва имкониятҳои зиёд медиҳанд. Ман бовар дорам, ки таҳсил дар Чин ба ман барои сохтани касби муваффақ кӯмак мекунад.",
keys:["name","tajikistan","school","china","future"]
},
{
q:"Why do you want to study in China?",
qr:"Вай ду ю уонт ту стади ин Чайна?",
ru:"Почему вы хотите учиться в Китае?",
tj:"Чаро шумо мехоҳед дар Чин таҳсил кунед?",
se:"I want to study in China because China has strong universities, modern technology, and many opportunities for international students.",
sr:"Ай уонт ту стади ин Чайна бикоз Чайна хэз стронг юниверситиз, модерн технолоджи, энд мэни опортюнитиз фор интернэшнл стьюдентс.",
sru:"Я хочу учиться в Китае, потому что там сильные университеты, современные технологии и много возможностей для иностранных студентов.",
stj:"Ман мехоҳам дар Чин таҳсил кунам, зеро дар Чин донишгоҳҳои қавӣ, технологияҳои муосир ва имкониятҳои зиёд барои донишҷӯёни хориҷӣ ҳастанд.",
keys:["china","universities","technology","opportunities"]
},
{
q:"Why did you choose this university?",
qr:"Вай дид ю чуз зис юниверсити?",
ru:"Почему вы выбрали этот университет?",
tj:"Чаро шумо ин донишгоҳро интихоб кардед?",
se:"I chose this university because it has a good reputation, strong teachers, and a program that matches my future goals.",
sr:"Ай чоуз зис юниверсити бикоз ит хэз э гуд репьютэйшн, стронг тичерз, энд э програм зэт мэтчиз май фьючер гоулз.",
sru:"Я выбрал этот университет, потому что у него хорошая репутация, сильные преподаватели и программа подходит моим будущим целям.",
stj:"Ман ин донишгоҳро интихоб кардам, зеро он обрӯи хуб, омӯзгорони қавӣ ва барномае дорад, ки ба мақсадҳои ояндаи ман мувофиқ аст.",
keys:["university","reputation","teachers","program","goals"]
},
{
q:"Why did you choose your major?",
qr:"Вай дид ю чуз ё мэйджор?",
ru:"Почему вы выбрали свою специальность?",
tj:"Чаро шумо ин ихтисосро интихоб кардед?",
se:"I chose this major because I am interested in this field and I believe it will help me build a successful career.",
sr:"Ай чоуз зис мэйджор бикоз ай эм интрэстид ин зис филд энд ай билив ит вил хэлп ми билд э саксэсфул кэрир.",
sru:"Я выбрал эту специальность, потому что мне интересна эта сфера, и я верю, что она поможет мне построить успешную карьеру.",
stj:"Ман ин ихтисосро интихоб кардам, зеро ин соҳа ба ман шавқовар аст ва бовар дорам, ки он барои сохтани касби муваффақ кӯмак мекунад.",
keys:["major","field","career"]
},
{
q:"What are your future plans?",
qr:"Вот ар ё фьючер плэнс?",
ru:"Какие у вас планы на будущее?",
tj:"Нақшаҳои ояндаи шумо чист?",
se:"After graduation, I want to use my knowledge to work professionally, develop my skills, and help my family and country.",
sr:"Афтэр грэдьюэйшн, ай уонт ту юз май нолидж ту ворк профэшэнали, дивэлоп май скилз, энд хэлп май фэмили энд кантри.",
sru:"После окончания учёбы я хочу использовать знания, работать профессионально, развивать навыки и помогать семье и стране.",
stj:"Пас аз хатми таҳсил ман мехоҳам донишамро истифода барам, касбӣ кор кунам, малакаҳоямро инкишоф диҳам ва ба оилаву кишварам кӯмак кунам.",
keys:["graduation","work","skills","family"]
},
{
q:"What are your strengths?",
qr:"Вот ар ё стрэнгс?",
ru:"Какие у вас сильные стороны?",
tj:"Ҷиҳатҳои қавии шумо кадомҳоянд?",
se:"My strengths are responsibility, discipline, and motivation. I always try to learn and improve myself.",
sr:"Май стрэнгс ар риспонсибилити, дисиплин, энд мотивэйшн. Ай олвэйз трай ту лёрн энд импрув майселф.",
sru:"Мои сильные стороны — ответственность, дисциплина и мотивация. Я всегда стараюсь учиться и улучшать себя.",
stj:"Ҷиҳатҳои қавии ман масъулият, интизом ва ҳавасмандӣ мебошанд. Ман ҳамеша кӯшиш мекунам омӯзам ва худро беҳтар кунам.",
keys:["responsibility","discipline","motivation"]
},
{
q:"What are your weaknesses?",
qr:"Вот ар ё викнэсэз?",
ru:"Какие у вас слабые стороны?",
tj:"Ҷиҳатҳои заифи шумо кадомҳоянд?",
se:"My weakness is that my English is not perfect yet, but I practice every day and I am improving.",
sr:"Май викнэс из зэт май инглиш из нот пёрфэкт йет, бат ай прэктис эври дэй энд ай эм импрувинг.",
sru:"Моя слабая сторона в том, что мой английский ещё не идеальный, но я каждый день практикуюсь и улучшаюсь.",
stj:"Ҷиҳати заифи ман ин аст, ки забони англисии ман ҳоло комил нест, аммо ман ҳар рӯз машқ мекунам ва беҳтар мешавам.",
keys:["english","practice","improving"]
},
{
q:"How will you pay for your studies?",
qr:"Хау вил ю пэй фор ё стадиз?",
ru:"Как вы будете оплачивать обучение?",
tj:"Шумо таҳсилро чӣ гуна пардохт мекунед?",
se:"My family will support me financially. We understand the tuition and living costs, and we are prepared for them.",
sr:"Май фэмили вил сапорт ми файнэншэли. Ви андэрстэнд зэ тьюишн энд ливинг костс, энд ви ар припэрд фор зэм.",
sru:"Моя семья будет поддерживать меня финансово. Мы понимаем стоимость обучения и проживания и готовы к этому.",
stj:"Оилаи ман маро аз ҷиҳати молиявӣ дастгирӣ мекунад. Мо арзиши таҳсил ва зиндагиро медонем ва ба он омода ҳастем.",
keys:["family","support","tuition"]
},
{
q:"What do you know about China?",
qr:"Вот ду ю ноу эбаут Чайна?",
ru:"Что вы знаете о Китае?",
tj:"Шумо дар бораи Чин чӣ медонед?",
se:"China is a country with a long history, rich culture, strong economy, and modern technology.",
sr:"Чайна из э кантри виз э лонг хистори, рич калчер, стронг икономи, энд модерн технолоджи.",
sru:"Китай — страна с древней историей, богатой культурой, сильной экономикой и современными технологиями.",
stj:"Чин кишварест бо таърихи қадимӣ, фарҳанги бой, иқтисоди қавӣ ва технологияҳои муосир.",
keys:["china","history","culture","economy"]
},
{
q:"Why should we choose you?",
qr:"Вай шуд ви чуз ю?",
ru:"Почему мы должны выбрать вас?",
tj:"Чаро мо бояд шуморо интихоб кунем?",
se:"You should choose me because I am serious, motivated, responsible, and ready to study hard.",
sr:"Ю шуд чуз ми бикоз ай эм сириэс, мотивэйтид, риспонсибл, энд рэди ту стади хард.",
sru:"Вы должны выбрать меня, потому что я серьёзный, мотивированный, ответственный и готов усердно учиться.",
stj:"Шумо бояд маро интихоб кунед, зеро ман ҷиддӣ, боғайрат, масъулиятнок ва омодаам сахт таҳсил кунам.",
keys:["serious","motivated","responsible"]
}
];

let i=0;

function show(){
document.getElementById("num").innerText=(i+1)+"/"+data.length;
document.getElementById("q").innerText=data[i].q;
document.getElementById("qr").innerText=data[i].qr;
document.getElementById("ru").innerText=data[i].ru;
document.getElementById("tj").innerText=data[i].tj;
document.getElementById("se").innerText=data[i].se;
document.getElementById("sr").innerText=data[i].sr;
document.getElementById("sru").innerText=data[i].sru;
document.getElementById("stj").innerText=data[i].stj;
}

function speak(text){
speechSynthesis.cancel();
let u=new SpeechSynthesisUtterance(text);
u.lang="en-US";
u.rate=.85;
speechSynthesis.speak(u);
}

function next(){
i=(i+1)%data.length;
document.getElementById("answer").innerText="Пока ответа нет...";
document.getElementById("fb").innerHTML="";
["g","p","v","f"].forEach(x=>document.getElementById(x).innerText="0%");
show();
}

function record(){
let SR=window.SpeechRecognition||window.webkitSpeechRecognition;
if(!SR){alert("Голос не поддерживается. Попробуй Chrome или Safari.");return}
let rec=new SR();
rec.lang="en-US";
rec.interimResults=false;
rec.maxAlternatives=1;
document.getElementById("answer").innerText="Слушаю... говори по-английски.";
rec.start();
rec.onresult=e=>{
let text=e.results[0][0].transcript;
let conf=Math.round(e.results[0][0].confidence*100);
document.getElementById("answer").innerText=text;
check(text,conf);
};
rec.onerror=()=>document.getElementById("answer").innerText="Не понял голос. Попробуй ещё раз.";
}

function check(text,conf){
let lower=text.toLowerCase();
let words=lower.split(" ").filter(Boolean).length;
let hits=data[i].keys.filter(k=>lower.includes(k)).length;

let grammar=85;
let pronunciation=conf||65;
let vocabulary=Math.min(100,hits*25+words*2);
let fluency=Math.min(100,words*5);
let mistakes=[];

if(lower.includes("i want study")){
grammar-=25;
mistakes.push("❌ I want study China → ✅ I want to study in China");
}
if(lower.includes("i am study")){
grammar-=25;
mistakes.push("❌ I am study → ✅ I study / I am studying");
}
if(lower.includes("study china")){
grammar-=15;
mistakes.push("❌ study China → ✅ study in China");
}
if(words<8){
grammar-=15;
mistakes.push("Ответ короткий. Лучше сказать 3–5 предложений.");
}

grammar=Math.max(35,grammar);

document.getElementById("g").innerText=grammar+"%";
document.getElementById("p").innerText=pronunciation+"%";
document.getElementById("v").innerText=vocabulary+"%";
document.getElementById("f").innerText=fluency+"%";

let html="";
if(mistakes.length){
html+="<p class='bad'><b>Ошибки:</b><br>"+mistakes.join("<br>")+"</p>";
}else{
html+="<p class='good'>Хорошо! Больших ошибок не найдено.</p>";
}
if(hits<2){
html+="<p class='bad'>Добавь больше важных слов по теме вопроса.</p>";
}
html+="<p class='small'>Совет: отвечай спокойно, 3–5 предложений.</p>";
document.getElementById("fb").innerHTML=html;
}

show();
</script>

</body>
</html>