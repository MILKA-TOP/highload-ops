## Задание 1. Kernel and Module Inspection (15 баллов)

### Продемонстрировать версию ядра вашей ОС.

Получаем версию ядра `6.14.0-15-generic` благодаря команде `uname -r`

![img.png](imgs/img.png)

### Показать все загруженные модули ядра.

Получаем список всех загруженных модулей благодаря команде `lsmod`

![img_1.png](imgs/img_1.png)![img_2.png](imgs/img_2.png)![img_3.png](imgs/img_3.png)![img_4.png](imgs/img_4.png)

### Отключить автозагрузку модуля cdrom.

Если проанализировать предыдущий пункт, то там бы `cdrom` не увидим. Также удостоверимся в этом с помощью `grep`-а.
Проверим информацию об этом модуле командой `modinfo cdrom`. `filename:     (builtin)` говорит о том, что этот модуль
встроен в ядро, а такие модули не занести в blacklist.

![img_6.png](imgs/img_6.png)

### Найти и описать конфигурацию ядра (файл конфигурации, параметр CONFIG_XFS_FS).

Это означает, что поддержка файловой системы XFS не встроена в ядро, а реализована в виде загружаемого модуля.

![img_7.png](imgs/img_7.png)

## Задание 2. Наблюдение за VFS (20 баллов)

### Используйте strace для анализа команды cat /etc/os-release > /dev/null.

#### Для этого запустите strace -e trace=openat,read,write,close cat/etc/os-release > /dev/null

![img_8.png](imgs/img_8.png)

### Описать открываемый и читаемый файл, объяснить отсутствие записывающих вызовов в выводе.**

У нас есть команда `cat /etc/os-release > /dev/null`. Она берет данные из файла `/etc/os-release` и записывает их в
`/dev/null`. Команда `strace -e trace=openat,read,write,close ...` выводит системные вызовы

- `openat(AT_FDCWD, "/etc/os-release", O_RDONLY) = 3` - открываем файл для чтения
- `read(3, "PRETTY_NAME=\"Ubuntu 25.04\"\nNAME=...", 262144) = 391` - читаем содержимое
- `write(1, "PRETTY_NAME=\"Ubuntu 25.04\"\nNAME=...", 391) = 391` - записываем данные в стандартный вывод
- `close(3)` - закрываем файл

Записывающих вызовов нет, т.к вывод перенаправлен в `/dev/null`, а не в терминал. Из-за этого `cat` просто читает данные
и сбрасывает их

## Задание 3. LVM Management (40 баллов)

### Добавить к своей виртуальной машине  диск /dev/sdb размером 2GB.

Добавил `vdb    253:16   0     2G  0 disk`

![img_9.png](imgs/img_9.png)

### Создать раздел на /dev/sdb, используя fdisk или parted.

![img_10.png](imgs/img_10.png)

![img_11.png](imgs/img_11.png)

### Создать Physical Volume (PV) на этом разделе.

![img_12.png](imgs/img_12.png)

### Создать Volume Group (VG) с именем vg_highload.

![img_13.png](imgs/img_13.png)

### Создать два Logical Volume (LV): data_lv (1200 MiB) и logs_lv (оставшееся место).

![img_14.png](imgs/img_14.png)

### Отформатировать data_lv как ext4 и примонтировать в /mnt/app_data.

![img_15.png](imgs/img_15.png)

### Отформатировать logs_lv как xfs и примонтировать в /mnt/app_logs.

![img_16.png](imgs/img_16.png)

## Задание 4. Использование pseudo filesystem (25 баллов)

### Извлечь из /proc модель CPU и объём памяти (KiB).

В виртуальной машине отсутствует "человеко-читаемое" наименование модели CPU в `/proc/cpuinfo`, поэтому использовал для
этого пункта `lscpu`

![img_17.png](imgs/img_17.png)

![img_18.png](imgs/img_18.png)

### Используя `/proc/$$/status`, найдите Parent Process ID (PPid) вашего текущего shell. что означает `$$` ?

`$$` — это PID текущего shell, встроенная переменная оболочки bash

![img_19.png](imgs/img_19.png)

### Определить настройки I/O scheduler для основного диска /dev/sda.

![img_20.png](imgs/img_20.png)

### Определить размер MTU для основного сетевого интерфейса (например, eth0 или ens33).

![img_21.png](imgs/img_21.png)