# BR-SRV

Сервер филиала. `10.20.20.2/28`. В Модуле 2: Samba DC, ansible, Docker, chrony-клиент.

## 0. Сверка

```
ip -c -br a
hostname -f
ping -c2 10.10.100.2
ping -c2 172.16.1.1
apt-get update
```

## 1. Samba DC

```
apt-get update && apt-get install -y task-samba-dc
for service in smb nmb krb5kdc slapd bind; do systemctl disable $service; systemctl stop $service; done
rm -f /etc/samba/smb.conf
rm -rf /var/lib/samba /var/cache/samba
mkdir -p /var/lib/samba/sysvol
samba-tool domain provision --realm=AU-TEAM.IRPO --domain=AU-TEAM --server-role=dc --dns-backend=SAMBA_INTERNAL --option="dns forwarder=10.10.100.2" --adminpass='P@ssw0rd'
cp /var/lib/samba/private/krb5.conf /etc/krb5.conf
systemctl enable --now samba
cp /etc/net/ifaces/ens3/resolv.conf /root/resolv.conf.bak
{ echo "nameserver 127.0.0.1"; cat /root/resolv.conf.bak; echo "search au-team.irpo"; } > /etc/net/ifaces/ens3/resolv.conf
systemctl restart network
samba-tool domain info 127.0.0.1
smbclient -L 127.0.0.1 -U administrator
kinit Administrator@AU-TEAM.IRPO
klist
apt-get install -y bind-utils
host au-team.irpo
```

## 2. Пользователи hquser1–5

```
samba-tool group add hq
for i in 1 2 3 4 5; do samba-tool user add hquser$i P@ssw0rd; samba-tool user setexpiry hquser$i --noexpiry; samba-tool group addmembers hq hquser$i; done
samba-tool group listmembers hq
```

## 3. chrony (после ISP)

```
apt-get install -y chrony
sed -i 's/^pool /#pool /' /etc/chrony.conf
echo "server 172.16.2.1 iburst" >> /etc/chrony.conf
systemctl enable --now chronyd
systemctl restart chronyd
chronyc sources
```

## 4. Ansible

```
apt-get update && apt-get install -y ansible sshpass
```

В `/etc/ansible/hosts`:

```
[hosts]
HQ-SRV ansible_host=10.10.100.2 ansible_user=sshuser ansible_password=P@ssw0rd ansible_port=2027
HQ-CLI ansible_host=10.10.200.2 ansible_user=user ansible_password=resu
HQ-RTR ansible_host=10.10.10.1 ansible_user=net_admin ansible_password=P@ssw0rd ansible_connection=network_cli ansible_network_os=ios
BR-RTR ansible_host=10.20.10.1 ansible_user=net_admin ansible_password=P@ssw0rd ansible_connection=network_cli ansible_network_os=ios

[all:vars]
ansible_python_interpreter=/usr/bin/python3
```

В `/etc/ansible/ansible.cfg`:

```
[defaults]
inventory = /etc/ansible/hosts
host_key_checking = False
```

```
ansible-galaxy collection install ansible.netcommon
ansible-galaxy collection install cisco.ios
apt-get install -y python3-module-pip
pip3 install ansible-pylibssh
ansible all -m ping
```

## 5. Docker

```
apt-get install -y docker-engine docker-compose-v2
systemctl enable --now docker.service
mount /dev/sr0 /mnt/
docker load < /mnt/docker/site_latest.tar
docker load < /mnt/docker/mariadb_latest.tar
```

Файл `/root/compose.yaml` — см. тему `07-docker`. Затем:

```
cd /root
docker compose up -d
docker compose ps
curl -sI http://localhost:8080 | head -1
```
