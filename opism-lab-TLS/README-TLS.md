<!--
Бланк звіту до лабораторної роботи «TLS та сертифікати».
Скопіювати цей файл у власний публічний репозиторій звіту як README.md і заповнити.
Вивід команд вставляти текстом у блоки коду, а не знімками екрана.
Порожні поля не допускаються: якщо щось не вдалося, записати, що саме і чому.
-->

# Лабораторна робота 2. TLS та сертифікати

| Поле | Значення |
|---|---|
| ПІБ | Кузьменко Дмитро Ігорьович |
| Група | І.П.З. - 2.0.1 |
| Ідентифікатор | s16 |
| Дата виконання | 09.12.26 - 11.12.26 |
| Середовище | GitHub Codespaces |
| Версія OpenSSL | OpenSSL 3.0.13 30 Jan 2024 (Library: OpenSSL 3.0.13 30 Jan 2024) |

## Параметри варіанта

<!-- Переписати з картки stand/cards/<id>.md. -->

| Параметр | Значення |
|---|---|
| Віддалений сервер | `origin.s16.lab` |
| Імена для сертифіката | `www.s16.lab`, `docs.s16.lab` |
| Ваш сервер (IP) | `10.53.1.1` |

<!-- Якщо стенд перезапускався під час роботи, вказати, після якого завдання. -->

## Завдання 1. HTTP і HTTPS у дампі трафіку

Вивід кроку 1.1:

```
[1] 56
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
server: web
Host: origin.s16.lab
SNI: 
protocol: HTTP/1.1 
client: 10.53.1.1
10 packets captured
10 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 8 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 80' > t1-http.txt
13:56:43.406009 IP 10.53.1.1.38052 > 10.53.0.80.80: Flags [P.], seq 1:78, ack 1, win 502, options [nop,nop,TS val 4210765144 ecr 1340549390], length 77: HTTP: GET / HTTP/1.1
..-XO.).GET / HTTP/1.1
Host: origin.s16.lab
server: web
Host: origin.s16.lab
```

Вивід кроку 1.2:

```
[1] 65
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
server: web
Host: origin.s16.lab
SNI: origin.s16.lab
protocol: HTTP/2.0 TLSv1.3
client: 10.53.1.1
22 packets captured
22 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 8 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 443' > t1-https.txt
0
1
```

| Що шукали в дампі | HTTP | HTTPS |
|---|---|---|
| рядок запиту `GET /` | GET / HTTP/1.1 (знайдено) | не знайдено (0 / зашифровано) |
| заголовок `Host` | origin.s16.lab (знайдено) | не знайдено (0 / зашифровано) |
| тіло відповіді (`server: web`) | web (знайдено) | не знайдено (0 / зашифровано) |
| ім'я віддаленого сервера (кількість входжень) | 2 (21-ша та 44-та) | 1 (21-ша) |

1. У якому повідомленні і в якому полі передається ім'я сервера, яке видно в дампі HTTPS?
<br>`Ім'я сервера - у повідомленні Client Hello протоколу TLS, а саме в полі Server Name.`

2. Чому рядок `SNI:` у відповіді сервера порожній для HTTP і заповнений для HTTPS?
<br>`SNI - це індикатор шифрування, використовується у захищеному з'єднанні https.`

3. Рядок `protocol:` показує HTTP/1.1 для запиту по HTTP і HTTP/2.0 для запиту по HTTPS, хоча обидва запити виконано однією командою `curl` без додаткових ключів. Що визначило версію HTTP у другому випадку?
<br>`Версію HTTP/2.0 визначило розширення TLS ALPN під час TLS-рукостискання: клієнт (curl) у повідомленні ClientHello запропонував список підтримуваних протоколів (h2, http/1.1), а сервер підтвердив вибір найновішого спільного протоколу h2 (HTTP/2.0). У незашифрованому HTTP механізм ALPN відсутній, тому використовується стандартний HTTP/1.1.`

## Завдання 2. Рукостискання по записах

Вивід кроку 2.1 (TLS 1.3):

```
Sent Record
  Content Type = Handshake (22)
    ClientHello, Length=325
Received Record
  Content Type = Handshake (22)
    ServerHello, Length=118
Received Record
  Content Type = ChangeCipherSpec (20)
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    EncryptedExtensions, Length=15
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Certificate, Length=978
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    CertificateVerify, Length=75
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Finished, Length=48
Sent Record
  Content Type = ChangeCipherSpec (20)
Sent Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Finished, Length=48
Sent Record
  Content Type = ApplicationData (23)
  Inner Content Type = Alert (21)
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
ALPN protocol: h2
Verify return code: 0 (ok)
```

Вивід кроку 2.2 (TLS 1.2):

```
Sent Record
  Content Type = Handshake (22)
    ClientHello, Length=220
Received Record
  Content Type = Handshake (22)
    ServerHello, Length=74
Received Record
  Content Type = Handshake (22)
    Certificate, Length=973
Received Record
  Content Type = Handshake (22)
    ServerKeyExchange, Length=111
Received Record
  Content Type = Handshake (22)
    ServerHelloDone, Length=0
Sent Record
  Content Type = Handshake (22)
    ClientKeyExchange, Length=33
Sent Record
  Content Type = ChangeCipherSpec (20)
Sent Record
  Content Type = Handshake (22)
    Finished, Length=12
Received Record
  Content Type = Handshake (22)
    NewSessionTicket, Length=214
Received Record
  Content Type = ChangeCipherSpec (20)
Received Record
  Content Type = Handshake (22)
    Finished, Length=12
Received Record
  Content Type = ApplicationData (23)
Sent Record
  Content Type = Alert (21)
New, TLSv1.2, Cipher is ECDHE-ECDSA-AES256-GCM-SHA384
ALPN protocol: h2
    Verify return code: 0 (ok)
```

<!-- Один рядок на кожен запис з виводу 2.1, у тому самому порядку. Напрям: К→С або С→К. -->

| № | Напрям | `Content Type` | `Inner Content Type` | Повідомлення | `Length` |
|---|---|---|---|---|---|
| 1 | K->C | Handshake (22) | — | ClientHello | 325 |
| 2 | C->K | Handshake (22) | — | ServerHello | 118 |
| 3 | C->K | ChangeCipherSpec (20) | — | — | — |
| 4 | C->K | ApplicationData (23) | Handshake (22) | EncryptedExtensions | 15 |
| 5 | C->K | ApplicationData (23) | Handshake (22) | Certificate | 978 |
| 6 | C->K | ApplicationData (23) | Handshake (22) | CertificateVerify | 75 |
| 7 | C->K | ApplicationData (23) | Handshake (22) | Finished | 48 |
| 8 | K->C | ChangeCipherSpec (20) | — | — | — |
| 9 | K->C | ApplicationData (23) | Handshake (22) | Finished | 48 |
| 10 | K->C | ApplicationData (23) | Alert (21) | — | — |

Вивід кроків 2.3 і 2.4:

```
Output 2.3:
extension_type=server_name(0), length=19
          0000 - 00 11 00 00 0e 6f 72 69-67 69 6e 2e 73 31 36   .....origin.s16
          000f - 2e 6c 61 62                                    .lab
extension_type=ec_point_formats(11), length=4

Output 2.4:
[1] 108
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
22 packets captured
22 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 6 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 443' > t2-dump-$v.txt
TLS 1.3: 0
[1] 114
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
21 packets captured
21 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 6 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 443' > t2-dump-$v.txt
TLS 1.2: 2
```

| Показник | TLS 1.3 | TLS 1.2 |
|---|---|---|
| Довжина ClientHello, байт | 325 | 204 |
| Номер першого запису, тип якого спостерігач не бачить | 4 | 10 |
| Кількість RTT від ClientHello до першого HTTP-запиту | 1 | 2 |
| Чи видно сертифікат у дампі (результат 2.4) | no (0) | yes (2)  |
| Обраний протокол ALPN | h2 | h2 |

1. За якими рядками виводу 2.1 визначено, з якого запису починається шифрування? Що бачить спостерігач замість типу кожного наступного запису?<br>`Шифрування починається із запису № 4 (EncryptedExtensions), що визначається за появою зовнішнього заголовка Content Type = ApplicationData (23) замість відкритого Handshake (22) та додаванням розшифрованого поля Inner Content Type = Handshake (22). Пасивний спостерігач бачить у заголовку кожного наступного зашифрованого запису однаковий тип ApplicationData (23) і зашифрований потік байтів, тому не може визначити реальний тип прихованих повідомлень.`

2. Чому ClientHello у TLS 1.3 довший, ніж у TLS 1.2? Назвіть розширення, яке за рахунок цього скорочує рукостискання на один RTT.<br>`ClientHello у TLS 1.3 довший (325 байт проти 204 байт у TLS 1.2), оскільки клієнт одразу в першому повідомленні надсилає згенеровані ефемерні відкриті ключі для обміну ключами (наприклад, X25519), не чекаючи відповіді сервера. За це відповідає розширення key_share, яке дозволяє серверу обчислити спільний секрет одразу після отримання ClientHello і скорочує рукостискання на один RTT (з 2 RTT до 1 RTT).`

3. Довжина розширення `server_name` у виводі 2.3 становить 17 байт для імені з 12 символів. З яких частин складається це значення і яким воно буде для вашого імені?<br>`Довжина поля даних розширення server_name складається з 5 службових байтів (2 байти на довжину списку імен + 1 байт на тип імені host_name + 2 байти на довжину самого рядка) та 12 байтів самого доменного імені. Для мого імені origin.s16.lab, яке має 14 символів, це значення становить 5 + 14 = 19 байт.`

4. Навіщо в TLS 1.3 передається запис ChangeCipherSpec, якщо в рукостисканні він нічого не змінює?<br>У TLS 1.3 фіктивний запис ChangeCipherSpec (20) передається виключно для зворотної сумісності зі старими проміжними мережевими пристроями (middleboxes) — брандмауерами, проксі-серверами та балансувальниками навантаження, які налаштовані під TLS 1.2. Такі пристрої очікують побачити ChangeCipherSpec перед зашифрованими даними (ApplicationData) і без нього можуть хибно вважати з'єднання пошкодженим та обривати його.

## Завдання 3. Сертифікат для власного сервера

Вивід кроків 3.1 і 3.2:

```
3.1:
збережено /lab/tls/acme-root.crt
subject=CN = Pebble Root CA 26562b
notBefore=Dec  9 13:17:03 2026 GMT
notAfter=Dec  9 13:17:03 2056 GMT

-----BEGIN CERTIFICATE-----
MIIDJTCCAg2gAwIBAgIIbtZPpOJ6zj8wDQYJKoZIhvcNAQELBQAwIDEeMBwGA1UE
AxMVUGViYmxlIFJvb3QgQ0EgMjY1NjJiMCAXDTI2MTIwOTEzMTcwM1oYDzIwNTYx
MjA5MTMxNzAzWjAgMR4wHAYDVQQDExVQZWJibGUgUm9vdCBDQSAyNjU2MmIwggEi
MA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQDn8jIjiT7lEjus5UMzpm+FEPje
x/d8bbzXxWl6K6XnelFbbR9fxytwa4I2OxOYQ45QW72ssQGzF8rLsyQDE8wJzpKu
RCLOGFuW8fOjqVC3HXfbYiii1gIuIBoPkY0OvYOl0GfTMVlT8xqtBFol8BJoHJrO
6d/1sivqWfkEnnfSElRZk/kcLr07lrX8GvrBEiVuEhxjT3riEqwK6M5kR9tu9VVR
l8vhLQejZ6yVccMqebpdhRCLb6OmhWlCUGGMXG45lPV9MzTX20rI490qUjG73gEw
x7C+oKwPR3wSBqicVruUhwf2EBWX+D04mZWM+BxY9HP1MYX2TQnX/xJYhGshAgMB
AAGjYTBfMA4GA1UdDwEB/wQEAwIChDAdBgNVHSUEFjAUBggrBgEFBQcDAQYIKwYB
BQUHAwIwDwYDVR0TAQH/BAUwAwEB/zAdBgNVHQ4EFgQUpzkKhGkNlsqAtEh19QP1
w/DOlZYwDQYJKoZIhvcNAQELBQADggEBADCtwsWuYVtIkgUuhQimmwscEwKx4HTN
KJXWp6HFAtcI5igjOxVAmz1vIG1S8atYYaF1s9ZiaODIRdov6uJLx9F+bh/53QvT
EkZjijGHa1eUBz76ZVJYwH48emVwktczKA4xUQakC4EOFppUDQujQQEEUYyGzA/u
sQfFB5eUhSpkzqogNSB/zWjIJJp3rKTzRXRZxkUXhnSfIC0yl8vDZ3yO35MhFpH2
qsiAEOxW3k1BKXaVzlaf3OitgOHG4PMfBbYDnb6OTgLJX2xhg+sThglXSzMyoSDb
r9dUNKGSXi2N73G67S5DN8VGn4A8ymr0JJvBzXeeFJB67dIasjH+y94=
-----END CERTIFICATE-----

3.2:
curl: (60) SSL certificate problem: self-signed certificate
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the web page mentioned above.
```

Вивід кроку 3.3 (останні рядки `lego` і рядки журналу nginx):

```
grep acme-challenge /var/log/nginx/access.log
2026/12/09 15:58:54 No key found for account admin@s16.lab. Generating a P256 key.
2026/12/09 15:58:54 Saved key to /lab/work/lego/accounts/ca.lab_14000/admin@s16.lab/keys/admin@s16.lab.key
2026/12/09 15:58:54 [INFO] acme: Registering account for admin@s16.lab

2026/12/09 15:58:54 [INFO] [www.s16.lab, docs.s16.lab] acme: Obtaining SAN certificate
2026/12/09 15:58:54 [INFO] [www.s16.lab] AuthURL: https://ca.lab:14000/authZ/LTVjHShcV7xpTWW0Rim6lEzba2ypc34u3Rk145u5ksQ
2026/12/09 15:58:54 [INFO] [docs.s16.lab] AuthURL: https://ca.lab:14000/authZ/ucPw78JM9K-lUQcLtcy2utx55kW_vR4z19fcILs0DM0
2026/12/09 15:58:54 [INFO] [docs.s16.lab] acme: Could not find solver for: tls-alpn-01
2026/12/09 15:58:54 [INFO] [docs.s16.lab] acme: use http-01 solver
2026/12/09 15:58:54 [INFO] [www.s16.lab] acme: Could not find solver for: tls-alpn-01
2026/12/09 15:58:54 [INFO] [www.s16.lab] acme: use http-01 solver
2026/12/09 15:58:54 [INFO] [docs.s16.lab] acme: Trying to solve HTTP-01
2026/12/09 15:58:58 [INFO] [docs.s16.lab] The server validated our request
2026/12/09 15:58:58 [INFO] [www.s16.lab] acme: Trying to solve HTTP-01
2026/12/09 15:59:03 [INFO] [www.s16.lab] The server validated our request
2026/12/09 15:59:03 [INFO] [www.s16.lab, docs.s16.lab] acme: Validations succeeded; requesting certificates
2026/12/09 15:59:03 [INFO] Wait for certificate [timeout: 30s, interval: 500ms]
2026/12/09 15:59:03 [INFO] [www.s16.lab] Server responded with a certificate.
10.53.0.10 - - [09/Dec/2026:15:58:54 +0000] "GET /.well-known/acme-challenge/ZHKX_LqWAdtEKf5L6DpsouclzyakMl3roWkdfyT_5a4 HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [09/Dec/2026:15:58:54 +0000] "GET /.well-known/acme-challenge/ZHKX_LqWAdtEKf5L6DpsouclzyakMl3roWkdfyT_5a4 HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [09/Dec/2026:15:58:54 +0000] "GET /.well-known/acme-challenge/ZHKX_LqWAdtEKf5L6DpsouclzyakMl3roWkdfyT_5a4 HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [09/Dec/2026:15:58:58 +0000] "GET /.well-known/acme-challenge/BSbWcKnMSqYS-AAjpmT40tecVug76wxQX96P3dsfkqs HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [09/Dec/2026:15:58:58 +0000] "GET /.well-known/acme-challenge/BSbWcKnMSqYS-AAjpmT40tecVug76wxQX96P3dsfkqs HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [09/Dec/2026:15:58:58 +0000] "GET /.well-known/acme-challenge/BSbWcKnMSqYS-AAjpmT40tecVug76wxQX96P3dsfkqs HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
```

Вивід кроку 3.4:

```
subject=CN = www.s16.lab
issuer=CN = Pebble Intermediate CA 09d785
notBefore=Dec  9 15:59:03 2026 GMT
notAfter=Dec  9 15:59:02 2031 GMT
serial=742AD034A901A545
X509v3 Subject Alternative Name: 
    DNS:www.s16.lab, DNS:docs.s16.lab

subject=CN = Pebble Intermediate CA 09d785
issuer=CN = Pebble Root CA 26562b
```

Вивід кроку 3.5:

```
nginx: the configuration file /lab/nginx.conf syntax is ok
nginx: configuration file /lab/nginx.conf test is successful
2026/12/09 16:08:28 [notice] 155#155: signal process started

curl: (60) SSL certificate problem: unable to get local issuer certificate
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the web page mentioned above.
```

Вивід кроку 3.6:

```
nginx: the configuration file /lab/nginx.conf syntax is ok
nginx: configuration file /lab/nginx.conf test is successful
2026/12/09 16:12:36 [notice] 165#165: signal process started

повтор запитів 3.5:
curl -sS --cacert /lab/tls/acme-root.crt https://www.s16.lab/
server: s16 (https)
Host: www.s16.lab
SNI: www.s16.lab
protocol: TLSv1.3

запит до <alias>:
curl -sS --cacert /lab/tls/acme-root.crt https://docs.s16.lab/
server: s16 (https)
Host: docs.s16.lab
SNI: docs.s16.lab
protocol: TLSv1.3
```

| Параметр | Значення |
|---|---|
| Видавець сертифіката сервера | `CN = Pebble Intermediate CA 09d785` |
| Видавець сертифіката видавця | `CN = Pebble Root CA 26562b` |
| Імена в SAN | `DNS:www.s16.lab`, `DNS:docs.s16.lab` |
| Строк дії (від – до) | `Dec 9 15:59:03 2026 GMT -> Dec 9 15:59:02 2031 GMT` |
| Тип ключа сервера і алгоритм підпису | `Ключ сервера: ECDSA (P-256); алгоритм підпису: sha256WithRSAEncryption` |
| Кількість сертифікатів, які надсилає сервер, у кроці 3.5 і в кроці 3.6 | `3.5 — 1 (лише сертифікат сервера);`<br>`3.6 — 2 (сертифікат сервера + сертифікат проміжного видавця)` |

1. Хто і як перевірив, що ви контролюєте обидва імена? Вкажіть рядки виводу, які це підтверджують.
<Br>`Контроль над обома іменами перевірив центр сертифікації Pebble (LetsEncrypt-Pebble-VA, IP 10.53.0.10) за допомогою виклику http-01: він зробив HTTP-запити до файлів-токенів у /.well-known/acme-challenge/ на обох доменах (docs.s16.lab та www.s16.lab) і отримав відповідь 200 OK.`<br>`- acme: use http-01 solver (для обох імен)<br>- [docs.s16.lab] The server validated our request та [www.s16.lab] The server validated our request<br>- 10.53.0.10 - - ... "GET /.well-known/acme-challenge/..." 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"`

2. Чому в кроці 3.5 перевірка не пройшла, хоча корінь центру сертифікації вказано в `--cacert`, а сертифікат виданий правильно?
<br>`Перевірка не пройшла, тому що сертифікат сервера (www.s16.lab) підписаний проміжним центром сертифікації (Pebble Intermediate CA 09d785), а не безпосередньо кореневим (Pebble Root CA 26562b). У кроці 3.5 вебсервер надіслав клієнту лише власний сертифікат без сертифіката проміжного видавця, тому curl не зміг побудувати безперервний ланцюжок довіри від кінцевого сертифіката до довіреного кореня (unable to get local issuer certificate).`

3. У виводі ланцюжка для сертифіката сервера вказано `id-ecPublicKey` і `RSA-SHA256`. Що означає кожне з цих значень і чому вони не суперечать одне одному?
<br>`id-ecPublicKey означає тип відкритого ключа самого вебсервера (ключ на еліптичній кривій ECDSA), а RSA-SHA256 — алгоритм, яким центр сертифікації (видавець) підписав цей сертифікат (хешування SHA-256 + підпис закритим RSA-ключем ЦС). Вони не суперечать одне одному, оскільки належать різним власникам: тип ключа описує ключ суб'єкта (вашого сервера), а алгоритм підпису залежить виключно від ключа видавця (Pebble Intermediate CA), яким засвідчено сертифікат.`

4. Що станеться з перевіркою вашого сервера після перезапуску стенда і чому? Що в реальній інфраструктурі відповідає цій ситуації?
<br>`Після перезапуску стенда перевірка сертифіката сервера знову завершиться помилкою (SSL certificate problem: unable to get local issuer certificate або помилкою невідповідності видавця), оскільки тестовий центр сертифікації Pebble працює в пам'яті без збереження стану між запусками і при кожному рестарті генерує нову пару ключів та новий кореневий сертифікат (Root CA). Старий файл /lab/tls/acme-root.crt у клієнта перестане відповідати новому кореневому та проміжному сертифікатам сервера.`

У реальній інфраструктурі цій ситуації відповідає заміна або ротація приватного центру сертифікації (Private PKI) (наприклад, перестворення внутрішнього корпоративного CA без оновлення кореневого сертифіката у сховищах довіри клієнтів) або перевстановлення системи/контейнера зі втратою приватних ключів CA, коли всі раніше видані сертифікати втрачають довіру клієнтів, доки на клієнтах не оновлять новий Root CA і не перевипустять сертифікати серверів.

## Завдання 4. Діагностика несправностей

Вивід кроку 4.1:

```
=== f1.s16.lab
curl: (60) SSL certificate problem: self-signed certificate
Certificate chain
 0 s:CN = f1.s16.lab
   i:CN = f1.s16.lab
   v:NotBefore: Dec  9 12:20:05 2026 GMT; NotAfter: Mar  9 12:20:05 2027 GMT
---
Verify return code: 18 (self-signed certificate)
=== f2.s16.lab
curl: (60) SSL: no alternative certificate subject name matches target host name 'f2.s16.lab'
Certificate chain
 0 s:CN = old.s16.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Dec  9 12:20:05 2026 GMT; NotAfter: Mar  9 12:20:05 2027 GMT
 1 s:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   i:O = OPISM Lab, CN = OPISM Stand Root CA
   v:NotBefore: Dec  9 12:20:05 2026 GMT; NotAfter: Dec  8 12:20:05 2031 GMT
---
Verify return code: 0 (ok)
=== f3.s16.lab
curl: (60) SSL certificate problem: unable to get local issuer certificate
Certificate chain
 0 s:CN = f3.s16.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Dec  9 12:20:06 2026 GMT; NotAfter: Mar  9 12:20:06 2027 GMT
---
Verify return code: 21 (unable to verify the first certificate)
=== f4.s16.lab
server: web, f4
Certificate chain
 0 s:CN = f4.s16.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Dec  9 12:20:06 2026 GMT; NotAfter: Mar  9 12:20:06 2027 GMT
 1 s:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   i:O = OPISM Lab, CN = OPISM Stand Root CA
   v:NotBefore: Dec  9 12:20:05 2026 GMT; NotAfter: Dec  8 12:20:05 2031 GMT
---
Verify return code: 0 (ok)
=== f5.s16.lab
curl: (60) SSL certificate problem: certificate has expired
Certificate chain
 0 s:CN = f5.s16.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: May 23 12:20:06 2026 GMT; NotAfter: Nov 19 12:20:06 2026 GMT
 1 s:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   i:O = OPISM Lab, CN = OPISM Stand Root CA
   v:NotBefore: Dec  9 12:20:05 2026 GMT; NotAfter: Dec  8 12:20:05 2031 GMT
---
Verify return code: 10 (certificate has expired)
```

| Сервер | Помилка `curl` | `Verify return code` | Яка перевірка не пройшла | Рядок виводу, що це доводить | Що має змінити власник сервера |
|---|---|---|---|---|---|
| f1 | SSL certificate problem: self-signed certificate | 18 (self-signed certificate) | Самопідписаний сертифікат | 0 s:CN = f1.s16.lab / i:CN = f1.s16.lab && Verify return code: 18 (self-signed certificate) | Замінити самопідписаний сертифікат на сертифікат, підписаний довіреним центром сертифікації (CA), і встановити повний ланцюжок |
| f2 | SSL: no alternative certificate subject name matches target host name 'f2.s16.lab' | 0 (ok) | Ім'я відсутнє в SAN (перевірка імені хоста) | 0 s:CN = old.s16.lab (та помилка curl про невідповідність імені 'f2.s16.lab') | Перевипустити сертифікат, додавши доменне ім'я f2.s16.lab до розширення SAN (Subject Alternative Name) |
| f3 | SSL certificate problem: unable to get local issuer certificate | 21 (unable to verify the first certificate) | Сервер не надсилає проміжний сертифікат | У Certificate chain є лише запис 0 s:CN = f3.s16.lab (відсутній запис 1 для OPISM Stand Intermediate CA) | Додати сертифікат проміжного видавця (Intermediate CA) до файлу сертифіката сервера (повний ланцюжок) та перезавантажити вебсервер |
| f4 | Немає (успішна відповідь: server: web, f4) | 0 (ok) | Усі перевірки пройшли успішно (сервер справний) | server: web, f4 та Verify return code: 0 (ok) | Нічого змінювати не потрібно — конфігурація та сертифікат коректні |
| f5 | SSL certificate problem: certificate has expired | 10 (certificate has expired) | Прострочений сертифікат (строк дії) | v:NotBefore: May 23 12:20:06 2026 GMT; NotAfter: Nov 19 12:20:06 2026 GMT (строк сплив 19.11.2026) | Перевипустити (поновити) сертифікат із новим актуальним строком дії |

1. Для сервера з помилкою `unable to get local issuer certificate` визначте, яка це несправність: сервер не надсилає проміжний сертифікат чи сертифікат виданий центром, якому клієнт не довіряє. Чим ці дві несправності відрізняються у виводі `openssl s_client`?
<br>`Для сервера f3.s16.lab це несправність «сервер не надсилає проміжний сертифікат» (неповний ланцюжок сертифікатів). Головна різниця в тому, скільки сертифікатів надсилає сервер і чи є корінь ланцюжка у довіреному списку клієнта. 1. Сервер не надсилає проміжний сертифікат (f3): ланцюжок обривається посередині (сервер віддав лише свій сертифікат 0, а проміжний 1 забув), хоча кореневий ЦС клієнту відомий. У виводі OpenSSL: у Certificate chain лише 1 запис (0), код помилки — 21 (unable to verify the first certificate). 2. Сертифікат виданий недовіреним центром: сервер віддає повний ланцюжок (і свій сертифікат 0, і проміжний/кореневий 1), але кореневий сертифікат на кінці цього ланцюжка невідомий клієнту (його немає в --cacert). У виводі OpenSSL: у Certificate chain є сертифікати видавців (0, 1), а код помилки — 19 (self-signed certificate in certificate chain) або 20 (unable to get local issuer certificate).`

2. Якщо серед ваших серверів є сервер з невідповідним ім'ям, чому `openssl s_client` повертає для нього `Verify return code: 0 (ok)`, а `curl` повідомляє про помилку? Якщо такого сервера немає, дайте відповідь для загального випадку.
<br>```Такий сервер є — це f2.s16.lab. Команда openssl s_client без явного прапорця перевірки імені хоста (-verify_hostname) перевіряє лише криптографічний ланцюжок довіри до кореневого ЦС (OPISM Stand Root CA), який у сертифіката справжній, тому повертає Ok```

3. Які з п'яти серверів відповіли б на запит `curl -k`? Що при цьому втрачається порівняно з `--cacert`?
<br>`На запит curl -k відповіли б усі п'ять серверів (f1, f2, f3, f4, f5). Прапорець -k (--insecure) повністю вимикає перевірку TLS-сертифіката клієнтом (ігнорує невідомого/самопідписаного видавця, неповний ланцюжок, невідповідність імені в SAN та прострочений строк дії), залишаючи лише саме шифрування каналу. Порівняно з --cacert, при використанні -k повністю втрачається автентифікація сервера та захист від атак «людина посередині» (MITM) — клієнт шифрує трафік, але не має жодної гарантії, що спілкується зі справжнім сервером, а не зі зловмисником.`

## Завдання 5. Ціна нового з'єднання

**Прогноз** (записати до вимірювання). Скільки RTT мине до завершення кожного етапу:

| Етап | TLS 1.3, нове з'єднання | TLS 1.2, нове з'єднання | Повторне використання з'єднання |
|---|---|---|---|
| `time_connect` | 1 RTT | 1 RTT | 0 RTT |
| `time_appconnect` | 2 RTT (1 TCP + 1 TLS) | 3 RTT (1 TCP + 2 TLS) | 0 RTT |
| `time_starttransfer` | 3 RTT (2 на з'єднання + 1 HTTP) | 4 RTT (3 на з'єднання + 1 HTTP) | 1 RTT (лише HTTP-запит/відповідь) |

Вивід кроків 5.2 і 5.3:

```
0.060854 0.091015 0.124354 0.154649 0.154723 2 1
0.030426 0.060522 0.094148 0.124449 0.124513 2 1
0.030460 0.060755 0.094204 0.124549 0.124610 2 1
0.030442 0.060546 0.124245 0.154682 0.154749 2 1
0.030473 0.060741 0.124744 0.155068 0.155132 2 1
0.030444 0.060593 0.124177 0.154558 0.154626 2 1

0.030438 0.060581 0.095484 0.125744 0.125787 2 1
0.000020 0.000000 0.000000 0.030295 0.030349 2 0
0.000018 0.000000 0.000000 0.030298 0.030365 2 0
```

<!-- Значення в мілісекундах. Для нових з'єднань — медіана трьох вимірювань. -->

| Запит | `namelookup` | `connect` | `appconnect` | `starttransfer` | `total` | `num_connects` |
|---|---|---|---|---|---|---|
| TLS 1.3, нове | 30,46 | 60,76 | 94,20 | 124,55 | 124,61 | 1 |
| TLS 1.2, нове | 30,44 | 60,59 | 124,25 | 154,68 | 154,75 | 1 |
| 5.3, перший запит | 30,44 | 60,58 | 95,48 | 125,74 | 125,79 | 1 |
| 5.3, другий запит | 0,02 | 0,00 | 0,00 | 30,30 | 30,35 | 0 |
| 5.3, третій запит | 0,02 | 0,00 | 0,00 | 30,30 | 30,37 | 0 |

RTT, визначений вимірюванням, і з якого значення його визначено: приб. 30.3 мілісекунд<br>`Пояснення: зі значення starttransfer у 2-му та 3-му запитах кроку 5.3 де з'єднання вже встановлене (connect = 0, appconnect = 0) і весь час до першого байта становить рівно 1 RTT (сам HTTP-запит/відповідь). `

1. Виразіть кожне виміряне значення через RTT. Де вимірювання відрізняється від цілого числа RTT і чим це пояснюється?
<br>`При базовому мережевому (RTT = приб. 30,3 мс) виміряні етапи виражаються так (з урахуванням 1 RTT на DNS-запит namelookup для нового з'єднання):`
 - TLS 1.3, нове з'єднання: namelookup = 1 RTT (30,46 мс), connect = 2 RTT (60,76 мс), appconnect = 3 RTT + приб. 3,1 мс (94,20 мс), starttransfer = 4 RTT + приб. 3,3 мс (124,55 мс).
 - TLS 1.2, нове з'єднання: namelookup = 1 RTT (30,44 мс), connect = 2 RTT (60,59 мс), appconnect = 4 RTT + приб. 3,1 мс (124,25 мс), starttransfer = 5 RTT + приб. 3,2 мс (154,68 мс).
 - Повторне з'єднання (5.3, запити 2 і 3): namelookup = 0 RTT (0,02 мс), connect = 0 RTT (0,00 мс), appconnect = 0 RTT (0,00 мс), starttransfer = 1 RTT (30,30 мс).

2. Чому `time_namelookup` не близький до нуля, хоча резолвер уже має ім'я в кеші? За яких умов він був би приблизно вдвічі більшим?
<br>`Клієнт (curl) при кожному запуску не зберігає постійний DNS-кеш, тому надсилає запит по мережі до резолвера. Затримка туди й назад до резолвера на стенді становить 1 RTT (приб. 30,3 мс), а оскільки ім'я вже є в кеші резолвера, він відповідає одразу без звернення до інших DNS-серверів. Коли був би вдвічі більшим (приб. 2 RTT / 60 мс):`
- Холодний кеш резолвера: якщо запис відсутній у кеші (або сплив TTL), і резолвер змушений зробити додатковий запит на 1 RTT до авторитетного DNS-сервера.
- Перенаправлення CNAME: якщо запитуване ім'я є псевдонімом, і цільового імені немає в кеші резолвера (потрібен 2-й запит на 1 RTT).
- Пошуковий суфікс (search у /etc/resolv.conf): якщо клієнт спочатку запитує ім'я з локальним суфіксом (отримує NXDOMAIN за 1-й RTT), а потім робить другий запит для повного імені (2-й RTT).

3. Сервіс виконує 200 послідовних запитів до цього сервера. Розрахуйте, скільки часу займе лише очікування мережі, якщо кожен запит встановлює нове з'єднання TLS 1.3, нове з'єднання TLS 1.2 і якщо всі запити йдуть через одне з'єднання.<br>
`за RTT = 30,30 мс:
Нове з'єднання TLS 1.3 для кожного запиту: 1 запит: 124,55 мс; 200 запитів - 24,91 с (18,82 с без урахування DNS).
Нове з'єднання TLS 1.2 для кожного запиту: 1 запит: 154,68 мс; 200 запитів - 30,94 с (без урахування DNS буде 24,85).
Усі 200 запитів через одне з'єднання (HTTP keep-alive / HTTP/2): 1-й запит - 125,74 мс; Наступні 199 запитів - 6 029,70 мс.
Разом: 125,74 + 6 029,70 = 6 155,44 мс = 6,16 с (у 4–5 разів швидше, ніж створення нового з'єднання для кожного запиту).`

## Висновки

**Що виявилося несподіваним.** Результат, який не збігся з очікуванням, і рядок виводу, де це видно:
```curl: (60) SSL certificate problem: unable to get local issuer certificate```<br>
```У кроці 3.5 очікувалося, що після успішного випуску сертифіката через центр сертифікації (ca.lab) та додавання його кореневого сертифіката (acme-root.crt) до параметра --cacert клієнт curl одразу підтвердить справжність сайту [https://www.s16.lab/](https://www.s16.lab/). Натомість виникла помилка перевірки видавця (unable to get local issuer certificate).```

```Причина та вирішення: Отриманий через ACME сертифікат був підписаний не безпосередньо кореневим центром (Pebble Root CA 26562b), а проміжним (Pebble Intermediate CA 09d785). Оскільки вебсервер (nginx) у кроці 3.5 передавав клієнту лише власний сертифікат без проміжного, клієнт не міг побудувати безперервний ланцюжок довіри до кореня. Проблему вирішили у кроці 3.6, об'єднавши сертифікати у файл повного ланцюжка (/lab/tls/server.crt) у строгому порядку: спочатку сертифікат сервера, а потім — сертифікат проміжного видавця (Intermediate CA).```

**Яке питання залишилося без відповіді.** Що саме не вдалося пояснити; до якого рядка виводу це стосується; що вже перевірено і що з'ясувати не вдалося:
```Під час аналізу результатів вимірювання затримок для TLS 1.3 та TLS 1.2 виникло питання, чи існують у реальних високонавантажених системах механізми динамічного вибору версії протоколу TLS (перемикання між TLS 1.3 та TLS 1.2) залежно від прогнозованого навантаження або кількості запитів, які має обробити сервер.```
Рядок з якого це питання:
```curl -w у кроці 5.2 (три нові з'єднання TLS 1.3 із appconnect ≈ 94,20 мс та три нові з'єднання TLS 1.2 із appconnect ≈ 124,25 мс) та кроці 5.4 (серія з 200 запитів при різних режимах з'єднання)```
Що з'ясувалося а що ні:
```Експериментально перевірено та підтверджено, що нове з'єднання TLS 1.3 встановлюється швидше за TLS 1.2 приблизно на 1 RTT (~30 мс), а повторне використання сесії (keep-alive) усуває накладні витрати рукостискання до 0 RTT. Проте в межах інструментів лабораторного стенда (curl, openssl s_client, статична конфігурація nginx) не вдалося перевірити, чи може сервер або балансувальник навантаження динамічно змінювати пріоритет версій TLS або політику перевикористання сесій залежно від поточного навантаження на CPU та кількості вхідних запитів.```

## Декларація використання ШІ

Використовувалися інструменти ШІ: так

<!-- Якщо так, заповнити таблицю: один рядок на кожне звернення, що вплинуло на звіт. Промпт наводити дослівно. -->

| № | Інструмент | Промпт (дослівно) | Що використано у звіті і що змінено самостійно |
|---|---|---|---|
| 1 | Gemini | питання з пункту висновків "що залишилося не з'ясованим | отримана первична відповідь без реальних пруфів |
