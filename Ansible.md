# Ansible
1. [Установка](#install)
2. [Ad-hoc commands](#adhoc)
3. [Ansible-vault](#vault)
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
## Установка <a name="install"></a>
Установку на ОС oel7/8 лучше производить с помощью pip3. Ниже приведен список команд: <br/>
1. `useradd ansible && echo PASSWORD | passwd --stdin ansible` <br/>
2. echo "ansible ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/ansible <br/>
3. Для настройки доступа к хостам с ansible-сервера по ключам, сгенерируем и разольем их по всему списку хостов: <br/>
  `su - ansible; ssh-keygen; ssh-copy-id host1; ssh-copy-id host2; ...` <br/>
4. `su -; yum install python3-pip` <br/>
5. `alternatives --set python /usr/bin/python3` <br/>
6. `su - ansible`; pip3 install ansible --user <br/>
7. `ansible -version` <br/>

## Ad-hoc commands <a name="adhoc"></a>
Эти команды удобны тем, что можно сразу решить какую-то простую задачу, связанную с рутинными процедурами на большом количестве сервером, например проверить доступность этих хостов или получить список версий операционных систему. Например проверить доступность можнос следующим образом: <br/>
**`ansible -i inventory all -m ping`**  (*)<br/>
или запустить какую-нибудь команду bash: <br/>
**`ansible -i inventory all -m shell -a 'cat /etc/passwd' --become`** (**) <br/>
Ключ -m или `--module-name` указывает какой именно модуль необходимо использовать для выполнения команды, `--become` повышает права (запускать с правами СП) <br/>
**Полный список всех молдулей можно получить следующим образом:**<br/>
**`ansible-doc -l`** <br/>
найти в списке нужный модуль и получить развернутую справку по ее использованию: <br/>
`ansible-doc shell` <br/>
В ( * ) inventory - [файл](https://github.com/pogosyan-it/itsm.github.io/blob/master/inventory) со списоком хостов, который имеет следующий вид: <br/>
[lamp] <br/>
host1 <br/>

[fileservers] <br/>
host2 <br/>

[servers:children] <br/>
lamp <br/>
fileservers <br/>

[all:vars] <br/>
ansible_connection = ssh <br/>
ansible_user = vagrant <br/>
ansible_ssh_pass = vagrant <br/>

В файле inventory в квадратных скобках указываются группы хостов, к которым можно напрямую обращаться в командах ( * ) ( ** ) заменим all на имя группы. Еще команда требует повышения прав, то тогда она будет выглядить следующим образом: <br/>
`ansible lamp -m command -a "/sbin/reboot" -u user --become --ask-become-pass` <br/>
user должен принадлежать группе sudoers.

## Ansible-vault <a name="vault"></a>
&nbsp;&nbsp;&nbsp; Для хранения паролей аутентификации в плейбуках необходимо использовать шифрование. Для этой цели существует Ansible-Vault. Кратко опишем использование шифрованных паролей при выполении плейбуков: <br/>
1. Создаем файл с логином и паролем для доступа к хосту: <br/>
**`ansible-vault create cred`** <br/>
После введения пароля для защиты файла <br/>
`New Vault password:` <br/>
 `Confirm New Vault password:` <br/>
открывается файл, в который мы вводим логин и пароль: <br/>
`ansible_ssh_user: username`<br/>
`ansible_ssh_pass: mypasswd`<br/>

2. Чтобы посмотреть или изменить данные: <br/>
**`ansible-vault view cred`** <br/>
**`ansible-vault edit cred`** <br/>

3. В сам файл плейбука добавляем следующие строки (выделены жирным): <br/>
   `- hosts: all` <br/>
  `gather_facts: true` <br/>
  **`vars_files:`** <br/>
&nbsp;&nbsp;&nbsp;    **`- cred`** <br/>

4. Дале запускаем плейбук: <br/>
  **`ansible-playbook playbook.yml --ask-vault-pass`** <br/>
При запуске попросит ввести пароль, который был введен при создании файла `cred` (см. пункт 1). <br/>
5. Можно сделать так, чтобы не приходилось вводить пароль от vault-файла. Для этого сперва нужно создать зашифрованный плейбук: <br/>
`ansible-vault create playbook.yml`  <br/>
затем, пароль от vault файла поместить в текстовый файл vault_pass.txt и дать права ему `root:root 600`. После чего запустить командой: <br/>
**`ansible-playbook --vault-password-file=vault_pass.txt playbook.yml`**

**Самый удобный способ использовать ansible-vault это шифровать только пароль, для этого достаточно выполнить следующие шаги:** <br/>
a)  В проекте ansible создать папку `group_vars` в папке создать файл `all.yaml` <br/>
b) `ansible-vault create password.yml`  <br/> 
   Команда попросит ввести пароль, который нам понадобится для дешифрации содержимого файла `password.yml`. После ввода пароля, откроется файл  <br/>
   `password.yml`, в который мы пропишем значение переменной `ansible_ssh_pass`. Введенный пароль сохраним в файл `vault_password.txt`<br/> 
   `echo 'your_vault_password' > vault_password.txt && chmod 400 vault_password.txt` <br/> 
c) Содержимое password.yml скопируем в файл ./group_vars/all.yaml, так чтобы он имел следующий вид: <br/> 
`ansible_connection: ssh`  <br/>
`ansible_user: vagrant`  <br/>
`ansible_ssh_pass: !vault |` <br/> 
&nbsp;&nbsp;&nbsp;  `$ANSIBLE_VAULT;1.1;AES256` <br/> 
&nbsp;&nbsp;&nbsp;  `37363536356530643831636364326330633164363631613365303662613636636261366264363835`<br/> 
&nbsp;&nbsp;&nbsp;  `62383332313635386239653138633....` <br/>
d) После чего например команда ансибл пинг будет иметь вид: <br/> 
   **`ansible -i inventory -m ping all --vault-password-file 'vault_password.txt'`** <br/>
Сам инвентори файл можно посмотреть [тут](https://github.com/pogosyan-it/itsm.github.io/blob/master/inventory_new) <br/>
**Тут важно ответить**, что если учёток несколько, и на часть серверов необходимо заходить под одной уз, а на часть под другой, то в директории  ./group_vars необходимо создать файлы имена которых будут соответствовать, упомянутым выше, группам серверов. Таким образом, если у нас 2 уз: user1 и user2 и соответствующие им группы серверов - group1 и group2. Тогда в директории group_vars должны быть 2 файлы:  **group1.yaml** и **group2.yaml**, полученные описанным выше способом. Файл интвентори в таком случае будет иметь следующий вид:  
`[group1]` <br/>
`IP1`      <br/>
`IP2`      <br/>
`.....`     <br/>
`[group2]` <br/>
`IP3` <br/>
`IP4` <br/>

### Создание пользователя <a name="useradd"></a>
Необходимо создать пользователя и задать ему пароль. Пароль необходимо указать в файле vault. [Плейбук](https://github.com/pogosyan-it/itsm.github.io/blob/master/create_user.yaml) выглядит очень просто, пароль в зашифрованном виде храниться в файле secret.yaml. Как было показано выше, для создания такого файла необходимо выполнить команду
`ansible-vault create secret.yaml` и ввести пароль, который будет запрошен при попытке запустить плейбук, открыть или отредактировать сам файл secret. 
В файл записываем имя пользователя и хеш его пароля (чтобы получить хэш пароль необходимо вручнуюб на одной машине задать требуемый пароль пользователя и забрать его из файла /etc/shadow). Содержимое файла secret.yaml можно посмотеть [тут](https://github.com/pogosyan-it/itsm.github.io/blob/master/secret.yaml). 
 

## Variables <a name="vars"></a>
Переменные можно создавать:

    в файле inventory

    в playbook-е

    в специальных файлах для группы/устройства

    в отдельных файлах, которые добавляются в playbook через include (как в Jinja2)

    в ролях, которые затем используются

    можно даже передавать переменные при вызове playbook

Также можно использовать факты, которые были собраны про устройство, как переменные. <br/>
Очень важен приоритет переменных, так как если одна и та же переменная описана в разных местах, то и согласно приоритету, она будет перезаписываться при выполении плейбука. Приведем тут шкалу по возрастанию приоритета переменных:


    переменные в инвентарном файле

    переменные для группы хостов в инвентарном файле

    переменные для хостов в инвентарном файле

    переменные в каталоге group_vars

    переменные в каталоге host_vars

    факты хоста

    переменные сценария (play)

    переменные, полученные через параметр register

    переменные, которые передаются при вызове playbook через параметр –extra-vars (всегда наиболее приоритетные). <br/>

Удобнее и проще всего хранить переменные в отдельном файле  vars/main.yml. В общем виде он выглядит так:  <br/>
`user_name_1: 'user1'` <br/>
`user_name_2: 'user2'` <br/>
И в самом плейбуке указывать путь к файлу с переменными: <br/>
`---` <br/>
`- name: My target` <br/>
&nbsp;&nbsp;&nbsp;  `become: true`  <br/>
&nbsp;&nbsp;&nbsp;  `hosts: all` <br/>
&nbsp;&nbsp;&nbsp;  **`vars_files: vars/main.yml`**  <br/>

Обращаться к переменным нужно в разделе tasks, следующим образом: <br/>
&nbsp;&nbsp;&nbsp; `tasks:` <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    `- name: Debug {{ user_name_1  }}` <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      `debug:` <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;        `msg: "My variable value is {{ user_name_1 }}"` <br/>

### Extra Variables <a name="extravars"></a>
Бывают случае, что надо выполнить плейбук на одном каком -то сервере, ради этого переделывать весь файл инвентори  или выделять этот сервер в какую-то группу нецелесообразно, поэтому можно воспользоваться `extra-vars` следующим образом: <br/> 
`---`<br/>
`- name: Install Apache andd upload my Python scripts`<br/>
&nbsp;&nbsp;&nbsp;  `hosts: "{{ MYHOST }}"`<br/>
&nbsp;&nbsp;&nbsp;  `become: yes`<br/>
И запускать плейбук нужно будет слежубщим образом: <br/>
`ansible-playbook install_apache_role.yml --extra-vars "MYHOSTS=group1"`  <br/>
где `group1`  - это группа серверов из файла инвертори. Внешние переменные имеют более высокий приоритет чем переменные внутренние, поэтому с помощью них легко можно переопределить любую переменную, определенную в самом плейбуке. Если такое переопределение необходимо, то в аргементе `extra-vars` будет вырадение `"MYHOSTS=group1" int_var=New_var`

## Arrays <a name="array"></a>
&nbsp;&nbsp;&nbsp; Массив в Ansible должен иметь структуру yml файла. Например рассмотрим файл в котором указаны пользователи user1, user2, user3 у которых домашняя директория находится в /home/user1, /home/user2 и /home/user3 соответственно и у всех задан shell = /bin/bash. Тогда файл с массивом должен выглядеть следующим образом: <br/>
`users:` <br/>
&nbsp;&nbsp;&nbsp;  `user1:` <br/>
&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;    `username: user1` <br/>
&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;    `homedir: /home/user1` <br/>
&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;    `shell: /bin/bash` <br/>
&nbsp;&nbsp;&nbsp;  `user2:` <br/>
&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;   `username: user2` <br/>
&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;    `homedir: /home/lisa` <br/>
&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;    `shell: /bin/bash` <br/>
&nbsp;&nbsp;&nbsp;  `user3:` <br/>
&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;    `username: user3` <br/>
&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;    `homedir: /home/user3` <br/>
&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;    `shell: /bin/bash` <br/>
А обращаться к ним нужно следующим образом:  <br/>
`"User {{ users.user1.username }} has homedirectory {{ users.user1.homedir }} and shell {{ users.user1.shell }}"`
Откуда легко понять, что users - это название самого массива, user1 - название первой строки в этом массиве, а  username  homedir и shell это соответственно 1-й, 2-й и 3-й элементы 1-й строки массива. (если массив представить как 3-х мерную матрицу, то это будут соответственно `a_11`, `a_12` и `a_13`).<br/> 
 Соответствующий Playbook выглядит следующим образом - [Array.yml](https://github.com/pogosyan-it/itsm.github.io/blob/master/Array.yml).

### Bash Variables <a name="bashvars"></a>
Рассмотрим пример, например необходимо проверить есть ли на ФС пустое место и если есть место выполнить какое-то действие.   
Например нас интересует директория /var. Для того чтобы использовать переменную bash в плейбуке напишем следующий таск:  
`- name: Var FS usage` <br/>
&nbsp;&nbsp;&nbsp;`shell: |` <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `f_space=$(df -h /var/ | grep VGNAME | awk '{print $5}' | rev | cut -c 2- | rev)` <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `echo $f_space` <br/>
&nbsp;&nbsp;&nbsp; `register: f_space` <br/>
&nbsp;&nbsp;&nbsp;    `- debug:` <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `var: f_space.stdout_lines` <br/>
Вывод на экран значение переменной можно следующим образом: <br/>
`- name: Check the free space on var FS` <br/>
&nbsp;&nbsp;&nbsp; `debug:` <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `msg: "{{ f_space.stdout }}"` <br/>
Таким образом переменная bash в  ansible записывается в 2-х фигурных скобках, как указано выше.  
Мы получаем массив, состоящий из одной строки, а наша переменная должна быть числом и именно это число мы сравниваем со 100%. Чтобы указать интерпретатору ansible, что переменная является числом, надо записать это условие в следующем виде:   <br/>
`when: f_space.stdout_lines[0] | int < 100` <br/>

### Saving Facts into variables <a name="facts"></a>
Все необходимые переменные можно получить из вывода команды: <br/> 
`ansible -i inventory -m setup all` <br/> 
Например, хотим получить название ОС и версию - в выводе предыдущей команды легко найти что название ОС содержит переменная `ansible_distribution`, а версия  - в переменной `ansible_distribution_major_version`. <br/>
`- name: Define OS version` <br/>
&nbsp;&nbsp;&nbsp; `debug:  msg={{ ansible_distribution }}_{{ ansible_distribution_major_version }}` <br/>
А в операторе условия when их можно использовать следующим образом: <br/> 
`when:` <br/>
&nbsp;&nbsp;&nbsp; `- ansible_distribution == "CentOS"` <br/>
&nbsp;&nbsp;&nbsp; `- ansible_distribution_major_version == "7"` <br/>

## Условия <a name="conditions"></a>
В Ansible можно определять условия, которые будут оцениваться перед выполнением задачи: если условие не выполнено, задача пропускается. Условия  определяются с помощью ключевого слова when. Оно принимает выражения, которые, как правило, основаны на переменной или факте.  
В условиях в Ansible для сравнения используются `== (равно)`, `!= (не равно)`, `>` (больше), `<`(меньше), `>=` (больше равно), `<=` (меньше равно).
Можно также указать несколько условий с помощью операторов `and` и `or`. Для проверки вхождения символа или подстроки 
в строку используются операторы `in` и `not`.  <br/>
Рассмотрим простую задачу - создадим файл в каталоге пользователя в случае если этого файла еще нет. Если он есть выведем сообщение о том что файл существует. Проверка существования файла осуществляется с помощью команды ls и записывается в переменную file_exists: <br/>
`tasks:` <br/>
&nbsp;&nbsp;&nbsp;  `- name: Check if file already exists`  <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   `command: ls /home/{{ user }}/myfile`   <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      `register: file_exists`  <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    `ignore_errors: yes`  <br/>

Если же файл существует, плейбук выведет сообщение с помощью модуля debug:

&nbsp;&nbsp;&nbsp;  `- name: show message if file exists`  <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   `debug`   <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `msg: The user file already exists.`  <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    `when: file_exists is succeeded`  <br/>

Важно отметить, что переменная `file_exists` принимает 2 значения  - `succeeded` и `failed`, вместо привычных нам `FULSE & TRUE`<br/>
Полноcтью плейбук - [file_create.yml](https://github.com/pogosyan-it/itsm.github.io/blob/master/file_create.yml)<br/>

### Примеры плейбуков с условиями <a name="examples"></a>
&nbsp;&nbsp;&nbsp;&nbsp; Сперва рассмотрим задачу установки web сервера на хосты с ОС Ubuntu и Rhel. Как известно этот пакет в Ubuntu называется appache2, а в Rhel - httpd. Поэтому перед установкой пакета мы сперва должны определить версию ОС, после чего установить соответствуюший пакет. В Ansible уже существует куча втроенный переменных, например для определения семейства ОС есть переменная `ansible_os_family`. Чтобы вывести весь список таких переменных для данного хоста, можно выполнить следующую команду `ansible -i inventory local -m ansible.builtin.setup` (а группе local всего 1 хост). <br/>
&nbsp;&nbsp;&nbsp;&nbsp; Легко проверить, что для rhel значение переменной ansible_os_family будет RedHat, а для Ubuntu - Debian. Таким образом, получим следующий [install_httpd_apache.yml](https://github.com/pogosyan-it/itsm.github.io/blob/master/install_httpd_apache.yml)<br/> <br/>

Так же есть прексрасный метод использовать **блоки**, в каждом из которых будут все те действия, которые должны быть выполнены в случае ОС ubuntu и Debian. Причем важно отметить, что условия, при выполении которого происходят действия нужно писать один раз в конце каждого блока - что уменьшает кол-во кода и делает его более понятным. Плейбук, с использованием блоков и выполняющий туже задачу, которая была описана выше, будет иметь [тут](https://github.com/pogosyan-it/itsm.github.io/blob/master/install_apache_block.yml)

Рассмотрим еще одну задачу - Проверить конфиг сервиса sshd на наличие в нем строки `PermitRootLogin yes`, разрешающая подключатся под root-м, и если есть, запретить доступ (заменить эту строку на PermitRootLogin no) и перезапустить сервис. Причем перезапустить сервис только в том случае, если конфиг был изменен. <br/> 
&nbsp;&nbsp;&nbsp;&nbsp; Так как плейбук состоит из блоков, в каждом из которых выполняется одна какая-то задача, поэтому плейбук будет состоять из следующих частей: <br/> 
1. Нахождение в конфиге строки, соджержащей `PermitRootLogin`  и запись ее в переменную. <br/>
2. Вывести список хостов у которых в конфиге имеется строка `PermitRootLogin yes`  <br/>
3. Замена строки `PermitRootLogin yes` на `PermitRootLogin no` <br/>
4. Перезапуск сервисов на целевых хостах. <br/>

Больше всего проблем было с реализацией 4-го пункта, так как не было известно о существовании специально созданной для этого директивы Handlers. Смысл в том, что в блоке, где по некоторому условию, вносятся изменения в конфиг, ставится метка: <br/>
`notify:` <br/>
  &nbsp;&nbsp;&nbsp;      `- Restart sshd`<br/>
Для перезапуска сервиса именно на тех хостах, на которых были внесены изменения в конфиг, пишем следующее:<br/>

`handlers:`<br/>
 &nbsp;&nbsp;&nbsp;   `- name: Restart sshd` <br/>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;     `ansible.builtin.service:`<br/>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;       `name: sshd` <br/>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;       `state: restarted` <br/>

Целиком конфиг можно посмотреть [тут](https://github.com/pogosyan-it/itsm.github.io/blob/master/ssh_param.yml) <br/>

## Циклы <a name="loops"></a>
&nbsp;&nbsp;&nbsp;Существует специальная функция `loop` которая используется для перебора значений переменной в цикле Можно этот вид цикла в Ansible сравнить с циклом for в Python-e. В отличае от того же Python-а, в котором переменной цикла может быть любая латинская буква, тут имеется зарезервированное слово - `item`. Таск для простейшего цикла, в котором происходит перебор значений имеет вид: <br/>
`tasks:` <br/>
&nbsp;&nbsp;&nbsp;   `- name: "Say Hello to ALL"` <br/> 
&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;     `debug: msg="Hello {{ item }}"` <br/>
&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;     `loop:` <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      `- "Vasya"` <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      `- "Petya"` <br/>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;     `- "Masha"` <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      `- "Kolya"` <br/>

Так же можно использовать цикл `do ... while`. Для примера можно привести следующий пример таска:  <br/>
`- name: Loop DO Until Example` <br/>
&nbsp;&nbsp;&nbsp;    `shell: echo -n A >> myfile.txt && cat myfile.txt` # Пишет в файл букву A, без перевода на новую строку <br/>
&nbsp;&nbsp;&nbsp;    `register: output` #записывается результат <br/> 
&nbsp;&nbsp;&nbsp;    `delay: 2` #Задержка 2с между итерациями <br/>
&nbsp;&nbsp;&nbsp;    `retries: 10 # Кол-во итераций `<br/>
&nbsp;&nbsp;&nbsp;   `until: output.stdout.find("AAAA") == false` # Выполнять, до тех пор пока в выводе не будет 4-х букв A <br/>
  `- name: Print Final Output` <br/>
 &nbsp;&nbsp;&nbsp;   `debug:` <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      `var: output.stdout` <br/>

Так же циклы нужны, для копирования содержимого директорий на удаленные сервера в плейбуке, для этого используется следующая функция `with_fileglob`. Пример таска с рекурсивным копированием файлов выгдядит следующим образом: <br/>

`- name: Copy HomePage file to Web Server` <br/>
&nbsp;&nbsp;&nbsp;    `copy: src={{ item }} dest={{ dest_folder }} mode=644` <br/>
&nbsp;&nbsp;&nbsp;    `with_fileglob: "{{ source_folder  }}/*.*"` <br/>

Рабочий плейбук с вышеприведенными примерами можно посмотреть [тут](https://github.com/pogosyan-it/itsm.github.io/blob/master/loop.yml) <br/>
## Handlers <a name="hand"></a>
Обработчики необходимы нам в случае если например, необходимо перезапустить сервис только в том случае, если был изменен его конфиг. Или например нужно совершить какое-то действие при условии что успешно выполнен предыдущий таск. Рассмотрим пример - допустим нам нужно создать пользователя root БД mariadb при условии что сервис mariadb запущен. Соответствуюший таски будут иметь следующий вид:  
&nbsp;&nbsp;&nbsp;&nbsp; `- name: start database` <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `service:` <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `name: mariadb` <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `state: started`  <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `enable: true` <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `notify:` <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `- set db password` <br/>

`handlers:` <br/>
&nbsp;&nbsp;&nbsp; `- name: set db password` <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `mysql_user:` <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `name: root` <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `password: passw0rd` <br/>

## Роли <a name="roles"></a>

Роли облегчают написание плейбуков, так как автоматически создается структура файлов, в каждый из которых записывабтся свои директивы, что  же облегчают последующее редактирование плейбуков и нахождение в них ошибок. Для создания структуры директорий для роли необходимо создать катало `roles` в котором выполнить следующую команду: <br/>
`ansible-galaxy init role_name` <br/>
После выполнения которой появится следующая структура папок:  <br/>

├── defaults <br/>
│   └── main.yml <br/>
├── files <br/>
│   
├── handlers <br/>
│   └── main.yml <br/>
├── meta <br/>
│   └── main.yml <br/>
├── README.md <br/>
├── tasks <br/>
│   └── main.yml <br/>
├── templates <br/>
├── tests <br/>
│   ├── inventory <br/>
│   └── test.yml <br/>
└── vars <br/>
    └── main.yml <br/>
`defaults` — переменные по умолчанию. У них самый низкий приоритет и их могут легко переопределить переменные в каталоге vars (ниже по списку). <br/>
`files` — для файлов, которые могут быть скопированы на настраиваемый сервер. <br/>
`handlers` — обработчики, которые могут запускаться при определенных обстоятельствах. Например, перезапуск сервиса в случае обновления    &nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; конфигурационного файла. <br/>
`meta` — добавление метаданных, например: автор, описание, среда и так далее. <br/>
`tasks` — папка с описанием выполняемых задач. <br/>
`template`s — файлы с шаблонами. Мы можем использовать переменные в данных шаблонах — тогда при копировании файлов, они будут заменяться значениями. <br/>
`tests` — скрипты для выполнения тестов — ansible покажет результаты выполнения команд, но не применит их. <br/>
`vars` — файлы с переменными. Имеют высокий приоритет. <br/>

По  [ссылке ](https://github.com/pogosyan-it/otus-linux/tree/master/Lesson_14_Ansible_1/roles/nginx_install) вылажена роль с помощью которой на хостах host1 и host2 устанавливается nginx. На хосте host1 nginx работает на порту 8080, а на хосте host2 - 443. <br/>
Для установки nginx подключаются репозитории epel, устанавливается пакет, меняются конфиги и запускается сервис.  <br/> Роль запускается с помощью плейбука: <br/>
`---` <br/>
`- name: NGINX | Install and configure NGINX` <br/>
&nbsp;&nbsp;&nbsp;  `hosts: all` <br/>
&nbsp;&nbsp;&nbsp;  `become: true` <br/>
&nbsp;&nbsp;&nbsp;    `roles:`  <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    `- { role: nginx_install, nginx_listen_port: 8080, when: ansible_hostname == 'host1' }` <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    `- { role: nginx_install, nginx_listen_port: 443, when: ansible_hostname == 'host2' }` <br/>

## Перенаправление Заданий <a name="delegate"></a>
Очень удобно когда нужно чтобы конкретный таск отработал на определенном сервере, для этого используется директива  `delegate_to:`. Рассмотрим работу этого метода на примере [плейбука](https://github.com/pogosyan-it/itsm.github.io/blob/master/delegate.yml). Для того чтобы таск `Create file1` был выполнен только лишь на одном сервере, прописываем в нем `delegate_to: IP_or_srv_name`, как это показано в примере. Таким образом только на сервере с указанным ip будет создано оба файла, на остальных мы в домашней директории  увидим лишь файл file2.txt. Так же данная директива помагает, когда после проведения каких-то монипуляций с сервером необходимо его перезагрузить, после чего выполнить какие-то команды. Таск для этого будет выглядить следующим образом: <br/> 
`- name: Wait til ma server come up after reboot` <br/> 
&nbsp;&nbsp;&nbsp;  `wait_for: "{{ inventory_hostname }}"`  # Зарезервированная переменная для хостов в inventory <br/> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    `state: started`  # Статус сервера - запущен <br/> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    `delay: 5`   # Ожидание начинать спустя 5с  <br/> 
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   `timeout: 40` # Пишет ошибку если после 40с сервера все еще в дауне. <br/> 
 `delegate_to: ansible_srv_ip`  # если не было бы этой строки то этот таск запустился бы на хостах, котрые находятся в дауне.  <br/> 





  




