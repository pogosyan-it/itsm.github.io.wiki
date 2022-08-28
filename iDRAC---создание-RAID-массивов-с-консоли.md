&nbsp;&nbsp;&nbsp;Управление и настройку серверов DELL очень удобно осуществлять через командную строку, так как в ней содержится весь необходимый набор утилит, с помощью которых можно решать абсолютно все задачи, необходимые для настройки сервера. Тут хотелось бы отметить, что таким функционалом наделяют свои сервера не все вендоры, например сервера HP и HUAWEI позволяют администраторам настраивать весьма узкий набор параметров из командной строки ilo и  ibmc соответственно. <br/>
&nbsp;&nbsp;&nbsp; В данной статье рассмотрим настройку рэйд массивов с помощью утилиты racadm командной стройки idrac. В принципе настолько понятный help, что особой необходимости создания каких-то руководств нет, все-же не лишним будет иметь под рукой несколько базовых команд, для дальнейшей автоматизации настройки большого количества серверов. <br/>
1. Список дисков с указанием их размера: <br/>
`racadm storage get pdisks -o -p size` <br/>
2. Если необходимо вывести все доступные параметры дисков - `racadm storage get pdisks -o`:
Disk.Bay.17:Enclosure.Internal.0-1:RAID.Slot.3-1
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
   ManufacturedDay                  = 5
   ManufacturedWeek                 = 21
   ManufacturedYear                 = 2021
   ForeignKeyIdentifier             = null
   SasAddress                       = 0x5000039AE85BC39A
   WWN                              = 0x5000039AE85BC39A
   FormFactor                       = 3.5 Inch
   RaidNominalMediumRotationRate    = 7200
   T10PICapability                  = Not Capable
   BlockSizeInBytes                 = 512
   MaxCapableSpeed                  = 12 Gb/s
   RaidType                         = Unknown
   SystemEraseCapability            = CryptographicErasePD
   SelfEncryptingDriveCapability    = Not Capable
   EncryptionCapability             = Not Capable
   CryptographicEraseCapability     = Capable
   Certified                        = Yes
   NonRAIDDiskCachePolicy           = Not Applicable
   EncryptionProtocol               = None