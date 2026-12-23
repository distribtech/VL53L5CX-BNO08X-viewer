# Апаратні та програмні варіанти реалізації соніфікації в реальному часі (ESP32 + VL53L5CX + BNO085)

Дата збору: 2026-12-23. Ціни та статус прев'ю-функцій можуть змінитися; усе, що не підтверджено джерелом, винесено в «Прогалини».

## 1. Аудіовихід на ESP32: I2S DAC/підсилювач, внутрішній DAC, PWM/PDM; бібліотеки

### Takeaway
Найпрактичніший шлях: I2S і зовнішній стерео-DAC з виходом на навушники (UDA1334A або PCM5102A, за потреби з невеликим підсилювачем). MAX98357A — це моно-підсилювач класу D для динаміка, а не для навушників. Внутрішній 8-бітний DAC є лише на класичному ESP32 (на S3 його немає), а на S3 є PDM через I2S0 з RC/активним фільтром. Для синтезу тонів підходять arduino-audio-tools (SineWaveGenerator → I2SStream) або Mozzi (затримка буфера ≤ ~15 мс при 16384 Гц). Затримку на боці ESP32 визначають насамперед розмір і кількість DMA-буферів I2S.

### Cited Findings
**Зовнішні I2S-чипи**
- MAX98357A: I2S-вхід, вбудований DAC і моно-підсилювач класу D, до якого «треба лише під'єднати динамік». Окремий DAC не потрібен. Підсилення задають піном GAIN (VCC/GND або через резистор 100 кОм) — [Random Nerd Tutorials](https://randomnerdtutorials.com/esp32-max98357a-i2s-digital-amplifier/)
- Характеристики MAX98357A: живлення 2,5–5,5 В, 3,2 Вт на 4 Ом при 5 В, струм спокою 2,4 мА, ККД 92 % (8 Ом, 1 Вт) — [Analog Devices, MAX98357A](https://www.analog.com/en/products/max98357a.html)
- Струм вимкнення (shutdown) саме для MAX98357A у знайдених матеріалах не наведено. Цифри для MAX98356/MAX98358 стосуються інших чипів — [Analog Devices, MAX98358](https://www.analog.com/en/products/max98358.html)
- PCM5102A дає лінійний рівень (типово 1–2 Vrms) і не потребує I2C. Для навушників чи динаміків після нього потрібен підсилювач, бо на низькоомному навантаженні чип дає спотворення — [applied-ee: External Audio ADCs & DACs](https://applied-ee.github.io/embedded/docs/audio-projects/audio-conversion/external-audio-converters/). Це суперечить [Zbotic](https://zbotic.in/pcm5102-i2s-dac-module-crystal-clear-audio-for-esp32/), де сказано, що вихід можна вести прямо на 3,5-мм гніздо для навушників на малій гучності.
- PCM5102A порівняно з UDA1334A: близько 112 дБ SNR / −93 дБ THD+N проти ~100 дБ / −85 дБ (порівняльна таблиця з неясним походженням даних) — [applied-ee](https://applied-ee.github.io/embedded/docs/audio-projects/audio-conversion/external-audio-converters/)
- Плата Adafruit UDA1334A — стерео I2S DAC з 3,5-мм гніздом для навушників, працює з логікою 3,3–5 В — [Adafruit UDA1334A](https://learn.adafruit.com/adafruit-i2s-stereo-decoder-uda1334a.md?view=all); [даташит плати (Mouser)](https://www.mouser.com/datasheet/2/737/adafruit_i2s_stereo_decoder_uda1334a-1396555.pdf)
- Посібник Adafruit по платі PCM510x (PCM5100/5102) — [Adafruit PCM510x](https://learn.adafruit.com/adafruit-pcm510x-i2s-dac.md)
- Вікі arduino-audio-tools має окрему сторінку про під'єднання зовнішніх DAC — [pschatzmann/arduino-audio-tools wiki: External DAC](https://github.com/pschatzmann/arduino-audio-tools/wiki/External-DAC)

**Внутрішній DAC і PDM**
- Класичний ESP32 має два 8-бітні канали DAC: GPIO25 (канал 1) і GPIO26 (канал 2), значення 0–255 відповідають 0…Vref. Режим continuous/DMA вмикається через `dac_continuous_new_channels()` / `dac_continuous_enable()` / `dac_continuous_write()`. Є приклади `dac_audio` і `signal_generator`. Джерело тактування PLL_160M дає від ~19,6 кГц, APLL — від ~648 Гц. Старий драйвер `dac.h` не можна використовувати разом із новим — [ESP-IDF: DAC](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/dac.html)
- ESP32-S3 має PCM→PDM-конвертер на I2S0. PDM TX доступний лише на I2S0 і лише з 16-бітними семплами, частота PDM-тактів 1,024–6,144 МГц — [ESP-IDF I2S (ESP32-S3)](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/peripherals/i2s.html)
- PDM-аудіо (sigma-delta) з ESP32-S3 без DAC можна відновити RC-фільтром. I2S для цього ефективніший за таймерне бітбангування — [atomic14: We don't need a DAC](https://atomic14.substack.com/p/esp32-s3-no-dac); [Hackaday: No DAC? Try PDM](https://hackaday.com/2024/01/06/no-dac-try-pdm)
- Mozzi: у класичного ESP32 внутрішній DAC на GPIO25/26, а у варіантів ESP32-S/C/H/P DAC немає — [Mozzi (GitHub)](https://github.com/sensorium/Mozzi)

**Бібліотеки та затримка**
- Приклад arduino-audio-tools для ESP32-S3 + MAX98357A: `AudioTools.h`, піни BCLK/LRC/DATA, I2S у режимі TX, генератор синуса — [MIT Fab Academy test_speaker.ino](https://fab.cba.mit.edu/classes/863.25/people/SaetbyeolLeeyouk/src/img/week9/test_speaker.ino)
- Типовий ланцюжок arduino-audio-tools: `SineWaveGenerator` → `GeneratedSoundStream` → `StreamCopy` → `I2SStream`, амплітуда до 32000, AudioInfo наприклад 22000 Гц, моно, 16 біт — [Seeed wiki: ReSpeaker streams generator](https://wiki.seeedstudio.com/respeaker_streams_generator/); [вікі arduino-audio-tools: Introduction](https://github.com/pschatzmann/arduino-audio-tools/wiki/Introduction)
- Розмір DMA-буфера I2S — це прямий компроміс між затримкою і стійкістю до пропусків (underrun) — [applied-ee: I2S DMA Buffer Management](https://applied-ee.github.io/embedded/docs/audio-projects/i2s-audio-pipelines/i2s-dma-buffer-management/)
- Старий I2S API Arduino-ESP32: буфер 8–1024 семпл-слів (типово 128), кількість буферів типово 2 — [Arduino-ESP32 I2S](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/i2s.html)
- Mozzi: `MOZZI_CONTROL_RATE` типово 64 Гц (бажано степені двійки). Вихідний буфер на 256 комірок дає максимальну затримку близько 15 мс при 16384 Гц (удвічі менше при 32768 Гц) — [Mozzi: Under the hood](https://sensorium.github.io/Mozzi/learn/under-the-hood); [Mozzi: hints](https://sensorium.github.io/Mozzi/learn/hints)
- У скетчі з форуму ESP32 Mozzi працює з control rate 256 і зовнішнім I2S DAC — [esp32.com: Mozzi polyphonic](https://esp32.com/viewtopic.php?p=136556)
- Автор ESP32-A2DP/audio-tools попереджає, що з Arduino v3.0.0 (IDF v5) старий I2S API прибрано, тому стара інтеграція не працюватиме — [pschatzmann/ESP32-A2DP](https://github.com/pschatzmann/ESP32-A2DP)

### Inferences
- Для стерео в навушниках (ліво/право = напрямок перешкоди) MAX98357A не годиться: він моно. Потрібні UDA1334A (гніздо на платі) або PCM5102A + підсилювач для навушників. MAX98357A має сенс лише для моно-динаміка (сигнал тривоги).
- Буфер 128 семплів × 2 при 44,1 кГц ≈ 5,8 мс, тобто затримка ESP32→I2S буде одиниці–десятки мілісекунд, що на порядок менше за Bluetooth (розрахунок із параметрів буфера, а не вимір).
- На ESP32-S3 з дешевим «аналоговим» виходом можна обійтися PDM + RC-фільтром. Якість обмежена, але для тонів-попереджень цього достатньо.
- Synthesis CPU для кількох генераторів синуса/шуму є невеликим навантаженням для ESP32, але це не виміряно (див. прогалини).

### Gaps
- Не знайдено виміряної наскрізної затримки «сенсор → I2S-вихід» для arduino-audio-tools або ESP8266Audio на ESP32. Не підтверджено, як `I2SConfig.buffer_size/buffer_count` в audio-tools відображаються на DMA.
- ESP8266Audio окремо не досліджено (немає цитованих даних).
- Цін на модулі MAX98357A/PCM5102A/UDA1334A в Україні не знайдено.

## 2. Bluetooth: затримка A2DP з ESP32, BLE Audio / LC3

### Takeaway
A2DP (лише класичний ESP32, бо S3/C3/C6/H2 не мають Bluetooth Classic) додає приблизно 100–250 мс затримки з SBC, і протокол не дозволяє її суттєво зменшити. LE Audio серед чипів Espressif підтримує лише ESP32-S31, і то в статусі прев'ю. Для попереджень про перешкоди при ходьбі (~1,4 м/с, тобто 0,15–0,35 м «запізнення») BT допустимий лише як другорядний канал. Критичні сигнали краще вести дротом (I2S DAC → навушники).

### Cited Findings
- A2DP від кінця до кінця триває приблизно 100–200 мс (кодування, буферизація BT, декодування в навушниках), і протокол не має механізму її зменшити. Callback джерела має повертати дані за кілька мілісекунд, а черга чи кільцевий буфер допомагають згладити таймінги — [applied-ee: A2DP Audio Streaming](https://applied-ee.github.io/embedded/docs/audio-projects/bluetooth-audio/a2dp-audio-streaming/)
- Серед недорогих чипів Espressif A2DP підтримує лише оригінальний ESP32. ESP32-S3, C3, C6 і H2 не мають Bluetooth Classic — [applied-ee: Bluetooth Classic for Audio](https://applied-ee.github.io/embedded/docs/audio-projects/bluetooth-audio/bluetooth-classic-overview/)
- Таблиця ESP-ADF: ESP32 — Classic BR/EDR 4.2 + BLE 4.2, LE Audio немає. ESP32-S3 — лише BLE 5, без Classic і без LE Audio. ESP32-S31 — BR/EDR + BLE 5.4 + LE Audio (CIS/BIS). Цифр затримки на сторінці немає — [ESP-ADF: Bluetooth Audio](https://docs.espressif.com/projects/esp-adf/en/latest/solution-center/bluetooth-audio.html)
- Бібліотека BLE Audio в Arduino-ESP32 працює лише на ESP32-S31, на інших цілях вона вимкнена при компіляції — [Arduino-ESP32: BLE Audio](https://docs.espressif.com/projects/arduino-esp32/en/latest/libraries/ble_audio.html)
- Функції LE Audio в ESP-IDF мають статус «preview»: API і поведінка можуть змінитися — [ESP-IDF: LE Audio Feature Support Status (ESP32-S31)](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s31/api-guides/esp-ble-audio/ble-audio-feature-support-status.html); [ESP-IDF: esp-ble-audio (ESP32-H4)](https://docs.espressif.com/projects/esp-idf/en/latest/esp32h4/api-reference/bluetooth/esp-ble-audio.html)
- Для ESP32-C6 LE Audio лише запитують як нову функцію, тобто вона недоступна — [esp-idf issue #12277](https://github.com/espressif/esp-idf/issues/12277)
- Програмний кодек LC3 (кодування й декодування) є в компоненті `esp_audio_codec`, з тестами продуктивності на ESP32-S3R8. Це лише кодек, а не стек LE Audio — [Espressif Component Registry: esp_audio_codec](https://components.espressif.com/components/espressif/esp_audio_codec/versions/2.3.0)
- ESP32-A2DP (pschatzmann): `BluetoothA2DPSource` вимагає callback з PCM 44,1 кГц, 16 біт, 2 канали — [pschatzmann/ESP32-A2DP](https://github.com/pschatzmann/ESP32-A2DP); [вікі: Audio Output](https://github.com/pschatzmann/ESP32-A2DP/wiki/Audio-Output)
- Користувач не зміг змінити частоту дискретизації джерела на 16/22,05/32 кГц — [esp32.com](https://esp32.com/viewtopic.php?p=125516)
- Обгортка A2DPStream в audio-tools має `sample_rate_callback` — [arduino-audio-tools: A2DPStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_a2_d_p_stream.html)
- Підключення ESP32 до деяких колонок як A2DP-джерела займає від 21 до 40 с — [esp32.com](https://esp32.com/viewtopic.php?p=147936)
- RTINGS, Shokz OpenRun (лише SBC): затримка з ПК 229 мс, iOS близько 58 мс, Android близько 118 мс. Низькі цифри для iOS/Android, ймовірно, відображають компенсацію затримки в застосунках/ОС для відео, а не фізичну затримку — [RTINGS: OpenRun vs OpenFit](https://www.rtings.com/headphones/tools/compare/shokz-openrun-bone-conduction-shokz-openfit-true-wireless/31341/40954); [RTINGS: методика вимірювання затримки](https://www.rtings.com/headphones/learn/research/latency)
- OpenRun підтримує лише SBC — [SoundGuys: OpenRun review](https://www.soundguys.com/shokz-OpenRun-review-71111/). OpenRun Pro 2 має високу затримку і не має ігрового режиму — [RTINGS: OpenRun Pro 2](https://www.rtings.com/headphones/reviews/shokz/openrun-pro-2-bone-conduction)
- SoundGuys: для BT-навушників бажано ≤ ~100 мс. На Android розкид між найшвидшим і найповільнішим виміром становив ~47 мс — [SoundGuys: Android Bluetooth latency](https://soundguys.com/android-bluetooth-latency-22732)
- Затримка BT, яку повідомляє ОС, може бути набагато нижчою за реальну і дрейфує, наприклад 193–260 мс протягом хвилини (AirPods/iOS) — [Apple Developer Forums #126277](https://developer.apple.com/forums/thread/126277); [Apple Developer Forums #679274](https://developer.apple.com/forums/thread/679274)
- Android: застосунки мають вказувати `AAUDIO_USAGE_GAME`, щоб отримати оптимізації затримки, особливо з BT-гарнітурами — [Android: Oboe low-latency audio](https://developer.android.com/games/sdk/oboe/low-latency-audio)

### Inferences
- Пряма передача з ESP32 по A2DP на навушники означає ~150–250 мс, плюс до 40 с підключення та ризик розривів. При швидкості 1,4 м/с це 0,2–0,35 м пройденої відстані, що для попередження на 1–2 м прийнятно, але для «краю сходинки» вже на межі.
- Якщо обрано ESP32-S3 (наприклад, через PSRAM чи USB), A2DP недоступний взагалі: лишаються дріт, BLE-дані на телефон (а телефон уже веде звук) або Wi-Fi.
- LE Audio (LC3, теоретично нижча затримка) на ESP32 у 2026 році є лише експериментальним варіантом на S31. Для прототипу покладатися на нього не варто.

### Gaps
- Немає опублікованого виміру затримки саме «ESP32-A2DP → конкретні навушники» (фізичний вимір мікрофоном). Його треба виміряти самостійно.
- Немає виміряних даних затримки LE Audio на ESP32-S31.

## 3. Браузерний шлях: Web Audio на Android/iOS, StereoPanner проти HRTF, Wi-Fi з ESP32 AP

### Takeaway
Web Audio має `baseLatency` (iOS Safari 14.5+) і `outputLatency` (Chrome 102+, Safari 18.4+) для оцінки затримки. Нативні Android-застосунки мають у середньому ~39 мс (2021), браузер помітно гірший і дуже залежить від пристрою. Для вашого JSON-по-WebSocket каналу з ESP32 у режимі softAP з вимкненим Wi-Fi power save можна очікувати десятки мілісекунд (оцінка з форумних даних). StereoPannerNode дешевий. PannerNode з HRTF дає кращу просторовість, але коштує CPU/пам'яті на слабких телефонах і з кістковою провідністю дає мало користі.

### Cited Findings
- `outputLatency` — це оцінка апаратної вихідної затримки. Chrome підтримує її з версії 102, Safari — з 18.4 — [web.dev: Synchronize audio and video playback](https://web.dev/articles/audio-output-latency); [blink-dev: Intent to Ship outputLatency](https://groups.google.com/a/chromium.org/g/blink-dev/c/dTQniJNVVMY)
- `baseLatency` — затримка обробки між destination і пристроєм. У прикладі MDN з `latencyHint: "playback"` вона дорівнює 0,15 с. Доступна в усіх браузерах з квітня 2021 — [MDN: baseLatency](https://developer.mozilla.org/en-US/docs/Web/API/AudioContext/baseLatency); на iOS Safari з 14.5 — [caniuse: baseLatency](https://caniuse.com/mdn-api_audiocontext_baselatency)
- Chrome 136 додав адаптивну буферизацію Web Audio, щоб усунути глітчі, особливо на Android з бекендом AAudio — [fugu-dev: New in Chrome 136: WebAudio Lower Latency](https://groups.google.com/a/chromium.org/g/fugu-dev/c/AavLqm3hk0Y)
- API Playback Statistics (`AudioContext.playbackStats`) дає середню, мінімальну й максимальну затримку з часом — [blink-dev: Playback Statistics API](https://groups.google.com/a/chromium.org/g/Blink-dev/c/p-IHBp8Nw2Q); [MDN: AudioPlaybackStats](https://developer.mozilla.org/docs/Web/API/AudioPlaybackStats)
- Твердження «Web Audio на Android понад 200–300 мс на багатьох пристроях», з посиланням на базу Superpowered, є неперевіреним коментарем — [Hacker News](https://news.ycombinator.com/item?id=28835656). Тест Superpowered вимірює round-trip (біп через динамік → мікрофон) — [Superpowered Web Browser Audio Latency Test](https://superpowered.com/webbrowserlatency); [GitHub](https://www.github.com/superpoweredSDK/WebBrowserAudioLatencyMeasurement)
- Середня затримка 20 найпопулярніших Android-телефонів (нативний аудіошлях) знизилася з 109 мс (січень 2017) до 39 мс (січень 2021) — [Android Developers Blog, 2021](https://android-developers.googleblog.com/2021/03/an-update-on-androids-audio-latency.html?hl=de)
- Android CDD (рекомендація): холодна вихідна затримка ≤ 100 мс, безперервна ≤ 45 мс — [Android CDD 5.6](https://android.googlesource.com/platform/compatibility/cdd/+/android-cts-9.0_r3/5_multimedia/5_6_audio-latency.md). API для визначення затримки під час виконання немає — [Android NDK: Audio latency](https://developer.android.com/ndk/guides/audio/audio-latency)
- iOS: після iOS 15.1 `getOutputTimestamp` повертав некоректний contextTime — [Apple Forums #696356](https://developer.apple.com/forums/thread/696356). Також є повідомлення про екстремальну затримку AudioContext у Chrome на iOS — [Apple Forums #699192](https://developer.apple.com/forums/thread/699192)
- PannerNode HRTF використовує згортку з виміряними імпульсними характеристиками людей, а equal-power панорамування просте й ефективне. StereoPannerNode простіший, але менш гнучкий — [MDN: Web audio spatialization basics](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API/Web_audio_spatialization_basics); [MDN: panningModel](https://developer.mozilla.org/docs/Web/API/PannerNode/panningModel)
- Обговорення в W3C (2014): база HRTF для слабких мобільних пристроїв — «значні ресурси», і вона завантажується при створенні panner — [W3C public-audio (Chris Wilson, 2014)](https://lists.w3.org/Archives/Public/public-audio/2014JulSep/0036.html)
- Підтримка StereoPannerNode/PannerNode у браузерах — [caniuse: StereoPannerNode](https://caniuse.com/mdn-api_stereopannernode); [caniuse: PannerNode](https://caniuse.com/mdn-api_pannernode)
- Wi-Fi на ESP32: затримка пакетів у режимі power save може сягати кількох сотень мс, без нього близько 15 мс (форум) — [esp32.com: Why are WebSockets so painfully slow?](https://esp32.com/viewtopic.php?p=115552). Час HTTP-відповіді в AP-режимі 19 мс (Arduino WebServer) проти 197 мс у station-режимі — [esp32.com: httpd performance](https://esp32.com/viewtopic.php?p=142220). TCP echo 512 Б займає ~40–50 мс round-trip — [esp32.com: TCP socket latency](https://esp32.com/viewtopic.php?p=71585)

### Inferences
- Бюджет затримки браузерного шляху: Wi-Fi (~10–50 мс) + JS-обробка (<5 мс) + Web Audio на телефоні (десятки–сотні мс залежно від пристрою) + за наявності BT-навушники (+100–250 мс). З дротовими навушниками на телефоні це ~50–150 мс, з BT — до 300+ мс.
- Вже наявний WebSocket/JSON-канал можна використати для прототипування мапінгів без перепрошивки, але для продукту доцільно синтезувати звук на ESP32 (I2S) і залишити телефон для налаштувань і візуалізації.
- Обов'язково вимкнути Wi-Fi power save на ESP32 (`WiFi.setSleep(false)` / `esp_wifi_set_ps(WIFI_PS_NONE)`) і використовувати `latencyHint: "interactive"`. Варто логувати `baseLatency + outputLatency` на цільових телефонах.
- Для 4–8 стовпців ToF достатньо StereoPannerNode (або PannerNode `equalpower`). HRTF має сенс лише зі звичайними навушниками на сильних телефонах.

### Gaps
- Немає надійних опублікованих значень `outputLatency`/`baseLatency` для конкретних сучасних Android/iOS телефонів, тож вимірювати доведеться самостійно.
- Немає бенчмарку HRTF проти StereoPanner на мобільних пристроях (CPU у %).

## 4. Навушники: кісткова провідність, open-ear, дріт проти BT; стереорозділення; ціни в Україні

### Takeaway
Кісткова провідність (Shokz) не закриває вуха, що критично для незрячих, але дає обмежене стереорозділення через передачу звуку черепом. Лівий і правий канали розрізняються, проте крайні позиції відтворити важко. Майже всі моделі мають лише BT (SBC). Ціни в Україні: Shokz OpenRun від ~4,7 тис. грн (агрегатор) до ~10,6 тис. грн (Rozetka), OpenMove від ~5 тис., OpenComm від ~10,3 тис. Дешеві безіменні моделі на prom.ua (Lobkin) коштують 665–1860 грн.

### Cited Findings
**Ціни (Україна; дата знімків невідома)**
- Shokz OpenRun Grey на Rozetka: 10 590 грн (стара ціна 13 350 грн), є в наявності — [Rozetka p347320818](https://rozetka.com.ua/ua/347320818/p347320818/)
- Shokz OpenRun Black на Rozetka: 9 450 грн, немає в наявності — [Rozetka p371278596](https://rozetka.com.ua/ua/371278596/p371278596/)
- Shokz OpenRun Pro Black на Rozetka: 11 390 грн (стара ціна 14 700 грн) — [Rozetka p347320746](https://rozetka.com.ua/347320746/p347320746/)
- ek.ua (мінімальні ціни серед магазинів): OpenRun від 4 656 грн, OpenRun Pro від 6 322 грн, OpenMove від 5 041 грн, OpenComm від 10 307 грн — [ek.ua: Shokz](https://ek.ua/katalog/SHOKZ/); [ek.ua: OpenRun Pro](https://ek.ua/SHOKZ-OPENRUN-PRO.htm)
- Офіційна ціна OpenMove у США: $79,95 — [shokz.com: OpenMove](https://shokz.com/pages/openmove)
- prom.ua, Lobkin: X10 (BT 5.3, IPX5) 665 грн, X25 (BT 5.4, IPX5) 1 860 грн, X21 6 800 грн, спортивна версія з MP3 на 32 ГБ 2 610 грн — [prom.ua: Lobkin](https://prom.ua/Lobkin.html)
- Інші українські каталоги кісткових навушників — [Foxtrot](https://www.foxtrot.com.ua/ru/shop/naushniki_kostnye.html); [Jabko](https://jabko.ua/navushnyky/navushnyky-bone-conduction/); огляд Naenka Runner Pro — [Root-Nation](https://root-nation.com/ua/audio-ua/headphones-ua/ua-oglyad-naenka-runner-pro/)

**Стереорозділення та локалізація**
- Стерео-гарнітури з кістковою провідністю дають обмежену міжвушну ізоляцію в дихотичному завданні і, ймовірно, не можуть розмістити сигнал у крайньому лівому/правому положенні — [Human Factors and Ergonomics Society 2005 (SAGE)](https://journals.sagepub.com/doi/10.1177/154193120504901725)
- Кісткова стимуляція за своєю природою дає низьке міжвушне розділення. Компенсація перехресних перешкод (crosstalk cancellation) покращила стереорозділення в білатеральних BC-апаратах, але може потребувати періодичного перекалібрування — [Cardiff University, 2025](https://orca.cardiff.ac.uk/180434)
- Патент на компенсацію перехресних перешкод між двома BC-каналами: crosstalk може заважати локалізації — [USPTO 8989417](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8989417)
- Перехресні перешкоди в BC-навушниках мало впливають на розбірливість мовлення — [Kondo et al., Interspeech 2010](https://www.isca-archive.org/interspeech_2010/kondo10b_interspeech.html)
- AR «hear-through»: BC-пристрої дали точність локалізації рухомих звуків, близьку до масиву динаміків — [Lindeman et al., IEEE VR 2008](https://web.cs.wpi.edu/~gogo/papers/Lindeman_vr2008.pdf)
- SoundSight: якщо сенсор закріплено на одязі (пояс, нагрудна кишеня), для активного «сканування» доводиться рухати всім тілом — [SoundSight, J. Multimodal User Interfaces](https://link.springer.com/article/10.1007/s12193-021-00376-w)

### Inferences
- Використовувати потрібно не точну азимутальну локалізацію, а грубе L/C/R (3–5 положень) і додаткові ознаки (висота тону, темп, тембр). Інтерауральна різниця рівнів у BC зменшена, тому панорамування варто робити «з запасом» (жорсткий L/R) і, можливо, додавати часову різницю.
- Для мінімальної затримки потрібні дротові BC-/open-ear-навушники з 3,5-мм гніздом → UDA1334A. Серед знайдених джерел дротових моделей Shokz не виявлено (див. прогалини). Альтернатива — розібрати дешеві BC-навушники й підключити BC-транcдюсери напряму до підсилювача класу D (DIY, не перевірено).
- Дешеві Lobkin за 665–1860 грн підходять для тестів мапінгів, але їхні BT-затримка й стерео невідомі.

### Gaps
- Немає підтверджених даних про дротові моделі кісткової провідності, доступні в Україні.
- Немає вимірів стереорозділення (дБ) саме для Shokz OpenRun/OpenMove.
- Немає ціни на open-ear air-conduction моделі (наприклад, Shokz OpenFit) в Україні в межах цього пошуку.

## 5. Обробка сигналу ToF: статуси, sigma, sharpener, згладжування, гістерезис, видалення підлоги, нахил, сходи вниз

### Takeaway
UM2884 (Rev 7) прямо радить фільтрувати за `target_status`: 5 — 100 % валідний, 6 і 9 — ~50 %, решта нижче 50 %. Максимальна частота становить 60 Гц для 4x4 і 15 Гц для 8x8, типове енергоспоживання ~216 мВт у continuous-режимі. Типовий sharpener 14 %. Sigma — корисний, але ненадійний абсолютний поріг. Підлогу треба видаляти геометрично: проєктувати кожну зону через вектор гравітації BNO085 (gravity/game rotation vector до 400 Гц) у висоту відносно стоп. Перепад «сходи вниз» видно як зону, що мала б бачити підлогу на відомій відстані, але повертає значно більшу дальність або «немає цілі».

### Cited Findings
**VL53L5CX (UM2884, Rev 7, ST)**
- Максимум 4 м на зону, до 60 Гц. Діагональний FoV 63°. Гістограмна обробка дає стійкість до перехресних перешкод від покривного скла понад 60 см. I2C до 1 МГц. Під час `vl53l5cx_init()` завантажується ~84 КБ прошивки — [ST UM2884](https://st.com/resource/en/user_manual/um2884-a-guide-to-using-the-vl53l5cx-multizone-timeofflight-ranging-sensor-with-a-wide-field-of-view-ultra-lite-driver-uld-stmicroelectronics.pdf)
- Частота: 4x4 від 1 до 60 Гц, 8x8 від 1 до 15 Гц, типово 1 Гц — [ST UM2884](https://st.com/resource/en/user_manual/um2884-a-guide-to-using-the-vl53l5cx-multizone-timeofflight-ranging-sensor-with-a-wide-field-of-view-ultra-lite-driver-uld-stmicroelectronics.pdf)
- Режими: Continuous (VCSEL увімкнений постійно, краща дальність і стійкість до засвітки) та Autonomous (типовий, VCSEL лише на integration time, типово 5 мс, нижче споживання). Сума integration times + 1 мс має бути меншою за період кадру, причому 8x8 складається з чотирьох integration times — [ST UM2884](https://st.com/resource/en/user_manual/um2884-a-guide-to-using-the-vl53l5cx-multizone-timeofflight-ranging-sensor-with-a-wide-field-of-view-ultra-lite-driver-uld-stmicroelectronics.pdf)
- Sharpener прибирає сигнал «вуалюючого відблиску» (veiling glare), через який близька ціль «розмазується» на сусідні зони. Значення 0–99 %, типово 14 % (у Rev 7 змінено з 5 %) — [ST UM2884](https://st.com/resource/en/user_manual/um2884-a-guide-to-using-the-vl53l5cx-multizone-timeofflight-ranging-sensor-with-a-wide-field-of-view-ultra-lite-driver-uld-stmicroelectronics.pdf); також 14 % у даташиті — [VL53L5CX datasheet (SparkFun)](https://cdn.sparkfun.com/assets/6/e/3/0/6/vl53l5cx-datasheet.pdf)
- Через конверсію байт↔% у ULD set/get для sharpener має крок ~3 % (задане 14 повертається як 13) — [ST Community](https://community.st.com/imaging-sensors-49/unexpected-behavior-with-sharpener-when-a-secondary-target-approaches-the-primary-target-168538). Деякі користувачі віддають перевагу ~7 % для чіткіших країв — [ST Community](https://community.st.com/imaging-sensors-49/vl53l5cx-should-i-change-sharpener-for-my-use-case-how-can-i-tune-it-20601)
- Порядок цілей: Closest або Strongest (типово Strongest). Можна отримувати кілька цілей на зону — [ST UM2884](https://st.com/resource/en/user_manual/um2884-a-guide-to-using-the-vl53l5cx-multizone-timeofflight-ranging-sensor-with-a-wide-field-of-view-ultra-lite-driver-uld-stmicroelectronics.pdf)
- Таблиця статусів: 0 — не оновлено, 1 — низький сигнал на SPAD, 2 — target phase, 3 — sigma завелика, 4 — target consistency failed, 5 — дальність валідна, 6 — wrap-around не виконано (зазвичай перший кадр), 7 — rate consistency failed, 8 — низький сигнал для поточної цілі, 9 — валідна з широким імпульсом (можливо злиті цілі), 10 — валідна, але на попередньому кадрі цілі не було, 11 — measurement consistency failed, 12 — ціль розмита іншою через sharpener, 13 — неузгоджені дані (часто для вторинних цілей), 255 — цілі немає. Статус 5 = 100 %, 6/9 = 50 %, решта < 50 %. ST радить завжди залишати ввімкненими `nb_target_detected` і `target_status` — [ST UM2884](https://st.com/resource/en/user_manual/um2884-a-guide-to-using-the-vl53l5cx-multizone-timeofflight-ranging-sensor-with-a-wide-field-of-view-ultra-lite-driver-uld-stmicroelectronics.pdf)
- Спільнота ST: статус 12 корисний, коли потрібні всі відбиття, але його слід відкидати, коли потрібні точні краї. Хтось приймає лише 5, хтось 5/6/9 — [ST Community: target status validity](https://community.st.com/imaging-sensors-49/vl53l5-l7cx-target-status-validity-136986)
- `range_sigma_mm` — оцінка шуму дальності. Рекомендується спочатку перевіряти статус, потім sigma, але числового порогу немає — [ST Community: VL53L8CX features](https://community.st.com/imaging-sensors-49/analysis-of-vl53l8cx-sensor-features-166933). Повернута sigma часто значно нижча за реальний розкид — [ST Community: range sigma too low](https://community.st.com/imaging-sensors-49/range-sigma-of-vl53l5cx-is-too-low-19665)
- Motion indicator (плагін): інтенсивність руху по зонах, типовий рух дає 100–500 — [ST UM2884](https://st.com/resource/en/user_manual/um2884-a-guide-to-using-the-vl53l5cx-multizone-timeofflight-ranging-sensor-with-a-wide-field-of-view-ultra-lite-driver-uld-stmicroelectronics.pdf)
- Калібрування перехресних перешкод (xtalk) потрібне лише з покривним склом. Мінімальна відстань калібрувальної цілі 600 мм. На коротких дистанціях xtalk може створювати хибні або «наближені» цілі — [ST Community: xtalk in housing](https://community.st.com/imaging-sensors-49/vl53l5cx-crosstalk-when-sensor-is-mounted-inside-a-movable-housing-168430)
- Енергоспоживання: у continuous-режимі типово 216 мВт (AVDD 2,8 В, IOVDD 1,8 В), максимум 430 мВт (3,3/3,3 В) — [ST AN5657](https://www.st.com/resource/en/application_note/an5657-pcb-thermal-guidelines-for-the-vl53l5cx-timeofflight-ranging-sensor-with-multiobject-detection-stmicroelectronics.pdf). За форумом ST, 216/266/313 мВт залежно від напруг — [ST Community](https://community.st.com/mems-sensors-48/what-is-the-power-consumption-of-vl53l5-36641)
- Бібліотеки: SparkFun VL53L5CX Arduino Library — [GitHub](https://github.com/sparkfun/SparkFun_VL53L5CX_Arduino_Library); посібник Adafruit — [Adafruit](https://learn.adafruit.com/adafruit-vl53l5cx-time-of-flight-distance-8x8-pixel-camera)

**BNO085 і компенсація нахилу**
- BNO08x: game rotation vector (акселерометр + гіроскоп, без магнітометра: roll/pitch прив'язані до гравітації, yaw дрейфує) і окремий звіт gravity, обидва до 400 Гц — [Luxonis: BNO08X](https://docs.luxonis.com/hardware/platform/sensors/imu/bno08x)
- При звітах 100 Гц і опитуванні кожні 50 мс дані часто «дивні», тож читати треба з постійною частотою — [SparkFun Community](https://community.sparkfun.com/t/strange-output-from-bno086-when-using-delay/62735)
- Посібник Adafruit BNO085 (звіти, підключення) — [Adafruit BNO085](https://learn.adafruit.com/adafruit-9-dof-orientation-imu-fusion-breakout-bno085)
- Даташит BNO080 (SH-2, звіти) — [BNO080 datasheet (SparkFun)](https://cdn.sparkfun.com/assets/b/e/e/7/4/BNO080.pdf)

**Підлога, перешкоди нижче рівня, сходи**
- ROS `depth_nav_tools`: висоту й орієнтацію сенсора оцінює RANSAC по глибині, а cliff detector за відомою позою знаходить «перешкоди нижче площини землі». Висоту й нахил сенсора треба знати — [depth_nav_tools (GitHub)](https://github.com/navrobot/depth_nav_tools); [ROS index](https://index.ros.org/r/depth_nav_tools/)
- Вісь висоти можна взяти з IMU або оцінити трекінгом площини землі (детектор сходів зі стерео та IMU) — [Harms et al., KIT, 2015](https://www.mrt.kit.edu/z/publ/download/harms/StairDetection/2015_Harms_StairDetection.pdf)
- Система має розв'язати проблему площини землі, щоб виявляти сходи вгору/вниз і перешкоди — [PMC4634443](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4634443/)
- Лише кут нахилу легко сплутати зі схилами/килимами як «порогами» — [USPTO 12632067](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12632067)
- GuideTouch: два VL53L5CX 8x8 на плечовому/шарфовому носінні, нахил 30° між ними (≈90° вертикального FoV), ESP32 зчитує кожні 0,1 с, «темпоральна фільтрація викидів». Для зросту 170 см виявляє об'єкти на рівні коліна (30 см) і голови (160 см) з 50 см, а на 1 м об'єкт ~4 см (має займати ~30 % зони). Батарея до 12 год, вартість ~100 USD, IMU немає, метод виявлення перепадів не описано. Точність розпізнавання вібропатернів у незрячих 93,7 % — [GuideTouch, arXiv 2601.13813](https://arxiv.org/html/2601.13813v2)
- Розміщення на взутті дає змогу виявляти «негативні перешкоди» (перепади, сходи, бордюри), які камера на грудях пропускає — [Preprints.org 202512.2022](https://www.preprints.org/manuscript/202512.2022/v1); [IJACSA 2026](https://thesai.org/Downloads/Volume17No11/Paper_23-An_IoT_Enabled_Wearable_Prototype.pdf)
- IMU фіксує зміни швидкості ходьби й нахил тіла — [Survey: From White Canes to Edge AI, arXiv 2611.00671](https://arxiv.org/pdf/2611.00671)
- Студентський прототип: тростина з VL53L4CX + ICM-20948 + вібромотори + п'єзо — [UIUC ECE 445](https://courses.physics.illinois.edu/ece445/getfile.asp?id=25811)

### Inferences
Рекомендований конвеєр на кадр (4x4 при 30–60 Гц для низької затримки або 8x8 при 15 Гц для деталізації):
1. **Валідація:** приймати статус 5; статус 6/9 приймати з вагою 0,5 або лише якщо підтверджено в ≥2 послідовних кадрах; 12 відкидати для країв; 255/0 трактувати як «немає цілі» (тобто «вільно далі за 4 м», а не помилка). Target order = Closest (для безпеки потрібна найближча ціль, а не найяскравіша).
2. **Sigma:** відносний поріг (наприклад, відкидати зону, якщо sigma перевищує медіану по кадру в k разів), а не абсолютний. Калібрувати на відомих цілях.
3. **Просторова обробка:** sharpener 7–14 % (налаштувати експериментально); медіана 3x3 по сусідах для 8x8.
4. **Компенсація нахилу:** для кожної зони (i,j) обчислити одиничний промінь у системі сенсора (кут ≈ ±FoV/2 по сітці), повернути кватерніоном game rotation vector BNO085 у світову систему, отримати висоту точки h = H_sensor + d·(r·ĝ). Зони з |h| < ~10–15 см вважати підлогою і не озвучувати як перешкоду. Зони з h > 0 (тулуб/голова) озвучувати як перешкоди.
5. **Перепад/сходи вниз:** для «нижніх» зон, які за геометрією мають бачити підлогу на очікуваній відстані d_floor = H/cos(θ), позначати як перепад, якщо d ≫ d_floor (наприклад, на понад 15–20 см глибше за підлогу) або статус «немає цілі». Підтверджувати N кадрів поспіль і подавати окремим, найпріоритетнішим звуком.
6. **Часове згладжування:** EMA/one-euro filter по відстані. Гістерезис для порогів зон тривоги (наприклад, увімкнення при 1,0 м, вимкнення при 1,2 м) і мінімальна тривалість стану, щоб уникнути «тремтіння» звуку.
7. **Висота сенсора H:** брати з налаштувань користувача (зріст × коефіцієнт місця кріплення) або оцінювати RANSAC-площиною підлоги, коли користувач стоїть рівно (як у depth_nav_tools).

### Gaps
- Не знайдено офіційної специфікації затримки BNO085 (SH-2 reference manual не відкрито).
- Немає числового рекомендованого порогу `range_sigma_mm` від ST.
- Немає опублікованої реалізації «VL53L5CX + IMU → виявлення сходів униз» на носимому пристрої. Наведений конвеєр є синтезом із робототехнічних підходів.
- Енергоспоживання VL53L5CX в autonomous-режимі з даташиту DS13754 не підтверджено цифрами.

## 6. Відкритий код: ToF → аудіо або depth → Web Audio

### Takeaway
Готового відкритого проєкту «VL53L5CX → соніфікація для незрячих» не знайдено. Найближчі аналоги: GuideTouch (VL53L5CX ×2 + ESP32, але вібрація), AcoustSee (Web Audio, панорамування за x, глибина через гучність і спектр), SoundSight (дослідницький застосунок для смартфона), дослідження Commère & Rouat, де порівнюються 5 мапінгів глибини. Бібліотеки (SparkFun ULD, arduino-audio-tools, ESP32-A2DP, Mozzi) покривають окремі блоки.

### Cited Findings
- AcoustSee: у Web Audio позиція передається стерео-панорамуванням за x-координатою bounding box, глибина — гучністю і спектральною складністю (статус проєкту не підтверджено) — [AcoustSee TO DO](https://mamware.github.io/acoustsee/docs/TO_DO.html)
- SoundSight: мобільний пристрій сенсорного заміщення, що соніфікує глибину та інші дані. Стовпці зображення → висота тону, гучність, панорама в часі — [SoundSight (Springer)](https://link.springer.com/article/10.1007/s12193-021-00376-w)
- Commère & Rouat порівнюють п'ять соніфікацій глибини на короткій дистанції для візуально-слухового заміщення — [arXiv 2304.05462](https://arxiv.org/abs/2304.05462)
- sonifyJS: Web Audio для озвучення RGB зображень, не глибини — [GitHub slowe/sonifyJS](https://github.com/slowe/sonifyJS)
- IMAGE Project (McGill): відкриті серверні компоненти і Chrome-розширення для аудіо-/гаптичного відтворення графіки — [IMAGE](https://image.a11y.mcgill.ca/)
- ArtEcho: веб-аудіо VR-музей для незрячих — [GitHub lanzhang76/artEcho](https://github.com/lanzhang76/artEcho)
- Schauerte et al. (KIT): система соніфікації на JavaScript у браузері (репозиторій не знайдено) — [KIT](https://publikationen.bibliothek.kit.edu/1000051010/92340548)
- Огляд мультимодальних інтерфейсів сенсорного заміщення — [J. Multimodal User Interfaces, 2018](https://link.springer.com/article/10.1007/s12193-018-0281-3)
- GuideTouch (VL53L5CX ×2 + ESP32, вібротактильний вихід) — [arXiv 2601.13813](https://arxiv.org/html/2601.13813)

### Inferences
- Потрібно складати конвеєр із блоків: SparkFun VL53L5CX lib (або ST ULD) + SparkFun/Adafruit BNO08x + arduino-audio-tools (I2S, генератори) на ESP32, а паралельно Web Audio-прототип на наявній Three.js-сторінці через WebSocket-JSON для швидкого підбору мапінгів.
- Мапінг у стилі SoundSight/AcoustSee (стовпець → панорама, відстань → висота тону/темп/гучність) добре лягає на сітку 4x4/8x8: 4 або 8 стовпців → 4/8 положень панорами (з урахуванням обмеженого стерео BC краще 3–5).

### Gaps
- Не знайдено коду, що поєднує VL53L5CX і звук (ні на GitHub, ні в статтях). Ліцензії та активність знайдених репозиторіїв не перевірялися.

---

### Підсумкова порівняльна таблиця шляхів аудіовиводу (за знайденими джерелами + оцінки)

| Шлях | Чип | Затримка (оцінка) | Стерео | Примітки |
|---|---|---|---|---|
| I2S → UDA1334A/PCM5102A → дротові навушники | ESP32 / S3 | одиниці–десятки мс (DMA-буфер) | так | найнижча затримка; PCM5102A потребує підсилювача для навушників |
| I2S → MAX98357A → динамік | ESP32 / S3 | одиниці–десятки мс | ні (моно) | 2,4 мА спокою, 3,2 Вт; для тривог |
| Внутрішній 8-біт DAC | лише ESP32 classic | мала | 2 канали | низька якість, GPIO25/26 |
| PDM + RC-фільтр | ESP32-S3 (I2S0) | мала | обмежено | дешево, 16 біт |
| A2DP → BT-навушники (Shokz) | лише ESP32 classic | ~100–250 мс | так | SBC, підключення до 40 с |
| LE Audio (LC3) | лише ESP32-S31 (preview) | невідомо | так | експериментально |
| Wi-Fi → телефон → Web Audio | будь-який | ~50–150 мс дротом, 200–300+ мс з BT | так (StereoPanner/HRTF) | вже є WebSocket-канал |
