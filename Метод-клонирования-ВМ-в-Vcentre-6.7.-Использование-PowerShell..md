1. В новых версиях VCentre ( начиная с 6.5) появилась возможность при клонировании указать заранее
приготовленный файл с настройками, чтобы полученная ВМ была бы уникальной и готовой к использованию.
Например, в случае клонирования ОС Windows, отпадает необходимость использовать утилиту sysprep,
изменять имя сервера, IP адрес и вводить в домен.
В случае ОС linux все настройки накатываются из файла, но система в домен не входит.
Для создания файла настроек:
Menu –> Polices and Profiles–> +NEW…
И далее, выбрав нужную ОС изаполняем все необходимые поля. После чего, в процессе клонирования ставим 2-е галочки:
 [[https://raw.githubusercontent.com/pogosyan-it/itsm.github.io/master/VM-Clone.png|alt=octocat]]

В Пункте 5 будет предложено выбрать ранее созданный файл с настройками. После завершения создания ВМ мы получим готовый к использованию сервер.

2. Процесс Клонирования удобно проводить средствами PowerCLI:
Подключение к Vcenter Server:

 `Connect-VIServer -Server vcenter.rgs.ru -Protocol https -User 'domen\UserName' -Password 'Password'`

Пусть необходимо сделать Клоны VM_1_Clone, VM_2_Clone, … ВМ SourceVM и разместить все эти ВМ на хосте VMHOST в хранилище DataStore.
Массив, элементами которого будут клоны ВМ SourceVM имеет вид:

`$VMNAME = @{"VM_1" = "VM_1_Clone"; "VM_2" = "VM_2_Clone"; …}`

Командлет создания клона ВМ:

`$VM = New-VM -Name $VMNAME["VM_$i"] -VM $SourceVM -VMHost $VMHOST -Datastore $DataStore  (*)`

 где, `$VMNAME["VM_$i"]` — элементы массива <br/>
`$SourceVM="SourceVM_Name"` <br/>
`$VMHOST = "Destination_Host"` <br/>
`$DataStore="Detsination Store"` <br/>
Перебор массива осуществляется в цикле: 

     `for ($i = 1; $i -le $VMNAME.Count; $i++)`

Чтобы уже при создании клонов добавить TAG`s и Notes:

 `Get-VM $VMNAME["VM_$i"] | New-TagAssignment -Tag "Engin" ` <br/>
 ``Set-VM -VM $VMNAME["VM_$i"] -Notes "Владелец: Имя_Владельца `nДата создания: 25.12.2019`nJIRA: Номер Задачи"
-Confirm:$False``.

Если нужно использовать файл конфигурации file_name, с настройками, то (*)
будет выглядить так:

   `$VM = New-VM -Name $VMNAME["VM_$i"] -VM $SourceVM -VMHost $VMHOST -Datastore $DataStore -OSCustomizationSpec ClientSpec -Name file_name`

Скрипт для клонирования Виртуальных Машин выложен [тут.](https://github.com/pogosyan-it/itsm.github.io/blob/master/VM-Clone.ps1) : <br/>



 

