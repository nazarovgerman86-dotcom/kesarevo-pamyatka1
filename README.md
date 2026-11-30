
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#f8eeeb">
<title>Плановое кесарево сечение — подготовьтесь спокойно</title>
<style>
:root{
 --pink:#e8c5c6;--rose:#bd858b;--mint:#c9ded4;
 --green:#66877b;--cream:#fbf8f3;--white:#fff;
 --ink:#465650;--muted:#7d8983;--line:#eee5df;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth;scroll-padding-top:90px}
body{margin:0;background:var(--cream);color:var(--ink);
 font-family:Arial,"Helvetica Neue",sans-serif;line-height:1.7}
a{color:inherit}
button{font:inherit}
.topbar{background:#fff;padding:12px 5%;display:flex;
 align-items:center;justify-content:space-between;gap:15px;
 border-bottom:1px solid var(--line)}
.brand{font-size:13px;color:var(--green);font-weight:bold}
.brand small{display:block;color:var(--muted);font-weight:normal}
.menu{display:flex;gap:15px;flex-wrap:wrap;justify-content:center}
.menu a{text-decoration:none;font-size:12px;color:var(--green)}
.menu a:hover{color:var(--rose)}
.hero{padding:65px 20px 55px;text-align:center;
 background:linear-gradient(130deg,#f6e5e2,#e3eee7,#f8f0e9)}
.hero-inner{max-width:850px;margin:auto}
.eyebrow{letter-spacing:3px;text-transform:uppercase;
 color:var(--rose);font-size:12px;font-weight:bold}
.hero h1{font-family:Georgia,serif;font-weight:normal;
 font-size:clamp(36px,6vw,65px);line-height:1.15;
 color:#627e73;margin:15px 0}
.hero p{font-size:18px;max-width:690px;margin:15px auto 25px}
.hero-art{font-size:75px;margin:10px}
.btn{display:inline-block;background:var(--green);color:white;
 text-decoration:none;border:0;border-radius:30px;padding:12px 24px;
 margin:5px;cursor:pointer}
.btn.light{background:white;color:var(--green);border:1px solid var(--mint)}
.stats{max-width:850px;margin:30px auto 0;display:grid;
 grid-template-columns:repeat(3,1fr);gap:12px}
.stat{background:#ffffffb8;border-radius:16px;padding:15px}
.stat strong{display:block;color:var(--rose);font-size:23px}
.stat span{font-size:12px;color:var(--muted)}
main{max-width:1050px;margin:auto;padding:20px}
.section{background:white;border:1px solid #f0e9e3;
 border-radius:22px;padding:clamp(20px,4vw,38px);
 margin:25px 0;box-shadow:0 7px 25px #66554a08}
.kicker{color:var(--rose);text-transform:uppercase;
 letter-spacing:2px;font-size:11px;font-weight:bold}
h2{font-family:Georgia,serif;font-size:clamp(27px,4vw,37px);
 line-height:1.25;color:var(--green);font-weight:normal;margin:5px 0 15px}
h3{font-size:18px;color:#987078;margin:10px 0}
p{margin:10px 0}
.intro{font-size:17px;color:#68756f}
.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:15px;margin-top:20px}
.card{background:#fbf8f5;border:1px solid var(--line);
 border-radius:17px;padding:19px}
.card .emoji{font-size:30px}
.card h3{margin:5px 0}
.callout{background:#edf5f0;border-left:4px solid #94b9a7;
 border-radius:8px;padding:17px 20px;margin:20px 0}
.warning{background:#fff1ef;border-left:4px solid #d68e8e;
 border-radius:8px;padding:17px 20px;margin:20px 0}
ul,ol{padding-left:23px}
li{padding:4px 0}
.steps{counter-reset:step}
.step{position:relative;padding:4px 0 18px 55px;margin:12px 0;
 border-bottom:1px solid var(--line)}
.step:before{counter-increment:step;content:counter(step,decimal-leading-zero);
 position:absolute;left:0;top:3px;background:#e8f1eb;color:var(--green);
 border-radius:50%;width:38px;height:38px;display:grid;place-items:center;
 font-weight:bold}
.timeline{border-left:2px solid var(--mint);margin:20px 0 10px 12px;padding-left:22px}
.timeline-item{position:relative;padding:0 0 20px}
.timeline-item:before{content:"";position:absolute;left:-29px;top:8px;
 width:12px;height:12px;border-radius:50%;background:var(--rose)}
.tag{display:inline-block;background:#f5e9e8;color:#9e7078;
 padding:4px 11px;border-radius:20px;font-size:12px}
.checklist{background:#f8fbf8;border-radius:16px;padding:20px}
.checklist label{display:flex;align-items:flex-start;gap:12px;
 padding:11px 5px;border-bottom:1px solid #e8eee9;cursor:pointer}
.checklist input{width:19px;height:19px;accent-color:var(--green);
 flex-shrink:0;margin-top:4px}
.progress{height:8px;background:#e5ebe6;border-radius:20px;margin:12px 0}
.progress span{display:block;height:100%;width:0;background:#83aa97;
 border-radius:20px;transition:.3s}
.progress-text{font-size:13px;color:var(--muted)}
.myth{border:1px solid var(--line);border-radius:14px;margin:10px 0;overflow:hidden}
.myth button{width:100%;text-align:left;background:#fbf8f5;
 border:0;padding:16px;color:var(--ink);cursor:pointer;font-weight:bold}
.myth button:after{content:"＋";float:right;color:var(--rose)}
.myth button[aria-expanded="true"]:after{content:"−"}
.answer{display:none;padding:0 17px 17px;background:white}
.answer.open{display:block}
.myth .answer b{color:var(--green)}
.photo{background:linear-gradient(135deg,#f3e2df,#dcebe3);
 border-radius:17px;min-height:145px;display:flex;align-items:center;
 justify-content:center;font-size:65px;margin:18px 0}
footer{background:#e8f0e9;text-align:center;padding:35px 20px;color:#647c70}
footer h2{font-size:26px}
.small{font-size:13px;color:var(--muted)}
.print{position:fixed;right:18px;bottom:18px;border:0;
 background:var(--green);color:white;border-radius:50px;
 padding:13px 19px;box-shadow:0 5px 18px #0002;cursor:pointer;z-index:10}
@media(max-width:700px){
 .topbar{display:block;text-align:center}
 .menu{margin-top:10px;gap:10px}
 .menu a{font-size:11px}
 .grid{grid-template-columns:1fr}
 .stats{gap:6px}
 .stat{padding:10px 5px}
 .stat strong{font-size:19px}
 main{padding:10px}
 .hero{padding:45px 17px}
}
@media print{
 .topbar,.print,.btn{display:none!important}
 body{background:white}
 .section{box-shadow:none;break-inside:avoid}
 .answer{display:block!important}
}
</style>
</head>
<body>

<div class="topbar">
 <div class="brand">ОТДЕЛЕНИЕ ПАТОЛОГИИ БЕРЕМЕННЫХ
 <small>Якутская республиканская клиническая больница</small></div>
 <nav class="menu">
  <a href="#indications">Показания</a>
  <a href="#prepare">Подготовка</a>
  <a href="#stockings">Чулки</a>
  <a href="#operation">Операция</a>
  <a href="#partner">Партнёрские роды</a>
  <a href="#care">Уход</a>
  <a href="#danger">Тревожные признаки</a>
  <a href="#myths">Мифы</a>
 </nav>
</div>

<header class="hero">
 <div class="hero-inner">
  <div class="hero-art">🌷🤰🏻</div>
  <div class="eyebrow">Памятка для будущих мам</div>
  <h1>Плановое кесарево сечение</h1>
  <p>Спокойная и подробная памятка: подготовка, день операции,
  встреча с малышом, уход за швом и забота о себе после рождения.</p>
  <a class="btn" href="#prepare">Начать подготовку</a>
  <a class="btn light" href="#danger">Тревожные признаки</a>
  <div class="stats">
   <div class="stat"><strong>39 недель</strong><span>часто планируемый срок</span></div>
   <div class="stat"><strong>5–10 мин</strong><span>примерно до рождения малыша</span></div>
   <div class="stat"><strong>40–60 мин</strong><span>примерная длительность операции</span></div>
  </div>
 </div>
</header>

<main>

<section class="section">
 <div class="kicker">Самое главное</div>
 <h2>Вы не одни — мы рядом</h2>
 <p class="intro">Плановое кесарево сечение — это хирургический способ рождения ребёнка.
  К операции заранее готовятся мама, акушер-гинеколог, анестезиолог,
  неонатолог и вся операционная бригада.</p>
 <div class="photo">👩🏻‍⚕️💗🤰🏻</div>
 <div class="callout">Все практические назначения и точный план определяет лечащий
 врач акушер-гинеколог с учётом вашего здоровья и протоколов клиники.</div>
</section>

<section class="section" id="indications">
 <div class="kicker">Сроки и показания</div>
 <h2>Когда и почему назначают операцию</h2>
 <p>Решение о плановом вмешательстве принимается врачами на основании
 медицинских показаний, состояния мамы и малыша. При отсутствии причин
 для более раннего родоразрешения плановое кесарево обычно проводят
 с 39 полных недель.</p>
 <div class="grid">
  <div class="card"><div class="emoji">🌸</div><h3>Возможные показания</h3>
   <ul><li>Полное предлежание плаценты.</li>
   <li>Поперечное положение плода.</li>
   <li>Некоторые виды рубца на матке с высоким риском.</li>
   <li>Определённые анатомические особенности таза.</li></ul>
  </div>
  <div class="card"><div class="emoji">🩺</div><h3>Индивидуальная оценка</h3>
   <ul><li>Тазовое предлежание плода.</li>
   <li>Предыдущие операции на матке.</li>
   <li>Сопутствующие заболевания мамы.</li>
   <li>Другие акушерские обстоятельства.</li></ul>
  </div>
 </div>
 <div class="callout">Само по себе наличие одного из перечисленных факторов
 не всегда означает обязательное кесарево сечение. Тактику определяет врач.</div>
</section>

<section class="section">
 <div class="kicker">Диагностика в отделении</div>
 <h2>Обследования перед операцией</h2>
 <p>Перед операцией медицинская команда оценивает состояние организма
 и малыша, чтобы подготовить безопасный план вмешательства.</p>
 <div class="grid">
  <div class="card"><div class="emoji">🧪</div><h3>Лабораторные анализы</h3>
   Общий анализ крови, гемоглобин, тромбоциты, показатели свёртывания,
   группа крови и резус-фактор — по назначению врача.</div>
  <div class="card"><div class="emoji">👩🏻‍⚕️</div><h3>Осмотры специалистов</h3>
   Консультации акушера-гинеколога, анестезиолога и других специалистов
   при наличии показаний.</div>
  <div class="card"><div class="emoji">💓</div><h3>Мониторинг малыша</h3>
   КТГ, УЗИ и допплерометрия — в соответствии с клинической ситуацией.</div>
  <div class="card"><div class="emoji">📋</div><h3>План операции</h3>
   Обсуждение обезболивания, лекарств, профилактики осложнений
   и контакта с малышом.</div>
 </div>
</section>

<section class="section">
 <div class="kicker">Доверительный диалог</div>
 <h2>Поговорите с командой заранее</h2>
 <div class="steps">
  <div class="step"><h3>Аллергии и препараты</h3>
   Сообщите обо всех лекарствах, витаминах и известных аллергических реакциях.</div>
  <div class="step"><h3>Прошлый опыт анестезии</h3>
   Расскажите о предыдущих операциях, особенностях обезболивания и реакциях на наркоз.</div>
  <div class="step"><h3>План обезболивания</h3>
   Обсудите вид анестезии, возможные ощущения во время операции и обезболивание после неё.</div>
  <div class="step"><h3>Встреча с малышом</h3>
   Уточните возможность раннего контакта «кожа к коже», прикладывания к груди и присутствия партнёра.</div>
 </div>
</section>

<section class="section" id="prepare">
 <div class="kicker">Безопасность анестезии</div>
 <h2>Еда и питьё перед операцией</h2>
 <p>Перед анестезией необходимо соблюдать правила голодания,
 чтобы снизить риск попадания содержимого желудка в дыхательные пути.</p>
 <div class="grid">
  <div class="card"><div class="emoji">🍽️</div><h3>Твёрдая пища</h3>
   Время последнего приёма пищи определяет анестезиолог.
   Необходимо соблюдать именно его рекомендации.</div>
  <div class="card"><div class="emoji">💧</div><h3>Прозрачная жидкость</h3>
   Допустимость и время последнего питья также уточняются
   у анестезиолога. Не пейте и не ешьте вопреки его указаниям.</div>
 </div>
 <div class="warning">Не устанавливайте интервалы голодания самостоятельно.
  Правила могут отличаться в зависимости от состояния здоровья,
  вида анестезии и особенностей операции.</div>
</section>

<section class="section" id="stockings">
 <div class="kicker">Профилактика тромбоза</div>
 <h2>Как подобрать компрессионные чулки</h2>
 <div class="photo">🧦</div>
 <p>Компрессионный трикотаж может использоваться для профилактики
 венозных тромбоэмболических осложнений. Необходимость, вид и размер
 определяет медицинский специалист.</p>
 <div class="grid">
  <div class="card"><h3>1. Лодыжка</h3>
   Измеряется окружность самой узкой части голени над косточкой.</div>
  <div class="card"><h3>2. Голень</h3>
   Измеряется окружность икроножной мышцы в самом широком месте.</div>
  <div class="card"><h3>3. Бедро</h3>
   Измеряется окружность бедра в точке, указанной производителем.</div>
  <div class="card"><h3>4. Длина ноги</h3>
   Измеряется расстояние согласно таблице размеров выбранной модели.</div>
 </div>
 <h3>Когда надеть и сколько носить</h3>
 <p>Чулки надевают в срок, согласованный с медицинским персоналом.
  Продолжительность ношения зависит от индивидуального риска тромбоза
  и восстановления подвижности.</p>
 <div class="callout">Чулки должны лежать ровно, без складок и перекручивания.
  При боли, онемении, изменении цвета пальцев или сильном сдавливании
  сообщите медицинскому персоналу.</div>
</section>

<section class="section">
 <div class="kicker">Гигиена и правила</div>
 <h2>Накануне и утром операции</h2>
 <div class="grid">
  <div class="card"><h3>🚿 Вечером</h3>
   Примите душ по рекомендациям отделения, наденьте чистое бельё.</div>
  <div class="card"><h3>🪒 Удаление волос</h3>
   Не брейте самостоятельно область операции без указания персонала.
   При необходимости подготовку выполнят медицинские работники.</div>
  <div class="card"><h3>💍 Украшения и линзы</h3>
   Снимите украшения, пирсинг и контактные линзы.
   Следуйте указаниям отделения по лаку и косметике.</div>
  <div class="card"><h3>💊 Лекарства</h3>
   Постоянные препараты принимайте только по согласованному плану
   с анестезиологом и лечащим врачом.</div>
 </div>
</section>

<section class="section">
 <div class="kicker">Мой чек-лист утра</div>
 <h2>Проверьте свою подготовку</h2>
 <p>Отмечайте выполненные пункты. Отметки сохраняются на этом устройстве.</p>
 <div class="checklist" id="checklist">
  <label><input type="checkbox"> Выполнены назначенные обследования</label>
  <label><input type="checkbox"> Пройдена консультация анестезиолога</label>
  <label><input type="checkbox"> Уточнено время последнего приёма пищи и воды</label>
  <label><input type="checkbox"> Принят душ согласно рекомендациям</label>
  <label><input type="checkbox"> Сняты украшения и контактные линзы</label>
  <label><input type="checkbox"> Подготовлены компрессионные чулки, если назначены</label>
  <label><input type="checkbox"> Лекарства согласованы с врачом</label>
  <label><input type="checkbox"> Подписано информированное согласие</label>
 </div>
 <div class="progress"><span id="progressBar"></span></div>
 <div class="progress-text" id="progressText">Готово: 0 из 8</div>
 <button class="btn" onclick="resetChecks()">Сбросить отметки</button>
</section>

<section class="section">
 <div class="kicker">Маршрут пациентки</div>
 <h2>Что происходит в день операции</h2>
 <div class="timeline">
  <div class="timeline-item"><h3>Проверка и подготовка</h3>
   Проверят документы и согласие, измерят основные показатели,
   помогут переодеться и подготовиться к переводу.</div>
  <div class="timeline-item"><h3>Перед операцией</h3>
   Установят венозный катетер, подключат мониторинг.
   Мочевой катетер устанавливают по принятому в отделении порядку.</div>
  <div class="timeline-item"><h3>Операционная</h3>
   Анестезиолог проведёт обезболивание, хирургическая команда
   выполнит операцию.</div>
  <div class="timeline-item"><h3>После операции</h3>
   Вас переведут в палату наблюдения, где будут контролировать
   давление, пульс, кровопотерю и самочувствие.</div>
 </div>
</section>

<section class="section" id="operation">
 <div class="kicker">В операционной</div>
 <h2>Этапы операции: шаг за шагом</h2>
 <p>При регионарной анестезии женщина обычно остаётся в сознании.
  Вы можете ощущать прикосновения и давление, но не должны чувствовать боль.
  Если появляется боль или выраженный дискомфорт, сразу сообщите анестезиологу.</p>
 <div class="steps">
  <div class="step"><h3>Спинальная или эпидуральная анестезия</h3>
   Анестезиолог выполняет обезболивание и проверяет его эффективность.</div>
  <div class="step"><h3>Подготовка операционного поля</h3>
   Кожу обрабатывают антисептиком, накрывают стерильным бельём.
   Перед лицом устанавливают хирургическую ширму.</div>
  <div class="step"><h3>Разрез кожи</h3>
   При плановой операции часто используют поперечный надлобковый доступ.</div>
  <div class="step"><h3>Доступ к матке</h3>
   Хирург выполняет необходимые этапы операции с учётом анатомических особенностей.</div>
  <div class="step"><h3>Рождение малыша</h3>
   Врач извлекает ребёнка, после чего неонатолог оценивает его состояние.</div>
  <div class="step"><h3>Знакомство с малышом</h3>
   При стабильном состоянии мамы и ребёнка возможен ранний контакт кожа к коже.</div>
  <div class="step"><h3>Завершение операции</h3>
   Врач удаляет плаценту, проверяет состояние тканей и ушивает операционную рану.</div>
  <div class="step"><h3>Наблюдение</h3>
   После операции мама находится под медицинским наблюдением.</div>
 </div>
 <div class="callout">Малыш обычно рождается в первой части операции.
  Общая продолжительность зависит от клинической ситуации и сложности вмешательства.</div>
</section>

<section class="section">
 <div class="kicker">Какой будет разрез</div>
 <h2>Аккуратно и с заботой о восстановлении</h2>
 <div class="grid">
  <div class="card"><h3>Поперечный</h3>
   Часто выполняется в нижней части живота, над лобком.</div>
  <div class="card"><h3>Вертикальный</h3>
   Применяется реже, по определённым медицинским показаниям.</div>
 </div>
 <p>Вид разреза выбирает хирург с учётом предыдущих операций,
 состояния тканей и безопасности мамы и малыша.</p>
</section>

<section class="section" id="partner">
 <div class="kicker">Партнёрские роды</div>
 <h2>Вместе — даже в операционной</h2>
 <div class="photo">🤝🏻👶🏻</div>
 <p>В некоторых стационарах присутствие близкого человека при плановом
 кесаревом сечении возможно. Это заранее согласовывается с лечащим врачом
 и заведующим отделением.</p>
 <div class="grid">
  <div class="card"><h3>Анестезия</h3>
   Возможность присутствия зависит от вида анестезии и клинической ситуации.</div>
  <div class="card"><h3>Документы</h3>
   Уточните перечень документов, обследований и справок для партнёра.</div>
  <div class="card"><h3>Здоровье партнёра</h3>
   При температуре, признаках инфекции или недомогании присутствие может быть запрещено.</div>
  <div class="card"><h3>Одежда</h3>
   Понадобится хирургическая одежда: халат или костюм, шапочка, маска и бахилы.</div>
 </div>
 <h3>Что может делать партнёр</h3>
 <ul>
  <li>Находиться у изголовья мамы, если это разрешено.</li>
  <li>Поддерживать, разговаривать и держать за руку.</li>
  <li>Увидеть малыша вместе с мамой.</li>
  <li>Помочь с первым контактом с ребёнком, если мама пока не может.</li>
  <li>Сопровождать малыша по согласованию с персоналом.</li>
 </ul>
 <div class="callout">Правила партнёрского кесарева различаются в разных стационарах.
  Обсудите условия заранее.</div>
</section>

<section class="section" id="care">
 <div class="kicker">Повязка на шве</div>
 <h2>Уход за послеоперационной раной</h2>
 <div class="photo">🌷🩹</div>
 <div class="timeline">
  <div class="timeline-item"><span class="tag">Сразу после операции</span>
   <h3>Стерильная повязка</h3>
   На рану накладывают повязку. Не снимайте и не меняйте её самостоятельно.</div>
  <div class="timeline-item"><span class="tag">Первые дни</span>
   <h3>Осмотр и перевязка</h3>
   Медицинский персонал осматривает рану и определяет необходимость перевязки.</div>
  <div class="timeline-item"><span class="tag">При выписке</span>
   <h3>Рекомендации домой</h3>
   Врач объяснит, как ухаживать за раной, когда можно принимать душ
   и требуется ли снятие швов.</div>
  <div class="timeline-item"><span class="tag">Дома</span>
   <h3>Ежедневный уход</h3>
   Соблюдайте гигиену, не трите рану и не наносите средства без назначения.</div>
 </div>
 <h3>Правила ухода</h3>
 <ul>
  <li>Перед прикосновением к ране вымойте руки.</li>
  <li>Соблюдайте рекомендации по смене повязки.</li>
  <li>Не используйте мази, кремы и антисептики без назначения.</li>
  <li>Носите свободное бельё, не натирающее область шва.</li>
  <li>При покраснении, выделениях или расхождении краёв раны обратитесь к врачу.</li>
 </ul>
 <div class="warning">Не снимайте наклейку самостоятельно, пока врач не разрешит.
  Сроки и способ ухода зависят от вида повязки и состояния раны.</div>
</section>

<section class="section">
 <div class="kicker">Уход после операции</div>
 <h2>Бережное восстановление день за днём</h2>
 <div class="photo">🤱🏻💕</div>
 <div class="timeline">
  <div class="timeline-item"><h3>Первые часы</h3>
   <ul><li>Наблюдение за давлением, пульсом, кровопотерей и самочувствием.</li>
   <li>Обезболивание по назначению.</li>
   <li>Контроль восстановления чувствительности и движений после анестезии.</li>
   <li>Питьё и питание — по разрешению медицинской команды.</li></ul>
  </div>
  <div class="timeline-item"><h3>Первые сутки</h3>
   <ul><li>Первый подъём только с помощью персонала.</li>
   <li>Постепенное увеличение двигательной активности.</li>
   <li>Помощь с прикладыванием малыша к груди.</li>
   <li>Контроль боли и состояния послеоперационной раны.</li></ul>
  </div>
  <div class="timeline-item"><h3>В стационаре</h3>
   <ul><li>Постепенное возвращение к обычной активности.</li>
   <li>Уход за швом по рекомендациям врача.</li>
   <li>Профилактика запоров и достаточное питьё при отсутствии ограничений.</li>
   <li>Обсуждение грудного вскармливания.</li></ul>
  </div>
  <div class="timeline-item"><h3>Дома</h3>
   <ul><li>Избегайте тяжёлых нагрузок до разрешения врача.</li>
   <li>Не спешите возвращаться к интенсивному спорту.</li>
   <li>Посетите послеродовой осмотр в назначенный срок.</li>
   <li>Обсудите контрацепцию и планирование следующей беременности.</li></ul>
  </div>
 </div>
</section>

<section class="section" id="danger">
 <div class="kicker">Важная информация</div>
 <h2>Тревожные признаки: не ждите обхода</h2>
 <p>До операции сразу сообщите акушерке или врачу о следующих симптомах,
 даже если они появились ночью.</p>
 <div class="warning"><b>Немедленно позовите медицинский персонал, если:</b>
  <ul>
   <li>Малыш стал заметно реже шевелиться или движения изменились.</li>
   <li>Появились кровянистые выделения или подозрение на подтекание вод.</li>
   <li>Начались регулярные схватки или выраженная боль в животе.</li>
   <li>Появилась сильная головная боль, нарушение зрения.</li>
   <li>Возникла боль под правыми рёбрами или резкое ухудшение самочувствия.</li>
   <li>Появилась одышка, боль в груди, обморок.</li>
   <li>Возникли боль и отёк одной ноги.</li>
   <li>Повысилась температура или появился озноб.</li>
  </ul>
 </div>
 <div class="callout">После выписки при выраженной одышке, боли в груди,
  обмороке или массивном кровотечении вызывайте скорую помощь.
  При других тревожных симптомах срочно свяжитесь с медицинским учреждением.</div>
</section>

<section class="section" id="myths">
 <div class="kicker">Мифы и правда</div>
 <h2>Чего не стоит бояться</h2>
 <p>Нажмите на карточку, чтобы узнать больше.</p>
 <div id="mythsList"></div>
</section>

<section class="section">
 <div class="photo">🌷🤱🏻🌷</div>
 <h2 style="text-align:center">Вы справитесь!</h2>
 <p class="intro" style="text-align:center">Ваша задача — заботиться о себе,
 задавать вопросы и следовать рекомендациям медицинской команды.
 Мы рядом с вами и вашим малышом.</p>
</section>

</main>

<footer>
 <h2>Отделение патологии беременных</h2>
 <p>Якутская республиканская клиническая больница</p>
 <p class="small">Информационная памятка для будущих мам.
  Не заменяет консультацию врача и индивидуальные назначения.
  Все сроки, обследования и рекомендации определяются лечащей командой.</p>
 <p>С заботой о маме и малыше 💗</p>
</footer>

<button class="print" onclick="window.print()">🖨 Распечатать</button>

<script>
const checks=[...document.querySelectorAll('#checklist input')];
const saved=JSON.parse(localStorage.getItem('kesarevoChecks')||'[]');

function updateChecks(){
 let count=0;
 checks.forEach((c,i)=>{
  c.checked=!!saved[i];
  if(c.checked)count++;
 });
 document.getElementById('progressBar').style.width=
  (count/checks.length*100)+'%';
 document.getElementById('progressText').textContent=
  'Готово: '+count+' из '+checks.length;
}
checks.forEach((c,i)=>c.addEventListener('change',()=>{
 saved[i]=c.checked;
 localStorage.setItem('kesarevoChecks',JSON.stringify(saved));
 updateChecks();
}));
function resetChecks(){
 checks.forEach((c,i)=>{c.checked=false;saved[i]=false});
 localStorage.setItem('kesarevoChecks',JSON.stringify(saved));
 updateChecks();
}
updateChecks();

const myths=[
 ['«Кесарево — это лёгкий путь, а не настоящие роды»',
  'Кесарево сечение — полноценный способ рождения ребёнка и серьёзная операция. Восстановление требует времени и заботы.'],
 ['«Под спинальной анестезией всё равно больно»',
  'Боль ощущаться не должна. Возможны прикосновения, давление и потягивание. Если чувствуете боль, сразу сообщите анестезиологу.'],
 ['«После укола в спину всю жизнь болит спина»',
  'Место пункции может некоторое время быть чувствительным. Стойкая боль не является неизбежным последствием спинальной анестезии.'],
 ['«После кесарева нельзя кормить грудью»',
  'Грудное вскармливание после кесарева возможно. Медицинская команда поможет подобрать удобное положение и начать кормление.'],
 ['«Перед операцией нужно голодать целые сутки»',
  'Нет. Интервалы голодания определяет анестезиолог. Самостоятельно продлевать голодание не нужно.'],
 ['«Шов будет огромным и заметным»',
  'Чаще выполняют поперечный разрез в нижней части живота. Вид и особенности рубца индивидуальны.'],
 ['«После операции нужно несколько дней лежать»',
  'При отсутствии противопоказаний ранняя постепенная активизация помогает восстановлению и снижает риск тромбоза.'],
 ['«Малыши после кесарева слабее и болеют чаще»',
  'Способ рождения сам по себе не определяет здоровье ребёнка на всю жизнь. Важны множество факторов и состояние малыша.'],
 ['«После одного кесарева рожать можно только кесаревым»',
  'В некоторых случаях после кесарева возможны роды через естественные родовые пути. Решение принимается индивидуально.'],
 ['«Больше двух кесаревых сделать нельзя»',
  'Универсального ограничения по числу операций нет. Каждый последующий случай требует оценки рисков.'],
 ['«Партнёра на кесарево никогда не пускают»',
  'В некоторых учреждениях присутствие партнёра возможно. Условия необходимо заранее согласовать с роддомом.'],
 ['«Нельзя брать малыша на руки после операции»',
  'При хорошем самочувствии и отсутствии противопоказаний мама может ухаживать за малышом. В первое время может понадобиться помощь.']
];

const mythsList=document.getElementById('mythsList');
myths.forEach((item)=>{
 const box=document.createElement('div');
 box.className='myth';
 const btn=document.createElement('button');
 btn.type='button';
 btn.textContent='Миф: '+item[0];
 btn.setAttribute('aria-expanded','false');
 const answer=document.createElement('div');
 answer.className='answer';
 const label=document.createElement('b');
 label.textContent='Правда: ';
 answer.appendChild(label);
 answer.appendChild(document.createTextNode(item[1]));
 btn.addEventListener('click',()=>{
  const opened=answer.classList.toggle('open');
  btn.setAttribute('aria-expanded',String(opened));
 });
 box.appendChild(btn);
 box.appendChild(answer);
 mythsList.appendChild(box);
});
</script>
</body>
</html>
