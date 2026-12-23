# Психоакустика та дизайн аудіодисплея для кодування відстані й напрямку перешкод для незрячих (VL53L5CX, 4x4/8x8 зон, до ~4 м, нагрудне/наголовне кріплення)

## 1. Кодування відстані: висота тону (pitch) vs частота повторення біпів (BRR) vs гучність vs тембр vs реверберація; полярність мапінгу; magnitude estimation

### Takeaway
Найпряміше порівняння (Commère & Rouat, 28 учасників) показало: частота повторення біпів (BRR) дає найточнішу оцінку глибини, найкраще запам'ятовується і найменше страждає, коли паралельно треба оцінювати азимут; pitch дає найменший поріг розрізнення (JND), а гучність і реверберація найгірші, тож їх варто уникати. Полярність і масштаб мапінгу (наприклад, «ближче = вищий тон» або «ближче = швидше») треба перевіряти magnitude estimation саме на незрячих, бо їхні вподобання відрізняються від вподобань зрячих (Walker & Mauney).

### Cited Findings
- **Commère & Rouat (arXiv 2304.05462, IEEE):** порівнювали 5 соніфікацій глибини: частоту (MIDI 107→48, тобто ~3951→131 Гц, для 0→1 м), амплітуду (0→−40 дБ, тон 500 Гц), реверберацію (час 0.05→0.95, біпи 200 мс раз на секунду, 1200 Гц), BRR (10→1 Гц, несуча 1200 Гц) та SNR суміші тону з шумом (20→0.05). Азимут лінійно мапили на стерео-панораму (±90°). 28 зрячих учасників із зав'язаними очима — [Commère & Rouat, ar5iv](https://ar5iv.labs.arxiv.org/html/2304.05462)
- Етап 1 (лише глибина): середня похибка 12.3 ± 11.3 см при рівні вгадування ~33 см. Частота й BRR найкращі вже після першого блоку навчання, амплітуда найгірша. Етап 2 (глибина + азимут): похибка глибини зросла до 21.5 ± 13.9 см, і BRR значуще кращий за Reverb, SNR та Amp. Етап 3 (після 10-хв перерви): BRR зберіг точність етапу 1, інші соніфікації погіршились — [Commère & Rouat](https://ar5iv.labs.arxiv.org/html/2304.05462); [arXiv abstract](https://arxiv.org/abs/2304.05462)
- JND (у см) на відстанях 5 / 95 см: Freq 1.3 / 1.6; BRR 3.1 / 2.2; SNR 2.1 / 4.3; Amp 3.1 / 6.7; Reverb 3.3 / 8.8. Рекомендації авторів: BRR для глибини; якщо BRR недоступний і важлива точність, то частота; Amp і Reverb не використовувати. Обмеження: перевіряли лише діапазон 0–1 м («на відстані руки») — [Commère & Rouat](https://ar5iv.labs.arxiv.org/html/2304.05462)
- **WatchOut (Presti et al., ASSETS 2019):** найуспішніші мапінги в ітеративному дизайні: відстань → частота переривання (50–280 імпульсів/хв, «як сонар»), позиція → стерео-панорама, висота перешкоди → pitch (низький тон для перешкод, через які можна переступити, високий для тих, що треба обійти). Мапінги відстані й позиції дали >90% точності вже з першої ітерації — [Presti et al., WatchOut PDF](https://air.unimi.it/bitstream/2434/687254/2/p402-presti.pdf)
- **Огляд ETA (Bujacz & Strumiłło 2016, Archives of Acoustics):** класифікація схем соніфікації у відомих електронних засобах для пересування (ETA) — [Bujacz & Strumiłło PDF](https://www.journals.pan.pl//Content/102689/PDF/aoa-2016-0040.pdf); [сторінка статті](https://acoustics.ippt.pan.pl/index.php/aa/article/view/1586)
- Найчастіші «природні» мапінги в ETA: азимут → стерео-панорама або HRTF; елевація → HRTF або pitch; відстань → амплітуда або pitch. Naviton: панорама для азимуту, гучність для розміру, частота для відстані; Sound of Vision кодує відстань одночасно гучністю, частотою й часовою затримкою — [Kalimeri et al., model-based obstacle sonification](https://www.isi.it/wp-content/uploads/2024/01/model-based-obstacle-sonification-for-the-navigation-of-visually-impaired-persons_Kalimeri.pdf)
- **MeloSee (Stoll et al. 2015, Applied Bionics and Biomechanics):** глибина → інтенсивність звуку, латеральна позиція → стерео, вертикаль → pitch. 21 учасник із зав'язаними очима пройшов по 4 маршрути у двох сесіях з інтервалом у тиждень. Усі навчились користуватись системою, зокрема на нових маршрутах і з додатковим тактильним завданням — [Stoll et al., PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4745448); [HAL](https://hal-ecp.archives-ouvertes.fr/GIPSA-AGPIG/hal-01128384)
- **Hu et al. 2020 (Sensors):** 12 учнів з порушеннями зору (9 тотально незрячих). Три схеми: (а) «image»: 192 суперпікселі, синус 880 Гц, вертикаль → ±6 півтонів, горизонталь → ±90°, глибина → гучність (+5 дБ на 0.2 м, −50 дБ на 1.5 м, −70 дБ на 3.5 м); (б) «obstacle»: 5 секторів (−24°…+24°), кожен зі своїм інструментом, відстань → гучність 0…−70 дБ, темп повторів 0.1–2 с, pitch +6…−6 півтонів; (в) «path»: флейта вказує прохідний напрямок. Час проходження 41–42 с проти 37 с з тростиною (різниця незначуща), але 14 збоїв на 36 спроб із соніфікацією проти 0 з тростиною. Навчання тривало 5.8 / 11.3 / 14.5 хв. Автори роблять висновок, що «немає методу, найкращого для всіх учасників» — [Hu et al., PMC7309097](https://pmc.ncbi.nlm.nih.gov/articles/PMC7309097/)
- **Polarity та magnitude estimation (Walker):** судження про концептуальні величини (температура, тиск, швидкість) дають інші нахили психофізичних функцій, ніж суто перцептивні. Отже, мапінг треба масштабувати під конкретне поняття даних — [Walker PhD research](https://sonify.psych.gatech.edu/walkerb/research/phd/index.html); [Walker 2002, PubMed](https://pubmed.ncbi.nlm.nih.gov/12570096/)
- Позитивна полярність означає «більше значення = вищий/гучніший звук», негативна — навпаки. Вподобання полярності залежать від поняття: частота краще підходить для температури, темп для розміру — [Walker et al., A comparison of sonification mappings](https://wirelessrerc.gatech.edu/sites/default/files/publications/walker_et_al_-_a_comparison_of_sonification_mappings.pdf)
- Walker & Mauney (2010) порівняли незрячих і зрячих слухачів (частота, темп, індекс модуляції) і дійшли висновку, що дизайнери мають враховувати зорові можливості цільових користувачів. Вибірка незрячих була малою — [Walker & Mauney, Georgia Tech repository](https://repository.gatech.edu/entities/publication/c4f76dee-4c38-4876-b031-110b0ee212e0); [Universal design of auditory graphs](https://wirelessrerc.gatech.edu/node/341.html)
- Walker (2007, Applied Cognitive Psychology): у прямій реплікації на 226 нових учасниках полярності й нахили виявились стабільними — [Consistency of magnitude estimations](https://bvbvf1.bib-bvb.de/vufind/PrimoRecord/cdi_proquest_miscellaneous_57103090)
- Kramer & Walker (2005, ACM TAP): перше експериментальне дослідження того, як вибір акустичного параметра впливає на час реакції й точність (задача керування процесом). Гіпотеза: мапінги з сильнішою, «природнішою» метафорою дають швидші й точніші реакції — [Kramer & Walker, Georgia Tech](https://repository.gatech.edu/entities/publication/474b796e-aca3-4c72-ab0a-0ece8aaf3ebd); [ICAD'96 версія](https://www.icad.org/websiteV2.0/Conferences/ICAD96/proc96/walker5.htm)
- Японське психофізичне порівняння (Acoustical Science and Technology): зрячі зосереджуються переважно на кількісних змінах (pitch, гучність), незрячі також на якісних враженнях; незрячі точніше відповідали на питання про відстань до перешкоди — [J-Stage AST 31(2)](https://www.jstage.jst.go.jp/article/ast/31/2/31_2_137/_article)
- **Чому гучність ненадійна:** природні сигнали відстані — рівень звуку, реверберація (direct-to-reverberant ratio, DRR) і спектр. Рівень прямого звуку падає на ~6 дБ на кожне подвоєння відстані, але абсолютна гучність без еталона неоднозначна; DRR є абсолютним сигналом лише в реверберантному середовищі — [Kolarik et al. 2016, review, PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4744263); [UEA eprint](https://ueaeprints.uea.ac.uk/id/eprint/81367)
- Loomis та ін.: створити віртуальні акустичні дисплеї, які хоч трохи реалістично передають відстань, дуже складно — [Loomis et al., PMC2801896](https://pmc.ncbi.nlm.nih.gov/articles/PMC2801896)

### Inferences
- Для VL53L5CX (0.02–4 м) основний канал відстані — BRR, з негативною полярністю: ближче означає частіше. Діапазон WatchOut (50–280 імп./хв ≈ 0.8–4.7 Гц) і Commère (1–10 Гц) дає робочий коридор приблизно 1–10 Гц. Це збігається з метафорою паркувального сенсора (розділ 7).
- Pitch бажано додати як надлишкове кодування (redundant mapping) відстані або висоти/елевації: він має найменший JND і найкраще працює на початку навчання.
- Гучність варто використовувати лише як допоміжний сигнал «пріоритету», а не як основний носій відстані: вона гірша і за точністю, і за запам'ятовуванням, і маскує довкілля.
- Шкалу відстаней доцільно робити нелінійною (наприклад, логарифмічною або з більшою роздільністю поблизу), бо зміни на близькій відстані критичніші. Це логічний висновок, а не перевірений у цитованих джерелах результат.

### Gaps
- Commère & Rouat перевіряли лише 0–1 м. Чи переноситься перевага BRR на 1–4 м, не перевірено (автори це прямо визнають).
- Не знайдено дослідження, яке систематично варіює полярність pitch-відстань («ближче = вище» проти «ближче = нижче») саме на незрячих у задачі обходу перешкод.
- Не знайдено повного тексту Schwarze et al. з деталями мапінгу. Відомо лише, що система стереокамери передає перешкоди звуком і користувачі проходили незнайому міську місцевість ([ICCV 2015 workshop](https://openaccess.thecvf.com/content_iccv_2015_workshops/w12/html/Schwarze_An_Intuitive_Mobility_ICCV_2015_paper.html); [DLR record](https://elib.dlr.de/98831/)). Чи використовувалась HRTF, не підтверджено.
- Тембр як носій відстані прямо не порівнювався з BRR/pitch у знайдених джерелах.

## 2. Напрямок: стерео-панорама (ILD/ITD) vs індивідуальна/узагальнена HRTF, front/back confusion, кодування елевації, точність у градусах

### Takeaway
Слух найточніший спереду: мінімальний чутний кут (MAA) становить ~1°, а на 75° збоку близько 7°. Узагальнені (неіндивідуальні) HRTF помітно збільшують front/back confusion (~17% для KEMAR проти ~8% для власної HRTF). Для нагрудного сенсора з полем зору ~45–65° простого ILD/ITD-панорамування в межах ±90° достатньо, а елевацію надійніше кодувати висотою тону (pitch-height correspondence), ніж спектральними сигналами HRTF.

### Cited Findings
- MAA за Mills (1958): ~1° для чистих тонів близько 750 Гц прямо попереду; ~7° для периферійних позицій (75°) — [SFU Handbook for Acoustic Ecology, MAA](https://www.sfu.ca/sonic-studio-webdav/cmns/Handbook5/handbook/Minimum_Audible_Angle.html); [огляд, PMC4610194](https://pmc.ncbi.nlm.nih.gov/articles/PMC4610194)
- Позаду MAA трохи більший: в одному дослідженні 3.6° в задньо-латеральних позиціях проти 2.2° спереду — [Cardiff, ORCA](https://orca.cardiff.ac.uk/152835/4/2140_1_10.0014599-1.pdf)
- Localization blur (типова похибка локалізації) для широкосмугового шуму спереду становить ~5° — [TUM mediatum](https://mediatum.ub.tum.de/doc/1743432/1743432.pdf)
- Wenzel та ін. (NASA): у віртуальних (HRTF) джерел частота front-back і up-down confusions значуще вища, ніж у реальних джерел у вільному полі — [Wenzel, NASA NTRS](https://ntrs.nasa.gov/citations/19930067961)
- Неіндивідуальні HRTF дають більше front-back confusion, ніж індивідуальні; спектральна обробка Ngan et al. зменшила confusion у 65% слухачів — [Ngan et al. 2010, Ergonomics](https://www.ieda.ust.hk/dfaculty/so/pdf/Ngan-et-al-2010-Ergonomics.pdf)
- Спектральне підсилення неіндивідуальних HRTF зменшило front-back confusion на 66% — [So et al. 2011, Human Factors](https://www.ieda.ust.hk/dfaculty/so/pdf/So-et-al-2011-HumanFactors.pdf)
- VR-дослідження з 5 рівнями індивідуалізації: front-back confusion 17.2% з KEMAR, 8.1% з власною виміряною HRTF, 9.1% з випадковою виміряною HRTF (препринт, не рецензований) — [arXiv 2606.30114](https://arxiv.org/pdf/2606.30114)
- Частота confusions сильно залежить від напрямків, досвіду слухача й методу відтворення; back-to-front confusions рідкісні для всіх типів HRTF — [DAGA 2018](https://pub.dega-akustik.de/DAGA_2018/data/articles/000219.pdf)
- **Pitch-height correspondence:** записи природних звуків показують стійку відповідність «вища частота ↔ вище джерело» (переважно в смузі 1–6 кГц). Фільтрація вушною раковиною і похибки локалізації людей відтворюють цю статистику — [Parise, Knorre & Ernst 2014, PNAS, PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4000839); [Bielefeld news](https://blogs.uni-bielefeld.de/blog/uninews/entry/why_auditory_pitch_and_spatial)
- MeloSee та Hu et al. використовують саме pitch для вертикалі (Hu: ±6 півтонів) — [Stoll et al.](https://pmc.ncbi.nlm.nih.gov/articles/PMC4745448); [Hu et al.](https://pmc.ncbi.nlm.nih.gov/articles/PMC7309097/)
- У Commère & Rouat азимут через стерео-панораму (±90°) не залежав від того, яка соніфікація глибини використовувалась (F(4,48)=0.243, p=0.913) — [Commère & Rouat](https://ar5iv.labs.arxiv.org/html/2304.05462)
- Порівняння дисплеїв у системі Personal Guidance System: віртуальний просторовий звук (напрямок і відстань до waypoint) дав найкращий загальний час і трохи вищі оцінки у 8 учасників з порушеннями зору. Спатіальні дисплеї рекомендовано як альтернативу синтезованому мовленню — [Marston et al. 2006, ACM TAP](https://api.crossref.org/works/10.1145%2F1141897.1141900); [Loomis et al. 2005, JVIB](https://pmc.ncbi.nlm.nih.gov/articles/PMC2801896); [UCSB PGS](https://pgs.geog.ucsb.edu/)
- Sound of Vision керує аудіокодуванням через положення голови (інерційний трекер на голові). Учасники з порушеннями зору швидко навчились виявляти перешкоди в межах ~3.5 м і знаходити прохід між ними — [Hoffmann et al. 2018, PMC6133230](https://pmc.ncbi.nlm.nih.gov/articles/PMC6133230)

### Inferences
- Поле зору VL53L5CX (~45° по діагоналі, за даташитом ST; у цьому дослідженні не перевірялось) лежить у фронтальній зоні з найкращою роздільністю. Колонки 4x4 або 8x8 можна мапити на азимут з розширенням (наприклад, ±45° сенсора → ±60–90° звукової сцени), щоб збільшити розрізнюваність. HRTF для такого вузького фронтального сектора майже нічого не додає і лише вносить ризик front/back confusion.
- Рядки зон (елевацію) краще кодувати pitch: вища зона → вищий тон. Це відповідає природній кореспонденції (Parise) і практиці MeloSee/Hu.
- Якщо сенсор на голові, а аудіо прив'язане до голови, напрямок узгоджений з поворотом голови автоматично. Якщо сенсор на грудях, повороти голови не змінюють сцену, і це треба пояснити користувачу (або компенсувати за допомогою BNO08x, тобто inference).

### Gaps
- Не знайдено прямих даних про точність локалізації 4–8 дискретних азимутальних позицій при простому панорамуванні (ILD-only) у рухомих користувачів.

## 3. Скільки одночасних джерел можна сегрегувати (auditory streaming, informational masking); рекомендований максимум

### Takeaway
Практична межа становить 3–5 одночасних джерел. Ідентифікація конкурентних earcons падає з ~70% (1 earcon) до ~30% (4 earcons), тому для навігаційного дисплея розумно мати не більше 2–3 одночасних потоків, рознесених у просторі, за тембром і в часі (≥300 мс між початками).

### Cited Findings
- McGookin & Brewster: ідентифікація падала з ~70% для одного earcon до ~30% для чотирьох одночасних — [McGookin PhD thesis](https://theses.gla.ac.uk/14/1/mcgookin.pdf); [thesis record](https://theses.gla.ac.uk/14/)
- Унікальний тембр для кожного earcon і затримка між початками (onset-to-onset) ≥300 мс значуще покращували ідентифікацію, але загальний рівень лишався низьким (~30%) — [McGookin & Brewster, ICAD 2003](https://www.dcs.gla.ac.uk/~stephen/papers/ICAD2003_david.pdf); [ICAD 2003 sound samples](https://www.icad.org/websiteV2.0/Conferences/ICAD2003/paper/extras/McGookin/index.html)
- Просторове рознесення earcons значуще підвищило ідентифікацію — [McGookin & Brewster 2004, "Understanding concurrent earcons", ACM TAP](https://api.crossref.org/works/10.1145%2F1024083.1024087); [dblp ICAD 2004](https://dblp1.uni-trier.de/rec/conf/icad/McGookinB04.html)
- Zhong & Yost: перцептивна межа кількості просторово рознесених джерел становить 3–5. Коли вже є ≥4 мовленнєвих джерела, локалізація ще одного близька до випадкової — [Zhong & Yost 2017, APP](https://link.springer.com/content/pdf/10.3758/s13414-017-1416-4.pdf)
- Складність «переповненої» сцени зумовлена переважно informational masking (помилками вибору), а не енергетичним маскуванням. Informational masking можна зменшити, якщо слухач стежить за відмітною ознакою цілі — [PMC3482251](https://pmc.ncbi.nlm.nih.gov/articles/PMC3482251)
- AES (2025): ідентифікація 2–9 одночасних побутових звуків падає одразу і різко зі збільшенням складності — [AES e-library 23046](https://aes.org/publications/elibrary-page/?id=23046)
- **Auditory streaming:** temporal coherence boundary (van Noorden 1975) — максимальний частотний інтервал між почерговими тонами, за якого ще чути один потік. Становить 3–15 півтонів залежно від темпу (що швидше, то менше). Fission boundary близько 2–3 півтонів — [Auditory stream segregation boundaries, SAGE](https://sk.sagepub.com/ency/edvol/embed/music-in-the-social-and-behavioral-sciences/chpt/auditory-stream-segregation-boundaries); [French-St George & Bregman 1989](https://webpages.mcgill.ca/staff/Group2/abregm1/web/pdf/1989_French-St%20George_Bregman.pdf)
- Тембр (окремі атрибути) також впливає на перцептивну сегрегацію потоків — [Singh & Bregman 1997](https://webpages.mcgill.ca/staff/Group2/abregm1/web/pdf/1997_Singh_Bregman.pdf)
- Kristjánsson et al.: передавання додаткової інформації про довкілля загрожує сенсорним перевантаженням; треба лишати лише ключову інформацію, прибирати надлишковість і робити пристрій «task-focused» — [Kristjánsson et al. 2016, PubMed](https://www.pubmed.gov/27567755/); [повний текст, IUAV](https://air.iuav.it/bitstream/11578/312795/1/RNN_2016.pdf)

### Inferences
- Для 8x8 зон не варто соніфікувати всі 64 зони одночасно. Краще агрегувати по 3–5 колонках (азимут) і для кожної колонки озвучувати лише найближчу перешкоду, причому одночасно звучать максимум 2–3 найближчих сектори. Альтернатива — послідовне сканування (sweep) зліва направо, як у vOICe-подібних системах.
- Сектори варто розносити одночасно за тембром, панорамою і pitch, а onset'и біпів різних секторів зсувати (≥300 мс за McGookin, або інтерлівінг).
- Якщо pitch-кроки між секторами/рядками малі (<3 півтони) при швидкому темпі, потоки можуть зливатися. Для чіткої сегрегації кроки мають бути більшими.

### Gaps
- Немає досліджень саме для ToF-матриць 4x4/8x8 щодо оптимальної кількості одночасних секторів у ходьбі.

## 4. Маскування звуків довкілля, безпека: open-ear, кістковопровідні навушники, transparency; рекомендації O&M

### Takeaway
Незрячі пішоходи критично покладаються на слух (стратегія «cross when quiet», виявлення машин). Кістковопровідні (bone conduction) навушники залишають вуха відкритими і дають латералізацію, близьку до звичайних навушників, але точність локалізації гірша (похибка ~30–35°). Вони також тонко погіршують сприйняття довкілля, і користувач цього може не помічати. Тому звук має бути розрідженим, негучним і з паузами в «тихих» станах.

### Cited Findings
- Незрячі використовують звук трафіку для пошуку проміжків; стратегія «cross when quiet» досі поширена на нерегульованих переходах. Люди з порушеннями зору добре виявляли автомобілі в тиші, але погано за помірного фонового шуму — [PMC2814321](https://pmc.ncbi.nlm.nih.gov/articles/PMC2814321); [PMC3046409](https://pmc.ncbi.nlm.nih.gov/articles/PMC3046409)
- Мовлення скрінрідера в навушниках може відволікати увагу від корисних звукових сигналів (акустичні світлофори, наближення автомобіля). Лише меншість користувачів має pass-through або bone conduction навушники через ціну, незнайомство з ними та якість звуку — [Ahmetovic et al. 2023](https://iris.unito.it/bitstream/2318/2016332/1/ahmetovic2023enhancing.pdf)
- Тихі гібридні та електромобілі ускладнюють орієнтування незрячих пішоходів за звуком трафіку — [PMC3448288](https://pmc.ncbi.nlm.nih.gov/articles/PMC3448288)
- Walker & Lindsay (ICAD 2005): з bonephones усі учасники виконали навігаційні завдання SWAN з хорошою ефективністю, хоча спочатку не так добре, як зі звичайними навушниками (алгоритми не оптимізовані під BC). Автори вважають перспективи BC для аудіонавігації «відмінними» — [Walker & Lindsay, Georgia Tech](https://repository.gatech.edu/entities/publication/d22df9f0-06df-4188-8e2b-f1efcc1567fc); [core.ac.uk PDF](https://core.ac.uk/download/19562103.pdf); [HFES proceedings](https://journals.sagepub.com/doi/10.1177/154193120504901725)
- Walker & Lindsay запропонували bone-related transfer functions (BRTF) для BC-пристроїв. Обидва BC-пристрої перевершили звичайні навушники для рухомих звуків — [Lindeman et al. 2008](https://web.cs.wpi.edu/~gogo/papers/Lindeman_vr2008.pdf)
- Barde et al. (AES): похибки локалізації через BC 30–35° для фронтальних, задніх і бічних стимулів, значуще гірше, ніж з гучномовцями чи навушниками. В іншій роботі похибка у вертикальній площині ~21° з хорошою екстерналізацією — [Barde et al., AES 18254](https://www.aes.org/e-lib/browse.cfm?elib=18254)
- Точність у горизонтальній площині через BC падає, коли додається вертикальна компонента — [ICAD 2016](https://www.doi.org/10.21785/ICAD2016.013)
- Applied Ergonomics 2017: дистрактори через BC-навушники систематично зміщують судження про локалізацію зовнішніх звуків у бік уявного напрямку BC-звуку. Можливе тонке, непомічене зниження обізнаності про довкілля — [PubMed 28237013](https://pubmed.ncbi.nlm.nih.gov/28237013/)
- MacDonald & Letowski (2006): латералізація через BC майже ідентична стереонавушникам. McBride et al. (2015, Human Factors): точність локалізації при BC-віброфоні спереду чи зверху порівнянна з навушниками, позаду гірша — [Effects of bone vibrator position, NCAT](https://profiles.ncat.edu/en/publications/effects-of-bone-vibrator-position-on-auditory-spatial-perception--4/); [Henry & Letowski 2007, ARL report](https://apps.dtic.mil/sti/pdfs/ADA468459.pdf)
- ICAD 2022: порівняння повітряного та кісткового проведення у VR-симуляторі переходу (виявлення й локалізація сирени) — [ICAD2022_35](https://icad2022.icad.org/wp-content/uploads/2022/06/ICAD2022_35.pdf)
- Microsoft/Guide Dogs (2014, прототип Soundscape): BC-гарнітура з 3D-аудіо; більшість тестувальників у Лондоні відчули більше допомоги в пересуванні (неповний, нерецензований звіт) — [Windows blog](https://blogs.windows.com/devices/2014/11/14/microsoft-research-3d-soundscape-technology-helps-visually-impaired/)
- Огляд-тест Shokz OpenComm: open-ear дизайн зберігає ситуаційну обізнаність; частину людей турбує вібрація (некомерційне, неакадемічне джерело) — [Reviewed.com](https://reviewed.com/accessibility/content/shokz-opencomm-review-ideal-headset-blind-users)
- Kristjánsson et al.: SSD не повинні заважати іншим перцептивним функціям (inter- та intramodal) — [Kristjánsson et al. 2016](https://www.pubmed.gov/27567755/)

### Inferences
- Рекомендовано BC або open-ear навушники. Кодування напрямку робити через простий ILD (левел-панорамування), бо при BC ITD/HRTF-сигнали частково руйнуються через перехресну передачу (crosstalk). BC-трансдуктори мають бути перед вухами.
- Потрібен режим «тиша, коли шлях вільний» (нічого не звучить, якщо всі зони далі за поріг, наприклад 1.5–2 м). Це зменшує маскування і втому (див. розділ 6).
- Гучність дисплея має бути невисокою й адаптивною до фонового шуму; бажана кнопка миттєвого вимкнення звуку.

### Gaps
- Не знайдено формалізованих рекомендацій O&M-асоціацій (наприклад, AER або ACVREP) щодо гучності чи частки часу звучання ETA. Знайдено лише загальну позицію Loomis щодо спатіальних дисплеїв як опції до мовлення.
- Результати ICAD 2022 (повітря vs кістка на переході) у сніпетах не видно.

## 5. Латентність, частота оновлення, згладжування/гістерезис, усунення клацань (огинаючі)

### Takeaway
Затримку аудіо відносно руху голови помічають від ~60–75 мс (у найкращих слухачів), а понад ~73 мс зростають похибки локалізації й час реакції. Розумний бюджет для всього тракту сенсор→звук становить ≤50–70 мс. Частота оновлення сцени в робочих прототипах 8–13 Гц. Огинаючі (ramps) тривалістю ~10–30 мс зменшують клацання (spectral splatter).

### Cited Findings
- Brungart, Kordik & Simpson (AES 2006): найкращі слухачі помічали затримку head-tracker'а 60–70 мс для ізольованих звуків. За наявності еталонного тону з низькою затримкою поріг на 25 мс нижчий. Затримка понад ~73 мс збільшувала похибки локалізації коротких звуків і час відповіді для неперервних — [Brungart et al., AES 13665](https://aes2.org/publications/elibrary-page/?id=13665); [USUHS record](https://scholar.usuhs.edu/en/publications/effects-of-headtracker-latency-in-virtual-audio-displays/)
- Brungart et al. (ICAD 2004): при затримках 12–243 мс точність відкритих відповідей не змінювалась, але час відповіді зростав понад 73 мс. Висновок: затримки менше ~70 мс прийнятні — [Georgia Tech repository](https://repository.gatech.edu/entities/publication/89a2958f-fc6d-4021-ba14-e2f2f7b3e6ef)
- Wenzel (1999, NASA): дослідження впливу системної затримки на локалізацію віртуальних звуків — [Wenzel 1999 PDF](https://hsi.arc.nasa.gov/publications/Wenzel_1999_system_lantency_virtual_sounds.pdf); [NASA project page](https://human-factors.arc.nasa.gov/groups/ACD/projects/acoustic_latency_impact.php)
- Огляд EAA (Forum Acusticum 2023): за різними протоколами середній поріг виявлення затримки для одного джерела 50–110 мс — [Forum Acusticum 2023](https://dael.euracoustics.org/confs/fa2023/data/articles/000605.pdf)
- Частота кадрів у соніфікаційних прототипах: 13 Гц (image), 8 Гц (obstacle), 10 Гц (path) — [Hu et al. 2020](https://pmc.ncbi.nlm.nih.gov/articles/PMC7309097/)
- ETA на ESP32 (Technologies 2025): затримка proximity→feedback менше 30 мс — [MDPI Technologies 13(12):550](https://www.mdpi.com/2227-7080/13/12/550)
- Smart cane (arXiv): пороги тривог розраховані на середню наскрізну затримку 330 мс і швидкість ходьби ~1.2 м/с; критична зона менше 50 см; для компенсації пропусків кадрів тривоги згладжуються через вікно персистенції — [arXiv 2609.22277](https://arxiv.org/pdf/2609.22277)
- Для локального наведення (обхід перешкод) потрібна висока частота оновлення інформації — [Frontiers in ICT 2017](https://www.frontiersin.org/journals/ict/articles/10.3389/fict.2017.00023/pdf)
- Огинаючі: ramp зменшує spectral splatter, але не прибирає його повністю; різницю між ramp 10 мс і 30 мс чути — [The Cracked Bassoon, spectral splatter](https://sammosummo.github.io/writing/spectral-splatter); [Wikipedia: Spectral splatter](https://en.wikipedia.org/wiki/Spectral_splatter)
- Patterson: різкі onset'и імпульсів неприйнятні, особливо для нетермінових сигналів; повільніший onset менш аверсивний і рідше викликає startle-реакцію. Offset ~50 мс прийнятний. Імпульс зазвичай триває 100–500 мс, «burst» 1–3 с — [Patterson, Guidelines for the design of auditory warning sounds (IOA)](https://www.ioa.org.uk/system/files/publications/RD%20PATTERSON%20GUIDELINES%20FOR%20THE%20DESIGN%20OF%20AUDITORY%20WARNING%20SOUNDS.pdf); [Patterson 1982, CAA Paper 82017](https://www.pdn.cam.ac.uk/system/files/documents/AuditoryWarningSystems_CAA82017.pdf)
- Suied et al. (2008) підсумовують 4 кроки Patterson: рівень, імпульс, burst, warning; inter-onset interval визначає темп — [Suied et al. 2008, JEP:Applied](https://www.mcgill.ca/mpcl/files/mpcl/suied_2008_jepappl.pdf)
- Паркувальні системи вимикають біп, якщо перешкода в зоні ≥6 с (крім найближчої зони), тобто працює антигабітуаційна логіка — [Mazda MX-5 manual](https://owners-manual.mazda.com/gen/en/mx-5/mx-5_8ja8ee19k/contents/05200104.html)

### Inferences
- Бюджет: кадр VL53L5CX (за даташитом 8x8 до 15 Гц, 4x4 до 60 Гц; не перевірено в цьому дослідженні) + обробка + аудіобуфер ≤ ~70 мс сумарно. Для 8x8 при 15 Гц уже ~67 мс на кадр, тому аудіобуфер має бути коротким (≤10–20 мс), а в режимі 4x4 при 30–60 Гц запас більший. При швидкості 1.2 м/с затримка 70 мс відповідає ~8 см пройденої відстані, тобто прийнятно.
- Згладжування: експоненційний фільтр або медіана по 2–3 кадрах для відстані та гістерезис між зонами BRR (наприклад, ±5–10% відстані), щоб частота біпів не «тремтіла». Параметри неперервного тону (pitch, гучність) змінювати поступово за 20–50 мс; нові значення BRR застосовувати лише на межі між біпами.
- Огинаючі біпів: атака і спад 5–10 мс (raised cosine) як мінімум; для м'якших біпів 10–30 мс. Біп 50–100 мс для BRR до 10 Гц.

### Gaps
- Не знайдено стандартизованої вимоги до латентності ETA (ні ISO, ні O&M). Цифри вище запозичені з літератури про віртуальне аудіо з head-tracking.
- Не знайдено психоакустичного порогу «з якої тривалості ramp клацання стає нечутним» (5 vs 10 мс).

## 6. Когнітивне навантаження, втома й габітуація від неперервної соніфікації; earcons vs auditory icons vs speech; фреймворки дизайну соніфікації

### Takeaway
Довгострокових даних про втому від неперервної навігаційної соніфікації майже немає. Практики очікують утоми від постійного звуку, а Kristjánsson et al. застерігають від перевантаження. Тому доцільні «event-driven» (звук лише за потреби), тиша за вільного шляху, мінімум інформації та активне навчання. Для дискретних повідомлень мовлення та spearcons швидші й точніші за earcons і auditory icons; earcons найважче вивчити.

### Cited Findings
- Spearcons (прискорене мовлення) і мовлення дали швидшу й точнішу навігацію в аудіо-меню, ніж auditory icons та ієрархічні earcons — [Walker, Nance & Lindsay 2006, Georgia Tech](https://repository.gatech.edu/entities/publication/ad27273b-db94-4caf-9b43-9b46ef6098e9); [core.ac.uk PDF](https://core.ac.uk/download/4718939.pdf)
- Earcons значуще важче й неприємніше вивчати, ніж spearcons (Palladino & Walker 2007) — [Spindex/spearcons, Walker et al.](https://wirelessrerc.gatech.edu/sites/default/files/publications/walker_et_al_-_spindex_improves_auditory_menu_acceptance_and_navigation_performance.pdf)
- Skulimowski et al. (2019, JMUI): інтерактивна соніфікація U-depth map (вид згори) з голосовим режимом, що за запитом зачитує відстань до вибраного об'єкта. 3 незрячі користувачі виконали завдання в приміщенні (коридор, обхід перешкод, пошук відчинених дверей) — [Skulimowski et al., Springer](https://link.springer.com/article/10.1007/s12193-018-0281-3); [Naviton project page](https://ie.p.lodz.pl/en/archive-articles/interactive-sonification-u-depth-images-navigation-aid-visually-impaired)
- Hu et al.: соніфікація високорівневої інформації (напрямок проходу) легша для вивчення, а сирої глибини дає повніше уявлення, але вимогливіша. Індивідуальні відмінності значні — [Hu et al. 2020](https://pmc.ncbi.nlm.nih.gov/articles/PMC7309097/)
- Kristjánsson et al.: обмежена ємність уваги, тому треба фокусуватися на ключовій інформації. Сприйняття неперервне. Рекомендовано активне навчання, яке сприяє екстерналізації (віднесенню стимуляції до зовнішнього об'єкта), а також мультисенсорний (аудіо + тактильний) дизайн — [Kristjánsson et al. 2016](https://air.iuav.it/bitstream/11578/312795/1/RNN_2016.pdf)
- Bertram & Stafford (2016): тренування для sensory augmentation з погляду науки про експертизу; огляд обмежень навчання — [Bertram & Stafford, White Rose](https://eprints.whiterose.ac.uk/101090/1/bertram16.pdf)
- Опитування практиків SOC: близько третини очікували, що постійна соніфікація втомлюватиме; епізодичне використання здавалось реалістичнішим — [arXiv 1807.06706](https://arxiv.org/pdf/1807.06706)
- Неперервна соніфікація подій процесу (18 учасників) покращила периферійний моніторинг без шкоди для основного завдання — [Continuous sonification, Univ. Vienna](https://eprints.cs.univie.ac.at/4755)
- Розрізняють перцептивне роздратування (від самого звуку) та когнітивне (від частих переривань і поганої вписаності в роботу) — [TU Delft repository](https://repository.tudelft.nl/file/File_80f4a50a-61fd-404f-b6c2-c2f47f84e87a)
- Естетично оформлені auditory icons або музичні структури можуть зменшити втому при тривалому моніторингу (гіпотеза пілотного дослідження) — [Rönnberg, ISon 2019](https://www.itn.liu.se/~nikro27/tnm113-2023/la4/ISon2019-01-Ronnberg.pdf)
- **Фреймворки:** The Sonification Handbook (Hermann, Hunt, Neuhoff, ред., 2011) безкоштовно доступний онлайн. Розділ 15 «Parameter Mapping Sonification» (Grond & Berger) описує переваги й проблеми parameter mapping — [sonification.de/handbook](https://sonification.de/handbook/); [Grond & Berger, Bielefeld](https://pub.uni-bielefeld.de/record/2935185); [Handbook record](https://pub.uni-bielefeld.de/record/2442349)
- Розділ 2 Handbook (Walker & Nees, «Theory of Sonification») охоплює таксономію аудіодисплеїв (alarms, earcons, auditory icons, spearcons, parameter mapping) — [Walker & Nees, chapter 2 PDF](https://sites.lafayette.edu/neesm/files/2011/10/WalkerNeesTheSonificationHandbook-chapter2.pdf)
- Дизайнерам не слід ухвалювати рішення лише на основі того, що звучить «добре» чи «інтуїтивно» для них самих; потрібна емпірична перевірка — [Kramer & Walker 2005](https://repository.gatech.edu/entities/publication/474b796e-aca3-4c72-ab0a-0ece8aaf3ebd)
- Walker, Stanley & Lindsay: характеристики задачі й користувача визначають дизайн аудіонавігаційних інтерфейсів (SWAN) — [Walker, Stanley & Lindsay](https://www.pervasive.ifi.lmu.de/workshops/w4/WalkerStanleyLindsay_TaskUserCharacteristics.pdf)
- Walker & Lindsay (2006, Human Factors): маяк «sonar-like ping» разом із радіусом захоплення 1.5 м дав найкращий баланс безпеки й ефективності; рожевий шум і чистий тон 1000 Гц гірші. Практика значуще покращує результати — [Walker & Lindsay 2006, dblp](https://dblp1.uni-trier.de/rec/journals/hf/WalkerL06.html); [SWOV](https://swov.nl/nl/publicatie/navigation-performance-virtual-auditory-display-effects-beacon-sound-capture-radius-and)

### Inferences
- Архітектура: (1) неперервний/ритмічний parameter mapping (BRR + pitch + pan) лише для найближчих перешкод у межах порогу; (2) тиша, коли шлях вільний; (3) короткі спіркони або мовлення за запитом кнопкою («1.2 метра, зліва»), як у Skulimowski; (4) окремий терміновий earcon для «<0.5 м».
- Біпи типу «sonar ping» з широким спектром (не чистий синус) краще локалізуються й менш набридливі, ніж чисті тони (за Walker & Lindsay). Потрібна перевірка.
- Навчання: закладати 10–15 хв первинного тренування (за Hu et al.) і поступове ускладнення.

### Gaps
- Не знайдено лонгітюдних (тижні/місяці) досліджень втоми й габітуації від соніфікації в ETA.
- Немає прямого порівняння earcons, auditory icons і мовлення саме для попередження про перешкоди в ходьбі.

## 7. Паркувальні сенсори (автомобільні) як аналогічний, добре відомий дизайн

### Takeaway
Автомобільні паркувальні системи (ISO 17386) використовують зони з наростаючою частотою біпів і неперервним тоном поблизу (~30–35 см). Це та сама BRR-метафора, яку емпірично підтримують Commère & Rouat і WatchOut, і її знає більшість людей. Точні значення стандарту ISO у відкритому доступі не знайдено.

### Cited Findings
- ISO 17386:2023 (3-тє видання) встановлює вимоги до продуктивності й методи випробувань систем маневрування на низькій швидкості (manoeuvring aids for low-speed operation). Не охоплює системи лише з камерою та задні системи для важких транспортних засобів — [ISO 17386](https://www.iso.org/standard/82952.html)
- Mazda MX-5, задні сенсори: повільний переривчастий біп ~150–60 см, середній 60–45 см, швидкий 45–35 см, неперервний тон менше ~35 см. Якщо перешкода в зоні ≥6 с, біп вимикається (крім найближчої зони) — [Mazda MX-5 manual](https://owners-manual.mazda.com/gen/en/mx-5/mx-5_8ja8ee19k/contents/05200104.html); [Mazda3 2021 manual](https://www.mazdausa.com/static/manuals/2021/mazda3/contents/05200104.html)
- Ford Mondeo: переривчасті тони починаються ззаду з ~180 см, неперервний тон менше ~30 см — [Ford Mondeo manual](https://www.manualslib.com/manual/668602/Ford-Mondeo.html?page=144)
- Seat Ibiza: перехід на неперервний тон приблизно на 30 см — [Seat Ibiza manual](https://www.manualslib.com/manual/1326357/Seat-Ibiza.html?page=156)

### Inferences
- Для носимого пристрою з дальністю 4 м пропонується адаптація «парктроніка»: тиша далі ~2–2.5 м (або налаштований поріг); BRR ~1→8 Гц у діапазоні 2.0→0.5 м (нелінійно, з більшою роздільністю поблизу); неперервний тон або подвійний терміновий сигнал менше ~0.4–0.5 м (критична зона як у smart cane <50 см). Плюс антигабітуаційне приглушення, коли статична перешкода довго лишається на тій самій відстані (як Mazda ≥6 с), якщо користувач стоїть.
- На відміну від авто, пішохід має отримувати ще й напрямок (панорама/сектор) і висоту (pitch), бо перешкоди на рівні голови тростина не виявляє.

### Gaps
- Текст ISO 17386 платний; конкретні вимоги до зон і частот біпів у стандарті не перевірено. Значення вище з посібників окремих виробників, і вони не є вимогами стандарту.
