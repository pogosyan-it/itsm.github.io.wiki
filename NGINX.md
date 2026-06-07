#  NGINX
1. [Введение](#intro)
2. [Кофиг Nginx](#config)
3. [Locations](#loc)
   1. [Именовынные locations](#named_loc)
   2. [Директивы Index and Try Files](#Try)
4. [Обработка статических файлов](#stat)
5. [Rewrite URL](#rewrite)
   1. [Флаги](#flags)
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
**cat your.site.com.conf** 
```nginx 
server {   
         listen 80  
         server_name  first.your.site.com; 
         location / {  
             default_type text/plain;  
             return 201 "ALPHA\n";  
        }  
}
server {    
       listen 80   
        server_name second.your.site.com;  
  
       location / {
.................................... 
           }  
}
```
Проверка: **curl -i -H "Host: first.your.site.com" http://127.0.0.1**  
`HTTP/1.1 201 Created`
`Server: nginx/1.29.8`    
`Date: Sat, 25 Apr 2026 20:32:08 GMT`     
`Content-Type: text/plain`    
`Content-Length: 6`    
`Connection: keep-alive `     
`ALPHA`    

## Locations <a name="loc"></a>
Nginx определяет с помощью раздела в конфиоге server {}, какой virtual host будет обрабатывать входящий запрос. Разберемся теперь, как nginx будет обрабатывать запрос, который попал в нужный virtual host  

Внутри определенного виртуального хоста nginx позволяет определить различную логику обработки в зависимости от строки запроса (/path/to/document.php).  
Рассмотрим пример:  
```nginx
server {    
    listen 80; 
    server_name example.com;  
   
   location / {    
        return 200;   
   }    
   
    location /admin {
        return 201;  
    }     
  location /test {  
        return 202;  
    }  
}  
```
При запросе http://example.com/index.html  будет получен ответ 200. При запросе http://example.com/admin/index.php  - получим ответ 201; ну и по http://example.com/test//admin/index.php - index.php.  
Механизм обработки запросов для определения куда именно перенаправить запрос очень похож на то как обрабатываются таблицы маршрутизации. Например, если вы определите маршруты для сетей 10.10.0.0/16 и 10.10.10.0/24 и вам придет пакет, который надо отправить компьютеру 10.10.10.45, то будет использован маршрут 10.10.10.0/24, поскольку он является более конкретным, нежели более общий 10.10.0.0/16.   
Можно указать конкретное совпадение с помощью   
**Модификатора** `=`.     
**Модификатор** `~` - регистрозависимое регулярное выражение  regexp. Имеет приоритет над location без модификторов:  
```nginx
location ~ \.Html$ {  
        return 200;  
    }
```  
На запрос http://example.com/admin/test.Html будет получен ответ - 200
Модификатор `^~` - повышает приоритет:  
```nginx
location ^~ /admin/ {  
        return 202;  
    }  
    
    location ~ \.Html$ { 
        return 200;
     }
```  
На запрос http://example.com/admin/test.Html будет получен ответ 202. См вложение Lesson2_Locations.txt).  


### Named Locations <a name="named_loc"></a>
```nginx
server {
    listen 80;
    
    root /var/www/html;
    
    error_page 404 = @not_found;
    
    location @not_found {
        rewrite ^(.*)$ /hello.txt break;
        root /tmp;
    }
}
```
В местоположение @notfound будут отправлены все запросы к ненайденным страницам, в котором происходим изменение запроса, а поиск будет происхдить в директории /tmp/. Такие конструкции недоступны извне и используются только для отладки с самого сервера или из локальной сети. 

### Директивы Index and Try Files <a name="try"></a>

Директива index задает файлы, которые nginx будет искать, если пользователь не указал их в своем запросе. Пример:

```nginx
server {
    listen 443;
    
    root /test;
    
    index hello_world.txt;
}
```

Если пользователь будет запрашивать страницы без указания файла (например, http://example.org/ или http://example.org/path/to/directory/), то nginx добавит в конце файл hello_world.txt и будет его искать. Указать можно несколько файлов, например, index index.html index.php, тогда nginx будет пытаться обработать сначала index.html, а если не найдет его, то будет пытаться обработать index.php.  
Директива **try_files** - наиболее часто используемая директива, позволяет проверить несколько файлов, может изменять их пути, а также перекидывать запросы на именованные location:  
```nginx
server {
    listen 80;
    server_name example.com;
    root /var/www/html;

    location / {
        # 1. Проверяет $uri (то, что запросил пользователь).
        # 2. Проверяет $uri/ (существует ли такая папка).
        # 3. Если ничего нет, отдает /index.html.
        try_files $uri $uri/ /index.html;
    }
}
```
## Обработка статических файлов <a name="stat"></a>  

Рассмотрим пример:  
```nginx
server {
    listen 80;
    
    root /var/www/html;
    
    location /new {
        root /tmp;
    }
}
```
Важно понимать что весь запрос пользователя добавляется в root, в нашем случае это /var/www/html. Создадим 2-е директории:
mkdir -p /var/www/html/TST/path && echo "TEST" > /var/www/html/TST/path/hello.txt. Допустим запрашиваем страницу http://example.org/TST/path/hello.txt -    
nginx будет использовать директорию /var/www/html/TST/path/ и в ней искать файл hello.txt так как он не может попасть в location /new:    

```
$ curl -D - -s http://example.org/test/path/hi.txt
HTTP/1.1 200 OK
Server: nginx/1.14.0 (Ubuntu)
Date: Sat, 13 Jun 2020 14:14:50 GMT
Content-Type: text/plain
Content-Length: 5
Last-Modified: Sat, 13 Jun 2020 14:14:18 GMT
Connection: keep-alive
ETag: "5ee4df3a-5"
Accept-Ranges: bytes

**test**
```
Теперь давайте рассмотрим location /new, предварительно создав внутри файл hello2.txt в /new/tmp/, тогда запрос страницы http://example.org/new/hello2.txt отдаст нам код 404, так как такой страницы найти не удалось. 
Так произашло потому что nginx взял из location /new путь /tmp и соединил его с путем указанным в запросе: /new/hello.txt. В итоге получилось: /tmp/new/hello2.txt. А так как такой директории нет (у нас директория /new/tmp/hello2.txt), то мы получили ошибку 404.   Чтобы избещать таких замен и повторений, нужно использовать директиву alias   
```nginx
server {
    listen 80;
    
    root /var/www/html;
    
    location /new {
        alias /tmp;
    }
}
```
Тогда при запросе страницы http://example.org/new/hello2.txt префикс location-a будет отброшен, и будет осуществлятся поиск в директории /tmp/.  

## URL Rewrite  <a name="rewrite"></a>

   Если необходимо изменить строку запроса пользователя нужно использовать модуль url rewrite, который позволяет модифицировать строку запроса по вашим правилам.
Общий формат директивы выглядит следующим образом:
rewrite <regex> <final> [flag]

regex — regexp для разбора исходной строки запроса;
final — финальный вид строки запроса;
flag — флаги для rewrite, которые влияют на последующее поведение nginx.

Допустим необходимо изменитьь папку для файлов с /download/ на /static/, но эти файлы уже проиндексировались поисковиками и вы не можете просто убрать location /download. Так что давайте используем url rewrite, чтобы решить эту проблему:

```nginx
server {
    listen 80;
    server_name example.com;
    
    rewrite ^/download/(.*)$ /static/$1;
    
    location /static/ {
        return 200;
    }
}
```

Если пользователь запросит http://example.com/download/test.zip, то в ответ ему вернется код 200, а не 404, как можно было бы подумать. Так произошло, потому что nginx, используя директиву rewrite, нашел строку /download/ в запросе, выделил в переменную `$1` все, что находится после /download/ (в нашем случае — test.zip), и заменил весь запрос на /static/test.zip. После этого nginx начал искать подходящий location и нашел /static, который и вернул 200.

### Флаги <a name="flags"></a>

У Директивы rewrite существуют следующие флаги:

**redirect** — если вы используете этот флаг, то rewrite после изменения запроса вернет пользователю новый url с кодом 302 (временный редирект).
permanent — данный флаг также вернет пользователю новый url, но с кодом 301 (постоянный редирект).  

**last** — данная директива указывает, что это последнее rewrite правило, которое нужно обработать, и после обработки nginx пойдет искать новый location соответствующий измененному запросу.  

**break** — если используется внутри location, то данный флаг укажет nginx, что необходимо прекратить обработку rewrite правил, но при этом искать новый location не требуется — следует продолжать выполнение в текущем location.  

Давайте посмотрим на пример:

```nginx
server {
    listen 80;
    server_name example.com;
    
    location /test1/ {
        rewrite ^/test1/(.*)$ /good/$1 last;
        return 201;
        rewrite ^/test2/(.*)$ /good/$1;
        return 202;
    }
```
Если приходит запрос http://example.com/test1/123, то nginx изменит его на /good/123 и, поскольку указан флаг last, nginx больше не будет проверять остальные rewrite и начнет искать новый location.  

Eсли при перезаписи вы указываете аргументы к запросу, то они будут добавлены к уже существующим аргументам.  
 Допустим, у нас есть такое правило:

`rewrite ^/download/(.*)$ /get.php?file=$1?`  

Тогда запрос вида http://example.com/download/test.zip?ts=123 будет преобразован в  http://example.com/get.php?file=test.zip. 


