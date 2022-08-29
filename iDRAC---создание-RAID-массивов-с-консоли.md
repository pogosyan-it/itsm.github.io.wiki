&nbsp;&nbsp;&nbsp;Управление и настройку серверов DELL очень удобно осуществлять через командную строку, так как в ней содержится весь необходимый набор утилит, с помощью которых можно решать абсолютно все задачи, необходимые для настройки сервера. Тут хотелось бы отметить, что таким функционалом наделяют свои сервера не все вендоры, например сервера HP и HUAWEI позволяют администраторам настраивать весьма узкий набор параметров из командной строки ilo и  ibmc соответственно. <br/>
&nbsp;&nbsp;&nbsp; В данной статье рассмотрим настройку рэйд массивов с помощью утилиты racadm командной стройки idrac. В принципе настолько понятный help, что особой необходимости создания каких-то руководств нет, все-же не лишним будет иметь под рукой несколько базовых команд, для дальнейшей автоматизации настройки большого количества серверов. <br/>
1. Список дисков с указанием их размера: <br/>
`racadm storage get pdisks -o -p size` <br/>
2. Если необходимо вывести все доступные параметры дисков: 
 `racadm storage get pdisks -o`: <br/>
<details>parameters list </summary>
<!--                            ^ this / is missing -->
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
</details>

3. Если же нужно вывести только размер и, к примеру, серийный номер, то команда будет иметь вид:  <br/>
`racadm storage get pdisks -o -p size,serialnumber` <br/>

4. Чтобы диск был виден в ОС, необходимо создать raid0 из одного диска: <br/>
 `storage createvd:RAID.Slot.3-1 -rl r0 -pdkey:Disk.Bay.1:Enclosure.Internal.0-1:RAID.Slot.3-1`   <br/>
  см. help `racadm storage help createvd` <br/>
5. 
  