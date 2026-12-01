<!--
Бланк звіту до лабораторної роботи «DNS».
Скопіювати цей файл у власний публічний репозиторій звіту як README.md і заповнити.
Коментарі такого вигляду в GitHub не відображаються; видаляти їх не обов'язково.
Вивід команд вставляти текстом у блоки коду, а не знімками екрана.
Порожні поля не допускаються: якщо щось не вдалося, записати, що саме і чому.
-->

# Лабораторна робота. DNS

| Поле | Значення |
|---|---|
| ПІБ | Кузьменко Дмитро Ігорьович |
| Група | І.П.З. - 2.0.1 |
| Ідентифікатор (`sNN`) | s16 |
| Дата виконання | 30.11.26 - 01.12.26 |
| Середовище | GitHub Codespaces |
| Версія `dig` | DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu |

## Параметри варіанта

<!-- Переписати з картки stand/cards/sNN.md. -->

| Параметр | Значення |
|---|---|
| `$TTL`, с | 30 |
| TTL запису SOA, с | 120 |
| Поле `minimum` SOA, с | 60 |
| Псевдонім (CNAME на `www`) | `news` |
| Другий хост і його TTL, с | `canary`, 50 |
| Пріоритет MX | пріоритет 35, `mail` |
| Токен TXT | `"lab-token=4891e6f3"` |
| Ім'я для завдання 5 | `new-kdxvz.s16.lab` |

## Завдання 1. Складові URI

### 1.1. Розбір

<!-- Відсутню складову позначати «—». Порт за замовчуванням записувати з позначкою «(за замовч.)». -->

| № | scheme | userinfo | host | port | path | query | fragment |
|---|---|---|---|---|---|---|---|
| 1 | http | - | www.s16.lab | 80 (за замовч.) | /users/reports | page=42&id=uk | top |
| 2 | http | - | news.s16.lab | 80 | /reports/ | page=%D0%BA%D0%B8%D1%97%D0%B2 | - |
| 3 | http | user:pass | canary.s16.lab | 80 (за замовч.) | /users | - | comments |
| 4 | https | - | www.s16.lab | 9443 | /users/../reports | - | - |
| 5 | mailto | - | - | - | admin@s16.lab | subject=users | - |

| № | Ім'я, що запитується в DNS | Заголовок `Host` | Ціль запиту (request target) |
|---|---|---|---|
| 1 | www.s16.lab | www.s16.lab | /users/reports?page=42&id=uk#top |
| 2 | news.s16.lab | news.s16.lab:80 | /reports/?page=%D0%BA%D0%B8%D1%97%D0%B2 |
| 3 | canary.s16.lab | canary.s16.lab | /users#comments |
| 4 | www.s16.lab | www.s16.lab:9443 | /users/../reports |
| 5 | - | - | - |

Декодоване значення параметра URI 2:<br>?q=%D0%BA%D0%B8%D1%97%D0%B2
= «київ» в UTF-8. Застосовується до 
шляху, параметрів, фрагмента; не 
до хоста.

Чому URI 5 не має складової host, хоча містить символ `@`: <br>Компонент authority (у якому міститься host) має починатися з подвійного слеша (//), якого ми не бачимо в цій URI-адресі (за наявності // рядок host іде або одразу після нього, або після userinfo@). Щодо @: тут це звичайний символ у рядку path, не пов'язаний жодним чином із host.

### 1.2. Перевірка (після завдання 3)

<!-- Для URI 1–3: рядки запиту (починаються з ">") і тіло відповіді сервера. -->

```
URL 1: 'http://www.s16.lab/users/reports?page=42&id=uk#top'
> GET /users/reports?page=42&id=uk HTTP/1.1
> Host: www.s16.lab
> User-Agent: curl/8.5.0
> Accept: */*
> 
server: web-a
Host: www.s16.lab
request URI: /users/reports?page=42&id=uk
path: /users/reports
query: page=42&id=uk
client: 10.53.1.1

URL 2: 'http://www.s16.lab/users/reports?page=42&id=uk#top'
> GET /reports/?page=%D0%BA%D0%B8%D1%97%D0%B2 HTTP/1.1
> Host: news.s16.lab
> User-Agent: curl/8.5.0
> Accept: */*
> 
server: web-a
Host: news.s16.lab
request URI: /reports/?page=%D0%BA%D0%B8%D1%97%D0%B2
path: /reports/
query: page=%D0%BA%D0%B8%D1%97%D0%B2
client: 10.53.1.1

URL 3: 'http://user:pass@canary.s16.lab/users#comments'
> GET /users HTTP/1.1
> Host: canary.s16.lab
> Authorization: Basic dXNlcjpwYXNz
> User-Agent: curl/8.5.0
> Accept: */*
> 
server: web-b
Host: canary.s16.lab
request URI: /users
path: /users
query: 
client: 10.53.1.1
```

Значення заголовка `Authorization` і результат декодування:

```
echo dXNlcjpwYXNz | base64 -d
user:pass
```

URI 4: етап, на якому запит не вдається (пошук імені / TCP / TLS), і рядки виводу, що це підтверджують:

```
збій стався на етапі встановлення TCP-з'єднання:<br>* Trying 10.53.0.80:9443...<br>* connect to 10.53.0.80 port 9443 from 10.53.1.1 port 59208 failed: Connection refused<br>curl: (7) Failed to connect to www.s16.lab port 9443 after 1 ms: Couldn't connect to server<br>(Клієнт надіслав TCP SYN-пакет на порт 9443 сервера 10.53.0.80, але сервер відхилив підключення пакетом TCP RST — Connection refused, оскільки на порту 9443 не запущено жодного сервісу).<br>До етапу TLS справа не дійшла, оскільки з'єднання не було встановлено.
```

| Запит | `request URI`, отриманий сервером | `path`, отриманий сервером |
|---|---|---|
| звичайний | /reports | /reports |
| `--path-as-is` | /users/../reports | /reports |

Розбіжності між URI та тим, що отримав сервер, і їх пояснення:
Фрагменти (#top, #comments): повністю відсутні в запитах на сервер, оскільки обробляються виключно клієнтом (браузером або curl) локально і ніколи не передаються по мережі.<br><br>
Нормалізація шляху (/users/../reports): у звичайному запиті curl сам скоротив сегмент .. ще до відправки (GET /reports), а з параметром --path-as-is відправив шлях без змін (request URI: /users/../reports), проте вебсервер (nginx) все одно нормалізував його під час обробки до path: /reports.<br><br>
Інші компоненти URI: схема (http://) та стандартний порт (:80) не включаються до request URI, ім'я хоста виноситься в окремий заголовок Host, а облікові дані (user:pass@) передаються у заголовку Authorization: Basic ...

## Завдання 2. Проходження ієрархії вручну

```
#Request 1
root@ns-s16:/# dig @10.53.0.2 ns.s16.lab A +norec

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.2 ns.s16.lab A +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 61052
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 2d8898917b618a54010000006b0d5bbb64a6669838f175de (good)
;; QUESTION SECTION:
;ns.s16.lab.                    IN      A

;; AUTHORITY SECTION:
lab.                    172800  IN      NS      ns1.nic.lab.

;; ADDITIONAL SECTION:
ns1.nic.lab.            172800  IN      A       10.53.0.3

;; Query time: 79 msec
;; SERVER: 10.53.0.2#53(10.53.0.2) (UDP)
;; WHEN: Mon Nov 30 11:19:23 UTC 2026
;; MSG SIZE  rcvd: 111


#Request 2
root@ns-s16:/# dig @10.53.0.3 ns.s16.lab A +norec

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.3 ns.s16.lab A +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 54063
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: e6afb485238ed7a6010000006b0d5ccc412b951c31cc05d0 (good)
;; QUESTION SECTION:
;ns.s16.lab.                    IN      A

;; AUTHORITY SECTION:
s16.lab.                3600    IN      NS      ns.s16.lab.

;; ADDITIONAL SECTION:
ns.s16.lab.             3600    IN      A       10.53.1.1

;; Query time: 80 msec
;; SERVER: 10.53.0.3#53(10.53.0.3) (UDP)
;; WHEN: Mon Nov 30 11:23:56 UTC 2026
;; MSG SIZE  rcvd: 97


#Request 3
root@ns-s16:/# dig @10.53.1.1 ns.s16.lab A +norec

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 ns.s16.lab A +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 52111
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 2a94ff62f5198d22010000006b0d5d01811e8bea0f5f25f6 (good)
;; QUESTION SECTION:
;ns.s16.lab.                    IN      A

;; ANSWER SECTION:
ns.s16.lab.             30      IN      A       10.53.1.1

;; AUTHORITY SECTION:
s16.lab.                30      IN      NS      ns.s16.lab.

;; Query time: 1 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Mon Nov 30 11:24:49 UTC 2026
;; MSG SIZE  rcvd: 97
```

| Сервер | status | flags | ANSWER | AUTHORITY | ADDITIONAL |
|---|---|---|---|---|---|
| 10.53.0.2 | NOERROR | qr | 0 | 1 | 2 |
| 10.53.0.3 | NOERROR | qr | 0 | 1 | 2 |
| 10.53.1.1 | NOERROR | qr aa | 1 | 1 | 1 |

Вивід `dig ns.sNN.lab A +trace`:

```
root@ns-s16:/# dig ns.s16.lab A +trace

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> ns.s16.lab A +trace
;; global options: +cmd
.                       80818   IN      NS      a.root-servers.net.
;; Received 59 bytes from 10.53.0.53#53(10.53.0.53) in 0 ms

lab.                    172800  IN      NS      ns1.nic.lab.
;; Received 111 bytes from 10.53.0.2#53(a.root-servers.net) in 79 ms

s16.lab.                3600    IN      NS      ns.s16.lab.
;; Received 97 bytes from 10.53.0.3#53(ns1.nic.lab) in 40 ms

ns.s16.lab.             30      IN      A       10.53.1.1
s16.lab.                30      IN      NS      ns.s16.lab.
;; Received 97 bytes from 10.53.1.1#53(ns.s16.lab) in 0 ms
```

| Запит | TTL запису NS | Прапорець `aa` | Секція, у якій міститься NS |
|---|---|---|---|
| `dig @10.53.0.3 s16.lab NS +norec` | 3600 | ні | AUTHORITY |
| `dig @10.53.1.1 s16.lab NS +norec` | 30 | так | AUTHORITY |

1. Які відповіді є відсиланнями і за якими ознаками це визначено?
Відсиланнями (referrals) є відповіді від кореневого сервера 10.53.0.2 та TLD-сервера 10.53.0.3. Ознаки:
ANSWER: 0 — відсутня пряма відповідь на запит.
AUTHORITY: 1 — сервер вказує NS-сервер дочірньої зони для наступного кроку.
Відсутній прапорець aa (лише qr) — сервери не є авторитетними для зони s16.lab.
Статус NOERROR — помилки немає, це штатне перенаправлення (делегування).

2. Для чого у відповіді TLD присутній запис у секції ADDITIONAL і що сталося б, якби його не було?
У секції ADDITIONAL (значення 2) міститься glue-запис (A-запис) з IP-адресою 10.53.1.1 для ns.s16.lab. Він потрібен, оскільки ім'я цього NS-сервера знаходиться всередині зони s16.lab, яку він сам обслуговує. Без нього виникла б циклічна залежність: щоб дізнатися IP-адресу ns.s16.lab, резолвер мусив би звернутися до самого ns.s16.lab, і резолвінг зупинився б.

3. Яка з двох копій запису NS є авторитативною і чому?
Авторитативною є копія від сервера 10.53.1.1 (dig @10.53.1.1 s16.lab NS +norec):
Прапорець aa: так — сервер зберігає оригінальний файл зони s16.lab (TLD-сервер 10.53.0.3 має aa: ні, бо зберігає лише делегуючу копію).
TTL 30 — це актуальне значення, задане адміністратором зони s16.lab (на відміну від 3600 на TLD-сервері, що є лише часом кешування делегування).

## Завдання 3. Заповнення власної зони

Вивід `zone-reload`:

```
root@ns-s16:/# zone-reload
zone s16.lab/IN: loaded serial 2026113001
OK
zone reload queued
```

<!-- Шість запитів до 10.53.1.1 з +norec, по одному на кожен рядок таблиці картки. -->

| Запис | status | Прапорець `aa` | Значення в ANSWER | TTL | Відповідає картці (так/ні) |
|---|---|---|---|---|---|
| `www` A | NOERROR | так | 10.53.0.80 | 30 | так |
| псевдонім CNAME | NOERROR | так | www.s16.lab. | 30 | так |
| `mail` A | NOERROR | так | 10.53.0.80 | 30 | так |
| `@` MX | NOERROR | так | 35 mail.s16.lab. | 30 | так |
| `@` TXT | NOERROR | так | "lab-token=4891e6f3" | 30 | так |
| другий хост A | NOERROR | так | 10.53.0.81 | 50 | так |

Порівняння відповідей резолвера та власного сервера:

```
dig news.s16.lab +noall +comments +answer +authority +additional
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 41854
;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; ANSWER SECTION:
news.s16.lab.           30      IN      CNAME   www.s16.lab.
www.s16.lab.            30      IN      A       10.53.0.80

dig @10.53.1.1 news.s16.lab +norec +noall +comments +answer +authority +additional
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 23449
;; flags: qr aa; QUERY: 1, ANSWER: 2, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 3a112d0c759ad23f010000006b0d9626b1ec84eba7389c23 (good)
;; ANSWER SECTION:
news.s16.lab.           30      IN      CNAME   www.s16.lab.
www.s16.lab.            30      IN      A       10.53.0.80

;; AUTHORITY SECTION:
s16.lab.                30      IN      NS      ns.s16.lab.

;; ADDITIONAL SECTION:
ns.s16.lab.             30      IN      A       10.53.1.1

dig s16.lab MX +noall +comments +answer +authority +additional
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 3169
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; ANSWER SECTION:
s16.lab.                30      IN      MX      35 mail.s16.lab.

# dig @10.53.1.1 s16.lab MX +norec +noall +comments +answer +authority 
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 10177
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 3

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: d3fd99860493360f010000006b0d99f798873b3c090afc1c (good)
;; ANSWER SECTION:
s16.lab.                30      IN      MX      35 mail.s16.lab.

;; AUTHORITY SECTION:
s16.lab.                30      IN      NS      ns.s16.lab.
```

| Запит | flags | ANSWER (кількість, типи) | AUTHORITY (кількість, типи) | ADDITIONAL (кількість, типи) | TTL |
|---|---|---|---|---|---|
| псевдонім через resolver-a | qr rd ra | 2 (CNAME, A) | 0 | 0 | 30 |
| псевдонім через 10.53.1.1 | qr aa | 2 (CNAME, A) | 1 (NS) | 1 (A) | 30 |
| MX через resolver-a | qr rd ra | 1 (MX) | 0 | 0 | 30 |
| MX через 10.53.1.1 | qr aa | 1 (MX) | 1 (NS) | 2 (А) | 30 |

Пояснення відмінностей:

Повідомлення `zone-check` після тимчасового додавання `@ IN CNAME www`:

```
zone-check
dns_master_load: /lab/zone/s16.lab.zone:21: s16.lab: CNAME and other data
zone s16.lab/IN: loading from master file /lab/zone/s16.lab.zone failed: CNAME and other data
zone s16.lab/IN: not loaded due to errors.
```

1. Який TTL має кожен запис зони і звідки це значення взято?<br>Записи www (A), news (CNAME), mail (A), @ (MX) та @ (TXT) мають TTL 30 секунд. Це значення за замовчуванням для всієї зони, задане директивою $TTL 30 на початку файлу зони (/lab/zone/s16.lab.zone). Оскільки в картці варіанта для цих записів не вимагалося вказувати окремий час життя, DNS-сервер автоматично застосував до них глобальне значення $TTL.

Запис canary (A) має TTL 50 секунд. Це індивідуальне значення, вказане явно в самому рядку ресурсного запису (canary 50 IN A 10.53.0.81) згідно з умовою картки. Явно заданий TTL має вищий пріоритет і перевизначає стандартне значення $TTL 30 для конкретного запису.

2. Скільки записів містить секція ANSWER у відповіді на запит псевдоніма і чому?<br>Секція ANSWER у відповіді на запит псевдоніма (news.s16.lab) містить 2 записи (CNAME та A). Браузеру або програмі для підключення до сайту в кінцевому підсумку потрібна саме IP-адреса («номер телефону»), бо мережа передає пакети за IP-адресами, а не за словами. Тому DNS-сервер не обмежується підказкою «шукай на www.s16.lab», а одразу додає до неї ще й готову IP-адресу 10.53.0.80.

3. Чому запис CNAME неможливо розмістити для імені `@`?<br>Запис CNAME неможливо розмістити для кореневого імені зони @, оскільки за стандартами DNS псевдонім (CNAME) не може співіснувати з будь-якими іншими ресурсними записами для того самого імені (правило «CNAME and other data»). Оскільки корінь зони @ уже містить обов'язкові службові записи SOA та NS (а також може містити MX чи TXT), додавання CNAME спричиняє конфлікт і блокує завантаження зони DNS-сервером. Щоб прив'язати кореневий домен до сервера, замість CNAME використовують запис A. 

## Завдання 4. TTL і видимість змін

Два запити з інтервалом 5 с:

```
dig www.s16.lab +noall +answer
www.s16.lab.            30      IN      A       10.53.0.80

dig www.s16.lab +noall +answer
www.s16.lab.            25      IN      A       10.53.0.80
```

**Прогноз** (записати до вимірювання). Формула часу появи нової адреси через залишок R, найбільша можлива затримка:<br>Формула часу появи нової адреси через залишок R: `t(появи) >= R (секунд)`. Рекурсивний резолвер повертатиме стару закешовану IP-адресу (10.53.0.80), доки не спливе залишковий час життя запису в кеші (25 секунд в останньому запиті).
Найбільша можлива затримка (tmax): tmax = TTL = 30с. Максимальна затримка дорівнює повному початковому значенню TTL запису

Перевірка, що сервер до `zone-reload` повертає стару адресу:

```
dig @10.53.1.1 www.s16.lab +norec +short
10.53.0.80
```

Залишок R і час (крок 4), час `zone-reload` (крок 5), перевірка на сервері (крок 6):

```
date +%T; dig www.s16.lab +noall +answer
10:31:57
www.s16.lab.            30      IN      A       10.53.0.80

zone-reload; date +%T
zone s16.lab/IN: loaded serial 2026113006
OK
zone reload queued
10:32:01

dig @10.53.1.1 www.s16.lab +norec +short
10.53.0.81
```

Очікуваний час появи нової адреси (підставити R у формулу):<br>T(очік) = T(фікс) + R = 10:31:57 + 30 с = 10:32:01 + 26 с = 10:32:27

Вивід циклу спостереження (перші два рядки, два останні рядки зі старою адресою, рядок з новою адресою):

```
while true; do echo "$(date +%T) $(dig +short www.s16.lab)"; sleep 2; done
10:32:13 10.53.0.80
10:32:16 10.53.0.80
10:32:18 10.53.0.80
10:32:20 10.53.0.80
10:32:22 10.53.0.80
10:32:24 10.53.0.80
10:32:26 10.53.0.80
10:32:28 10.53.0.81
```

Рядок `server:` з відповіді `curl`: server: web-b

| Час зміни | Очікуваний час | Спостережений час | Виміряна затримка, с | Прогноз, с |
|---|---|---|---|---|
| 10:32:01 | 10:32:27 | 10:32:28 | 27 | 26 |

1. Чим пояснюється розбіжність між прогнозом і виміряним значенням? <br>команда виконувала запити до резолвера з інтервалом `sleep 2`, Оскільки запис у кеші сплив о `10:32:27`, цикл фізично зафіксував оновлення лише на наступній перевірці о `10:32:28`.

2. Якою була б найбільша можлива затримка для цього запису і за яких умов?<br>Найбільша можлива затримка дорівнює повному значенню `TTL = 30 с`. За умови, якщо рекурсивний резолвер щойно закешував старий запис зі свіжим таймером `R = 30 с`, і одразу в ту саму секунду на авторитетному сервері буде виконано зміну адреси.

3. Як слід діяти, щоб перенести сервіс на нову адресу, якщо TTL запису становить 86 400 с?<br>Варіант 1: мінімум за 24 години до міграції зміншити TTL до прийнятного мінімуму та зробити `zone-reload`.<br>Дочекатися спливання старого TTL (`86400 с`)<br>Виконати саму міграцію: змінити IP-адресу в DNS-зоні на нову (збільшивши Serial) і перезавантажити зону — тепер перемикання клієнтів відбудеться протягом кількох хвилин замість доби.<br>Після стабільної роботи нового сервера повернути значення TTL назад на 86400 с, щоб зменшити навантаження на авторитетні DNS-сервери.

## Завдання 5. Негативне кешування

**Прогноз** (записати до вимірювання). Формула за RFC 2308 і розраховане значення: T(neg) = min(60, 60) = 60 с

Перевірка, що сервер до `zone-reload` повертає `NXDOMAIN`:

```
dig @10.53.1.1 new-kdxvz.s16.lab +norec

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 new-kdxvz.s16.lab +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 38744
;; flags: qr aa; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 619f9d7bda308d66010000006b0ea83a3c51174ff10bcbb7 (good)
;; QUESTION SECTION:
;new-kdxvz.s16.lab.             IN      A

;; AUTHORITY SECTION:
s16.lab.                60      IN      SOA     ns.s16.lab. admin.s16.lab. 2026113006 3600 600 86400 60

;; Query time: 0 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Tue Dec 01 10:58:02 UTC 2026
;; MSG SIZE  rcvd: 119
```

Запит через resolver-a (крок 3), час `zone-reload` (крок 4), перевірка на сервері (крок 5):

```
date +%T; dig new-kdxvz.s16.lab
11:01:53
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 11614
;; AUTHORITY SECTION:
s16.lab.                60      IN      SOA     ns.s16.lab. admin.s16.lab. 2026113006 3600 600 86400 60

zone-reload; date +%T
zone s16.lab/IN: loaded serial 2026113007
OK
zone reload queued
11:01:57

dig @10.53.1.1 new-kdxvz.s16.lab +norec +short
10.53.0.80
```

Вивід циклу спостереження (перші два рядки, останній рядок з `NXDOMAIN`, перший рядок з `NOERROR`):

```
while true; do echo "$(date +%T) $(dig new-kdxvz.s16.lab +noall +comments | grep -o 'status: [A-Z]*')"; sleep 2; done
11:02:06 status: NXDOMAIN
11:02:08 status: NXDOMAIN
...
11:02:53 status: NXDOMAIN
11:02:55 status: NOERROR
```

| Негативну відповідь закешовано | Запис створено | Ім'я резолвиться через resolver-a | Виміряно, с | Прогноз, с |
|---|---|---|---|---|
| 11:01:53 | 11:01:57 | 11:02:55 | 62 (від закешування) / 58 (від створення) | 60 (від закешування) / 56 (від створення) |

<!-- Якщо завдання повторювалося з іншим ім'ям (new2-…), зазначити це й причину. -->

1. Чому тривалість негативного кешування визначається записом SOA, а не записом, який запитували?<br>Тому що запитуваного запису фізично немає (сервер відповідає NXDOMAIN — «імені не існує»). Раз немає самого запису, то немає і його власного TTL.

2. Чи збігається TTL запису SOA в секції AUTHORITY з TTL запису SOA у файлі зони? Поясніть.<br>В моєму випадку — так. Коли сервер відповідає «такого імені немає», у секції AUTHORITY він ставить менше з двох чисел: або TTL самого запису SOA, або останнє число з дужок запису SOA (поле minimum).

3. Скрипт розгортання перевіряє ім'я сервісу до створення запису, а потім одразу після. Що він побачить і як це виправити?<br>Після першої перевірки резолвер запам'ятає, що такого імені немає (NXDOMAIN), і триматиме цю відповідь у кеші всі 60 секунд. Тому при другій перевірці одразу після створення запису скрипт усе одно отримуватиме помилку NXDOMAIN. Спосіб виправлення: додати цикл очікування доки не буде status `NOERROR`.

## Завдання 6. Затримка пошуку імені

**Прогноз** (записати до вимірювання). До яких серверів звернеться resolver-a:

| Ім'я | Перший запит | Повторний запит |
|---|---|---|
| A: нове ім'я у власній зоні | Авторитетний сервер зони s16.lab (10.53.1.1) | Жодного (відповідь із кешу резолвера) |
| B: нове ім'я в зоні `lab.` | Сервер зони lab. | Жодного (негативний кеш NXDOMAIN резолвера) |
| C: ім'я в неіснуючому TLD | Кореневий сервер (.) | Жодного (негативний кеш NXDOMAIN резолвера) |
| D: `www.sNN.lab` після перезапуску резолвера | Кореневий (.) → сервер зони lab. → авторитетний сервер s16.lab (10.53.1.1) | Жодного (відповідь із кешу резолвера) |

Вивід вимірювань:

```
A=y$RANDOM.s16.lab; dig $A | grep 'Query time'; dig $A | grep 'Query time'
;; Query time: 404 msec
;; Query time: 0 msec

B=x$RANDOM.lab; dig $B | grep 'Query time'; dig $B | grep 'Query time'
;; Query time: 40 msec
;; Query time: 0 msec

C=x$RANDOM.zz$RANDOM; dig $C | grep 'Query time'; dig $C | grep 'Query time'
;; Query time: 80 msec
;; Query time: 0 msec

dig www.s16.lab | grep 'Query time'; dig www.s16.lab | grep 'Query time'
;; Query time: 401 msec
;; Query time: 0 msec

root@ns-s16:/# curl -so /dev/null -w '%{time_namelookup}\n' http://www.s16.lab/
0.402679
```

| Ім'я | Перший запит, мс | Повторний, мс | Сервери, до яких звернувся резолвер (за журналами) |
|---|---|---|---|
| A | 404 | 0 | tld (10.53.0.3) → s16 (10.53.1.1)|
| B | 40 | 0 | tld (10.53.0.3) |
| C | 80 | 0 | root (10.53.0.2) |
| D | 401 | 0 | root (10.53.0.2) → tld (10.53.0.3) → s16 (10.53.1.1) |

Значення `time_namelookup` з `curl` після перезапуску резолвера: `0.402679`

Фрагменти журналів запитів root, TLD і власного сервера для рядка D:

```
$ docker compose -f stand/compose.yaml exec root tail /var/log/named/queries.log
01-Dec-2026 16:21:36.299 client @0x7b2528002f38 10.53.0.53#48172 (a.root-servers.net): query: a.root-servers.net IN A -E(0)DC (10.53.0.2)
01-Dec-2026 16:21:36.379 client @0x7b253806ac88 10.53.0.53#19868 (www.s16.lab): query: www.s16.lab IN A -E(0)DC (10.53.0.2)
01-Dec-2026 16:21:36.379 client @0x7b2528002f38 10.53.0.53#13568 (www.s16.lab): query: www.s16.lab IN AAAA -E(0)DC (10.53.0.2)
01-Dec-2026 16:23:46.632 client @0x7b253806ac88 10.53.0.53#53876 (.): query: . IN NS -E(0)DC (10.53.0.2)
01-Dec-2026 16:23:46.712 client @0x7b253806ac88 10.53.0.53#23938 (a.root-servers.net): query: a.root-servers.net IN A -E(0)DC (10.53.0.2)
01-Dec-2026 16:23:46.792 client @0x7b253806ac88 10.53.0.53#41778 (www.s16.lab): query: www.s16.lab IN A -E(0)DC (10.53.0.2)
01-Dec-2026 16:24:00.842 client @0x7b2528002f38 10.53.0.53#41048 (.): query: . IN NS -E(0)DC (10.53.0.2)
01-Dec-2026 16:24:00.923 client @0x7b253806ac88 10.53.0.53#26719 (a.root-servers.net): query: a.root-servers.net IN A -E(0)DC (10.53.0.2)
01-Dec-2026 16:24:01.003 client @0x7b2528002f38 10.53.0.53#32490 (www.s16.lab): query: www.s16.lab IN AAAA -E(0)DC (10.53.0.2)
01-Dec-2026 16:24:01.003 client @0x7b253806ac88 10.53.0.53#23842 (www.s16.lab): query: www.s16.lab IN A -E(0)DC (10.53.0.2)

$ docker compose -f stand/compose.yaml exec tld tail /var/log/named/queries.log
01-Dec-2026 10:00:31.165 client @0x72eb48004488 10.53.0.53#23387 (www.s16.lab): query: www.s16.lab IN A -E(0)DC (10.53.0.3)
01-Dec-2026 11:01:53.160 client @0x72eb48004488 10.53.0.53#46126 (new-kdxvz.s16.lab): query: new-kdxvz.s16.lab IN A -E(0)DC (10.53.0.3)
01-Dec-2026 16:03:04.434 client @0x77148c001f78 10.53.0.53#54818 (y18888.s16.lab): query: y18888.s16.lab IN A -E(0)DC (10.53.0.3)
01-Dec-2026 16:04:08.053 client @0x77148c001f78 10.53.0.53#31621 (x12794.lab): query: x12794.lab IN A -E(0)DC (10.53.0.3)
01-Dec-2026 16:21:19.866 client @0x77148806b208 10.53.0.53#58694 (www.sNN.lab): query: www.sNN.lab IN A -E(0)DC (10.53.0.3)
01-Dec-2026 16:21:36.500 client @0x77148806b208 10.53.0.53#7417 (www.s16.lab): query: www.s16.lab IN A -E(0)DC (10.53.0.3)
01-Dec-2026 16:21:36.500 client @0x771489293bc8 10.53.0.53#60264 (www.s16.lab): query: www.s16.lab IN AAAA -E(0)DC (10.53.0.3)
01-Dec-2026 16:23:46.913 client @0x771489293bc8 10.53.0.53#14332 (www.s16.lab): query: www.s16.lab IN A -E(0)DC (10.53.0.3)
01-Dec-2026 16:24:01.124 client @0x771489293bc8 10.53.0.53#12620 (www.s16.lab): query: www.s16.lab IN A -E(0)DC (10.53.0.3)
01-Dec-2026 16:24:01.124 client @0x77148806b208 10.53.0.53#44978 (www.s16.lab): query: www.s16.lab IN AAAA -E(0)DC (10.53.0.3)

root@ns-s16:/# querylog
01-Dec-2026 10:58:02.565 client @0x749438004488 10.53.1.1#33438 (new-kdxvz.s16.lab): query: new-kdxvz.s16.lab IN A -E(0)K (10.53.1.1)
01-Dec-2026 11:01:53.201 client @0x749438004488 10.53.0.53#26194 (new-kdxvz.s16.lab): query: new-kdxvz.s16.lab IN A -E(0)DC (10.53.1.1)
01-Dec-2026 11:02:02.275 client @0x749438004488 10.53.1.1#48618 (new-kdxvz.s16.lab): query: new-kdxvz.s16.lab IN A -E(0)K (10.53.1.1)
01-Dec-2026 11:02:55.403 client @0x74943c06ac88 10.53.0.53#18426 (new-kdxvz.s16.lab): query: new-kdxvz.s16.lab IN A -E(0)DC (10.53.1.1)
01-Dec-2026 16:03:04.475 client @0x7a210c06ac88 10.53.0.53#26358 (y18888.s16.lab): query: y18888.s16.lab IN A -E(0)DC (10.53.1.1)
01-Dec-2026 16:21:36.540 client @0x7a210c06ac88 10.53.0.53#57068 (www.s16.lab): query: www.s16.lab IN A -E(0)DC (10.53.1.1)
01-Dec-2026 16:21:36.540 client @0x7a2104004488 10.53.0.53#24353 (www.s16.lab): query: www.s16.lab IN AAAA -E(0)DC (10.53.1.1)
01-Dec-2026 16:23:46.953 client @0x7a2104004488 10.53.0.53#61375 (www.s16.lab): query: www.s16.lab IN A -E(0)DC (10.53.1.1)
01-Dec-2026 16:24:01.164 client @0x7a210c06ac88 10.53.0.53#47047 (www.s16.lab): query: www.s16.lab IN A -E(0)DC (10.53.1.1)
01-Dec-2026 16:24:01.164 client @0x7a2104004488 10.53.0.53#37829 (www.s16.lab): query: www.s16.lab IN AAAA -E(0)DC (10.53.1.1)
```

1. Яку затримку вносить кожен із серверів root, TLD і власний сервер? Покажіть, з яких рядків таблиці це випливає.<br>Сервер TLD - 40 mls. Це видно з пункту B для неіснуючого імені в зоні lab., де запит обробив лише сервер tld.<br>Кореневий сервер (root): 80 mls. Випливає з пукнту C для вигаданого TLD, де відповідь повернув безпосередньо root.<br>Власний авторитетний сервер (s16): 404 секунди, вивід з пункту А.<br>Для рядка D кеш був "холодний", що склав 401 mls. - оскільки резолвер без кешу послідовно пройшов повний ланцюжок ієрархії.

2. Чому в рядку A перший запит не проходить через root і TLD, хоча ім'я нове?<br>Система DNS кешує не лише кінцеві A-записи хостів, а й проміжні записи делегування (NS) разом з адресами серверів імен (glue-записами), отримані під час попередніх запитів. Оскільки інформація про сервери кореневої зони (.) та зони lab. залишалася актуальною в кеші резолвера (їхній TTL ще не сплив), для нового імені третього рівня в зоні s16.lab резолвер не звертався до кореня (root), а одразу розпочав пошук із нижчого закешованого рівня (tld → s16).

3. Вебсторінка завантажує ресурси з п'яти різних доменів. Як це впливає на час першого відкриття сторінки?<br>Під час першого відкриття сторінки браузер змушений виконати 5 окремих процедур розв'язання DNS-імен. Якщо ці домени ще відсутні в кеші, для кожного з них резолвер проходитиме ієрархію серверів від кореня, додаючи сумарну мережеву затримку від десятків до кількох сотень мілісекунд (як у нашому експерименті — близько 400 мс) ще до початку встановлення TCP/TLS-з'єднань. Це створює початкову затримку перед завантаженням ресурсів і збільшує загальний час відображення сторінки для користувача.

## Завдання 7. Інцидент: зупинка власного сервера

**Прогноз** (записати до вимірювання). Що поверне кожен резолвер після зупинки сервера та спливання TTL і скільки часу займе відповідь:
resolver-a (10.53.0.53): поверне помилку SERVFAIL, приблизно 2 - 10 секунд.
resolver-b (10.53.0.54): завдяки `serve-expired` поверне `NOERROR` - буде брати дані з кешу. Швидкість буде у мілісекундах.

Кешування запису в обох резолверах (крок 2) і час зупинки сервера (крок 3):

```
root@ns-s16:/# dig @10.53.0.53 canary.s16.lab +noall +answer
canary.s16.lab.         50      IN      A       10.53.0.81
root@ns-s16:/# dig @10.53.0.54 canary.s16.lab +noall +answer
canary.s16.lab.         50      IN      A       10.53.0.81

named-stop; date +%T
17:18:43
```

Запити із заміром часу (крок 5):

```
time dig @10.53.0.53 canary.s16.lab +tries=1 +timeout=30
;; communications error to 10.53.0.53#53: timed out

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.53 canary.s16.lab +tries=1 +timeout=30
; (1 server found)
;; global options: +cmd
;; no servers could be reached

real    0m30.051s
user    0m0.004s
sys     0m0.007s

time dig @10.53.0.53 canary.s16.lab +tries=1 +timeout=30               
;; communications error to 10.53.0.53#53: timed out

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.53 canary.s16.lab +tries=1 +timeout=30
; (1 server found)
;; global options: +cmd
;; no servers could be reached

real    0m30.052s
user    0m0.003s
sys     0m0.007s

time dig @10.53.0.54 canary.s16.lab +tries=1 +timeout=30
; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.54 canary.s16.lab +tries=1 +timeout=30
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 41580
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;canary.s16.lab.                        IN      A

;; ANSWER SECTION:
canary.s16.lab.         30      IN      A       10.53.0.81

;; Query time: 1799 msec
;; SERVER: 10.53.0.54#53(10.53.0.54) (UDP)
;; WHEN: Tue Dec 01 17:24:29 UTC 2026
;; MSG SIZE  rcvd: 59


real    0m1.823s
user    0m0.008s
sys     0m0.004s
```

| Запит | status або тайм-аут | ANSWER, TTL | `real` |
|---|---|---|---|
| resolver-a, перший | timed out | — | 0m30.051s (30051 млс) |
| resolver-a, другий | timed out | — | 0m30.052s (30052 млс) |
| resolver-b | NOERROR | 10.53.0.81, TTL 30 | 0m1.823s (1823 млс) |

Час `named-start` і вивід циклу спостереження до першої успішної відповіді (крок 6):

```
root@ns-s16:/# named-stop
root@ns-s16:/# named-start; date +%T; while true; do res=$(dig @10.53.0.53 canary.s16.lab +short +tries=1 +timeout=3); echo "$(date +%T) $res"; [[ "$res" == "10.53.0.81" ]] && break; sleep 2; done

17:37:58
17:37:58 10.53.0.81
```

Перевірка після завдання (`dig @10.53.1.1 sNN.lab SOA +norec +short`):

```
ns.s16.lab. admin.s16.lab. 2026113007 3600 600 86400 60
```

### Постмортем

1. Що сталося: Відбулася повна зупинка єдиного авторитетного DNS-сервера зони s16.lab (10.53.1.1).
2. Вплив на клієнтів resolver-a і resolver-b: Після спливання TTL клієнти resolver-a припинили роботу та впали у time-out.
3. Хронологія з виміряним часом: Закешовано запис (TTL = 50 с) -> зупинено сервер (named-stop) -> витримано паузу 60 с (спливання TTL) -> зафіксовано таймаут на resolver-a (30051 мс) -> повторний таймаут на resolver-a (30052 мс) -> отримано відповідь від resolver-b (1823 мс, 17:24:29) -> запущено сервер (named-start, 17:37:58) -> відновлено успішну відповідь через resolver-a (17:37:58).
4. Чому кеш допоміг або не допоміг: На resolver-a стандартний кеш не допоміг після завершення 50-секундного TTL, оскільки кеш було видалено. На resolver-b кеш врятував сервіс завдяки механізму serve-expired, повернувши застарілий кеш.
5. Що слід змінити: Необхідно розгорнути щонайменше два незалежні авторитетні NS-сервери для зони, збільшити значення TTL для стабільних записів та увімкнути функцію serve-expired на рекурсивних резолверах.

1. Який TTL мав запис у відповіді resolver-b і навіщо такий TTL?<Br> Мав запис 30. Задля нетривалого збереження застарілої інформації в клієнтських програмах.

2. Порівняйте результат і тривалість двох запитів до resolver-a. Якщо вони різняться, сформулюйте гіпотезу щодо причини; якщо ні, поясніть, що робить резолвер протягом цього часу. Різняться вони на одну мілісекунду (другий запит більше). Протягом цього часу резолвел намагається виконати рекурсивне розв'язання імені: надсилає серію повторних запитів до єдиного авторитетного сервера зони, очікуючи відповіді на кожну спробу до вичерпання внутрішніх тайм-аутів резолвера (які перевищують 30 секунд).

3. Чому після `named-start` ім'я через resolver-a зарезолвилося не одразу? Зазвичай після серії невдалих запитів резолвер кешує недоступність авторитетного сервера (servfail cache на 1–30 с) і ще кілька секунд віддає помилку чи тайм-аут. В моєму експерименті пауза між попередніми тайм-аутами (17:24) і запуском named-start (17:37:58) перевищила час дії цього кешу, тому resolver-a одразу звернувся до 10.53.1.1 і миттєво повернув 10.53.0.81 о 17:37:58.

4. У якій ситуації serve-stale шкодить, а не допомагає? Пов'яжіть відповідь із завданням 4. serve-stale шкодить під час міграції сервісу на нову IP-адресу, де www.s16.lab переводили зі старої адреси (10.53.0.80) на нову (10.53.0.81). Якщо під час перемикання авторитетний сервер тимчасово стане недоступним, резолвер із увімкненим serve-stale продовжить віддавати клієнтам застарілу адресу 10.53.0.80 замість нової 10.53.0.81, спрямовуючи користувачів на вже вимкнений сервер.

## Фінальний файл зони

<!-- Повний вміст stand/students/sNN/zone/sNN.lab.zone після завершення роботи. -->

```
; Zone s16.lab — starting version.
; After every change: increase the serial, then run  zone-reload
$TTL 30
@     120 IN SOA ns.s16.lab. admin.s16.lab. (
            2026113007 ; serial
            3600       ; refresh
            600        ; retry
            86400      ; expire
            60         ; minimum
        )
@     IN NS ns.s16.lab.
ns    IN A  10.53.1.1

; ---- add records from your variant card below this line ----
www             IN A        10.53.0.81
new-kdxvz       IN A        10.53.0.80
news            IN CNAME    www
mail            IN A        10.53.0.80
@               IN MX       35 mail
@               IN TXT      "lab-token=4891e6f3"
canary  50      IN A        10.53.0.81

```

## Висновки

**Що виявилося несподіваним.** Результат, який не збігся з очікуванням, і рядок виводу, де це видно: Очікувалося, що команда з методички `while true; do echo "$(date +%T) $(dig @10.53.0.53 canary.s16.lab +short +tries=1 +timeout=3)"; sleep 2; done` зупинить цикл автоматично, щойно з'явиться перша успішна відповідь із IP-адресою `10.53.0.81`. Проте через нескінченну умову while true цикл не зупинився сам, тому довелося переписати команду з перевіркою результату та автоматичним виходом ([[ "$res" == "10.53.0.81" ]] && break), після чого у виводі коректно зафіксувалася перша відповідь: 17:37:58 10.53.0.81.

**Яке питання залишилося без відповіді.** Що саме не вдалося пояснити; до якого рядка виводу це стосується; що вже перевірено (RFC, документація, додатковий експеримент на стенді) і що з'ясувати не вдалося: ЧИ є якийсь пароль входу на сторінку сайту, що відкривається коли сервер is up?

## Декларація використання ШІ

Використовувалися інструменти ШІ: <так>

<!-- Якщо так, заповнити таблицю: один рядок на кожне звернення, що вплинуло на звіт. Промпт наводити дослівно. -->

| № | Інструмент | Промпт (дослівно) | Що використано у звіті і що змінено самостійно |
|---|---|---|---|
| 1 | Google Gemini (Hydrogen) | "после этой команды: querylog
у меня пропал опознователь ввода в стенде. всё что не введу не работает" | проблема сподвигла вивчити основні гарячі клавіши при роботі в терміналі GitHub Codespaces |
| 2 | Google Gemini (Hydrogen) | "як мені безпечно вийти з контейнеру та з codespaces (технічна перерва)" | коли вперше закривав вкладу codespaces (грубо) - були проблеми з активацією сервера та свого стенду. Навчився безпечно виходити з директорії проекту |