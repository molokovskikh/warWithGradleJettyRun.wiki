#Выполнить заливку с хоста server1 из каталога /usr/local/source_backup (команда выполняется на нем) на server2 в каталог /usr/local/backup
#С использованием ключа текущего пользователя на server1
rsync -avz --delete -e "ssh -i ~/.ssh/id_rsa.pub" /usr/local/source_backup git@server2:/usr/local/backup
