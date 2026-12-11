# BR-RTR

В Модуле 2: NTP-клиент, статический NAT, объект ansible. Внешний к ISP `172.16.2.2`, к BR-FW/BR-SRV `10.20.10.1`.

## 1. security none (для ansible)

```
enable
configure terminal
security none
write memory
```

## 2. NTP

```
enable
configure terminal
ntp server 172.16.2.1
write memory
show ntp status
```

## 3. Статический NAT

```
enable
configure terminal
ip nat source static tcp 10.20.20.2 8080 172.16.2.2 8080
ip nat source static tcp 10.20.20.2 2027 172.16.2.2 2027
write memory
show ip nat translations
```
