# ISP

В Модуле 2: chrony-сервер (stratum 5), nginx-прокси, web-auth, точка проверки «снаружи».

## 1. chrony-сервер

```
apt-get install -y chrony
sed -i 's/^pool /#pool /' /etc/chrony.conf
echo "server ntp5.ntp-servers.net iburst prefer minstratum 4" >> /etc/chrony.conf
echo "local stratum 5" >> /etc/chrony.conf
echo "allow 0.0.0.0/0" >> /etc/chrony.conf
systemctl enable --now chronyd
systemctl restart chronyd
chronyc sources
chronyc tracking
```

## 2. Проверка NAT снаружи (после п.8)

```
curl http://172.16.1.2:8080 | head -n 12
curl http://172.16.2.2:8080 | head -n 12
ssh -p 2027 sshuser@172.16.1.2
ssh -p 2027 sshuser@172.16.2.2
```

## 3. nginx reverse proxy

```
apt-get install -y nginx
```

Файл `/etc/nginx/sites-available.d/default.conf` — см. тему `10-nginx`.

```
ln -s /etc/nginx/sites-available.d/default.conf /etc/nginx/sites-enabled.d/
nginx -t
systemctl enable --now nginx
```

## 4. Авторизация WEB

```
apt-get install -y apache2
htpasswd -bc /etc/nginx/.htpasswd WEB 'P@ssw0rd'
```

В `location /` блока `web.au-team.irpo`:

```
auth_basic "Restricted area";
auth_basic_user_file /etc/nginx/.htpasswd;
```

```
nginx -t
systemctl restart nginx
curl -sI -H "Host: web.au-team.irpo" http://localhost | head -n 1
curl -sI -u WEB:'P@ssw0rd' -H "Host: web.au-team.irpo" http://localhost | head -n 1
```

httpd2 на ISP не включать.
