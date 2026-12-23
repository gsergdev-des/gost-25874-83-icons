# Значки ГОСТ 25874-83 в SVG

Все **206 условных функциональных обозначений** из ГОСТ 25874-83 «Аппаратура радиоэлектронная, электронная и электротехническая. Условные функциональные обозначения». Каждый символ лежит в отдельном SVG-файле.

**[Открыть каталог с поиском](https://gsergdev-des.github.io/gost-25874-83-icons/)**

Это значки для лицевых панелей, схем управления и документации: питание, вход и выход, микрофоны, громкоговорители, магнитная запись, антенны, настройка, телевидение, фильтры.

![Символы 001–070](preview/001-070.png)

<details>
<summary>Символы 071–206</summary>

![Символы 071–140](preview/071-140.png)
![Символы 141–206](preview/141-206.png)

</details>

## Что внутри

| Путь | Что это |
| --- | --- |
| `svg/` | 206 файлов вида `021-gotovnost-k-vklyucheniyu-dezhurnyy-rezhim.svg`: номер по ГОСТу и название латиницей |
| `index.html` | Каталог с поиском по номеру и названию, размерами и примечаниями. Открывается [по ссылке](https://gsergdev-des.github.io/gost-25874-83-icons/) или из скачанного репозитория, без интернета |
| `preview/` | Картинки для этой страницы |

## Как нарисованы

- Поле каждого файла 75×75 мм, модуль a = 50 мм. Вспомогательной сетки в файлах нет (п. 2.3).
- Высота и ширина каждого знака совпадают с принятыми размерами с точностью до 0,5 мм.
- Толщина линий 2, 3 или 4 мм. Исключение: буквы К, З, С, Ж в символах 133–158, они мелкие и начерчены линией 1,1 мм.
- Знаки построены линиями и дугами, это не обводка скана. Буквы К, З, С, Ж тоже нарисованы линиями, шрифты не нужны.
- Цвет чёрный, фон прозрачный. Номер и название записаны в `<title>`.

## Как использовать

Масштабируйте значки пропорционально (п. 2.4). Для мелкого размера линии толщиной 2 мм можно утолстить: приложение 4 допускает до 4 мм. Общая толщина задана атрибутом `stroke-width` в теге `<g>`. В 46 файлах у отдельных линий есть ещё и своя толщина: у жирных черт и у букв. Проверьте после этого зазоры: между линиями должно оставаться не меньше полутора толщин.

Чтобы сменить цвет, замените в файле все `#000` на нужный.

## Где ГОСТ расходится сам с собой

В восьми символах размеры в тексте явно ошибочны, поэтому взяты размеры с чертежа:

| № | Символ | Что не так |
| --- | --- | --- |
| 023 | Переключатель каналов, программ | В тексте высота и ширина переставлены: на чертеже спицы под 120°, фигура шире, чем выше |
| 039 | Синхронизация | В тексте 0,8×1,8 — ширина 90 мм не помещается в поле 75 мм; по чертежу 0,47×1,08 |
| 075 | Настройка гетеродина, гетеродин | В тексте ширина 1,80 (90 мм) не помещается в поле 75 мм; по чертежу 1,08 |
| 100 | Поиск информации по времени | В тексте ширина 1,40; по чертежу 1,00 |
| 181 | Отсечка носителя | В тексте ширина 0,22; по чертежу 0,50 |
| 183 | Кварц | В тексте повторены размеры символа 182 (0,50×1,40); по чертежу 1,33×1,04 |
| 186 | Гудок | В тексте высота и ширина переставлены |
| 195 | Действие от исходной точки | В тексте ширина 1,99 (99,5 мм) не помещается в поле 75 мм; по чертежу 1,49 |

Ещё в 33 символах печатный чертёж заметно расходится с текстом. Здесь взяты размеры из текста, поэтому знаки немного отличаются от картинки в ГОСТе: 002, 010, 011, 018, 024, 030, 031, 052, 065, 070, 082, 083, 086, 090, 094, 095, 101, 104, 105, 107, 119, 169, 170, 171, 177, 182, 185, 191, 200, 203, 204, 205, 206. Размеры с чертежа указаны в каталоге.

## Список символов

<details>
<summary>Все 206 символов</summary>

| № | Символ |
| --- | --- |
| 001 | [Плюс, положительная полярность](svg/001-plyus-polozhitelnaya-polyarnost.svg) |
| 002 | [Минус, отрицательная полярность](svg/002-minus-otritsatelnaya-polyarnost.svg) |
| 003 | [Постоянный ток](svg/003-postoyannyy-tok.svg) |
| 004 | [Переменный ток](svg/004-peremennyy-tok.svg) |
| 005 | [Преобразователь переменного тока в постоянный](svg/005-preobrazovatel-peremennogo-toka.svg) |
| 006 | [Преобразователь постоянного тока в переменный](svg/006-preobrazovatel-postoyannogo-toka.svg) |
| 007 | [Источник постоянного напряжения, батарея, аккумулятор](svg/007-istochnik-postoyannogo-napryazheniya.svg) |
| 008 | [Зарядка аккумулятора](svg/008-zaryadka-akkumulyatora.svg) |
| 009 | [Полярность батареи](svg/009-polyarnost-batarei.svg) |
| 010 | [Корпус, шасси](svg/010-korpus-shassi.svg) |
| 011 | [Заземление, масса](svg/011-zazemlenie-massa.svg) |
| 012 | [Заземление защитное](svg/012-zazemlenie-zashchitnoe.svg) |
| 013 | [Опасное напряжение](svg/013-opasnoe-napryazhenie.svg) |
| 014 | [Прибор II класса защиты](svg/014-pribor-ii-klassa-zashchity.svg) |
| 015 | [Предохранитель](svg/015-predokhranitel.svg) |
| 016 | [Сигнальная лампа](svg/016-signalnaya-lampa.svg) |
| 017 | [Лампа освещения, подсветка](svg/017-lampa-osveshcheniya-podsvetka.svg) |
| 018 | [Включено](svg/018-vklyucheno.svg) |
| 019 | [Выключено](svg/019-vyklyucheno.svg) |
| 020 | [Включено/выключено, кнопочный переключатель с двумя фиксированными положениями](svg/020-vklyucheno-vyklyucheno-knopochnyy.svg) |
| 021 | [Готовность к включению, дежурный режим](svg/021-gotovnost-k-vklyucheniyu-dezhurnyy-rezhim.svg) |
| 022 | [Ножной переключатель, педаль](svg/022-nozhnoy-pereklyuchatel-pedal.svg) |
| 023 | [Переключатель каналов, программ](svg/023-pereklyuchatel-kanalov-programm.svg) |
| 024 | [Старт, пуск, приведение в действие](svg/024-start-pusk-privedenie-v-deystvie.svg) |
| 025 | [Быстрый пуск](svg/025-bystryy-pusk.svg) |
| 026 | [Остановка, блокировка](svg/026-ostanovka-blokirovka.svg) |
| 027 | [Быстрая остановка, стоп](svg/027-bystraya-ostanovka-stop.svg) |
| 028 | [Пауза, перерыв](svg/028-pauza-pereryv.svg) |
| 029 | [Эффект или действие в направлении к исходной точке, нормальный режим](svg/029-effekt-ili-deystvie-v-napravlenii.svg) |
| 030 | [Автоматическое управление](svg/030-avtomaticheskoe-upravlenie.svg) |
| 031 | [Ручное управление](svg/031-ruchnoe-upravlenie.svg) |
| 032 | [Дистанционное управление](svg/032-distantsionnoe-upravlenie.svg) |
| 033 | [Регулирование](svg/033-regulirovanie.svg) |
| 034 | [Регулирование высоких звуковых частот](svg/034-regulirovanie-vysokikh-zvukovykh-chastot.svg) |
| 035 | [Регулирование низких звуковых частот](svg/035-regulirovanie-nizkikh-zvukovykh-chastot.svg) |
| 036 | [Музыка](svg/036-muzyka.svg) |
| 037 | [Звук](svg/037-zvuk.svg) |
| 038 | [Баланс](svg/038-balans.svg) |
| 039 | [Синхронизация](svg/039-sinkhronizatsiya.svg) |
| 040 | [Фильтр (пропускание) высоких частот](svg/040-filtr-vysokikh-chastot.svg) |
| 041 | [Фильтр (пропускание) низких частот](svg/041-filtr-nizkikh-chastot.svg) |
| 042 | [Фильтр полосно-заградительный, режекторный](svg/042-filtr-polosno-zagraditelnyy-rezhektornyy.svg) |
| 043 | [Фильтр средних частот, полосовой](svg/043-filtr-srednikh-chastot-polosovoy.svg) |
| 044 | [Тюнер, радиоприемник](svg/044-tyuner-radiopriemnik.svg) |
| 045 | [Вход](svg/045-vkhod.svg) |
| 046 | [Выход](svg/046-vykhod.svg) |
| 047 | [Тонкомпенсация](svg/047-tonkompensatsiya.svg) |
| 048 | [Усилитель](svg/048-usilitel.svg) |
| 049 | [Часы, реле времени](svg/049-chasy-rele-vremeni.svg) |
| 050 | [Монофонический, моно](svg/050-monofonicheskiy-mono.svg) |
| 051 | [Стереофонический](svg/051-stereofonicheskiy.svg) |
| 052 | [Магнитофон](svg/052-magnitofon.svg) |
| 053 | [Стереофонический магнитофон](svg/053-stereofonicheskiy-magnitofon.svg) |
| 054 | [Головные телефоны](svg/054-golovnye-telefony.svg) |
| 055 | [Головные телефоны стереофонические](svg/055-golovnye-telefony-stereofonicheskie.svg) |
| 056 | [Головные телефоны с микрофоном](svg/056-golovnye-telefony-s-mikrofonom.svg) |
| 057 | [Микрофон](svg/057-mikrofon.svg) |
| 058 | [Микрофон стереофонический](svg/058-mikrofon-stereofonicheskiy.svg) |
| 059 | [Наушник](svg/059-naushnik.svg) |
| 060 | [Громкоговоритель](svg/060-gromkogovoritel.svg) |
| 061 | [Громкоговоритель/микрофон](svg/061-gromkogovoritel-mikrofon.svg) |
| 062 | [Ненаправленный микрофон](svg/062-nenapravlennyy-mikrofon.svg) |
| 063 | [Двусторонне-направленный микрофон](svg/063-dvustoronne-napravlennyy-mikrofon.svg) |
| 064 | [Односторонне-направленный или кардиоидный микрофон](svg/064-odnostoronne-napravlennyy-ili-kardioidnyy.svg) |
| 065 | [Радиотрансляционная линия](svg/065-radiotranslyatsionnaya-liniya.svg) |
| 066 | [Звукосниматель](svg/066-zvukosnimatel.svg) |
| 067 | [Стереофонический звукосниматель](svg/067-stereofonicheskiy-zvukosnimatel.svg) |
| 068 | [Звукосниматель с пьезоэлектрическим преобразователем, кристаллическим или керамическим](svg/068-zvukosnimatel-s-pezoelektricheskim.svg) |
| 069 | [Звукосниматель с динамическим, электро- и магнитодинамическим преобразователем](svg/069-zvukosnimatel-s-dinamicheskim-elektro.svg) |
| 070 | [Регулирование скорости](svg/070-regulirovanie-skorosti.svg) |
| 071 | [Антенна (общий символ)](svg/071-antenna.svg) |
| 072 | [Дипольная антенна](svg/072-dipolnaya-antenna.svg) |
| 073 | [Настройка](svg/073-nastroyka.svg) |
| 074 | [Автоматическая подстройка частоты](svg/074-avtomaticheskaya-podstroyka-chastoty.svg) |
| 075 | [Настройка гетеродина, гетеродин](svg/075-nastroyka-geterodina-geterodin.svg) |
| 076 | [Ослабление силы сигнала, прием местный и дальний](svg/076-oslablenie-sily-signala-priem-mestnyy.svg) |
| 077 | [Приглушение, бесшумная настройка](svg/077-priglushenie-besshumnaya-nastroyka.svg) |
| 078 | [Магнитная запись на ленте](svg/078-magnitnaya-zapis-na-lente.svg) |
| 079 | [Магнитная запись с наложением](svg/079-magnitnaya-zapis-s-nalozheniem.svg) |
| 080 | [Магнитное воспроизведение или считывание с ленты](svg/080-magnitnoe-vosproizvedenie-ili-schityvanie.svg) |
| 081 | [Стирание магнитной записи с ленты](svg/081-stiranie-magnitnoy-zapisi-s-lenty.svg) |
| 082 | [Контроль входной во время записи на магнитной ленте](svg/082-kontrol-vkhodnoy-vo-vremya-zapisi.svg) |
| 083 | [Контроль с ленты в процессе проведения магнитной записи](svg/083-kontrol-s-lenty-v-protsesse-provedeniya.svg) |
| 084 | [Контроль во время воспроизведения или считывания магнитной записи](svg/084-kontrol-vo-vremya-vosproizvedeniya.svg) |
| 085 | [Блокировка записи в магнитофоне](svg/085-blokirovka-zapisi-v-magnitofone.svg) |
| 086 | [Пауза записи при движущемся носителе](svg/086-pauza-zapisi-pri-dvizhushchemsya-nositele.svg) |
| 087 | [Отсечка](svg/087-otsechka.svg) |
| 088 | [Нормальный ход](svg/088-normalnyy-khod.svg) |
| 089 | [Быстрый ход, перемотка](svg/089-bystryy-khod-peremotka.svg) |
| 090 | [Откат, регулирование времени отката](svg/090-otkat-regulirovanie-vremeni-otkata.svg) |
| 091 | [Кольцевая запись, циклическая запись](svg/091-koltsevaya-zapis-tsiklicheskaya-zapis.svg) |
| 092 | [Кольцевое воспроизведение, циклическое воспроизведение](svg/092-koltsevoe-vosproizvedenie-tsiklicheskoe.svg) |
| 093 | [Импульсный маркер в магнитофоне](svg/093-impulsnyy-marker-v-magnitofone.svg) |
| 094 | [Автоматическая запись по меткам](svg/094-avtomaticheskaya-zapis-po-metkam.svg) |
| 095 | [Автоматическое воспроизведение по меткам](svg/095-avtomaticheskoe-vosproizvedenie-po-metkam.svg) |
| 096 | [Метка начала записи](svg/096-metka-nachala-zapisi.svg) |
| 097 | [Метка конца записи](svg/097-metka-kontsa-zapisi.svg) |
| 098 | [Поиск метки при воспроизведении](svg/098-poisk-metki-pri-vosproizvedenii.svg) |
| 099 | [Поиск метки при перемотке](svg/099-poisk-metki-pri-peremotke.svg) |
| 100 | [Поиск информации по времени](svg/100-poisk-informatsii-po-vremeni.svg) |
| 101 | [Автоматическое регулирование уровня записи](svg/101-avtomaticheskoe-regulirovanie-urovnya.svg) |
| 102 | [Шумопонижение](svg/102-shumoponizhenie.svg) |
| 103 | [Установка нуля](svg/103-ustanovka-nulya.svg) |
| 104 | [Переключатель дорожек](svg/104-pereklyuchatel-dorozhek.svg) |
| 105 | [Перенос сигнала](svg/105-perenos-signala.svg) |
| 106 | [Выброс](svg/106-vybros.svg) |
| 107 | [Регулирование тока подмагничивания](svg/107-regulirovanie-toka-podmagnichivaniya.svg) |
| 108 | [Телефон](svg/108-telefon.svg) |
| 109 | [Указание или корректировка](svg/109-ukazanie-ili-korrektirovka.svg) |
| 110 | [Продолжительность или конец текста](svg/110-prodolzhitelnost-ili-konets-teksta.svg) |
| 111 | [Телевидение, видео](svg/111-televidenie-video.svg) |
| 112 | [Цвет (квалифицирующий символ)](svg/112-tsvet.svg) |
| 113 | [Цветное телевидение](svg/113-tsvetnoe-televidenie.svg) |
| 114 | [Видеоконтрольное устройство (ВКУ)](svg/114-videokontrolnoe-ustroystvo.svg) |
| 115 | [Видеоконтрольное устройство цветного изображения](svg/115-videokontrolnoe-ustroystvo-tsvetnogo.svg) |
| 116 | [Телевизионный приемник (телевизор)](svg/116-televizionnyy-priemnik.svg) |
| 117 | [Телевизионный приемник цветного изображения](svg/117-televizionnyy-priemnik-tsvetnogo.svg) |
| 118 | [Фокусировка](svg/118-fokusirovka.svg) |
| 119 | [Яркость](svg/119-yarkost.svg) |
| 120 | [Контрастность](svg/120-kontrastnost.svg) |
| 121 | [Насыщенность цвета](svg/121-nasyshchennost-tsveta.svg) |
| 122 | [Четкость, различимость](svg/122-chetkost-razlichimost.svg) |
| 123 | [Цветовой тон](svg/123-tsvetovoy-ton.svg) |
| 124 | [Частота строк](svg/124-chastota-strok.svg) |
| 125 | [Частота кадров](svg/125-chastota-kadrov.svg) |
| 126 | [Смещение изображения по горизонтали, центровка по горизонтали](svg/126-smeshchenie-izobrazheniya-po-gorizontali.svg) |
| 127 | [Смещение изображения по вертикали, центровка по вертикали](svg/127-smeshchenie-izobrazheniya-po-vertikali.svg) |
| 128 | [Размер изображения по горизонтали](svg/128-razmer-izobrazheniya-po-gorizontali.svg) |
| 129 | [Размер изображения по вертикали](svg/129-razmer-izobrazheniya-po-vertikali.svg) |
| 130 | [Регулирование размера изображения](svg/130-regulirovanie-razmera-izobrazheniya.svg) |
| 131 | [Линейность по горизонтали](svg/131-lineynost-po-gorizontali.svg) |
| 132 | [Линейность по вертикали](svg/132-lineynost-po-vertikali.svg) |
| 133 | [Сведение красных и зеленых горизонтальных линий в правой части экрана](svg/133-svedenie-krasnykh-i-zelenykh.svg) |
| 134 | [Сведение красных и зеленых горизонтальных линий в левой части экрана](svg/134-svedenie-krasnykh-i-zelenykh.svg) |
| 135 | [Разнополярное сведение красных и зеленых горизонтальных линий в левой и правой частях экрана](svg/135-raznopolyarnoe-svedenie-krasnykh.svg) |
| 136 | [Однополярное сведение красных и зеленых горизонтальных линий в левой и правой частях экрана](svg/136-odnopolyarnoe-svedenie-krasnykh.svg) |
| 137 | [Сведение красных и зеленых горизонтальных линий в нижней части экрана](svg/137-svedenie-krasnykh-i-zelenykh.svg) |
| 138 | [Сведение красных и зеленых горизонтальных линий в верхней части экрана](svg/138-svedenie-krasnykh-i-zelenykh.svg) |
| 139 | [Разнополярное сведение красных и зеленых горизонтальных линий в нижней и верхней частях экрана](svg/139-raznopolyarnoe-svedenie-krasnykh.svg) |
| 140 | [Однополярное сведение красных и зеленых горизонтальных линий в нижней и верхней частях экрана](svg/140-odnopolyarnoe-svedenie-krasnykh.svg) |
| 141 | [Сведение красных и зеленых вертикальных линий в правой части экрана](svg/141-svedenie-krasnykh-i-zelenykh-vertikalnykh.svg) |
| 142 | [Сведение красных и зеленых вертикальных линий в левой части экрана](svg/142-svedenie-krasnykh-i-zelenykh-vertikalnykh.svg) |
| 143 | [Разнополярное сведение красных и зеленых вертикальных линий в левой и правой частях экрана](svg/143-raznopolyarnoe-svedenie-krasnykh.svg) |
| 144 | [Однополярное сведение красных и зеленых линий в левой и правой частях экрана](svg/144-odnopolyarnoe-svedenie-krasnykh.svg) |
| 145 | [Сведение красных и зеленых вертикальных линий в нижней части экрана](svg/145-svedenie-krasnykh-i-zelenykh-vertikalnykh.svg) |
| 146 | [Коррекция формы красных и зеленых вертикальных линий в нижней части экрана](svg/146-korrektsiya-formy-krasnykh-i-zelenykh.svg) |
| 147 | [Сведение красных и зеленых вертикальных линий в верхней части экрана](svg/147-svedenie-krasnykh-i-zelenykh-vertikalnykh.svg) |
| 148 | [Коррекция формы красных и зеленых вертикальных линий в верхней части экрана](svg/148-korrektsiya-formy-krasnykh-i-zelenykh.svg) |
| 149 | [Разнополярное сведение красных и зеленых вертикальных линий в нижней и верхней частях экрана](svg/149-raznopolyarnoe-svedenie-krasnykh.svg) |
| 150 | [Однополярное сведение красных и зеленых вертикальных линий в нижней и верхней частях экрана](svg/150-odnopolyarnoe-svedenie-krasnykh.svg) |
| 151 | [Разнополярное сведение синих и желтых горизонтальных линий в левой и правой частях](svg/151-raznopolyarnoe-svedenie-sinikh-i-zheltykh.svg) |
| 152 | [Однополярное сведение синих и желтых горизонтальных линий в левой и правой частях экрана](svg/152-odnopolyarnoe-svedenie-sinikh-i-zheltykh.svg) |
| 153 | [Сведение синих и желтых горизонтальных линий в нижней части экрана](svg/153-svedenie-sinikh-i-zheltykh-gorizontalnykh.svg) |
| 154 | [Сведение синих и желтых горизонтальных линий в верхней части экрана](svg/154-svedenie-sinikh-i-zheltykh-gorizontalnykh.svg) |
| 155 | [Разнополярное сведение синих и желтых горизонтальных линий в нижней и верхней частях экрана](svg/155-raznopolyarnoe-svedenie-sinikh-i-zheltykh.svg) |
| 156 | [Однополярное сведение синих и желтых горизонтальных линий в нижней и верхней частях экрана](svg/156-odnopolyarnoe-svedenie-sinikh-i-zheltykh.svg) |
| 157 | [Разнополярное сведение синих и желтых вертикальных линий в левой и правой частях экрана](svg/157-raznopolyarnoe-svedenie-sinikh-i-zheltykh.svg) |
| 158 | [Сведение синих и желтых вертикальных линий в центральной части экрана](svg/158-svedenie-sinikh-i-zheltykh-vertikalnykh.svg) |
| 159 | [Телеигра](svg/159-teleigra.svg) |
| 160 | [Видеодисковый проигрыватель](svg/160-videodiskovyy-proigryvatel.svg) |
| 161 | [Телевизионная камера](svg/161-televizionnaya-kamera.svg) |
| 162 | [Камера цветного телевидения](svg/162-kamera-tsvetnogo-televideniya.svg) |
| 163 | [Видеомагнитофон](svg/163-videomagnitofon.svg) |
| 164 | [Видеомагнитофон цветного изображения](svg/164-videomagnitofon-tsvetnogo-izobrazheniya.svg) |
| 165 | [Видеозапись](svg/165-videozapis.svg) |
| 166 | [Цветная видеозапись](svg/166-tsvetnaya-videozapis.svg) |
| 167 | [Воспроизведение видеозаписи](svg/167-vosproizvedenie-videozapisi.svg) |
| 168 | [Воспроизведение цветной видеозаписи](svg/168-vosproizvedenie-tsvetnoy-videozapisi.svg) |
| 169 | [Работа телевизионной передающей камеры в режиме передачи](svg/169-rabota-televizionnoy-peredayushchey.svg) |
| 170 | [Работа телевизионной передающей камеры в режиме контроля качества записи](svg/170-rabota-televizionnoy-peredayushchey.svg) |
| 171 | [Заправка магнитной ленты](svg/171-zapravka-magnitnoy-lenty.svg) |
| 172 | [Расправка магнитной ленты](svg/172-raspravka-magnitnoy-lenty.svg) |
| 173 | [Запись (регистрация) на носителе информации](svg/173-zapis-na-nositele-informatsii.svg) |
| 174 | [Воспроизведение записи с носителя информации](svg/174-vosproizvedenie-zapisi-s-nositelya.svg) |
| 175 | [Стирание записи с носителя информации](svg/175-stiranie-zapisi-s-nositelya-informatsii.svg) |
| 176 | [Контроль входных данных во время записи или регистрации на носителе информации](svg/176-kontrol-vkhodnykh-dannykh-vo-vremya.svg) |
| 177 | [Контроль входных данных после записи или регистрации их на носителе информации](svg/177-kontrol-vkhodnykh-dannykh-posle-zapisi.svg) |
| 178 | [Контроль входных данных во время их воспроизведения](svg/178-kontrol-vkhodnykh-dannykh-vo-vremya-ikh.svg) |
| 179 | [Блокировка записи](svg/179-blokirovka-zapisi.svg) |
| 180 | [Отметчик (маркер)](svg/180-otmetchik.svg) |
| 181 | [Отсечка носителя](svg/181-otsechka-nositelya.svg) |
| 182 | [Постоянный и переменный ток](svg/182-postoyannyy-i-peremennyy-tok.svg) |
| 183 | [Кварц](svg/183-kvarts.svg) |
| 184 | [Включено/выключено, кнопочный переключатель с одним фиксированным положением](svg/184-vklyucheno-vyklyucheno-knopochnyy.svg) |
| 185 | [Звонок](svg/185-zvonok.svg) |
| 186 | [Гудок](svg/186-gudok.svg) |
| 187 | [Вентилятор](svg/187-ventilyator.svg) |
| 188 | [Заземление бесшумное](svg/188-zazemlenie-besshumnoe.svg) |
| 189 | [Эквипотенциальность](svg/189-ekvipotentsialnost.svg) |
| 190 | [Выпрямитель (без указания типа)](svg/190-vypryamitel.svg) |
| 191 | [Трансформатор](svg/191-transformator.svg) |
| 192 | [Движение в одном направлении](svg/192-dvizhenie-v-odnom-napravlenii.svg) |
| 193 | [Движение в двух направлениях](svg/193-dvizhenie-v-dvukh-napravleniyakh.svg) |
| 194 | [Движение ограниченное в двух направлениях](svg/194-dvizhenie-ogranichennoe-v-dvukh.svg) |
| 195 | [Действие от исходной точки](svg/195-deystvie-ot-iskhodnoy-tochki.svg) |
| 196 | [Действие по направлению к исходной точке](svg/196-deystvie-po-napravleniyu-k-iskhodnoy.svg) |
| 197 | [Действие в двух направлениях от исходной точки](svg/197-deystvie-v-dvukh-napravleniyakh.svg) |
| 198 | [Последовательное действие от исходной точки и обратно](svg/198-posledovatelnoe-deystvie-ot-iskhodnoy.svg) |
| 199 | [Одновременное действие от исходной точки и обратно](svg/199-odnovremennoe-deystvie-ot-iskhodnoy.svg) |
| 200 | [Установка минимума](svg/200-ustanovka-minimuma.svg) |
| 201 | [Установка максимума](svg/201-ustanovka-maksimuma.svg) |
| 202 | [Антенна рамочная](svg/202-antenna-ramochnaya.svg) |
| 203 | [Режекторный, резонансный фильтр (волновая ловушка)](svg/203-rezhektornyy-rezonansnyy-filtr.svg) |
| 204 | [Фильтр полосно-заградительный с переменной полосой заграждения (полосой пропускания)](svg/204-filtr-polosno-zagraditelnyy-s-peremennoy.svg) |
| 205 | [Фильтр полосовой с переменной средней частотой](svg/205-filtr-polosovoy-s-peremennoy-sredney.svg) |
| 206 | [Фильтр полосовой с переменной полосой пропускания (селективная регулировка)](svg/206-filtr-polosovoy-s-peremennoy-polosoy.svg) |

</details>

## Оговорка

Это неофициальная отрисовка по скану стандарта. Для официальной документации сверяйтесь с текстом ГОСТа. Сам текст стандарта в репозиторий не входит.
