# HQ-CLI

Клиент ГО, DHCP из `10.10.200.0/28`. В Модуле 2: домен, NFS, chrony, hosts для nginx, Яндекс Браузер.

## 0. Сверка

```
ip -c -br a
```

Запомни адрес для ansible.

## 1. DNS на BR-SRV и ввод в домен

```
nmcli -t -f NAME,DEVICE con show --active
nmcli con mod "<имя>" ipv4.ignore-auto-dns yes ipv4.dns 10.20.20.2 ipv4.dns-search au-team.irpo
nmcli con up "<имя>"
host au-team.irpo
apt-get update && apt-get install -y task-auth-ad-sssd
```

GUI: Аутентификация → AD `au-team.irpo` / `AU-TEAM` / `hq-cli` → SSSD → Administrator / `P@ssw0rd` → reboot.

## 2. sudo только cat, grep, id

```
apt-get install -y libnss-role
control libnss-role
roleadd hq wheel
sed -i '/^## Groups of commands/a Cmnd_Alias SHELLCMD = /bin/cat, /bin/grep, /usr/bin/id' /etc/sudoers
sed -i -E 's/^#?[[:space:]]*WHEEL_USERS[[:space:]]+ALL=\(ALL:ALL\)[[:space:]]+ALL[[:space:]]*$/WHEEL_USERS ALL=(ALL:ALL) SHELLCMD/' /etc/sudoers
visudo -c
```

## 3. NFS-клиент

```
apt-get install -y nfs-utils nfs-clients
mkdir -p /mnt/nfs
chmod -R 777 /mnt/nfs
echo "10.10.100.2:/raid/nfs		/mnt/nfs		nfs		defaults		0		0" >> /etc/fstab
mount -av
touch /mnt/nfs/test.txt
```

## 4. chrony

```
apt-get install -y chrony
sed -i 's/^pool /#pool /' /etc/chrony.conf
echo "server 172.16.1.1 iburst" >> /etc/chrony.conf
systemctl enable --now chronyd
systemctl restart chronyd
chronyc sources
```

## 5. sshd (для ansible)

```
systemctl enable --now sshd
```

## 6. hosts для nginx

```
echo "172.16.1.1		web.au-team.irpo" >> /etc/hosts
echo "172.16.2.1		docker.au-team.irpo" >> /etc/hosts
```

## 7. Яндекс Браузер (В ОТЧЁТ)

```
apt-get update
apt-get install -y yandex-browser-stable
rpm -q yandex-browser-stable
```
