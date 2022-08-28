&nbsp;&nbsp;&nbsp;Управление и настройку серверов DELL очень удобно осуществлять через командную строку, так как в ней содержится весь необходимый набор утилит, с помощью которых можно решать абсолютно все задачи, необходимые для настройки сервера. Тут хотелось бы отметить, что таким функционалом наделяют свои сервера не все вендоры, например сервера HP и HUAWEI позволяют администраторам настраивать весьма узкий набор параметров из командной строки ilo и  ibmc соответственно. <br/>
&nbsp;&nbsp;&nbsp; В данной статье рассмотрим настройку рэйд массивов с помощью утилиты racadm командной стройки idrac. В принципе настолько понятный help, что особой необходимости создания каких-то руководств нет, все-же не лишним будет иметь под рукой несколько базовых команд, для дальнейшей автоматизации настройки большого количества серверов. <br/>
1. Список дисков с указанием их размера: <br/>
`racadm storage get pdisks -o -p size` <br/>
2. Если необходимо вывести все доступные параметры дисков: 
 `racadm storage get pdisks -o`: <br/>
Disk.Bay.17:Enclosure.Internal.0-1:RAID.Slot.3-1 <br/>
   Status                           = Ok <br/>
   DeviceDescription                = Disk 17 in Backplane 1 of RAID Controller in Slot 3 <br/>
   RollupStatus                     = Ok <br/>
   Name                             = Physical Disk 0:1:17 <br/>
   State                            = Online <br/>
   OperationState                   = Not Applicable  <br/>
   PowerStatus                      = Spun-Up <br/>
   Size                             = 10948.500 GB  <br/>
   FailurePredicted                 = NO  <br/>
   Manufacturer                     = TOSHIBA  <br/>
   ProductId                        = MG07SCA12TEY  <br/>
   Revision                         = EI0C <br/>
   SerialNumber                     = 51J0A3CZFRLH <br/>
   PartNumber                       = PH0DK7C9TB20015K23Y7A02 <br/>
   NegotiatedSpeed                  = 12.0 Gb/s <br/>
   
<details>
<summary> Year 1 (2021 - 2022) </summary>
<!--                            ^ this / is missing -->
Status                           = Ok
   DeviceDescription                = Disk 17 in Backplane 1 of RAID Controller in Slot 3
   RollupStatus                     = Ok
   Name                             = Physical Disk 0:1:17
   State                            = Online
   OperationState                   = Not Applicable
   PowerStatus                      = Spun-Up
   Size                             = 10948.500 GB
   FailurePredicted                 = NO
   RemainingRatedWriteEndurance     = Not Applicable
   SecurityStatus                   = Not Capable
   BusProtocol                      = SAS
   MediaType                        = HDD
   UsedRaidDiskSpace                = 10948.500 GB
   AvailableRaidDiskSpace           = 0.000 GB
   Hotspare                         = NO
   Manufacturer                     = TOSHIBA
   ProductId                        = MG07SCA12TEY
   Revision                         = EI0C
   SerialNumber                     = 51J0A3CZFRLH
   PartNumber                       = PH0DK7C9TB20015K23Y7A02
   NegotiatedSpeed                  = 12.0 Gb/s  
</details>