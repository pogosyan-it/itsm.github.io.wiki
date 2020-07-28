&nbsp;&nbsp;&nbsp; С появлением NVMe дисков возникла проблема — новые сервера такие как, например, 
Lenovo серии SR 630, 650 и т.д и, наверно, сервера других брендов, оснащены RAID контроллероми, который не поддерживает создание RAID массивов на базе этих дисков (см. рис.1 и 2) .<br/>
[[https://raw.githubusercontent.com/pogosyan-it/itsm.github.io/master/nvme.png|alt=octocat]]<br/>
Рис.1 Список подключенных дисков на сервере LENOVO SR650<br/>
[[https://raw.githubusercontent.com/pogosyan-it/itsm.github.io/master/raid.png|alt=octocat]]<br/>
Рис.2 Конфигуратор RAID контроллеров.<br/>
<br/>

&nbsp;&nbsp;&nbsp; В результате, если на сервер не планируется ставить какой нибудь гипервизор, остается единственная возможность — создать софтовый рейд с помощью mdadm. Если же мы хотим этот сервер интегрировать в инфраструктуру VMWare, то есть установить на него ESXi и добавить в VСentre, нам утилита mdadm не поможет — дисковая подсистема будет недоступна  для использования в vCentre. <br/>
Было найдено оригинальное решение:
1) На доступном локальном хранилище хоста созадается ВМ с Enterprise Storage OS (ESOS).
2) NVMe диски пробросываются  внутрь этой  ВМ.
3) Средствами ESoS создается из этих дисков софтовый RAID массив.
4) Полученное, таким образом, дисковое пространство по ISCSI отдается самому хосту.<br/>

**Этап 1.** <br/>
 Enterprise Storage OS - проект Google, подробно описаны его свойства [тут.](https://github.com/quantum/esos/wiki)
Скачать версию 2.0.0 можно с оффициальной [страницы](http://download.esos-project.com/), а по [ссылке](https://drive.google.com/open?id=1DOZpwnexsJ5TZVdhj9iBSd849xRQ2vyJ) я выложил готовый vmdk диск с этой OS,
с которго можно прямо загрузить OS ESoS в ВМ. Важно отметить, что минимальное кол-во памяти для работы этой OS  равно 4GB. <br/>
**Этап 2.** <br/>
Чтобы пробросить в виртуальную машину NVMe диски необходимо подключиться к хосту по SSH
и, для каждого диска, который должен быть проброшен в виртуальную машину с ESoS на борту, создать соответствующий vmdk файл при помощи команты:  <br/>
**`vmkfstools -r /vmfs/devices/disks/NVMe_name_1 /vmfs/volumes/datastore/Esos_VM_Name/nvme_disk1.vmdk`**
<br/>
где NVMe_name_1 имя  NVMe диска 
(в моем случае было t10.ATA_____ThinkSystem_M.2_VD______________________7b7dcb17caf4001000000000),
Esos_VM_Name - имя ВМ с ESoS на борту. <br/>
**Этап 3.** <br/>
Создаем софтовый RAID нужного вам типа (рис. 3): <br/>
 a) Создание Raid массива - Вкладка Software Raid.  <br/>
    Выбираем нужный тип райд массива и создаем его.  <br/>
[[https://raw.githubusercontent.com/pogosyan-it/itsm.github.io/master/ESoS.png|alt=octocat]]<br/>

 б) Создать Target и его активировать:  <br/>
  Target--> Add iSCSI target <br/>
  **(e.g. iqn-19.06.yourdomen.ru.esos.m1.sas)** <br/>
   Target--> active <br/>
 в) Инициализация дискового пространства: <br/>
     Device --> Add Device --> vdisk_blockio <br/>
 г) Создание группы: <br/>
     Host --> Add Group (e.g. esos.m1.sas) <br/>
 д) Привязать созданный диск к группе: <br/>
     Device--> Map to Host Group <br/>
 e) Создать инициатора: <br/>
     Hosts --> Add Initiator <br/>
   Имя выбрать отличное от Target : Device Group (e.g. iqn.2019-06.ru.yourdomen:esx-m1-sas) <br/>
 ж) Настроить вкладку System (IP, MAil ..)<br/>
    IP адрес должен быть в Management Network хоста с ESXi на борту. <br/>
**Этап 4.** <br/>
Остается последний штрих - подключение дисков в VCenter. Для этого необходимо провести следующие монипуляции: <br/> 
  a) Необходимо добавить iSCSI адаптер в конфигурации хоста:<br/>
     Host_Name --&gt; Configure --&gt; Storage Adapters --&gt; &quot;+&quot; --&gt; Software iSCSI adapter <br/>
  б) Настроить адаптер:<br/>
    б1) Прописать имя совпадающее с именем Инициатора из пункта 2е). <br/>
        Properties --&gt; EDIT (e.g. iqn.2019-06.ru.yourdomen:esx-m1-sas) <br/>
    б2) Прописать iSCSI сервер (IP адрес ESoS) <br/>
        Target -&gt; Dinamic Discovery (IP:port) по умолчанию порт 3260 <br/>
        Target -&gt; Static Discovery так же прописать IP:порт <br/>
**и самое главное прописать имя сервера, которое должно совпадать с названием TARGET пункта 2б)** <br/>

После чего, если все сделано верно и я ничего не упустил, все должно подключиться - статус iSCSI должен поменяться на ONLINE. Далее переходим во вкладку Data Stores и добавляем только-что появившийся диск.<br/>
[[https://raw.githubusercontent.com/pogosyan-it/itsm.github.io/master/ISCSI_attache.png|alt=octocat]]
  