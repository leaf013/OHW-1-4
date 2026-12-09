# ZFS
    
Цель: научится самостоятельно устанавливать ZFS, настраивать пулы, изучить основные возможности ZFS

## Содержание

- [Подготовка](#подготовка)
- [Определенение алгоритма с наилучшим сжатием](#определенение-алгоритма-с-наилучшим-сжатием)
- [Импортирование пула](#импортирование-пула)
- [Определение настроек пула](#определение-настроек-пула)
- [Работа со снапшотами](#работа-со-снапшотами)
- [Структура проекта](#структура-проекта)

## Подготовка

1. Создаём виртуальную машину с Ubuntu 24.04 Server. Подключаем 8 дополнительных дисков по 512 MB.
2. Устанавливаем утилиты для работы с ZFS

   bash:
   ```
   sudo apt install zfsutils-linux
   ```
3. Смотрим список дисков в системе

   bash:
   ```
   lsblk
   ```

   ```
   NAME                      MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
   sda                         8:0    0    8G  0 disk 
   ├─sda1                      8:1    0    1M  0 part 
   ├─sda2                      8:2    0  1.8G  0 part /boot
   └─sda3                      8:3    0  6.2G  0 part 
     └─ubuntu--vg-ubuntu--lv 252:0    0  6.2G  0 lvm  /
   sdb                         8:16   0  512M  0 disk 
   sdc                         8:32   0  512M  0 disk 
   sdd                         8:48   0  512M  0 disk 
   sde                         8:64   0  512M  0 disk 
   sdf                         8:80   0  512M  0 disk 
   sdg                         8:96   0  512M  0 disk 
   sdh                         8:112  0  512M  0 disk 
   sdi                         8:128  0  512M  0 disk 
   ```
   
4. Создаем 4 пула в режиме RAID 1 по два диска в каждом

   bash:
   ```
   zpool create zfs_pool_1 mirror /dev/sdb /dev/sdc
   zpool create zfs_pool_2 mirror /dev/sdd /dev/sde
   zpool create zfs_pool_3 mirror /dev/sdf /dev/sdg
   zpool create zfs_pool_4 mirror /dev/sdh /dev/sdi
   ```

   смотрим результат

   bash:
   ```
   zpool list
   ```

   ```
   NAME         SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
   zfs_pool_1   480M   105K   480M        -         -     0%     0%  1.00x    ONLINE  -
   zfs_pool_2   480M   105K   480M        -         -     0%     0%  1.00x    ONLINE  -
   zfs_pool_3   480M   108K   480M        -         -     0%     0%  1.00x    ONLINE  -
   zfs_pool_4   480M   116K   480M        -         -     0%     0%  1.00x    ONLINE  -

   ```

   посмотреть статус каждого пула:
   
   bash:
   ```
   zpool status zfs_pool_1
   ```

   ```
     pool: zfs_pool_1
    state: ONLINE
   config:
   
   	NAME        STATE     READ WRITE CKSUM
   	zfs_pool_1  ONLINE       0     0     0
   	  mirror-0  ONLINE       0     0     0
   	    sdb     ONLINE       0     0     0
   	    sdc     ONLINE       0     0     0
   ```
   здесь можно увидеть ошибки, если они есть:
   
    • `READ` — ошибки чтения с носителя
   
	• `WRITE` — ошибки записи на носитель

	• `CKSUM` — ошибки контрольных сумм при передачи данных


## Определенение алгоритма с наилучшим сжатием

1. Применяем к каждому из пулов свой алгоритм сжатия

   bash:
   ```
   zfs set compression=gzip-9 zfs_pool_1
   zfs set compression=lzjb zfs_pool_2
   zfs set compression=lz4 zfs_pool_3
   zfs set compression=zle zfs_pool_4
   ```

   посмотреть какой метод сжатия используется в пуле можно командой:

   bash:
   ```
   zfs get compression
   ```

   ```
   NAME        PROPERTY     VALUE           SOURCE
   zfs_pool_1  compression  gzip-9          local
   zfs_pool_2  compression  lzjb            local
   zfs_pool_3  compression  lz4             local
   zfs_pool_4  compression  zle             local
   ```   

2. Для оценки каждого метода копируем какие-нибудь одинаковые данные в каждый из пулов. 

   bash:
   ```
   cp /var/cache/apt/*.bin /zfs_pool_1
   cp /var/cache/apt/*.bin /zfs_pool_2
   cp /var/cache/apt/*.bin /zfs_pool_3
   cp /var/cache/apt/*.bin /zfs_pool_4
   ```
   > уже на этапе копирования заметно, что копирование в пул с алгоритмом gzip-9 заняло значительно больше времени, чем в остальные три

3. смотрим результат копирования:

   bash:
   ```
   ll /zfs_pool_*
   ```

   ```
   /zfs_pool_1:
   total 44220
   drwxr-xr-x  2 root root        6 Dec  8 12:03 ./
   drwxr-xr-x 27 root root     4096 Dec  8 09:23 ../
   -rw-r--r--  1 root root 59854771 Dec  8 12:03 pkgcache.bin
   -rw-r--r--  1 root root 59832242 Dec  8 12:03 srcpkgcache.bin
   
   /zfs_pool_2:
   total 62530
   drwxr-xr-x  2 root root        6 Dec  8 12:03 ./
   drwxr-xr-x 27 root root     4096 Dec  8 09:23 ../
   -rw-r--r--  1 root root 59854771 Dec  8 12:03 pkgcache.bin
   -rw-r--r--  1 root root 59832242 Dec  8 12:03 srcpkgcache.bin
   
   /zfs_pool_3:
   total 68001
   drwxr-xr-x  2 root root        6 Dec  8 12:03 ./
   drwxr-xr-x 27 root root     4096 Dec  8 09:23 ../
   -rw-r--r--  1 root root 59854771 Dec  8 12:03 pkgcache.bin
   -rw-r--r--  1 root root 59832242 Dec  8 12:03 srcpkgcache.bin
   
   /zfs_pool_4:
   total 91209
   drwxr-xr-x  2 root root        6 Dec  8 12:03 ./
   drwxr-xr-x 27 root root     4096 Dec  8 09:23 ../
   -rw-r--r--  1 root root 59854771 Dec  8 12:03 pkgcache.bin
   -rw-r--r--  1 root root 59832242 Dec  8 12:03 srcpkgcache.bin
   ```

   по строке `total` заметно, что первый пул эффективнее сжал данные

   bash
   ```
   zfs list
   ```
   ```
   NAME         USED  AVAIL  REFER  MOUNTPOINT
   zfs_pool_1  43.4M   309M  43.2M  /zfs_pool_1
   zfs_pool_2  61.2M   291M  61.1M  /zfs_pool_2
   zfs_pool_3  66.6M   285M  66.4M  /zfs_pool_3
   zfs_pool_4  89.2M   263M  89.1M  /zfs_pool_4
   ```

   Смотрим степень сжатия

   bash
   ```
   zfs get compressratio
   ```
   ```
   NAME        PROPERTY       VALUE  SOURCE
   zfs_pool_1  compressratio  2.64x  -
   zfs_pool_2  compressratio  1.87x  -
   zfs_pool_3  compressratio  1.72x  -
   zfs_pool_4  compressratio  1.28x  -
   ```

   > Очевидно, алгоритм gzip-9 оказался самым эффекивным, но и самым медленным в работе


## Импортирование пула

1. Скачиваем архив в домашний каталог: 
   bash:
   ```
   wget -O archive.tar.gz --no-check-certificate 'https://drive.usercontent.google.com/download?id=1MvrcEp-WgAQe57aDEzxSRalPAwbNN1Bb&export=download'
   ```

   ```
   2026-12-08 12:38:17 (8.93 MB/s) - ‘archive.tar.gz’ saved [7275140/7275140]
   ```
      

2. Разархивируем:

   bash
   ```
   tar -xzvf archive.tar.gz
   ```
   ```
   zpoolexport/
   zpoolexport/filea
   zpoolexport/fileb
   ```
   ```
   ll zpoolexport/
   total 1024016
   drwxr-xr-x 2 root root      4096 May 15  2020 ./
   drwx------ 5 root root      4096 Dec  8 12:40 ../
   -rw-r--r-- 1 root root 524288000 May 15  2020 filea
   -rw-r--r-- 1 root root 524288000 May 15  2020 fileb
   ```
 
3. Проверим, возможно ли импортировать данный каталог в пул:
   bash:
   ```
   zpool import -d zpoolexport/
   ```
   ```
   pool: otus
     id: 6554193320433390805
     state: ONLINE
   status: Some supported features are not enabled on the pool.
   	(Note that they may be intentionally disabled if the
	'compatibility' property is set.)
    action: The pool can be imported using its name or numeric identifier, though
	some features will not be available without an explicit 'zpool upgrade'.
    config:

	otus                         ONLINE
	  mirror-0                   ONLINE
	    /root/zpoolexport/filea  ONLINE
	    /root/zpoolexport/fileb  ONLINE
   ```
   Данный вывод показывает нам имя пула, тип raid и его состав. 

4. Сделаем импорт данного пула к нам в ОС:
   bash:
   ```
   zpool import -d zpoolexport/ otus
   zpool status
   ```
   ```   
     pool: otus
    state: ONLINE
   status: Some supported and requested features are not enabled on the pool.
	The pool can still be used, but some features are unavailable.
   action: Enable all features using 'zpool upgrade'. Once this is done,
	the pool may no longer be accessible by software that does not support
	the features. See zpool-features(7) for details.
   config:


	NAME                         STATE     READ WRITE CKSUM
	otus                         ONLINE       0     0     0
	  mirror-0                   ONLINE       0     0     0
	    /root/zpoolexport/filea  ONLINE       0     0     0
	    /root/zpoolexport/fileb  ONLINE       0     0     0
   errors: No known data errors
   ```
   Здесь мы видим информацию о составе импортированного пула.

   > При необходимости, пулу можно задать новое имя во время импортирования: `zpool import -d zpoolexport/ otus newpoolname`

## Определение настроек пула

1. Определим настройки пула

   bash:
	```
	zpool get all otus
	```
	
	```
	NAME  PROPERTY                       VALUE                          SOURCE
	otus  size                           480M                           -
	otus  capacity                       1%                             -
	otus  altroot                        -                              default
	otus  health                         ONLINE                         -
	otus  guid                           6554193320433390805            -
	otus  version                        -                              default
	otus  bootfs                         -                              default
	otus  delegation                     on                             default
	otus  autoreplace                    off                            default
	otus  cachefile                      -                              default
	otus  failmode                       wait                           default
	otus  listsnapshots                  off                            default
	otus  autoexpand                     off                            default
	otus  dedupratio                     1.00x                          -
	otus  free                           475M                           -
	otus  allocated                      4.99M                          -
	otus  readonly                       off                            -
	otus  ashift                         0                              default
	otus  comment                        -                              default
	otus  expandsize                     -                              -
	otus  freeing                        0                              -
	otus  fragmentation                  0%                             -
	otus  leaked                         0                              -
	otus  multihost                      off                            default
	otus  checkpoint                     -                              -
	otus  load_guid                      16121862390172349650           -
	otus  autotrim                       off                            default
	otus  compatibility                  off                            default
	otus  bcloneused                     0                              -
	otus  bclonesaved                    0                              -
	otus  bcloneratio                    1.00x                          -
	otus  feature@async_destroy          enabled                        local
	otus  feature@empty_bpobj            active                         local
	otus  feature@lz4_compress           active                         local
	otus  feature@multi_vdev_crash_dump  enabled                        local
	otus  feature@spacemap_histogram     active                         local
	otus  feature@enabled_txg            active                         local
	otus  feature@hole_birth             active                         local
	otus  feature@extensible_dataset     active                         local
	otus  feature@embedded_data          active                         local
	otus  feature@bookmarks              enabled                        local
	otus  feature@filesystem_limits      enabled                        local
	otus  feature@large_blocks           enabled                        local
	otus  feature@large_dnode            enabled                        local
	otus  feature@sha512                 enabled                        local
	otus  feature@skein                  enabled                        local
	otus  feature@edonr                  enabled                        local
	otus  feature@userobj_accounting     active                         local
	otus  feature@encryption             enabled                        local
	otus  feature@project_quota          active                         local
	otus  feature@device_removal         enabled                        local
	otus  feature@obsolete_counts        enabled                        local
	otus  feature@zpool_checkpoint       enabled                        local
	otus  feature@spacemap_v2            active                         local
	otus  feature@allocation_classes     enabled                        local
	otus  feature@resilver_defer         enabled                        local
	otus  feature@bookmark_v2            enabled                        local
	otus  feature@redaction_bookmarks    disabled                       local
	otus  feature@redacted_datasets      disabled                       local
	otus  feature@bookmark_written       disabled                       local
	otus  feature@log_spacemap           disabled                       local
	otus  feature@livelist               disabled                       local
	otus  feature@device_rebuild         disabled                       local
	otus  feature@zstd_compress          disabled                       local
	otus  feature@draid                  disabled                       local
	otus  feature@zilsaxattr             disabled                       local
	otus  feature@head_errlog            disabled                       local
	otus  feature@blake3                 disabled                       local
	otus  feature@block_cloning          disabled                       local
	otus  feature@vdev_zaps_v2           disabled                       local
	```

2. Теперь посмотрим параметры файловой системы
   
   bash:
	```
	zfs get all otus
	```
	
	```
	NAME  PROPERTY              VALUE                  SOURCE
	otus  type                  filesystem             -
	otus  creation              Fri May 15  4:00 2020  -
	otus  used                  4.94M                  -
	otus  available             347M                   -
	otus  referenced            24K                    -
	otus  compressratio         1.23x                  -
	otus  mounted               yes                    -
	otus  quota                 none                   default
	otus  reservation           none                   default
	otus  recordsize            128K                   local
	otus  mountpoint            /otus                  default
	otus  sharenfs              off                    default
	otus  checksum              sha256                 local
	otus  compression           zle                    local
	otus  atime                 on                     default
	otus  devices               on                     default
	otus  exec                  on                     default
	otus  setuid                on                     default
	otus  readonly              off                    default
	otus  zoned                 off                    default
	otus  snapdir               hidden                 default
	otus  aclmode               discard                default
	otus  aclinherit            restricted             default
	otus  createtxg             1                      -
	otus  canmount              on                     default
	otus  xattr                 on                     default
	otus  copies                1                      default
	otus  version               5                      -
	otus  utf8only              off                    -
	otus  normalization         none                   -
	otus  casesensitivity       sensitive              -
	otus  vscan                 off                    default
	otus  nbmand                off                    default
	otus  sharesmb              off                    default
	otus  refquota              none                   default
	otus  refreservation        none                   default
	otus  guid                  14592242904030363272   -
	otus  primarycache          all                    default
	otus  secondarycache        all                    default
	otus  usedbysnapshots       0B                     -
	otus  usedbydataset         24K                    -
	otus  usedbychildren        4.91M                  -
	otus  usedbyrefreservation  0B                     -
	otus  logbias               latency                default
	otus  objsetid              54                     -
	otus  dedup                 off                    default
	otus  mlslabel              none                   default
	otus  sync                  standard               default
	otus  dnodesize             legacy                 default
	otus  refcompressratio      1.00x                  -
	otus  written               24K                    -
	otus  logicalused           4.56M                  -
	otus  logicalreferenced     12K                    -
	otus  volmode               default                default
	otus  filesystem_limit      none                   default
	otus  snapshot_limit        none                   default
	otus  filesystem_count      none                   default
	otus  snapshot_count        none                   default
	otus  snapdev               hidden                 default
	otus  acltype               off                    default
	otus  context               none                   default
	otus  fscontext             none                   default
	otus  defcontext            none                   default
	otus  rootcontext           none                   default
	otus  relatime              on                     default
	otus  redundant_metadata    all                    default
	otus  overlay               on                     default
	otus  encryption            off                    default
	otus  keylocation           none                   default
	otus  keyformat             none                   default
	otus  pbkdf2iters           0                      default
	otus  special_small_blocks  0                      default
	```

	Вместо параметра `all` можно указать конкретный интересующий параметр

	Размер: `zfs get available otus`

	```
 	NAME  PROPERTY   VALUE  SOURCE
	otus  available  347M   -
 	```
 	
	Тип сжатия: `zfs get compression otus`

	```
	NAME  PROPERTY     VALUE           SOURCE
	otus  compression  zle             local
 	```
	Эффективность сжатия: `zfs get compressratio otus`

	```
	NAME  PROPERTY       VALUE  SOURCE
	otus  compressratio  1.23x  -
 	```

   и так далее

 
## Работа со снапшотами

1. Скачиваем файл

   bash:
   ```
   wget -O otus_task2.file --no-check-certificate https://drive.usercontent.google.com/download?id=1wgxjih8YZ-cqLqaZVa0lA3h3Y029c3oI&export=download
   ```
   ```
   Redirecting output to ‘wget-log’.
   ```
   посмотрим лог

   bash:
   ```
   cat wget-log
   ```
   ```
   Saving to: ‘otus_task2.file’
   ```

   получен файл `otus_task2.file`

   восстановим файловую систему из снапшота:
   ```
   zfs receive otus/test@today < otus_task2.file
   ```

   Необходимо найти файл `secret_message`

   bash:
   ```
   find /otus/ -name "secret*"
   ```

   ```
   /otus/test/task1/file_mess/secret_message
   ```

   Смотрим содержимое:

   bash:
   ```
   cat /otus/test/task1/file_mess/secret_message
   ```

   ```
   https://otus.ru/lessons/linux-hl/
   ```

   По ссылке открывается страница курса


## Структура проекта
* `README.md` — документация проекта.
* `zfs.log` — скрипт исполнения команд в терминале
