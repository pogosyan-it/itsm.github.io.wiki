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

Помимо возможности обработки HTTP запросов, nginx позволяет проксировать такие протоколы, как **SMTP, IMAP, POP3**, а также TCP и UDP. Так что, если вы вдруг располагаете фермой smtp серверов, то nginx позволит вам забалансировать на них нагрузку.

## Кофиг Nginx <a name="config"></a>
В разных дистрибутивах используются разные пути для конфигурации nginx. К примеру, в ubuntu создатели пакета разделили конфигурацию, добавив папки **/etc/nginx/sites-available и /etc/nginx/sites-enabled**, а при установке из официальных репозиториев nginx будет доступна только папка **/etc/nginx/conf.d**  
В 1-м варианте конфигурационный файл хранится в каталоге sites-available, а в каталоге sites-enabled создается симлинк на него, что позволяет при необходимости подключать/отключать часть конфигурации без удаления самого файла. Файлы конфигурации желательно называть в соответствии с DNS именами
(your.domain.com.conf)
Во 2-м случае файлы кофигурации  кладут в /etc/nginx/conf.d с расширением conf. Эти конфиги инклюдятся в главном файле nginx.conf, который разбит на следущие секции:  
**main** -  базовые директивы конфигурации (имя пользователя, под которым работает сервер, путь до pid файла и т.д.)  
**events** - Параметры обработкаи подключения.   
**http** -  Основная секция, задаются основные параметры. В нее обычно добавляют **include /etc/nginx/conf.d/*.conf; ** 
**servers** подсекция http в ней описываются виртуальные хосты, обрабатываемые nginx.  
В загруженных файлах пример конфигурации сервера с 3-мя виртуальными хостами. В общем виде такую конфигурацию можно представить в виде:  
`**cat your.site.com.conf**`  
`server {`   
         `listen 80` 
         `server_name  first.your.site.com;` 
         `location / {`  
             `default_type text/plain;`  
             `return 201 "ALPHA\n";`  
        `}`  
`}`
`server {`    
       `listen 80`   
        `server_name second.your.site.com;`  
  
       `location / {`
`.................................... ` 
           `}`  
`}`

Проверка: `**curl -i -H "Host: first.your.site.com" http://127.0.0.1**`  
`HTTP/1.1 201 Created`
`Server: nginx/1.29.8`    
`Date: Sat, 25 Apr 2026 20:32:08 GMT`     
`Content-Type: text/plain`    
`Content-Length: 6`    
`Connection: keep-alive `     
`ALPHA`    





