###STGT###

#### Загрузка STGT target'а ####
  `sudo apt-get install tgt`

Администрирование (мониторинг) STGT осуществляется через  `tgtadm`

#### Запуск STGT target'а ####
`/usr/sbin/tgtd`

#### Определение имени STGT target'а ####

Пример ниже создает таргет с ID = 1, при чем IGN(iSCSI Qualified Name) таргета: iqn.2015-10.com.example:storage.disk2.amiens.sys1.xyz

`tgtadm --lld iscsi --op new --mode target --tid 1 -T iqn.2015-10.com.example:storage.disk2.amiens.sys1.xyz`

#### Просмотр текущей конфигурации STGT target'а ####
`tgtadm --lld iscsi --op show --mode target`

При выполнении команды выше получим примерно такие результаты:

```
Target 1: iqn.2015-10.com.example:storage.disk2.amiens.sys1.xyz
    System information:
        Driver: iscsi
        State: ready
    I_T nexus information:
    LUN information:
        LUN: 0
            Type: controller
            SCSI ID: IET     00010000
            SCSI SN: beaf10
            Size: 0 MB, Block sze: 1
            Online: Yes
            Removable media: No
            Prevent removal: No
            Readonly: No
            SWP: No
            Thin-provisioning: No
            Backing store type: null
            Backing store path: None
            Backing store flags: 
    Account information:
    ACL information:
```

#### Добавление дополнительной логической единицы к STGT target'у ####

`tgtadm --lld iscsi --op new --mode logicalunit --tid 1 --lun 1 -b /dev/sdd`

Замечание по поводу последнего параметра `/dev/sdd`. Нужно убедиться, чтобы `sdd` был в списке активных дисков (информация обо всех активных дисках `dmesg | grep sd`)

Обнаружим изменения в конфигурации по команде:

 `tgtadm --lld iscsi --op show --mode target`

Изменения:

```
Target 1: iqn.2015-10.com.example:storage.disk2.amiens.sys1.xyz
    System information:
        Driver: iscsi
        State: ready
    I_T nexus information:
    LUN information:
        LUN: 0
            Type: controller
            SCSI ID: IET     00010000
            SCSI SN: beaf10
            Size: 0 MB, Block size: 1
            Online: Yes
            Removable media: No
            Prevent removal: No
            Readonly: No
            SWP: No
            Thin-provisioning: No
            Backing store type: null
            Backing store path: None
            Backing store flags: 
        LUN: 1
            Type: disk
            SCSI ID: IET     00010001
            SCSI SN: beaf11
            Size: 67 MB, Block size: 512
            Online: Yes
            Removable media: No
            Prevent removal: No
            Readonly: No
            SWP: No
            Thin-provisioning: No
            Backing store type: rdwr
            Backing store path: /dev/sdd
            Backing store flags: 
    Account information:
    ACL information:
```

#### Моделирование "отношений" STGT initiator и target ####
Такой подход оценивается как удобный для изучения и тестирования STGT инициатора и целевого объекта в домашних условиях, просто используя для этих целей файловую систему.

* Для создания файловой системы на базе диска есть команда `dd` и ее вариации использования:

`dd if=/dev/zero of=/fs.iscsi.disk bs=1M count=512`

Результаты выполнения в нашем случае:

```
512+0 записей получено
512+0 записей отправлено
скопировано 536870912 байт (537 MB), 2,8441 c, 189 MB/c
```

* Добавим выделенный диск как логическую единицу в таргет:

`tgtadm --lld iscsi --op new --mode logicalunit --tid 1 --lun 2 -b /fs.iscsi.disk`

Обратим внимание, что при добавлении уточняется ID логической единицы, в данном примере `--lun 2`

Проверим изменения в конфигурации таргета (через `tgtadm --lld iscsi --op show --mode target`)


```
Target 1: iqn.2015-10.com.example:storage.disk2.amiens.sys1.xyz
    System information:
        Driver: iscsi
        State: ready
    I_T nexus information:
    LUN information:
        LUN: 0
            Type: controller
            SCSI ID: IET     00010000
            SCSI SN: beaf10
            Size: 0 MB, Block size: 1
            Online: Yes
            Removable media: No
            Prevent removal: No
            Readonly: No
            SWP: No
            Thin-provisioning: No
            Backing store type: null
            Backing store path: None
            Backing store flags: 
        LUN: 1
            Type: disk
            SCSI ID: IET     00010001
            SCSI SN: beaf11
            Size: 67 MB, Block size: 512
            Online: Yes
            Removable media: No
            Prevent removal: No
            Readonly: No
            SWP: No
            Thin-provisioning: No
            Backing store type: rdwr
            Backing store path: /dev/sdd
            Backing store flags: 
        LUN: 2
            Type: disk
            SCSI ID: IET     00010002
            SCSI SN: beaf12
            Size: 537 MB, Block size: 512
            Online: Yes
            Removable media: No
            Prevent removal: No
            Readonly: No
            SWP: No
            Thin-provisioning: No
            Backing store type: rdwr
            Backing store path: /new.tgt.disk
            Backing store flags: 
    Account information:
    ACL information:
```

#### Активирование STGT target'а для работы с инициаторами ####

* Для того чтобы таргет "включился" для приема запросов всех инициаторов выполняется команда:

`tgtadm --lld iscsi --op bind --mode target --tid 1 -I ALL`

* Проверка, открылся ли сетевой порт 3260:

`netstat -tulpn | grep 3260`

* Результат проверки:

```
tcp        0      0 0.0.0.0:3260            0.0.0.0:*               LISTEN      7703/iscsi-scstd
tcp6       0      0 :::3260                 :::*                    LISTEN      7703/iscsi-scstd
```

Видим, порт прослушивается. В принципе, при таком подходе, как обещают авторы [источника](http://www.cyberciti.biz/tips/howto-setup-linux-iscsi-target-sanwith-tgt.html), к сконфигурированному нами тартегу будет доступ из интернета. 

Для того чтобы в рамках нашего проекта к данному таргету начались обращения инициаторов, необходимо обратиться к [шагу настройки инициатора](https://github.com/pro100kot/iSCSI/wiki/Установка-и-настройка-iSCSI-Initiator-в-Ubuntu-Linux).