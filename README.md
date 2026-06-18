# Развертывание коммутируемой сети с резервными каналами  
## 	Топология
<img width="908" height="317" alt="image" src="https://github.com/user-attachments/assets/9a260fcf-441c-418a-8698-2dd0427c120d" />

## 	Таблица адресации

| Устройство | Интерфейс | IP-адрес     | Маска подсети   |
|------------|-----------|--------------|-----------------|
| S1         | VLAN 1    | 192.168.1.1  | 255.255.255.0   |
| S2         | VLAN 1    | 192.168.1.2  | 255.255.255.0   |
| S3         | VLAN 1    | 192.168.1.3  | 255.255.255.0   |
## Цели
- Часть 1. Создание сети и настройка основных параметров устройства
- Часть 2. Выбор корневого моста
- Часть 3. Наблюдение за выбором порта по стоимости
- Часть 4. Наблюдение за выбором порта по приоритету
## Часть 1. Создание сети и настройка базовых параметров

### 1.1 Базовая настройка S1

```cisco
Switch> enable
Switch# configure terminal
Switch(config)# no ip domain-lookup
Switch(config)# hostname S1
S1(config)# enable secret class
S1(config)# line console 0
S1(config-line)# password cisco
S1(config-line)# login
S1(config-line)# logging synchronous
S1(config-line)# exit
S1(config)# line vty 0 15
S1(config-line)# password cisco
S1(config-line)# login
S1(config-line)# exit
S1(config)# banner motd ^CGO OUT NOW^C
S1(config)# interface vlan 1
S1(config-if)# ip address 192.168.1.1 255.255.255.0
S1(config-if)# no shutdown
S1(config-if)#
%LINK-3-UPDOWN: Interface Vlan1, changed state to down
S1(config-if)# exit
S1(config)# end
S1# copy running-config startup-config
Destination filename [startup-config]? 
Building configuration...
[OK]
```
### 1.2 Базовая настройка S2

```cisco
Switch> enable
Switch# configure terminal
Switch(config)# no ip domain-lookup
Switch(config)# hostname S1
S1(config)# enable secret class
S1(config)# line console 0
S1(config-line)# password cisco
S1(config-line)# login
S1(config-line)# logging synchronous
S1(config-line)# exit
S1(config)# line vty 0 15
S1(config-line)# password cisco
S1(config-line)# login
S1(config-line)# exit
S1(config)# banner motd ^CGO OUT NOW^C
S1(config)# interface vlan 1
S1(config-if)# ip address 192.168.1.2 255.255.255.0
S1(config-if)# no shutdown
S1(config-if)#
%LINK-3-UPDOWN: Interface Vlan1, changed state to down
S1(config-if)# exit
S1(config)# end
S1# copy running-config startup-config
Destination filename [startup-config]? 
Building configuration...
[OK]
```
### 1.3 Базовая настройка S3

```cisco
Switch> enable
Switch# configure terminal
Switch(config)# no ip domain-lookup
Switch(config)# hostname S1
S1(config)# enable secret class
S1(config)# line console 0
S1(config-line)# password cisco
S1(config-line)# login
S1(config-line)# logging synchronous
S1(config-line)# exit
S1(config)# line vty 0 15
S1(config-line)# password cisco
S1(config-line)# login
S1(config-line)# exit
S1(config)# banner motd ^CGO OUT NOW^C
S1(config)# interface vlan 1
S1(config-if)# ip address 192.168.1.3 255.255.255.0
S1(config-if)# no shutdown
S1(config-if)#
%LINK-3-UPDOWN: Interface Vlan1, changed state to down
S1(config-if)# exit
S1(config)# end
S1# copy running-config startup-config
Destination filename [startup-config]? 
Building configuration...
[OK]
```
### 1.4 Проверка связности
```cisco
S1#ping 192.168.1.2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.1.2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/0 ms

S1#ping 192.168.1.3

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.1.3, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/0 ms
```
```cisco
S2>ping 192.168.1.3

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.1.3, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/0 ms
```
## Часть 2. Определение корневого моста
### 2.1 Отключение портов на коммутаторах:  
```cisco
S1(config)#interface range f0/1 - 24, g0/1 - 2
S1(config-if-range)# shutdown
%LINK-5-CHANGED: Interface FastEthernet0/5, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/6, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/7, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/8, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/9, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/10, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/11, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/12, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/13, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/14, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/15, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/16, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/17, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/18, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/19, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/20, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/21, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/22, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/23, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/24, changed state to administratively down

%LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to administratively down

%LINK-5-CHANGED: Interface GigabitEthernet0/2, changed state to administratively down
S1(config-if-range)#
%LINK-5-CHANGED: Interface FastEthernet0/1, changed state to administratively down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/1, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/2, changed state to administratively down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/2, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/3, changed state to administratively down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/3, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/4, changed state to administratively down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/4, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed state to down

S1(config-if-range)# exit
```
Аналогично делаем на S2 и S3
#### Включаем транк  на F0/2 и F0/4 и переводим порты в рабочий режим:
```cisco
S1(config)#interface f0/2
S1(config-if)#switchport mode trunk 
S1(config-if)#no shutdown 

%LINK-5-CHANGED: Interface FastEthernet0/2, changed state to down
S1(config-if)#exit
S1(config)#interface f0/4
S1(config-if)#switchport mode trunk 
S1(config-if)#no shutdown 

%LINK-5-CHANGED: Interface FastEthernet0/4, changed state to down
```
Аналогично делаем на S2 и S3  
<img width="640" height="418" alt="image" src="https://github.com/user-attachments/assets/a4df5f35-6227-4923-a08a-e6c5a105aaf0" />

### 2.2	Отображение данных протокола spanning-tree
#### S1:
```cisco
S1#show spanning-tree 
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0001.430E.7208
             Cost        19
             Port        4(FastEthernet0/4)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0004.9A76.54EB
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/2            Altn BLK 19        128.2    P2p
Fa0/4            Root FWD 19        128.4    P2p
```
#### S2:
```cisco
S2#show spanning-tree 
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0001.430E.7208
             Cost        19
             Port        4(FastEthernet0/4)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0002.4AB3.14CB
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/2            Desg FWD 19        128.2    P2p
Fa0/4            Root FWD 19        128.4    P2p
```
#### S3:
```cisco
S3#show spanning-tree 
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0001.430E.7208
             This bridge is the root
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0001.430E.7208
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/2            Desg FWD 19        128.2    P2p
Fa0/4            Desg FWD 19        128.4    P2p
```
### 2.3 Схема ролей портов
<img width="1091" height="616" alt="image" src="https://github.com/user-attachments/assets/e3ac7034-dfc9-463b-98d2-95e7e657fa33" />

По выводу результата команды show spanning-tree мы видим:   
- S3 стал корневым коммутатором (This bridge is the root), т.к. у него оказался наименьший MAC-адрес;  
- Порты S1: Fa0/4  и S2: Fa0/4 являются коневыми (Root);  
- S2: Fa0/2, S3: Fa0/2 и S3: Fa0/4 назначенными (Desg);  
- S1: Fa0/2 является альтернативным и заблокирован на данный момент(Role Altn, Sts BLK), т.к. S1 имеет два пути к корню S3, но STP выбирает с наименьшей стоимостью: Fa0/4= 19 < S1:Fa0/2 + S2:F0/4=19+19=38.

## Часть 3. Наблюдение за выбором порта по стоимости
Для выполнения задания мне необходимо увеличить стоимость Fa0/4  на корне S1:
```cisco
S1# conf term
S1(config)# interface f0/4
S1(config-if)# spanning-tree vlan 1 cost 18
S1(config-if)# end
```
Ожидаем около 30 секунд и проверяем результат:
```cisco
S1#show spanning-tree 
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0001.430E.7208
             Cost        18
             Port        4 (FastEthernet0/4)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0004.9A76.54EB
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/2            Altn BLK 19        128.2    P2p
Fa0/4            Root FWD 18        128.4    P2p
```
Стоимость корневого порта изменилась с 19 на 18, но его роль и состояние остались прежними Root и FWD. Fa0/2 по‑прежнему Altn и BLK.
Перестроения не произошло, т.к. путь через S1 Fa0/4 имеет cost 18, а через S1 Fa0/2 (19) + S2 Fa0/3 (19)= 38.  
Поскольку 18 < 38, STP продолжает выбирать Fa0/4 как корневой порт, а Fa0/2 остаётся альтернативным.  
Для того чтобы блокировка перешла на другой коммутатор, стоимость корневого порта должна стать больше, чем стоимость альтернативного пути, либо изменить стоимость портов на соседних коммутаторах. Уменьшение стоимости корневого порта не создаёт более дешёвого пути для других коммутаторов, поэтому топология остаётся стабильной.  
```cisco
S2#show spanning-tree 
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0001.430E.7208
             Cost        50
             Port        4 (FastEthernet0/4)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0002.4AB3.14CB
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/2            Desg FWD 19        128.2    P2p
Fa0/4            Root FWD 50        128.4    P2p
```
Убираем ранее заданные значения стоимости для портов:  
```cisco
S1(config)# interface f0/4
S1(config-if)# no spanning-tree vlan 1 cost
S1(config-if)# end
```
## Часть 4. Наблюдение за выбором порта по приоритету
Включаем все порты на всех коммутаторах:
```cisco
S1(config)#interface range f0/1 - 24, g0/1 - 2
S1(config-if-range)#no shutdown 

%LINK-5-CHANGED: Interface FastEthernet0/1, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/3, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/5, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/6, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/7, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/8, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/9, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/10, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/11, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/12, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/13, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/14, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/15, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/16, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/17, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/18, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/19, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/20, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/21, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/22, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/23, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/24, changed state to down

%LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to down

%LINK-5-CHANGED: Interface GigabitEthernet0/2, changed state to down
```
Аналогично с S2 и S3.  

### Результаты show spanning-tree на некорневых коммутаторах:
#### S1:
```cisco
S1#show spanning-tree 
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0001.430E.7208
             Cost        19
             Port        3(FastEthernet0/3)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0004.9A76.54EB
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/3            Root FWD 19        128.3    P2p
Fa0/1            Altn BLK 19        128.1    P2p
Fa0/2            Altn BLK 19        128.2    P2p
Fa0/4            Altn BLK 19        128.4    P2p
```
#### S2:
```cisco
S2#show spanning-tree 
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0001.430E.7208
             Cost        19
             Port        3(FastEthernet0/3)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0002.4AB3.14CB
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/2            Desg FWD 19        128.2    P2p
Fa0/4            Altn BLK 19        128.4    P2p
Fa0/1            Desg FWD 19        128.1    P2p
Fa0/3            Root FWD 19        128.3    P2p
```

Корневые порты на S1 и S2- это порт Fa0/3.
На S1 корневым портом стал Fa0/3, а не Fa0/1, потому что:
- Стоимость всех портов одинакова (19).
- Порт Fa0/3 подключён к S3 (корень, Bridge ID = 32769 + MAC `0001.430E.7208`).
- Порт Fa0/1 подключён к S2 (Bridge ID = 32769 + MAC `0002.4AB3.14CB`).
- BID S3 меньше, чем BID S2, поэтому порт к S3 (Fa0/3) предпочтительнее.

На S2 корневой порт Fa0/3 – аналогично: он ведёт к S3 (корень), а Fa0/1 ведёт к S1 (BID которого ещё выше).

При равной стоимости STP выбирает порт, ведущий к устройству с наименьшим Bridge ID (то есть к корню или к более близкому по BID коммутатору). Номер порта (приоритет) начинает играть роль только если стоимости и BID соседей одинаковы.
  




## Вопросы для повторения 

1. **Какое значение протокол STP использует первым после выбора корневого моста, чтобы определить выбор порта?**  
   -Сost (стоимость пути). Чем меньше значение стоимости, тем предпочтительнее порт.  

2. **Если первое значение на двух портах одинаково, какое следующее значение будет использовать протокол STP?**  
   -Bridge ID (BID) соседнего коммутатора. Порт, ведущий к устройству с меньшим BID, становится корневым.  

3. **Если оба значения на двух портах равны, каким будет следующее значение, которое использует протокол STP?**  
  -Prio.Nbr(приоритет порта).Выбирается порт с наименьшим значением .  

