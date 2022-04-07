&nbsp;&nbsp;&nbsp;Multipath — способ доступа к устройству массового хранения, при котором к нему от СХД ведёт несколько путей. <br/>
Установка на rhel[78]/oel[7]: <br/>
`yum install -y device-mapper-multipath` <br/>
&nbsp;&nbsp;&nbsp;Основным конфигурационным файлом multipath-a является `/etc/multipath.conf`, который не создается после установки пакета. Чтобы создать конфиг с дефолтными настройками, выполняем: <br/>
`mpathconf --enable`<br/>
Разделы конфигурационного файла `multipath.conf`: <br/>

a)   Раздел Defaults - создается автоматически и содержит следующие параметры: <br/>
`defaults {` <br/>
   >>     find_multipaths yes<br/>
   >>     user_friendly_names yes <br/>
`}`<br/>
`find_multipaths` -параметр автоматической настройки, создает устройство если существует по крайней мере два пути с одним и тем же WWID, не указанных в списке исключений. <br/>

б) [Blacklist](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/dm_multipath/config_file_blacklist) - раздел в котором прописываются все типы устройств, которые исключены из мультипасинга, например локальные диски: <br/>
   `blacklist {` 
 >>       devnode "^(ram|raw|loop|fd|md|dm-|sr|scd|st)[0-9]*"
 >>       devnode "^hd[a-z]" 
 `}`<br/>

г) blacklist_exceptions - секция в которой указаны исключения из блэклиста, обычно туда прописывают все wwid лунов: <br/>
`blacklist_exceptions {` <br/>
`wwid "3620ab4810005715fab2f015000000012"` <br/>
`}`<br/>
(wwid = 620ab4810005715fab2f015000000012, но вносим в файл multipath.conf так как указано выше)
г) Очень важной секцией является секция [devices](https://access.redhat.com/documentation/ru-ru/red_hat_enterprise_linux/5/html/dm_multipath/config_file_devices), в которой описываются, согласно рекомендациям вендора, основные параметры СХД с которого презентуются луны на сервер. В [статье](https://confluence.mts.ru/pages/viewpage.action?pageId=103949235) приведена  стандартная конфигурация, секции devices для HUAWEI. <br/>
&nbsp;&nbsp;&nbsp;Тут очень важно отметить, что с таким конфигом, для линейки HUAWEI DORADO 6000, в выводе команды `multipath -ll` будем получать ошибку `alua not supported` - [ALUA](https://access.redhat.com/documentation/ru-ru/red_hat_enterprise_linux/5/html/dm_multipath/config_file_devices) (Asymmetric Logical Units Access): протокол, используемый для управления путями и доступом к LUNам. Для массивов которые не поддерживают ассиметричный доступ, необходимо в devices [добавить](https://access.redhat.com/solutions/3544911): <br/>
   `device {` 
 >>       vendor "HUAWEI"
 >>       product "XSG1" 
 >>       path_grouping_policy "multibus"
 >>       prio "const"
 >>       path_checker "tur"
 >>       failback immediate
 `}`<br/>
д) В Секции `multipaths` прописываются алиасы WWN-ов, если не создавать алиасов, по по умолчанию имена лунов будут иметь вид: `mpatha, mpathb...`. <br/>

  `multipaths {` 
 >>       multipath {
 >>       wwid  360060160215042002fc282fb7434eb11 
 >>       alias   LUN_NAME
 >>       }
 `}`<br/>

Алиасы так же могут быть прописаны в файле `/etc/bindings`. <br/>

После создания конфига, необходимо запустить сервис (если уже запущен, то подгрузить изменения) и добавить его в автозагрузку:<br/>
`systemctl start|reload multipathd.service`<br/>
`systemctl enable multipathd.service`<br/>

## ASM (Automatic Storage Management) на базе multipath-устройств.
Как известно, бд oracle может использовать сырые диски, т.е. диски без какой либо ФС. Приведу пошаговую инструкцию по созданию ASM дисков:
1. Добавляем wwn-ы лунов в секцию `blacklist_exceptions` файла multipath.conf и прописываем соответствующие алиасы в файл multipath.conf или bindings (в зависимости от того, куда изначально были прописаны алиасы на сервере). <br/>
2. Подгружаем изменения в конфиге <br/>
`systemctl reload multipathd.service` <br/>
3. Чтобы система увидела вновь подключенные луны, необходимо запустить rescan:<br/>
`./rescan-scsi-bus.sh`<br/>v
- скрипт входящий в пакет sg3_utils<br/>
4. Проверяем нет ли каких-то ошибок в выводе `multipath -v3`, после чего команда<br/>
`multipath -ll LUN_NAME`<br/>
Отобразит все пути к луну LUN_NAME с соответствующим wwid, внесенным в файл multipath.conf (пункт 1)<br/>
5. Для того, чтобы в ASM отобразился подключенный диск, необходимо добавить в файл `/etc/udev/rules.d/99-asm-permissions.rules`:<br/>
`ENV{DM_NAME}=="LUN_NAME", SYMLINK+="oraasm/$env{LUN_NAME}-DATA", OWNER="ora", GROUP="dba", MODE="0660"`<br/>
6. Перечитываем конфиг:<br/>
`udevadm trigger --type=devices --action=change`<br/>
7. Диск подключен, проверяем:<br/>
`ls -lL /dev/oraasm/LUNE_NAME-DATA`<br/>
`brw-rw---- 1 ora dba 252, 14 Apr  8 00:26 /dev/oraasm/LUNE_NAME-DATA`<br/>
