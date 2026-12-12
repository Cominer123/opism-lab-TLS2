# Лабораторна робота 2. TLS та сертифікати

| Поле | Значення |
| --- | --- |
| ПІБ | Магомедов Ельдар |
| Група | ІПЗ 2 |
| Ідентифікатор | s20 (використаний на стенді) |
| Дата виконання | 12.12.2026 |
| Середовище | GitHub Codespaces, Docker (Ubuntu 24.04) |
| Версія OpenSSL | OpenSSL 3.0.13 30 Jan 2024 (Library: OpenSSL 3.0.13 30 Jan 2024) |

## Параметри варіанта

| Параметр | Значення |
| --- | --- |
| Віддалений сервер | edge.s20.lab |
| Імена для сертифіката | www.s20.lab, shop.s20.lab |
| Ваш сервер (IP) | 10.53.1.1 |

## Завдання 1. HTTP і HTTPS у дампі трафіку

Результати отримано під час нового запуску стенда 12.12.2026.

**Вивід кроку 1.1:**

```text
[1] 37
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
server: web
Host: edge.s20.lab
SNI:
protocol: HTTP/1.1
client: 10.53.1.1
10 packets captured
10 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 8 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 80' > t1-http.txt
13:38:40.375129 IP 10.53.1.1.42086 > 10.53.0.80.80: Flags [P.], seq 1:76, ack 1, win 502, options [nop,nop,TS val 2262783817 ecr 2390718190], length 75: HTTP: GET / HTTP/1.1
..WI..v.GET / HTTP/1.1
Host: edge.s20.lab
server: web
Host: edge.s20.lab
```


**Вивід кроку 1.2:**

```text
[1] 51
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
server: web
Host: edge.s20.lab
SNI: edge.s20.lab
protocol: HTTP/2.0 TLSv1.3
client: 10.53.1.1
23 packets captured
23 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 8 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 443' > t1-https.txt
0
1
```


| Що шукали в дампі | HTTP | HTTPS |
| --- | --- | --- |
| рядок запиту `GET /` | Видно | Не видно |
| заголовок `Host` | Видно | Не видно |
| тіло відповіді (`server: web`) | Видно | Не видно |
| ім'я віддаленого сервера (кількість входжень) | 2 | 1 |

**У якому повідомленні і в якому полі передається ім'я сервера, яке видно в дампі HTTPS?**

Відповідь: У повідомленні ClientHello, у розширенні `server_name` (SNI).

**Чому рядок `SNI:` у відповіді сервера порожній для HTTP і заповнений для HTTPS?**

Відповідь: Для HTTP TLS не використовується, тому SNI порожній. У HTTPS ім'я сервера передається під час рукостискання TLS.

**Рядок `protocol:` показує HTTP/1.1 для запиту по HTTP і HTTP/2.0 для запиту по HTTPS, хоча обидва запити виконано однією командою `curl` без додаткових ключів. Що визначило версію HTTP у другому випадку?**

Відповідь: Версію HTTP узгодили через ALPN під час рукостискання TLS. Сервер вибрав `h2` (HTTP/2).


## Завдання 2. Рукостискання по записах

**Вивід кроку 2.1 (TLS 1.3):**

```text
Sent Record
  Content Type = Handshake (22)
    ClientHello, Length=323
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
    Certificate, Length=974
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


**Вивід кроку 2.2 (TLS 1.2):**

```text
Sent Record
  Content Type = Handshake (22)
    ClientHello, Length=218
Received Record
  Content Type = Handshake (22)
    ServerHello, Length=74
Received Record
  Content Type = Handshake (22)
    Certificate, Length=969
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


**TLS 1.3**

| № | Напрям | `Content Type` | `Inner Content Type` | Повідомлення | `Length` |
| --- | --- | --- | --- | --- | --- |
| 1 | Клієнт → сервер | Handshake (22) | — | ClientHello | 323 |
| 2 | Сервер → клієнт | Handshake (22) | — | ServerHello | 118 |
| 3 | Сервер → клієнт | ChangeCipherSpec (20) | — | ChangeCipherSpec | — |
| 4 | Сервер → клієнт | ApplicationData (23) | Handshake (22) | EncryptedExtensions | 15 |
| 5 | Сервер → клієнт | ApplicationData (23) | Handshake (22) | Certificate | 974 |
| 6 | Сервер → клієнт | ApplicationData (23) | Handshake (22) | CertificateVerify | 75 |
| 7 | Сервер → клієнт | ApplicationData (23) | Handshake (22) | Finished | 48 |
| 8 | Клієнт → сервер | ChangeCipherSpec (20) | — | ChangeCipherSpec | — |
| 9 | Клієнт → сервер | ApplicationData (23) | Handshake (22) | Finished | 48 |
| 10 | Клієнт → сервер | ApplicationData (23) | Alert (21) | Alert | — |

**TLS 1.2**

| № | Напрям | `Content Type` | `Inner Content Type` | Повідомлення | `Length` |
| --- | --- | --- | --- | --- | --- |
| 1 | Клієнт → сервер | Handshake (22) | — | ClientHello | 218 |
| 2 | Сервер → клієнт | Handshake (22) | — | ServerHello | 74 |
| 3 | Сервер → клієнт | Handshake (22) | — | Certificate | 969 |
| 4 | Сервер → клієнт | Handshake (22) | — | ServerKeyExchange | 111 |
| 5 | Сервер → клієнт | Handshake (22) | — | ServerHelloDone | 0 |
| 6 | Клієнт → сервер | Handshake (22) | — | ClientKeyExchange | 33 |
| 7 | Клієнт → сервер | ChangeCipherSpec (20) | — | ChangeCipherSpec | — |
| 8 | Клієнт → сервер | Handshake (22) | — | Finished | 12 |
| 9 | Сервер → клієнт | Handshake (22) | — | NewSessionTicket | 214 |
| 10 | Сервер → клієнт | ChangeCipherSpec (20) | — | ChangeCipherSpec | — |
| 11 | Сервер → клієнт | Handshake (22) | — | Finished | 12 |
| 12 | Сервер → клієнт | ApplicationData (23) | — | ApplicationData | — |
| 13 | Клієнт → сервер | Alert (21) | — | Alert | — |

**Вивід кроків 2.3 і 2.4:**

```text
extension_type=server_name(0), length=17
  0000 - 00 0f 00 00 0c 65 64 67-65 2e 73 32 30 2e 6c   .....edge.s20.l
  000f - 61 62                                          ab
extension_type=ec_point_formats(11), length=4
[1] 78
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
22 packets captured
22 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 6 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 443' > t2-dump-$v.txt
TLS 1.3: 0
[1] 84
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
21 packets captured
21 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 6 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 443' > t2-dump-$v.txt
TLS 1.2: 2
```


| Показник | TLS 1.3 | TLS 1.2 |
| --- | --- | --- |
| Довжина ClientHello, байт | 323 | 218 |
| Номер першого запису, тип якого спостерігач не бачить | 4 | Зовнішній тип видимий; перше зашифроване повідомлення №8 (Finished) |
| Кількість RTT від ClientHello до першого HTTP-запиту | 1 | 2 |
| Чи видно сертифікат у дампі (результат 2.4) | Ні (0) | Так (2) |
| Обраний протокол ALPN | h2 | h2 |

**За якими рядками виводу 2.1 визначено, з якого запису починається шифрування? Що бачить спостерігач замість типу кожного наступного запису?**

Відповідь: Шифрування починається із запису №4. У ньому є `Content Type = ApplicationData (23)` та `Inner Content Type = Handshake (22)`. Спостерігач бачить ApplicationData, а внутрішній тип прихований. Службовий ChangeCipherSpec не шифрується.

**Чому ClientHello у TLS 1.3 довший, ніж у TLS 1.2? Назвіть розширення, яке за рахунок цього скорочує рукостискання на один RTT.**

Відповідь: У TLS 1.3 ClientHello містить більше розширень, зокрема `key_share`. Клієнт одразу передає свою частину ключового обміну, тому економиться один RTT.

**Довжина розширення `server_name` у виводі 2.3 становить 17 байт для імені з 12 символів. З яких частин складається це значення і яким воно буде для вашого імені?**

Відповідь: 2 байти — довжина списку, 1 — тип імені, 2 — довжина імені, 12 — саме ім'я `edge.s20.lab`. Разом 17 байтів.

**Навіщо в TLS 1.3 передається запис ChangeCipherSpec, якщо в рукостисканні він нічого не змінює?**

Відповідь: Для сумісності зі старими мережевими пристроями. На шифрування в TLS 1.3 цей запис не впливає.


## Завдання 3. Сертифікат для власного сервера

**Вивід кроків 3.1 і 3.2:**

```text
збережено /lab/tls/acme-root.crt
subject=CN = Pebble Root CA 5dc668
notBefore=Dec 12 13:35:51 2026 GMT
notAfter=Dec 12 13:35:51 2056 GMT
curl: (60) SSL certificate problem: self-signed certificate
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the web page mentioned above.
```


**Вивід кроку 3.3 (останні рядки `lego` і рядки журналу nginx):**

```text
…
2026/12/12 13:46:40 [INFO] [www.s20.lab] acme: Could not find solver for: tls-alpn-01
2026/12/12 13:46:40 [INFO] [www.s20.lab] acme: use http-01 solver
2026/12/12 13:46:40 [INFO] [shop.s20.lab] acme: Could not find solver for: tls-alpn-01
2026/12/12 13:46:40 [INFO] [shop.s20.lab] acme: use http-01 solver
2026/12/12 13:46:40 [INFO] [www.s20.lab] acme: Trying to solve HTTP-01
2026/12/12 13:46:45 [INFO] [www.s20.lab] The server validated our request
2026/12/12 13:46:45 [INFO] [shop.s20.lab] acme: Trying to solve HTTP-01
2026/12/12 13:46:51 [INFO] [shop.s20.lab] The server validated our request
2026/12/12 13:46:51 [INFO] [www.s20.lab, shop.s20.lab] acme: Validations succeeded; requesting certificates
2026/12/12 13:46:51 [INFO] Wait for certificate [timeout: 30s, interval: 500ms]
2026/12/12 13:46:51 [INFO] [www.s20.lab] Server responded with a certificate.
10.53.0.10 - - [12/Dec/2026:13:46:40 +0000] "GET /.well-known/acme-challenge/O5WXLdLs0TEhGSmmqzBSn-3iLQYv6W4FQYvPoNWQr6k HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [12/Dec/2026:13:46:40 +0000] "GET /.well-known/acme-challenge/O5WXLdLs0TEhGSmmqzBSn-3iLQYv6W4FQYvPoNWQr6k HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [12/Dec/2026:13:46:40 +0000] "GET /.well-known/acme-challenge/O5WXLdLs0TEhGSmmqzBSn-3iLQYv6W4FQYvPoNWQr6k HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [12/Dec/2026:13:46:45 +0000] "GET /.well-known/acme-challenge/AqNsZhUgCImWxY7xI9ekinOxGS4X1PhCcRMtuRfXgVs HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [12/Dec/2026:13:46:45 +0000] "GET /.well-known/acme-challenge/AqNsZhUgCImWxY7xI9ekinOxGS4X1PhCcRMtuRfXgVs HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [12/Dec/2026:13:46:45 +0000] "GET /.well-known/acme-challenge/AqNsZhUgCImWxY7xI9ekinOxGS4X1PhCcRMtuRfXgVs HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
```


**Вивід кроку 3.4:**

```text
subject=CN = www.s20.lab
issuer=CN = Pebble Intermediate CA 52fa4b
notBefore=Dec 12 13:46:51 2026 GMT
notAfter=Dec 12 13:46:50 2031 GMT
serial=2204857C63F865EA
X509v3 Subject Alternative Name:
    DNS:www.s20.lab, DNS:shop.s20.lab
subject=CN = Pebble Intermediate CA 52fa4b
issuer=CN = Pebble Root CA 5dc668
```


**Вивід кроку 3.5:**

```text
nginx: the configuration file /lab/nginx.conf syntax is ok
nginx: configuration file /lab/nginx.conf test is successful
2026/12/12 13:48:11 [notice] 110#110: signal process started
curl: (60) SSL certificate problem: unable to get local issuer certificate
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the web page mentioned above.
Certificate chain
 0 s:CN = www.s20.lab
   i:CN = Pebble Intermediate CA 52fa4b
   a:PKEY: id-ecPublicKey, 256 (bit); sigalg: RSA-SHA256
   v:NotBefore: Dec 12 13:46:51 2026 GMT; NotAfter: Dec 12 13:46:50 2031 GMT
---
Verify return code: 21 (unable to verify the first certificate)
```


**Вивід кроку 3.6:**

```text
nginx: the configuration file /lab/nginx.conf syntax is ok
nginx: configuration file /lab/nginx.conf test is successful
2026/12/12 13:49:47 [notice] 118#118: signal process started
server: s20 (https)
Host: www.s20.lab
SNI: www.s20.lab
protocol: TLSv1.3
Certificate chain
 0 s:CN = www.s20.lab
   i:CN = Pebble Intermediate CA 52fa4b
   a:PKEY: id-ecPublicKey, 256 (bit); sigalg: RSA-SHA256
   v:NotBefore: Dec 12 13:46:51 2026 GMT; NotAfter: Dec 12 13:46:50 2031 GMT
 1 s:CN = Pebble Intermediate CA 52fa4b
   i:CN = Pebble Root CA 5dc668
   a:PKEY: rsaEncryption, 2048 (bit); sigalg: RSA-SHA256
   v:NotBefore: Dec 12 13:35:51 2026 GMT; NotAfter: Dec 12 13:35:51 2056 GMT
---
Verify return code: 0 (ok)
server: s20 (https)
Host: shop.s20.lab
SNI: shop.s20.lab
protocol: TLSv1.3
```


| Параметр | Значення |
| --- | --- |
| Видавець сертифіката сервера | Pebble Intermediate CA 52fa4b |
| Видавець сертифіката видавця | Pebble Root CA 5dc668 |
| Імена в SAN | DNS:www.s20.lab, DNS:shop.s20.lab |
| Строк дії (від – до) | Dec 12 13:46:51 2026 GMT – Dec 12 13:46:50 2031 GMT |
| Тип ключа сервера і алгоритм підпису | id-ecPublicKey, 256 bit; RSA-SHA256 |
| Кількість сертифікатів, які надсилає сервер, у кроці 3.5 і в кроці 3.6 | 1 і 2 відповідно |

**Хто і як перевірив, що ви контролюєте обидва імена? Вкажіть рядки виводу, які це підтверджують.**

Відповідь: Обидва імені перевірив центр Pebble через HTTP-01. Він отримав файли перевірки з nginx. Це видно за рядками `The server validated our request` для обох імен та кодом 200 у журналі nginx.

**Чому в кроці 3.5 перевірка не пройшла, хоча корінь центру сертифікації вказано в `--cacert`, а сертифікат виданий правильно?**

Відповідь: Сервер не надіслав проміжний сертифікат. Через це клієнт не зміг побудувати ланцюжок до довіреного кореня.

**У виводі ланцюжка для сертифіката сервера вказано `id-ecPublicKey` і `RSA-SHA256`. Що означає кожне з цих значень і чому вони не суперечать одне одному?**

Відповідь: `id-ecPublicKey` — тип ключа самого сервера, а `RSA-SHA256` — алгоритм, яким центр сертифікації підписав сертифікат. Це різні ключі, тому суперечності немає.

**Що станеться з перевіркою вашого сервера після перезапуску стенда і чому? Що в реальній інфраструктурі відповідає цій ситуації?**

Відповідь: Після перезапуску Pebble створить новий корінь, тому старий сертифікат не пройде перевірку з новим коренем. У реальній мережі це схоже на заміну ключів центру сертифікації без збереження довіри до старого кореня.


## Завдання 4. Діагностика несправностей

**Вивід кроку 4.1:**

```text
=== f1.s20.lab
curl: (60) SSL certificate problem: unable to get local issuer certificate
Certificate chain
 0 s:CN = f1.s20.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Dec 12 13:35:50 2026 GMT; NotAfter: Mar 12 13:35:50 2027 GMT
---
Verify return code: 21 (unable to verify the first certificate)
=== f2.s20.lab
curl: (60) SSL certificate problem: unable to get local issuer certificate
Certificate chain
 0 s:CN = f2.s20.lab
   i:O = Foreign Org, CN = Foreign Intermediate CA
   v:NotBefore: Dec 12 13:35:50 2026 GMT; NotAfter: Mar 12 13:35:50 2027 GMT
 1 s:O = Foreign Org, CN = Foreign Intermediate CA
   i:O = Foreign Org, CN = Foreign Root CA
   v:NotBefore: Dec 12 13:35:49 2026 GMT; NotAfter: Dec 11 13:35:49 2031 GMT
---
Verify return code: 20 (unable to get local issuer certificate)
=== f3.s20.lab
curl: (60) SSL certificate problem: self-signed certificate
Certificate chain
 0 s:CN = f3.s20.lab
   i:CN = f3.s20.lab
   v:NotBefore: Dec 12 13:35:50 2026 GMT; NotAfter: Mar 12 13:35:50 2027 GMT
---
Verify return code: 18 (self-signed certificate)
=== f4.s20.lab
server: web, f4
Certificate chain
 0 s:CN = f4.s20.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Dec 12 13:35:50 2026 GMT; NotAfter: Mar 12 13:35:50 2027 GMT
 1 s:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   i:O = OPISM Lab, CN = OPISM Stand Root CA
   v:NotBefore: Dec 12 13:35:49 2026 GMT; NotAfter: Dec 11 13:35:49 2031 GMT
---
Verify return code: 0 (ok)
=== f5.s20.lab
curl: (60) SSL: no alternative certificate subject name matches target host name 'f5.s20.lab'
Certificate chain
 0 s:CN = old.s20.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Dec 12 13:35:50 2026 GMT; NotAfter: Mar 12 13:35:50 2027 GMT
 1 s:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   i:O = OPISM Lab, CN = OPISM Stand Root CA
   v:NotBefore: Dec 12 13:35:49 2026 GMT; NotAfter: Dec 11 13:35:49 2031 GMT
---
Verify return code: 0 (ok)
```


| Сервер | Помилка `curl` | `Verify return code` | Яка перевірка не пройшла | Рядок виводу, що це доводить | Що має змінити власник сервера |
| --- | --- | --- | --- | --- | --- |
| f1 | unable to get local issuer certificate | 21 | Неповний ланцюжок | `0 s:CN = f1.s20.lab`; запис 1 відсутній | Додати проміжний сертифікат |
| f2 | unable to get local issuer certificate | 20 | Недовірений корінь | `i:O = Foreign Org, CN = Foreign Root CA` | Отримати сертифікат від довіреного ЦС |
| f3 | self-signed certificate | 18 | Самопідписаний сертифікат | `s:CN = f3.s20.lab`; `i:CN = f3.s20.lab` | Замінити на сертифікат довіреного ЦС |
| f4 | Немає | 0 | Усі пройшли | `server: web, f4`; `Verify return code: 0 (ok)` | Не потрібно |
| f5 | no alternative certificate subject name matches target host name | 0 | Невідповідність імені | `0 s:CN = old.s20.lab`; помилка curl про f5.s20.lab | Перевидати сертифікат із SAN f5.s20.lab |

**Для сервера з помилкою `unable to get local issuer certificate` визначте, яка це несправність: сервер не надсилає проміжний сертифікат чи сертифікат виданий центром, якому клієнт не довіряє. Чим ці дві несправності відрізняються у виводі `openssl s_client`?**

Відповідь: У f1 немає проміжного сертифіката: у ланцюжку лише один запис, код 21. У f2 проміжний сертифікат є, але його видав недовірений Foreign Root CA, код 20.

**Якщо серед ваших серверів є сервер з невідповідним ім'ям, чому `openssl s_client` повертає для нього `Verify return code: 0 (ok)`, а `curl` повідомляє про помилку? Якщо такого сервера немає, дайте відповідь для загального випадку.**

Відповідь: `openssl s_client` без `-verify_hostname` не перевіряє ім'я сервера. У f5 ланцюжок правильний, але сертифікат має ім'я `old.s20.lab`, а curl звертається до `f5.s20.lab`.

**Які з п'яти серверів відповіли б на запит `curl -k`? Що при цьому втрачається порівняно з `--cacert`?**

Відповідь: Усі п'ять серверів мали б відповісти. З `-k` шифрування залишається, але клієнт не перевіряє сертифікат та ім'я сервера.


## Завдання 5. Ціна нового з'єднання

**Прогноз** (без урахування DNS, записаний до вимірювання). Скільки RTT мине до завершення кожного етапу:

| Етап | TLS 1.3, нове з'єднання | TLS 1.2, нове з'єднання | Повторне використання з'єднання |
| --- | --- | --- | --- |
| `time_connect` | 1 RTT | 1 RTT | 0 |
| `time_appconnect` | 2 RTT | 3 RTT | 0 |
| `time_starttransfer` | 3 RTT | 4 RTT | 1 RTT |

**Вивід кроків 5.2 і 5.3:**

```text
=== TLS 1.3
0.051163 0.076343 0.104669 0.129999 0.130047 2 1
0.025408 0.050600 0.078817 0.104096 0.104143 2 1
0.025492 0.050581 0.079331 0.104631 0.104677 2 1
=== TLS 1.2
0.025676 0.050912 0.104421 0.129990 0.130096 2 1
0.025689 0.050786 0.104039 0.129697 0.129820 2 1
0.025397 0.050546 0.104325 0.130014 0.130115 2 1

0.050716 0.075844 0.104229 0.130341 0.130399 2 1
0.000017 0.000000 0.000000 0.025439 0.025489 2 0
0.000014 0.000000 0.000000 0.025257 0.025295 2 0
```


| Запит | `namelookup` | `connect` | `appconnect` | `starttransfer` | `total` | `num_connects` |
| --- | --- | --- | --- | --- | --- | --- |
| TLS 1.3, нове | 0.025492 | 0.050600 | 0.079331 | 0.104631 | 0.104677 | 1 |
| TLS 1.2, нове | 0.025676 | 0.050786 | 0.104325 | 0.129990 | 0.130096 | 1 |
| 5.3, перший запит | 0.050716 | 0.075844 | 0.104229 | 0.130341 | 0.130399 | 1 |
| 5.3, другий запит | 0.000017 | 0.000000 | 0.000000 | 0.025439 | 0.025489 | 0 |
| 5.3, третій запит | 0.000014 | 0.000000 | 0.000000 | 0.025257 | 0.025295 | 0 |

Час наведено в секундах. Для нових з'єднань у таблиці використано медіану кожного показника з трьох вимірювань.

**RTT, визначений вимірюванням, і з якого значення його визначено:**

0,050600 − 0,025408 = 0,025192 с ≈ 25 мс (друге вимірювання TLS 1.3).

**Виразіть кожне виміряне значення через RTT. Де вимірювання відрізняється від цілого числа RTT і чим це пояснюється?**

Відповідь: Поділив кожне значення на RTT = 0,025 с.

| Запит | DNS | TCP | TLS | Перший байт | Загальний час |
| --- | --- | --- | --- | --- | --- |
| TLS 1.3 №1 | 2.05 | 3.05 | 4.19 | 5.20 | 5.20 |
| TLS 1.3 №2 | 1.02 | 2.02 | 3.15 | 4.16 | 4.17 |
| TLS 1.3 №3 | 1.02 | 2.02 | 3.17 | 4.19 | 4.19 |
| TLS 1.2 №1 | 1.03 | 2.04 | 4.18 | 5.20 | 5.20 |
| TLS 1.2 №2 | 1.03 | 2.03 | 4.16 | 5.19 | 5.19 |
| TLS 1.2 №3 | 1.02 | 2.02 | 4.17 | 5.20 | 5.20 |
| 5.3 №1 | 2.03 | 3.03 | 4.17 | 5.21 | 5.22 |
| 5.3 №2 | 0.00 | 0.00 | 0.00 | 1.02 | 1.02 |
| 5.3 №3 | 0.00 | 0.00 | 0.00 | 1.01 | 1.01 |

Час трохи відрізняється від цілих RTT через обробку запитів та шифрування. У першому запиті TLS 1.3 та першому запиті кроку 5.3 DNS зайняв близько 2 RTT. При повторному використанні з'єднання DNS, TCP та TLS майже не потребують часу.

**Чому `time_namelookup` не близький до нуля, хоча резолвер уже має ім'я в кеші? За яких умов він був би приблизно вдвічі більшим?**

Відповідь: Навіть якщо ім'я є в кеші резолвера, запит до нього все одно йде через мережу. Час може бути вдвічі більшим, якщо клієнт послідовно робить два DNS-запити (наприклад, A та AAAA), кожен з яких займає приблизно один RTT.

**Сервіс виконує 200 послідовних запитів до цього сервера. Розрахуйте, скільки часу займе лише очікування мережі, якщо кожен запит встановлює нове з'єднання TLS 1.3, нове з'єднання TLS 1.2 і якщо всі запити йдуть через одне з'єднання.**

Відповідь: Без DNS, при RTT = 0,025 с:

- TLS 1.3: 200 × 3 × 0,025 = 15 с.
- TLS 1.2: 200 × 4 × 0,025 = 20 с.
- Одне з'єднання TLS 1.3: (200 + 2) × 0,025 = 5,05 с.

Якщо врахувати ще один RTT на DNS для кожного нового з'єднання, вийде 20 с, 25 с та 5,075 с відповідно.


## Висновки

**Що виявилося несподіваним.** Результат, який не збігся з очікуванням, і рядок виводу, де це видно:

Відповідь: Несподівано, що перший DNS-запит зайняв 0,051163 с, а наступний — лише 0,025408 с. При кешуванні очікувався приблизно один RTT на DNS.


**Яке питання залишилося без відповіді.** Що саме не вдалося пояснити; до якого рядка виводу це стосується; що вже перевірено і що з'ясувати не вдалося:

Відповідь: Чому перший DNS-запит був удвічі довшим? За вимірюваннями видно приблизно два RTT замість одного. Без окремого дампа DNS точну причину встановити не вдалося.


## Декларація використання ШІ

Використовувалися інструменти ШІ: так

| № | Інструмент | Промпт (дослівно) | Що використано у звіті і що змінено самостійно |
| --- | --- | --- | --- |
| 1 | ChatGPT | тоже самое (разом із бланком звіту) | Допомога з виконанням роботи за методичкою. Команди запускав самостійно. |
| 2 | ChatGPT | но это уже другое задание воот пример (разом із файлом прикладу) | Приклад використано для оформлення, не для вимірювань. |
| 3 | ChatGPT | дай логин и праоль | Допомога зі входом до термінала. |
| 4 | ChatGPT | вошёл | Покрокові команди для роботи зі стендом. |
| 5 | ChatGPT | Знімки екрана без текстових промптів (послідовно після кожного кроку) | Результати отримав самостійно на стенді; ШІ допоміг розібрати виводи та перенести їх у звіт. |
| 6 | ChatGPT | теперь оформление работы,помоги | Оформлення Markdown, відповіді на запитання та розрахунки RTT за моїми результатами. |
| 7 | ChatGPT | нет,мне новый надо сделать | Створення нового репозиторію для нового запуску. |
| 8 | ChatGPT | сделал | Перехід до оформлення звіту в новому репозиторії. |
| 9 | ChatGPT | https://github.com/Cominer123/opism-lab-TLS2/edit/main/README.md | Заповнення README.md за результатами останнього запуску. |

Примітка: вивід команд перенесено зі знімків екрана; можливі дрібні відмінності у пробілах і символах дампа. Повний текст початкового промпту містив сам бланк звіту, а приклад був окремим файлом. Пароль стенда та приватні ключі не публікувалися.


