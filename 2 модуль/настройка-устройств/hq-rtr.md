# HQ-RTR

В Модуле 2: статический NAT (проброс) и объект ansible. Внешний адрес к ISP `172.16.1.2`.

## 1. security none (для ansible)

```
enable
configure terminal
security none
write memory
```

## 2. Статический NAT

```
enable
configure terminal
ip nat source static tcp 10.10.100.2 80 172.16.1.2 8080
ip nat source static tcp 10.10.100.2 2027 172.16.1.2 2027
write memory
show ip nat translations
```
