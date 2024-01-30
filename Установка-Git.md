## Windows

>[Документация по git](https://git-scm.com/book/ru/v2), сохраните, точно пригодится.

1. Перейти на [сайт](https://git-scm.com/downloads);
2. Нажать на ```Windows```;

![](https://raw.githubusercontent.com/qa-guru/getting-started-python/prepare-for-intro-lesson/src/img/py/git_w1.jpeg)

3. Выбрать розрядность системы и нажать ```Git for Windows Setup```;

![](https://raw.githubusercontent.com/qa-guru/getting-started-python/prepare-for-intro-lesson/src/img/py/git_w2.jpeg)

4. Дождаться скачивания и запустить установщик;

5. Разрешить установщику внести изменения в систему;

![](https://raw.githubusercontent.com/qa-guru/getting-started-python/prepare-for-intro-lesson/src/img/py/git_w3.jpeg)

6. В окне выбора компонентов убрать галочку с ```Open Git GUI here```, и установить ```Add a Git bash profile```. Нажать кнопку ```Next```;

![](https://raw.githubusercontent.com/qa-guru/getting-started-python/prepare-for-intro-lesson/src/img/py/git_w7.jpeg)

7. В окне ```Adjusting your PATH environment``` убедиться, что выбрана опция ```Git from the command line and also from 3rd-party software```, нажать кнопку ```Next```;

![](https://raw.githubusercontent.com/qa-guru/getting-started-python/prepare-for-intro-lesson/src/img/py/git_w10.jpeg)

8. Нажать ```Next``` без изменения параметров во всех остальных окнах;

9. После завершения установки проверить корректность установки: открыть терминал(PowerShell/cmd) и ввести ```git --version```. Убедиться, что система отображает установленную версию Git.

![](https://raw.githubusercontent.com/qa-guru/getting-started-python/prepare-for-intro-lesson/src/img/py/git_w22.jpeg)

## macOS

1. Проверить наличие Git: открыть терминал и ввести ```git --version```. 

![](https://raw.githubusercontent.com/qa-guru/getting-started-python/prepare-for-intro-lesson/src/img/py/git_m1.jpeg)

Если система отобразила версию Git, например, ```git version 2.39.2```, то переходить к следующему разделу установки(Установка Pycharm), в противном случае следовать далее по инструкции; 

2. Установка Git: открыть терминал и ввести ```brew install git```. Если система не распознает команду ```brew``` [менеджер пакетов], то дополнительно [установить и его](https://brew.sh). Закрыть терминал;

3. Проверить корректность установки: заново открыть терминал и ввести ```git --version```. Убедиться, что система отображает установленную версию Git.
