Постановка задачи:

**Цель**: Исследование производительности различных реализаций iSCSI в линукс


## SCSI Targets

 * SCST (http://scst.sourceforge.net/)
 * STGT (http://stgt.sourceforge.net/)
 * IET (http://iscsitarget.sourceforge.net/)
 * LIO/TCM (http://scst.sourceforge.net/scstvslio.html
http://events.linuxfoundation.org/sites/events/files/slides/tcmu-bobw_0.pdf https://community.spiceworks.com/how_to/99681-setup-a-linux-lio-tcm-target-for-xenserver
https://www.suse.com/documentation/sles11/stor_admin/data/sect_iscsi_lio_targetgp.html
http://wiki.alpinelinux.org/wiki/Linux_iSCSI_Target_(TCM))

##
Требуется изучить технологию iSCSI. 
На примере нескольких реализаций iSCSI target необходимо разработать инструмент, с помощью которого можно измерять производительность, а также настраивать параметры target'а под параметры доступа.