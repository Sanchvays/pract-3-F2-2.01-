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
| ПІБ |Сопран Олександр Олександрович|
| Група |F2|
| Ідентифікатор (`sNN`) |se-201-30|
| Дата виконання |12.12.2026|
| Середовище |GitHub Codespaces|
| Версія `dig` | DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu |

## Параметри варіанта

<!-- Переписати з картки stand/cards/sNN.md. -->

| Параметр | Значення |
|---|---|
| `$TTL`, с |120|
| TTL запису SOA, с |15|
| Поле `minimum` SOA, с |30|
| Псевдонім (CNAME на `www`) |blog|
| Другий хост і його TTL, с |canary, 25|
| Пріоритет MX |25|
| Токен TXT |lab-token=0488c7da|
| Ім'я для завдання 5 |new-hxhsl.s30.lab|

## Завдання 1. Складові URI

### 1.1. Розбір

<!-- Відсутню складову позначати «—». Порт за замовчуванням записувати з позначкою «(за замовч.)». -->

| № | scheme | userinfo | host | port | path | query | fragment |
|---|---|---|---|---|---|---|---|
| 1 |http|-|www.s30.lab|80|/search/media|limit=67&sort=x|summary|
| 2 |http|blog.s30.lab|80||/media/|limit=%D0%BA%D0%B8%D1%97%D0%B2|-|
| 3 |http|user:pass|canary.s30.lab|80|/search|-|top|
| 4 |https|-|www.s30.lab|4443|/search/../media|-|-|
| 5 |mailto|-|-|-|admin@s30.lab|subject=search|-|

| № | Ім'я, що запитується в DNS | Заголовок `Host` | Ціль запиту (request target) |
|---|---|---|---|
| 1 |www.s30.lab|www.s30.lab|/search/media?limit=67&sort=x|
| 2 |blog.s30.lab|blog.s30.lab:80|/media/?limit=%D0%BA%D0%B8%D1%97%D0%B2|
| 3 |canary.s30.lab|canary.s30.lab|/search|
| 4 |www.s30.lab|www.s30.lab:4443|/media|
| 5 |-|-|-|

Декодоване значення параметра URI 2: Київ

Чому URI 5 не має складової host, хоча містить символ `@`: За RFC 3986 блок authority існує лише після подвійного слешу. Оскільки після mailto: немає //, весь рядок admin@s30.lab вважається суцільним шляхом path, а не адресою хоста.

### 1.2. Перевірка (після завдання 3)

<!-- Для URI 1–3: рядки запиту (починаються з ">") і тіло відповіді сервера. -->

```
GET /search/media?limit=67&sort=x HTTP/1.1
Host: www.s30.lab
User-Agent: curl/8.5.0
Accept: */*

server: web-a
Host: www.s30.lab
request URI: /search/media?limit=67&sort=x
path: /search/media
query: limit=67&sort=x
client: 10.53.1.1

GET /media/?limit=%D0%BA%D0%B8%D1%97%D0%B2 HTTP/1.1
Host: blog.s30.lab
User-Agent: curl/8.5.0
Accept: */*

server: web-a
Host: blog.s30.lab
request URI: /media/?limit=%D0%BA%D0%B8%D1%97%D0%B2
path: /media/
query: limit=%D0%BA%D0%B8%D1%97%D0%B2
client: 10.53.1.1

GET /search HTTP/1.1
Host: canary.s30.lab
Authorization: Basic dXNlcjpwYXNz
User-Agent: curl/8.5.0
Accept: */*

server: web-b
Host: canary.s30.lab
request URI: /search
path: /search
query: 
client: 10.53.1.1

```

Значення заголовка `Authorization` і результат декодування:

```
Authorization: Basic dXNlcjpwYXNz
(base64 -d): user:pass
```

URI 4: етап, на якому запит не вдається (пошук імені / TCP / TLS), і рядки виводу, що це підтверджують:

```
$ curl -v 'https://www.s30.lab:4443/search/../media'
* IPv4: 10.53.0.80
*   Trying 10.53.0.80:4443...
* connect to 10.53.0.80 port 4443 from 10.53.1.1 port 34142 failed: Connection refused
curl: (7) Failed to connect to www.s30.lab port 4443 after 1 ms: Couldn't connect to server
```

| Запит | `request URI`, отриманий сервером | `path`, отриманий сервером |
|---|---|---|
| звичайний |/media|/media|
| `--path-as-is` |/search/../media|/media|

Розбіжності між URI та тим, що отримав сервер, і їх пояснення:
#summary (URI 1) і #top (URI 3) відсутні в GET-рядку й у request URI. Fragment обробляє лише клієнт

Порт 80 не потрапляє в Host. У URI 2 порт :80 указано явно, але Host: blog.s30.lab без нього, бо це порт за замовчуванням для http




## Завдання 2. Проходження ієрархії вручну

```root@ns-s30:/# dig -v
DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu
root@ns-s30:/# dig @10.53.0.2 ns.s30.lab A +norec

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.2 ns.s30.lab A +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 19101
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 0817b3cee3e54f2d010000006b1e7dd993237dd0ea71fc00 (good)
;; QUESTION SECTION:
;ns.s30.lab.                    IN      A

;; AUTHORITY SECTION:
lab.                    172800  IN      NS      ns1.nic.lab.

;; ADDITIONAL SECTION:
ns1.nic.lab.            172800  IN      A       10.53.0.3

;; Query time: 160 msec
;; SERVER: 10.53.0.2#53(10.53.0.2) (UDP)
;; WHEN: Sun Dec 13 11:13:29 UTC 2026
;; MSG SIZE  rcvd: 111

root@ns-s30:/# dig @10.53.0.3 ns.s30.lab A +norec

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.3 ns.s30.lab A +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 56146
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 5f9a5fd7cfe39c9a010000006b1e7ddff7d58df291e97075 (good)
;; QUESTION SECTION:
;ns.s30.lab.                    IN      A

;; AUTHORITY SECTION:
s30.lab.                3600    IN      NS      ns.s30.lab.

;; ADDITIONAL SECTION:
ns.s30.lab.             3600    IN      A       10.53.1.1

;; Query time: 80 msec
;; SERVER: 10.53.0.3#53(10.53.0.3) (UDP)
;; WHEN: Sun Dec 13 11:13:35 UTC 2026
;; MSG SIZE  rcvd: 97

root@ns-s30:/# dig @10.53.1.1 ns.s30.lab A +norec

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 ns.s30.lab A +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 24578
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 1f1e54ecf9bb4058010000006b1e7de34ba4449fb118e448 (good)
;; QUESTION SECTION:
;ns.s30.lab.                    IN      A

;; ANSWER SECTION:
ns.s30.lab.             120     IN      A       10.53.1.1

;; AUTHORITY SECTION:
s30.lab.                120     IN      NS      ns.s30.lab.

;; Query time: 1 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Sun Dec 13 11:13:39 UTC 2026
;; MSG SIZE  rcvd: 97

root@ns-s30:/# dig ns.s30.lab A +trace

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> ns.s30.lab A +trace
;; global options: +cmd
.                       86400   IN      NS      a.root-servers.net.
;; Received 59 bytes from 10.53.0.53#53(10.53.0.53) in 322 ms

lab.                    172800  IN      NS      ns1.nic.lab.
;; Received 111 bytes from 10.53.0.2#53(a.root-servers.net) in 80 ms

s30.lab.                3600    IN      NS      ns.s30.lab.
;; Received 97 bytes from 10.53.0.3#53(ns1.nic.lab) in 41 ms

ns.s30.lab.             120     IN      A       10.53.1.1
s30.lab.                120     IN      NS      ns.s30.lab.
;; Received 97 bytes from 10.53.1.1#53(ns.s30.lab) in 0 ms

root@ns-s30:/# dig @10.53.0.3 s30.lab NS +norec

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.3 s30.lab NS +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 63734
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 9078b47461aa915e010000006b1e7deda43a3fa324f3af93 (good)
;; QUESTION SECTION:
;s30.lab.                       IN      NS

;; AUTHORITY SECTION:
s30.lab.                3600    IN      NS      ns.s30.lab.

;; ADDITIONAL SECTION:
ns.s30.lab.             3600    IN      A       10.53.1.1

;; Query time: 40 msec
;; SERVER: 10.53.0.3#53(10.53.0.3) (UDP)
;; WHEN: Sun Dec 13 11:13:49 UTC 2026
;; MSG SIZE  rcvd: 97

root@ns-s30:/# dig @10.53.1.1 s30.lab NS +norec

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 s30.lab NS +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 49114
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 1f9003517bd3523a010000006b1e7df2e19c8b904ecf08a4 (good)
;; QUESTION SECTION:
;s30.lab.                       IN      NS

;; ANSWER SECTION:
s30.lab.                120     IN      NS      ns.s30.lab.

;; ADDITIONAL SECTION:
ns.s30.lab.             120     IN      A       10.53.1.1

;; Query time: 0 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Sun Dec 13 11:13:54 UTC 2026
;; MSG SIZE  rcvd: 97

root@ns-s30:/# 

```

| Сервер | status | flags | ANSWER | AUTHORITY | ADDITIONAL |
|---|---|---|---|---|---|
| 10.53.0.2 |NOERROR|qr|0|1|2|
| 10.53.0.3 |NOERROR|qr|0|1|2|
| 10.53.1.1 |NOERROR|qr|1|1|1|

Вивід `dig ns.sNN.lab A +trace`:

```root@ns-s30:/# dig ns.s30.lab A +trace

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> ns.s30.lab A +trace
;; global options: +cmd
.                       86400   IN      NS      a.root-servers.net.
;; Received 59 bytes from 10.53.0.53#53(10.53.0.53) in 322 ms

lab.                    172800  IN      NS      ns1.nic.lab.
;; Received 111 bytes from 10.53.0.2#53(a.root-servers.net) in 80 ms

s30.lab.                3600    IN      NS      ns.s30.lab.
;; Received 97 bytes from 10.53.0.3#53(ns1.nic.lab) in 41 ms

ns.s30.lab.             120     IN      A       10.53.1.1
s30.lab.                120     IN      NS      ns.s30.lab.
;; Received 97 bytes from 10.53.1.1#53(ns.s30.lab) in 0 ms

```

| Запит | TTL запису NS | Прапорець `aa` | Секція, у якій міститься NS |
|---|---|---|---|
| `dig @10.53.0.3 sNN.lab NS +norec` |3600|Відсутній|AUTHORITY|
| `dig @10.53.1.1 sNN.lab NS +norec` |120|Присутній|ANSWER|

1. Які відповіді є відсиланнями і за якими ознаками це визначено? -
Відсиланнями є відповіді 10.53.0.2 і 10.53.0.3. Ознаки: секція ANSWER порожня, у AUTHORITY лежать записи NS (делегування), прапорця aa немає. Відповідь 10.53.1.1 не є відсиланням: є aa і шуканий запис у ANSWER

2. Для чого у відповіді TLD присутній запис у секції ADDITIONAL і що сталося б, якби його не було? -
Запис у ADDITIONAL потрібен, бо сервер ns.s30.lab лежить усередині зони, яку він сам обслуговує. Щоб дізнатися його адресу, треба спитати цей сервер а щоб його спитати, треба знати адресу. Glue розриває це коло і одразу дає 10.53.1.1. Без нього резолвер не зміг би дійти до сервера зони, і ім'я не зарезолвилося

3. Яка з двох копій запису NS є авторитативною і чому? -
Авторитативна копія NS на 10.53.1.1: у відповіді є aa, запис у секції ANSWER, і сервер сам є власником зони. Копія на TLD є лише делегуванням, вона без aa і лежить в AUTHORITY

## Завдання 3. Заповнення власної зони

Вивід `zone-reload`:

```
root@ns-s30:/# zone-reload
zone s30.lab/IN: loaded serial 2026121201
OK
zone reload queued
```

<!-- Шість запитів до 10.53.1.1 з +norec, по одному на кожен рядок таблиці картки. -->

| Запис | status | Прапорець `aa` | Значення в ANSWER | TTL | Відповідає картці (так/ні) |
|---|---|---|---|---|---|
| `www` A |NOERROR|qr aa|10.53.0.80|120|так|
| псевдонім CNAME |NOERROR|qr aa|www.s30.lab.|120|так|
| `mail` A |NOERROR|qr aa|10.53.0.80|120|так|
| `@` MX |NOERROR|qr aa|25 mail.s30.lab.|120|так|
| `@` TXT |NOERROR|qr aa|"lab-token=0488c7da"|120|так|
| другий хост A |NOERROR|qr aa|10.53.0.81|25|так|

Порівняння відповідей резолвера та власного сервера:

```
root@ns-s30:/# dig blog.s30.lab
;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1
;; ANSWER SECTION:
blog.s30.lab.           120     IN      CNAME   www.s30.lab.
www.s30.lab.            120     IN      A       10.53.0.80

root@ns-s30:/# dig @10.53.1.1 blog.s30.lab +norec
;; flags: qr aa; QUERY: 1, ANSWER: 2, AUTHORITY: 1, ADDITIONAL: 2
;; ANSWER SECTION:
blog.s30.lab.           120     IN      CNAME   www.s30.lab.
www.s30.lab.            120     IN      A       10.53.0.80
;; AUTHORITY SECTION:
s30.lab.                120     IN      NS      ns.s30.lab.
;; ADDITIONAL SECTION:
ns.s30.lab.             120     IN      A       10.53.1.1

root@ns-s30:/# dig s30.lab MX
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; ANSWER SECTION:
s30.lab.                120     IN      MX      25 mail.s30.lab.

root@ns-s30:/# dig @10.53.1.1 s30.lab MX +norec
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 3
;; ANSWER SECTION:
s30.lab.                120     IN      MX      25 mail.s30.lab.
;; AUTHORITY SECTION:
s30.lab.                120     IN      NS      ns.s30.lab.
;; ADDITIONAL SECTION:
mail.s30.lab.           120     IN      A       10.53.0.80
ns.s30.lab.             120     IN      A       10.53.1.1
```

| Запит | flags | ANSWER (кількість, типи) | AUTHORITY (кількість, типи) | ADDITIONAL (кількість, типи) | TTL |
|---|---|---|---|---|---|
| псевдонім через resolver-a |qr rd ra|2 CNAME, A|0|1|120|
| псевдонім через 10.53.1.1 |qr aa|2 CNAME, A|1 NS|2|120|
| MX через resolver-a |qr rd ra|1 MX|0|1|120|
| MX через 10.53.1.1 |qr aa|1 MX|1 NS|2|120|

Пояснення відмінностей:
Авторитативний сервер 10.53.1.1 ставить прапорець aa, бо він є власником зони, і додає в AUTHORITY запис NS, а в ADDITIONAL адреси серверів. Резолвер 10.53.0.53 не є власником зони, тому ставить rd ra замість aa і повертає лише відповідь на питання, без секцій AUTHORITY та ADDITIONAL.

Повідомлення `zone-check` після тимчасового додавання `@ IN CNAME www`:

```
dns_master_load: /lab/zone/s30.lab.zone:21: s30.lab: CNAME and other data
zone s30.lab/IN: loading from master file /lab/zone/s30.lab.zone failed: CNAME and other data
zone s30.lab/IN: not loaded due to errors.
```

1. Який TTL має кожен запис зони і звідки це значення взято? -
Усі записи без явно вказаного TTL (www, blog, mail, MX, TXT, NS) мають TTL 120 с, взятий із директиви $TTL 120 на початку файлу зони. Запис canary має TTL 25 с, оскільки це значення вказано явно перед IN A.

2. Скільки записів містить секція ANSWER у відповіді на запит псевдоніма і чому? -
Секція ANSWER містить 2 записи (blog.s30.lab. IN CNAME www.s30.lab. та www.s30.lab. IN A 10.53.0.80), оскільки за замовчуванням dig запитує тип A, і DNS-сервер розгортає ланцюжок псевдоніма до кінцевої IP-адреси.

3. Чому запис CNAME неможливо розмістити для імені `@`? -

## Завдання 4. TTL і видимість змін

Два запити з інтервалом 5 с:

```
root@ns-s30:/# dig www.s30.lab +noall +answer
www.s30.lab.            120     IN      A       10.53.0.80
root@ns-s30:/# sleep 5
root@ns-s30:/# dig www.s30.lab +noall +answer
www.s30.lab.            107     IN      A       10.53.0.80

```

**Прогноз** (записати до вимірювання). Формула часу появи нової адреси через залишок R, найбільша можлива затримка: 120с

Перевірка, що сервер до `zone-reload` повертає стару адресу:

```
root@ns-s30:/# dig @10.53.1.1 www.s30.lab +norec +short
10.53.0.80
```

Залишок R і час (крок 4), час `zone-reload` (крок 5), перевірка на сервері (крок 6):

```
root@ns-s30:/# date +%T; dig www.s30.lab +noall +answer
12:23:51
www.s30.lab.            120     IN      A       10.53.0.80
root@ns-s30:/# zone-reload
zone s30.lab/IN: loaded serial 2026121202
OK
zone reload queued
root@ns-s30:/# date +%T
12:24:40
root@ns-s30:/# dig @10.53.1.1 www.s30.lab +norec +short
10.53.0.81
```

Очікуваний час появи нової адреси (підставити R у формулу): R = 120 - 49 = 71 с. 12:24:40 + 71 с = 12:25:51.

Вивід циклу спостереження (перші два рядки, два останні рядки зі старою адресою, рядок з новою адресою):

```
12:25:23 10.53.0.80
12:25:25 10.53.0.80
12:25:48 10.53.0.80
12:25:50 10.53.0.80
12:25:52 10.53.0.81
```

Рядок `server:` з відповіді `curl`:

| Час зміни | Очікуваний час | Спостережений час | Виміряна затримка, с | Прогноз, с |
|---|---|---|---|---|
|12:24:40|12:25:51|12:25:52|72|71|

1. Чим пояснюється розбіжність між прогнозом і виміряним значенням? - Розбіжність становить 1с. Цикл перевіряє адресу раз на 2 с, тому нову адресу видно на наступному опитуванні о 12:25:52, а не о 12:25:51 коли запис спливла в кеші.

2. Якою була б найбільша можлива затримка для цього запису і за яких умов? - Найбільша можлива затримка дорівнює TTL запису www, тобто 120 с. Вона виникла б, якби zone-reload виконали одразу після того, як resolver-a закешував запис зі свіжим TTL 120 с

3. Як слід діяти, щоб перенести сервіс на нову адресу, якщо TTL запису становить 86 400 с? - За добу до переносу знизити TTL запису до малого значення і перезавантажити зону. Коли старий TTL спливе в усіх кешах, змінити адресу

## Завдання 5. Негативне кешування

**Прогноз** (записати до вимірювання). Формула за RFC 2308 і розраховане значення: Запит імені new.s30.lab поверне статус NXDOMAIN. Резолвер закешує цю негативну відповідь на 15 секунд.

Перевірка, що сервер до `zone-reload` повертає `NXDOMAIN`:

```
root@ns-s30:/# dig @10.53.1.1 new.s30.lab +norec

;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 17573
;; flags: qr aa; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1
;; QUESTION SECTION:
;new.s30.lab.                   IN      A
;; AUTHORITY SECTION:
s30.lab.                15      IN      SOA     ns.s30.lab. admin.s30.lab. 2026121202 3600 600 86400 30
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
```

Запит через resolver-a (крок 3), час `zone-reload` (крок 4), перевірка на сервері (крок 5):

```
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 42764
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;new.s30.lab.                   IN      A

;; AUTHORITY SECTION:
s30.lab.                15      IN      SOA     ns.s30.lab. admin.s30.lab. 2026121202 3600 600 86400 30

;; Query time: 401 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
```

Вивід циклу спостереження (перші два рядки, останній рядок з `NXDOMAIN`, перший рядок з `NOERROR`):

```
13:11:53 status: NXDOMAIN
13:11:54 status: NXDOMAIN
13:12:08 status: NXDOMAIN
13:12:09 status: NOERROR
```

| Негативну відповідь закешовано | Запис створено | Ім'я резолвиться через resolver-a | Виміряно, с | Прогноз, с |
|---|---|---|---|---|
|13:11:53|13:11:53|13:12:09|16|15|

<!-- Якщо завдання повторювалося з іншим ім'ям (new2-…), зазначити це й причину. -->

1. Чому тривалість негативного кешування визначається записом SOA, а не записом, який запитували? - Тому що запитуваного запису не існує, тому в нього немає власного TTL

2. Чи збігається TTL запису SOA в секції AUTHORITY з TTL запису SOA у файлі зони? Поясніть. - У відповіді від авторитативного сервера (10.53.1.1) Так, збігається, бо це менше з двох значень у SOA. А коли відповідь іде з кешу резолвера(10.53.0.53), TTL щосекунди зменшується, показуючи, скільки часу залишилось до кінця кешування

3. Скрипт розгортання перевіряє ім'я сервісу до створення запису, а потім одразу після. Що він побачить і як це виправити? - Перша перевірка отримає NXDOMAIN, і резолвер закешує це на 15 секунд. Тому друга перевірка одразу після створення запису все одно побачить NXDOMAIN із кешу. Щоб це виправити питати напряму в авторитативного сервера або просто почекати, поки закінчиться кеш

## Завдання 6. Затримка пошуку імені

**Прогноз** (записати до вимірювання). До яких серверів звернеться resolver-a:

| Ім'я | Перший запит | Повторний запит |
|---|---|---|
| A: нове ім'я у власній зоні | | |
| B: нове ім'я в зоні `lab.` | | |
| C: ім'я в неіснуючому TLD | | |
| D: `www.sNN.lab` після перезапуску резолвера | | |

Вивід вимірювань:

```text

```

| Ім'я | Перший запит, мс | Повторний, мс | Сервери, до яких звернувся резолвер (за журналами) |
|---|---|---|---|
| A | | | |
| B | | | |
| C | | | |
| D | | | |

Значення `time_namelookup` з `curl` після перезапуску резолвера:

Фрагменти журналів запитів root, TLD і власного сервера для рядка D:

```text

```

1. Яку затримку вносить кожен із серверів root, TLD і власний сервер? Покажіть, з яких рядків таблиці це випливає.

2. Чому в рядку A перший запит не проходить через root і TLD, хоча ім'я нове?

3. Вебсторінка завантажує ресурси з п'яти різних доменів. Як це впливає на час першого відкриття сторінки?

## Завдання 7. Інцидент: зупинка власного сервера

**Прогноз** (записати до вимірювання). Що поверне кожен резолвер після зупинки сервера та спливання TTL і скільки часу займе відповідь:

Кешування запису в обох резолверах (крок 2) і час зупинки сервера (крок 3):

```text

```

Запити із заміром часу (крок 5):

```text

```

| Запит | status або тайм-аут | ANSWER, TTL | `real` |
|---|---|---|---|
| resolver-a, перший | | | |
| resolver-a, другий | | | |
| resolver-b | | | |

Час `named-start` і вивід циклу спостереження до першої успішної відповіді (крок 6):

```text

```

Перевірка після завдання (`dig @10.53.1.1 sNN.lab SOA +norec +short`):

```text

```

### Постмортем

1. Що сталося:
2. Вплив на клієнтів resolver-a і resolver-b:
3. Хронологія з виміряним часом:
4. Чому кеш допоміг або не допоміг:
5. Що слід змінити:

1. Який TTL мав запис у відповіді resolver-b і навіщо такий TTL?

2. Порівняйте результат і тривалість двох запитів до resolver-a. Якщо вони різняться, сформулюйте гіпотезу щодо причини; якщо ні, поясніть, що робить резолвер протягом цього часу.

3. Чому після `named-start` ім'я через resolver-a зарезолвилося не одразу?

4. У якій ситуації serve-stale шкодить, а не допомагає? Пов'яжіть відповідь із завданням 4.

## Фінальний файл зони

<!-- Повний вміст stand/students/sNN/zone/sNN.lab.zone після завершення роботи. -->

```text

```

## Висновки

**Що виявилося несподіваним.** Результат, який не збігся з очікуванням, і рядок виводу, де це видно:

**Яке питання залишилося без відповіді.** Що саме не вдалося пояснити; до якого рядка виводу це стосується; що вже перевірено (RFC, документація, додатковий експеримент на стенді) і що з'ясувати не вдалося:

## Декларація використання ШІ

Використовувалися інструменти ШІ: <!-- так / ні -->

<!-- Якщо так, заповнити таблицю: один рядок на кожне звернення, що вплинуло на звіт. Промпт наводити дослівно. -->

| № | Інструмент | Промпт (дослівно) | Що використано у звіті і що змінено самостійно |
|---|---|---|---|
| 1 | | | |
