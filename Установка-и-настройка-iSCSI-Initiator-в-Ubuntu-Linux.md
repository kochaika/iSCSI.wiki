### Установка iSCSI инициатора ###
    sudo apt-get install open-iscsi

### Настройка iSCSI инициатора ###
В файл /etc/iscsi/iscsid.conf требуется внеси изменение:

    node.startup = automatic

Определить доступные целевые объекты можно командой 

    sudo iscsiadm -m discovery -t st -p <ip-адрес>

<b>Аутентификация</b>

    iscsiadm -m node --targetname "iqn.2006-10.net.vlnb:tgt" --portal "<ip-адрес>:3260" --op=update --name node.session.auth.authmethod --value=CHAP
    iscsiadm -m node --targetname "iqn.2006-10.net.vlnb:tgt" --portal "<ip-адрес>:3260" --op=update --name node.session.auth.username --value=Username
    iscsiadm -m node --targetname "iqn.2006-10.net.vlnb:tgt" --portal "<ip-адрес>:3260" --op=update --name node.session.auth.password --value=passwordpassword

<b>Login</b>

    iscsiadm -m node --targetname "iqn.2006-10.net.vlnb:tgt" --portal "<ip-адрес>:3260" --login