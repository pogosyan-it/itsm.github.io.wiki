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
2) Проброс NVMe дисков внутрь этой  ВМ.
3) Создание софтового RAID массива на основе этих дисков.
4) Отдать полученное, таким образом, дисковое пространство по ISCI самому хосту.<br/>

**Этап 1.** <br/>
 Enterprise Storage OS - проект Google, подробно описаны его свойства [тут.](https://github.com/quantum/esos/wiki)
Скачать версию 2.0.0 можно с оффициальной [страницы.](http://download.esos-project.com/), а по [ссылке](https://drive.google.com/open?id=1DOZpwnexsJ5TZVdhj9iBSd849xRQ2vyJ) я выложил готовый vmdk диск с этой OS,
который нужно просто подцепить в созданной ВМ и сразу же загрузится OS. Важно отметить, что минимальное кол-во памяти для работы этой OS -4GB. <br/>
**Этап 2.** <br/>
Чтобы пробросить в виртуальную машину NVMe диски необходимо подключиться к хосту по SSH <br/>
и, для каждого диска, который должен быть проброшен в виртуальную машину с ESoS на борту, создать соответствующий vmdk файл при помощи команты:  <br/>
**`vmkfstools -r /vmfs/devices/disks/NVMe_name_1 /vmfs/volumes/datastore/Esos_VM_Name/nvme_disk1.vmdk`**
<br/>
где NVMe_name_1 имя  NVMe диска 
(в моем случае было t10.ATA_____ThinkSystem_M.2_VD______________________7b7dcb17caf4001000000000),
Esos_VM_Name - имя ВМ с ESoS на борту. <br/>
**Этап 3.** <br/>
Создаем софтовый RAID нужного вам типа (рис. 3): <br/>

[[https://raw.githubusercontent.com/pogosyan-it/itsm.github.io/master/ESoS.png|alt=octocat]]<br/>
a) Создание Raid массива - Вкладка Software Raid.
    Выбираем нужный тип райд массива и создаем его.
б) Создать Target и его активировать:
  Target--> Add iSCSI target
  (e.g. iqn-19.06.yourdomen.ru.esos.k7.sas)
   Target--> active
в) Инициализация дискового пространства:
    Device --> Add Device --> vdisk_blockio
г) Создание группы:
    Host --> Add Group (e.g. esos.k7.sas)
д) Привязать созданный диск к группе:
     Device--> Map to Host Group
e) Создать инициатора:
   Hosts --> Add Initiator
   Имя выбрать отличное от Target : Device Group (e.g. iqn.2019-06.ru.yourdomen:esx-k7-sas)
Ж) Настроить вкладку System (IP, MAil ..)
  IP адрес должен быть в Menegement Network хоста с ESXi на борту.
  