## Установка на Cubieboard2
(Взято с форума [ioBroker](http://forum.iobroker.org/viewtopic.php?f=25&t=477#p3156))

### Установка Debian

- Скачиваем образ cubieboard2 debian:
[http://dl.cubieboard.org/model/cubieboard2/Image/debian-server/](http://dl.cubieboard.org/model/cubieboard2/Image/debian-server/)
- Скачиваем программу для записи образа под Windows:
[http://dl.cubieboard.org/model/cubieboard2/Tools/](http://dl.cubieboard.org/model/cubieboard2/Tools/)
- Записываем образ на карту microSD
- Подключаем монитор/телевизор по hdmi и usb клавиатуру
- После полной загрузки мы увидим поля для ввода логина и пароля
- По умолчанию

```
Login: root
Password: cubieboard
```

### Сетевые настройки
Теперь нужно подключить наш miniPC к интеренту.
Если вы подключили к роутеру у которого есть DHCP сервер, то компьютер сам получит адрес и вам только остается зайти на роутер и посмотреть его IP.
Если нет DHCP сервера, то в командной строке вводим:

```
$ sudo nano /etc/network/interfaces
```

Закоментируем строку (в начеле поставим символ #)

```
# iface eth0 inet dhcp
```

И допишем свои настройки сети:

```
iface eth0 inet static 
address 192.168.0.200
netmask 255.255.255.0 
gateway 192.168.0.1
```

Сохраните файл и закройте редактор (нажмите Ctrl+X, затем Y и Enter).

Настроим DNS:

```
$ sudo nano /etc/resolv.conf
```

и впишите туда (тут нужно указать ваши DNS сервера от вашего провайдера интернета, можно оставить IP адреса по умолчанию которые указаны ниже, это dns google и yandex):

```
nameserver 8.8.8.8
nameserver 77.88.8.8
```

Сохраните файл и закройте редактор (нажмите Ctrl+X, затем Y и Enter).

Для вступления изменений в силу нужно перезагрузиться:

```
$ sudo init 6
```

### Настройки языка и звука Debian
Обновим систему:

```
sudo apt-get update
sudo apt-get upgrade
```

Локаль:

```
$ sudo localedef -c -i ru_RU -f UTF-8 ru_RU.UTF-8
$ sudo update-locale LANG=ru_RU.UTF-8
$ sudo dpkg-reconfigure locales (добавить если нет галочки ru_RU.UTF-8)
$ sudo dpkg-reconfigure tzdata (выбрать свой часовой пояс)
```

### Установка звука
Звук через наушники:

```
$ sudo nano /etc/asound.conf

pcm.!default {
type hw
card 0 //If you want to set HDMI as output ,turn 0 to 1.
device 0
}
ctl.!default {
type hw
card 0 //If you want to set HDMI as output ,turn 0 to 1.
}
```

Проверка звука:

```$ aplay /usr/share/sounds/alsa/Front_Center.wav```

### Репозитории Debian
Чтобы можно было работать с другими репозиториями нужно установить пакеты:
$ sudo apt-get install python-software-properties -y && sudo dpkg-reconfigure python-software-properties

### Установка node.js
Устанавливаем пакеты для установки node.js:

```
$ sudo apt-get -y install mc git build-essential wget mpg321 lame
$ cd /tmp
```

Скачиваем файл для установки node.js:

```
$ wget https://deb.nodesource.com/setup
$ chmod 755 ./setup
$ ./setup (нажать enter)
```
После того как скрипт отработает:

```$ apt-get install nodejs npm```

Создадим ссылку на "node" с помощью команды "sudo ln -s /usr/bin/nodejs /usr/bin/node"
Протестируем наш node.js:

```
$ node
> 1+1
```

Результат должен отобразиться на экране (для выхода нажать два раза crtl+c)

### Установка ioBroker
Установим ioBroker:

```
$ cd /opt
$ mkdir iobroker
$ cd iobroker
$ sudo npm install iobroker
$ sudo unit 6
```
После перезагрузки в браузере наберем адрес: ```http://localhost:8081```
Вы должны будите увидеть окно приветствия.
