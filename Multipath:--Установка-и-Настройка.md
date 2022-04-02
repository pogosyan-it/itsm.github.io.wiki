Multipath — способ доступа к устройству массового хранения, при котором к нему от СХД ведёт несколько путей. <br/>
Установка на rhel[78]/oel[7]: <br/>
`yum install -y device-mapper-multipath` <br/>
Основным конфигурационным файлом multipath-a является `/etc/multipath.conf`, который не создается после установки пакета. Чтобы создать конфиг с дефолтными настройками, выполняем: <br/>
`mpathconf --enable`<br/>
Разделы конфигурационного файла `multipath.conf`: <br/>
a) Раздел Defaults - создается автоматически и содержит следующие параметры: <br/>
`defaults {` <br/>
        `find_multipaths yes`<br/>
        `user_friendly_names yes` <br/>
`}`<br/>
`find_multipaths` -параметр автоматической настройки, создает устройство если существует по крайней мере два пути с одним и тем же WWID, не указанных в списке исключений. <br/>
б) [Blacklist](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/dm_multipath/config_file_blacklist) - раздел в котором прописываются все типы устройств, которые исключены из мультипасинга, например локальные диски: <br/>
`blacklist {` <br/>
        `devnode "^(ram|raw|loop|fd|md|dm-|sr|scd|st)[0-9]*"`<br/>
        `devnode "^hd[a-z]"` <br/>
`}`<br/>
г) blacklist_exceptions - секция в которой указаны исключения из блэклиста, обычно туда прописывают все wwid лунов: <br/>
`blacklist_exceptions {` <br/>
`wwid "620ab4810005715fab2f015000000012"` <br/>
`}`<br/>