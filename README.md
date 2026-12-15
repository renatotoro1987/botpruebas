BACKUP="/root/backup_php_$(date +%Y%m%d_%H%M%S)"

mkdir -p "$BACKUP"
chmod 700 "$BACKUP"

cp -a /etc/php.ini "$BACKUP/"
cp -a /etc/php.d "$BACKUP/"
cp -a /etc/php-fpm.conf "$BACKUP/"
cp -a /etc/php-fpm.d "$BACKUP/"
cp -a /etc/zabbix "$BACKUP/"

rpm -qa | sort > "$BACKUP/paquetes_instalados.txt"

ls -lh "$BACKUP"




systemctl list-units --type=service --state=running | grep -Ei 'zabbix|php|nginx|httpd|postgres|telegram'



dnf module switch-to php:8.3

php-fpm -v

php-fpm -t

systemctl restart php-fpm

systemctl status php-fpm --no-pager

journalctl -u php-fpm -n 50 --no-pager

systemctl status zabbix-server --no-pager




umask 077 && tar -czpf /root/respaldo_php_zabbix_$(date +%Y%m%d_%H%M%S).tar.gz /etc/php.ini /etc/php.d /etc/php-fpm.conf /etc/php-fpm.d /etc/zabbix
