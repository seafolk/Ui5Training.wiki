# Пошаговая инструкция по установке приложения

1.Создаем корневую папку для проекта

![d1.jpg](https://raw.githubusercontent.com/seafolk/Ui5Training/master/docs/dev_install/create_www.jpg)

2.Клонируем репозиторий (любым git клиентом)

![1](https://raw.githubusercontent.com/seafolk/Ui5Training/master/docs/dev_install/clone_repo.jpg)
![2](https://raw.githubusercontent.com/seafolk/Ui5Training/master/docs/dev_install/clone_repo2.jpg)
![3](https://raw.githubusercontent.com/seafolk/Ui5Training/master/docs/dev_install/clone_repo3.jpg)

3.Загружаем библиотеку [openui5](http://openui5.org/download.html) в корневую папку (без версии)

![1](https://raw.githubusercontent.com/seafolk/Ui5Training/master/docs/dev_install/load_openui5.jpg)

4.Распаковываем архив в папку /www/sdk/openui5-runtime-1.28.5, далее нужно используем это название для указания пути в config.json

![1](https://raw.githubusercontent.com/seafolk/Ui5Training/master/docs/dev_install/unzip_openui5.jpg)

5.Создаем приложение в [parse.com](https://www.parse.com/apps)

![1](https://raw.githubusercontent.com/seafolk/Ui5Training/master/docs/dev_install/parse_step1.png)

6. Получаем ключи

![1](https://raw.githubusercontent.com/seafolk/Ui5Training/master/docs/dev_install/parse_step2.png)

7.Создаем файл сonfig.json на основе config.tpl и заменяем ключи в секции parse, а так же указываем путь до библиотеки openui5 (относительно корневой директории)

```
...
    "resources_path": "/../sdk/openui5-runtime-1.28.5/resources",
    "parse": {
        "application_id": "Сюда_вводим_ключ",
        "rest_api_key": "Сюда_вводим_ключ"
    }
...
```

8.Устанавливаем [NodeJs](https://nodejs.org/) (нажать INSTALL) будет загружен msi фай, который нужно запустить.

9.Запускаем в командной строке установку пакетов (из корневой директории проекта)

```
npm install
```

10.Запускаем в командной строке сервер
```
node app.js
```

11.Запускаем [приложение в браузере](http://localhost:3000)