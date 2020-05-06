Используем для решения поставленной задачи [Vagrant](https://www.vagrantup.com/):<br/>
1. Установить последнюю версию Virtual Box (6.1.6) <br/>
2. Установить соответстующую версию Virtual box Extantion Pack <br/>
3. Установить последнюю версию Vagrant (2.2.7) <br/>
4. Добавить в Vagrantfile строки: <br/>
   config.vm.synced_folder "../path/to/shared/folder_on_host/", "/shared_folder_on_guest/" <br/>
   где первый аргумент это относительный путь к папке в host системе, а второй - путь в guest системе.<br/>
5. В host системе запустить 2 команды: <br/>
   `vagrant plugin install vagrant-vbguest` <br/>
   `vagrant vbguest ` <br/>
6. После запуска вм (`vagrant up`) shara заработает.