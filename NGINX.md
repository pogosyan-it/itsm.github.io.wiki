#  NGINX
1. [Введение](#intro)
2. [Кофиг Nginx](#config)
3. [Virtual hosts](#vhosts)
   1. [Создание пользователя](#useradd)
4. [Variables](#vars)
   1. [Extra Variables ](#extravars)
   2. [Bash Variable](#bashvars)
   3. [Saving Facts into variables](#facts)
5. [Arrays](#array)
6. [Условия](#conditions)
   1. [Примеры плейбуков с условием](#examples)
7. [Циклы](#loops)
8. [Handlers](#hand)
9. [Роли](#loops)
10. [Перенаправление заданий](#delegate)

## Введение <a name="intro"></a>
С помощью telnet можно получить страничку с web сервера:  
master@DESKTOP-EQ3BMHT:~$ telnet yandex.ru 80  
Trying 77.88.55.88...  
Connected to yandex.ru.  
Escape character is '^]'.  
GET /index.html HTTP/1.1  
Host: yandex.ru  
X-Api-Key: 123  

HTTP/1.1 301 Moved permanently  
NEL: {"report_to": "network-errors", "max_age": 100, "success_fraction": 0.001, "failure_fraction": 0.1}  
Date: Sun, 03 May 2026 16:54:50 GMT  
Report-To: { "group": "network-errors", "max_age": 100, "endpoints": [{"url": "https://dr.yandex.net/nel", "priority": 1}, {"url": "https://dr2.yandex.net/nel", "priority": 2}]}

