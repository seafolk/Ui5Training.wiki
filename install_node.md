Как установить приложение?

Пошаговая инструкция для разработчика

Для запуска вам потребуется:
* Установить [NodeJs](http://nodejs.org/) (нажать INSTALL) будет загружен msi файл
* Установить [MongoDB](http://www.mongodb.org/downloads)
* Выполнить инструкцию:

1.Создаем корневую папку для проекта

![d1.jpg](https://raw.githubusercontent.com/seafolk/Ui5Training/master/docs/dev_install/create_www.jpg)

2.Клонируем репозиторий (любым git клиентом)

![1](https://raw.githubusercontent.com/seafolk/Ui5Training/master/docs/dev_install/clone_repo.jpg)
![2](https://raw.githubusercontent.com/seafolk/Ui5Training/master/docs/dev_install/clone_repo2.jpg)
![3](https://raw.githubusercontent.com/seafolk/Ui5Training/master/docs/dev_install/clone_repo3.jpg)

3.Загружаем библиотеку [openui5](http://openui5.org/download.html) v.1.24.3  в корневую папку

![1](https://raw.githubusercontent.com/seafolk/Ui5Training/master/docs/dev_install/load_openui5.jpg)

4.Распаковываем архив в папку openui5-runtime-1.24.3

![1](https://raw.githubusercontent.com/seafolk/Ui5Training/master/docs/dev_install/unzip_openui5.jpg)

5.Запускаем браузер с параметром --disable-web-security

![1](https://raw.githubusercontent.com/seafolk/Ui5Training/master/docs/dev_install/disable_web_security.jpg)

6.Запускаем файл ui5training/index.html

![1](https://raw.githubusercontent.com/seafolk/Ui5Training/master/docs/dev_install/start_app.jpg)

7.Запускаем MongoDB из командной строки (с правами администратора)

`c:\Program Files\MongoDB 2.6 Standard\bin\mongod.exe`

_ВНИМАНИЕ: При первом запуске MongoDB потребует создать папку C:/data/db_

8.Запускаем OData сервер из командной строки

Перед запуском нужно установить библиотеку

`npm install odata-server`

![1](https://raw.githubusercontent.com/seafolk/Ui5Training/master/docs/dev_install/start_odataserver.png)