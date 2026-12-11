# HQ-SRV

Сервер ГО. `10.10.100.2/27`. В Модуле 2: RAID, NFS, Apache+MariaDB, chrony-клиент.

## 0. Сверка

```
ip -c -br a
lsblk
```

Нужны `sdb`/`sdc` по 1G.

## 1. RAID 0 → /raid

```
apt-get install -y mdadm
mdadm --create --verbose /dev/md0 -l 0 -n 2 /dev/sdb /dev/sdc
mdadm --detail --scan --verbose | tee -a /etc/mdadm.conf
mkfs.ext4 /dev/md0
mkdir /raid
echo "/dev/md0		/raid		ext4		defaults		0		0" >> /etc/fstab
mount -av
cat /proc/mdstat
df -h
```

## 2. NFS-сервер

```
apt-get install -y nfs-server nfs-utils
mkdir /raid/nfs
chmod 777 /raid/nfs
echo "/raid/nfs		10.10.200.0/28(rw,no_root_squash)" >> /etc/exports
exportfs -arv
systemctl enable --now nfs-server
```

## 3. chrony (после ISP)

```
apt-get install -y chrony
sed -i 's/^pool /#pool /' /etc/chrony.conf
echo "server 172.16.1.1 iburst" >> /etc/chrony.conf
systemctl enable --now chronyd
systemctl restart chronyd
chronyc sources
```

## 4. Apache + MariaDB

```
apt-get install -y lamp-server
mount /dev/sr0 /mnt/
cp /mnt/web/index.php /var/www/html/
cp -r /mnt/web/images /var/www/html/
cp /mnt/web/logo.png /var/www/html/
rm -f /var/www/html/index.html
systemctl enable --now mariadb
mariadb -u root -e "CREATE DATABASE webdb; CREATE USER 'web'@'localhost' IDENTIFIED BY 'P@ssw0rd'; GRANT ALL PRIVILEGES ON webdb.* TO 'web'@'localhost' WITH GRANT OPTION; FLUSH PRIVILEGES;"
cp /mnt/web/dump.sql /root/
file /root/dump.sql
iconv -f UTF-16LE -t UTF-8 /root/dump.sql -o /root/dump_new.sql
mariadb -u web -pP@ssw0rd -D webdb < /root/dump_new.sql
```

В `index.php`: `$servername="localhost"; $username="web"; $password="P@ssw0rd"; $dbname="webdb";`

```
systemctl enable --now httpd2
curl -s http://localhost | head -n 5
```
