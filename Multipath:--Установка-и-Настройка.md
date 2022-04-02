Multipath — способ доступа к устройству массового хранения, при котором к нему от СХД ведёт несколько путей. <br/>
Установка на rhel[78]/oel[7]: <br/>
`yum install -y device-mapper-multipath` <br/>
Основным конфигурационным файлом multipath-a является `/etc/multipath.conf`, который не создается после установки пакета. Чтобы создать конфиг с дефолтными настройками, выполняем: <br/>
`mpathconf --enable`<br/>
Разделы конфигурационного файла `multipath.conf`: <br/>
a) Раздел Defaults - создается автоматически и содержит следующие параметры: <br/>
`defaults {` <br/>
        `find_multipaths yes` <br/>
        `user_friendly_names yes` <br/>
`}`<br/>

