# Пошаговая инструкция по установке приложения

1.Создаем корневую папку для проекта

![d1.jpg](https://raw.githubusercontent.com/seafolk/Ui5Training/master/docs/dev_install/create_www.jpg)

2.Клонируем репозиторий (любым git клиентом)

![1](https://raw.githubusercontent.com/seafolk/Ui5Training/master/docs/dev_install/clone_repo.jpg)
![2](https://raw.githubusercontent.com/seafolk/Ui5Training/master/docs/dev_install/clone_repo2.jpg)
![3](https://raw.githubusercontent.com/seafolk/Ui5Training/master/docs/dev_install/clone_repo3.jpg)

3.Загружаем библиотеку [openui5](http://openui5.org/download.html) в корневую папку (без версии)

![1](https://raw.githubusercontent.com/seafolk/Ui5Training/master/docs/dev_install/load_openui5.jpg)

4.Распаковываем архив в папку /www/sdk

![1](https://raw.githubusercontent.com/seafolk/Ui5Training/master/docs/dev_install/unzip_openui5.jpg)

5.Создаем приложение в [parse.com](https://www.parse.com/apps)

![1](https://raw.githubusercontent.com/seafolk/Ui5Training/master/docs/dev_install/parse_step1.jpg)

6. Получаем ключи

![1](https://raw.githubusercontent.com/seafolk/Ui5Training/master/docs/dev_install/parse_step2.jpg)

6.Создаем файл courses/util/Config.js и добавляем ключи

```
jQuery.sap.declare("app.courses.util.Config");

app.courses.util.Config = {
    serviceHeaders: {
        "X-Parse-Application-Id": "Сюда_вводим_ключ",
        "X-Parse-REST-API-Key": "Сюда_вводим_ключ"
    }
};
```

6.Установить NodeJs (нажать INSTALL) будет загружен msi файл

7.Запускаем в командной строке сервер (из корневой директории проекта)
```
node app.js
```
8.Запускаем [приложение в браузере](http://localhost:3000)
