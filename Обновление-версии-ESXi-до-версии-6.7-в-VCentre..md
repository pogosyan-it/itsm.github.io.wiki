  Вроде бы такой простой вопрос как обновление версии ESXi на хостах в датацентре под управлением Vcentre Server не должен вызывать никаких вопросов, логично было бы предположить что обновление версии происходит так же как и установка - хост загружается с iso образа esxi 6.7 и в меню выбирается обновление версии. Однако этот метод не работает - попытка обновить заканчивается ошибкой. Существует единственный метод обновления до актуальной на данный момент версии - через Update Manager Vcenter Server.<br/>
Заходим Menu --> Update Manager -->  Esxi images и загружаем специально созданный вендором образ для обновления esxi. Можно конечно залить любой образ esxi, но при попытки обновиться получим ошибку. <br/>
Подробнее см. [тут](https://docs.vmware.com/en/VMware-vSphere/6.7/com.vmware.vsphere.update_manager.doc/GUID-DE8A8F0F-7211-4527-BA9C-F18907BF23EE.html)
Скачать образ для обновления можно с сайта vmware.com. <br/> или [тут](https://drive.google.com/open?id=1Id0PjYFrbl-thFA_Te9nbdKQG1O_SIiv)
После того как нужный образ залит чтобы иметь возможность обновлять хосты, нужно: <br/>
1. Создать Baseline <br/>
   Update Manager --> BaseLine --> NEW Baseline <br/>

2. Выбрать хост и обновить его.<br/>
   Menu --> Host and Clusters --> Host_name --> Updates --> Attached Baselines --> Attach --> Attache Baseline <br/>Baseline
    В меню выбрать созданное в предыдущем пункте имя Baseline, отметить (поставив галочку в чекбоксе) --> REMEDIATE <br/>


