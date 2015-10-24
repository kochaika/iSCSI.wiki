### Загрузка ресурсов ###
    cd /usr/src

Требуются следующие файлы:

    wget http://heanet.dl.sourceforge.net/project/scst/scst/scst-3.0.0.tar.bz2
    wget http://heanet.dl.sourceforge.net/project/scst/iscsi-scst/iscsi-scst-3.0.0.tar.bz2
    wget http://heanet.dl.sourceforge.net/project/scst/scstadmin/scstadmin-3.0.0.tar.bz2

Распаковка

    tar xjf scst-3.0.0.tar.bz2
    tar xjf iscsi-scst-3.0.0.tar.bz2
    tar xjf scstadmin-3.0.0.tar.bz2

### Компиляция SCST, ISCS-SCST и SCSTADMIN ###

    cd /usr/src/scst-3.0.0
    make install

    cd /usr/src/iscsi-scst-3.0.0
    make install

    cd /usr/src/scstadmin-3.0.0
    make install

### Конфигурирование ###
Копирование конфигурационного файла, представленного в качестве примера в /etc

    cp /usr/src/iscsi-scst-3.0.0/etc/scst.conf /etc

В данном случае, после редактирования он имеет такой вид:

    HANDLER vdisk_fileio {
    	DEVICE disk01 {
    		filename /dev/sdb
    		nv_cache 1
    	}
    }
    
    TARGET_DRIVER iscsi {
    	enabled 1
    
    	TARGET iqn.2006-10.net.vlnb:tgt {
                    IncomingUser "Username passwordpassword"
                    HeaderDigest   "CRC32C,None"
                    DataDigest   "CRC32C,None"
    		LUN 0 disk01
    
    		enabled 1
    	}
    }

### Запуск ###

Старт таргета выполняется командой

    /etc/init.d/scst start

Перезапуск, при изменении конфигурационных параметров

    /etc/init.d/scst restart

