# Домашнее задание к занятию "Установка и настройка Zabbix" - `Фамилия и имя студента`


### Инструкция по выполнению домашнего задания

   1. Сделайте `fork` данного репозитория к себе в Github и переименуйте его по названию или номеру занятия, например, https://github.com/имя-вашего-репозитория/git-hw или  https://github.com/имя-вашего-репозитория/7-1-ansible-hw).
   2. Выполните клонирование данного репозитория к себе на ПК с помощью команды `git clone`.
   3. Выполните домашнее задание и заполните у себя локально этот файл README.md:
      - впишите вверху название занятия и вашу фамилию и имя
      - в каждом задании добавьте решение в требуемом виде (текст/код/скриншоты/ссылка)
      - для корректного добавления скриншотов воспользуйтесь [инструкцией "Как вставить скриншот в шаблон с решением](https://github.com/netology-code/sys-pattern-homework/blob/main/screen-instruction.md)
      - при оформлении используйте возможности языка разметки md (коротко об этом можно посмотреть в [инструкции  по MarkDown](https://github.com/netology-code/sys-pattern-homework/blob/main/md-instruction.md))
   4. После завершения работы над домашним заданием сделайте коммит (`git commit -m "comment"`) и отправьте его на Github (`git push origin`);
   5. В личном кабинете прикрепите и отправьте ссылку на решение в виде md-файла в вашем Github.
   6. Любые вопросы по выполнению заданий спрашивайте в разделе "Вопросы по заданию" в личном кабинете.

Желаем успехов в выполнении домашнего задания!

### Дополнительные материалы, которые могут быть полезны для выполнения задания

1. [Руководство по оформлению Markdown файлов](https://gist.github.com/Jekins/2bf2d0638163f1294637#Code)

---

### Задание 1

**Установка Zabbix Server с веб-интерфейсом (PostgreSQL + Apache)**

**Этапы выполнения:**

1. Добавлен репозиторий Zabbix с помощью официального конфигуратора команд (zabbix.com)
2. Установлен PostgreSQL из системного репозитория UBUNTU 20
3. Установлен Zabbix Server с поддержкой PostgreSQL
4. Установлен Zabbix Web Server (Apache + PHP)
5. Создана база данных и пользователь для Zabbix
6. Импортирована начальная схема и данные в базу данных
7. Настроен файл конфигурации Zabbix Server (указано подключение к PostgreSQL)
8. Запущены и активированы сервисы Zabbix Server и Apache
9. Проверена авторизация в веб-интерфейсе Zabbix

**Использованные команды:**

```bash
# Установка PostgreSQL
apt update
apt install -y postgresql

# Установка Zabbix Server и Web (через репозиторий Zabbix)
 wget https://repo.zabbix.com/zabbix/8.0/release/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_8.0+ubuntu26.04_all.deb
 dpkg -i zabbix-release_latest_8.0+ubuntu26.04_all.deb

apt update

# Установка Zabbix Server с PostgreSQL и Apache
apt install -y zabbix-server-pgsql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts

# Создание базы данных Zabbix
sudo -u postgres createuser --createdb --username postgres --pwpassword password *****
sudo -u postgres createdb -U postgres -O zabbix zabbix

# Импортирование начальной схемы и данных
zcat /usr/share/zabbix-sql-scripts/postgresql/server.sql.gz | sudo -u postgres psql zabbix

# Настройка подключения Zabbix Server к базе данных
echo "DBPassword=password" >> /etc/zabbix/zabbix_server.conf

# Запуск сервисов
systemctl restart zabbix-server
systemctl enable zabbix-server
systemctl restart apache2
systemctl enable apache2
```

**Результат:**

![Web interface Zabbix Admin](img/admzabbix.jpg)

---

### Задание 2

**Установка Zabbix Agent на два хоста**

**Этапы выполнения:**

1. Установлен Zabbix Agent на Zabbix Server (первый хост)
2. Установлен Zabbix Agent на вторую виртуальную машину (второй хост)
3. На обоих агентах в файл конфигурации `/etc/zabbix/zabbix_agentd.conf` добавлен IP-адрес Zabbix Server в параметры `Server` и `ServerActive`
4. Перезапущен Zabbix Agent на обоих хостах
5. Zabbix Server добавлен в список разрешённых серверов (AllowedServers) на каждом агенте
6. В веб-интерфейсе Zabbix Server добавлены хосты через раздел Configuration > Hosts
7. Проверено появление данных в разделе Monitoring > Latest Data

**Использованные команды:**

```bash
# Установка Zabbix Agent (на обоих хостах)
apt update
apt install -y zabbix-agent

# Настройка Zabbix Agent (на обоих хостах, заменить IP на адрес сервера)


echo "Server=192.168.1.114" >> /etc/zabbix/zabbix_agentd.conf


# Запуск и включение Zabbix Agent (на обоих хостах)
systemctl restart zabbix-agent
systemctl enable zabbix-agent

# Проверка статуса Zabbix Agent
systemctl status zabbix-agent
```
# Проборос портоа в firewall AlmaLinux
sudo firewall-cmd --add-port=10050/tcp --permanent
sudo firewall-cmd --reload

**Результат:**

Скриншот раздела Configuration > Hosts — агенты подключены к серверу:

![Configuration > Hosts](img/ZABBIX_aLL.png)

Скриншот раздела Monitoring > Latest Data — данные от обоих хостов поступают:

![Latest Data](img/lATEST_dATA_fREE_SPACE.jpg)

---

### Задание 3

**Установка Zabbix Agent на Windows (компьютер) и подключение к серверу Zabbix**

**Этапы выполнения:**

1. Скачан Zabbix Agent для Windows с официального сайта zabbix.com
2. Установлен Zabbix Agent на Windows-машину
3. В файл `zabbix_agentd.conf` добавлен IP-адрес Zabbix Server в параметры `Server` и `ServerActive`
4. Запущен Zabbix Agent как служба Windows
5. Хост добавлен в веб-интерфейсе Zabbix Server через Configuration > Hosts
6. Проверено появление данных от Windows-агента в разделе Monitoring > Latest Data

---
