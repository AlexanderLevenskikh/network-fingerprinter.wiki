https://packages.debian.org/source/sid/iptables-netflow

Подробнее про NetFlow:
https://www.osp.ru/lan/2018/09/13054476/

Модули ядра:
http://www.rhd.ru/docs/manuals/enterprise/RHEL-4-Manual/sysadmin-guide/ch-kernel-modules.html

#### Ipt-netflow (debian, ubuntu):

##### Фичи
* Высокая производительность
* Поддержка v5, v9, IPFIX
* Неразборчивый режим

##### Установка
1. Загрузка последней версии ipt-netflow
```
# git clone git://github.com/aabc/ipt-netflow.git ipt-netflow
# cd ipt-netflow
```

2. Подготовка ядра
Далее, необходимо установить `module-assistant` и загрузить необходимые заголовочные файлы ядра и пакеты:
```
# apt-get install module-assistant
# m-a prepare
```

3. Подготовка Iptables
Установка `pkg-config` (управление флагами компилятора и компоновщика для библиотек), `iptables-devel`:
```
# apt install iptables-dev pkg-config
```

4. Сборка модуля 
*DKMS нужен для автоматической компиляции модуля после обновления ядра (--disable-snmp-agent)*
*Включим NAT events (--enable-natevents)*
*Экспортировать MAC-адрес источника/назначения, MAC-адрес становится частью ключа потока (--enable-macaddress)*
*Отслеживание направления (--enable-direction)*
*В данной конфигурации SNMP отключен, если необходимо, обратитесь к официальной документации ipt-netflow*
*Неразборчивый режим (--enable-promisc)*
```
# apt-get install dkms
~/ipt-netflow# ./configure --disable-snmp-agent --enable-natevents --enable-macaddress  --enable-direction --enable-promisc
~/ipt-netflow# make all install
~/ipt-netflow# depmod
```

##### Конфигурация