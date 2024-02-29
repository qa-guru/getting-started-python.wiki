## Windows
**Шаг 1 — загружаем установщик с официального сайта**   

Переходим по [ссылке](https://www.python.org/downloads/) на официальную страницу языка программирования Python. Сайт автоматически распознает операционную систему компьютера и предлагает скачать актуальную версию. Поэтому нужно убедиться, что система предложила версию для Windows и смело нажимать большую кнопку «Download Python».

В блоке Releases можно увидеть все версии Python, которые доступны для скачивания.

![](https://raw.githubusercontent.com/qa-guru/getting-started-python/prepare-for-intro-lesson/src/img/python/python_version_1.jpg)

Но если вдруг вам нужна конкретная версия, то можно выбрать ее в списке.

![](https://raw.githubusercontent.com/qa-guru/getting-started-python/prepare-for-intro-lesson/src/img/python/python_version_2.jpg)

**Шаг 2 — запускаем установщик**

Запускаем скачанный установщик. В открывшемся окне отмечаем галочкой пункт «Add python.exe to PATH» и нажимаем кнопку «Install Now».

![](https://raw.githubusercontent.com/qa-guru/getting-started-python/prepare-for-intro-lesson/src/img/python/win-1.jpg)

После этого начнется процесс установки и в окне будет выводиться прогресс.

Установка займет некоторое время и после этого появится следующее окно, которое можно будет закрыть:

![](https://raw.githubusercontent.com/qa-guru/getting-started-python/prepare-for-intro-lesson/src/img/python/win-3.jpg)

**Шаг 3 — проверяем корректность установки Python**

Теперь надо убедиться, что Python успешно установился и распознается системой. Для этого переходим в командную строку Windows(PowerShell) и вводим команду `python -V`. Если все установилось правильно, то в командной строке появится версия Python.

![](https://raw.githubusercontent.com/qa-guru/getting-started-python/prepare-for-intro-lesson/src/img/python/win-4.jpeg)

**Шаг 4 — проверяем корректность установки pip**

Pip — система управления пакетами, используемая для управления программных пакетов, написанных на Python. Pip упрощает процесс установки дополнительных библиотек и инструментов.

В командной строке Windows(PowerShell) вводим команду `pip -V`. Если все установилось, то в командной строке появится версия pip и путь к файлу.

![](https://raw.githubusercontent.com/qa-guru/getting-started-python/prepare-for-intro-lesson/src/img/py/pip_w.jpeg)


## macOS
Интерпретатор языка программирования Python поставляется вместе с macOS и уже установлен. Поэтому для первого урока его можно не устанавливать.

Проверим, что все и правда уже установлено. Для этого откроем терминал и введем команду `python3 --V`. В итоге в терминале должна появиться версия установленного Python и путь к директории.

![](https://raw.githubusercontent.com/qa-guru/getting-started-python/prepare-for-intro-lesson/src/img/python/mac.jpeg)

**Как установить или обновить Python самостоятельно**   

**Шаг 1 — загружаем установщик с официального сайта**   

Переходим по [ссылке](https://www.python.org/downloads/) на официальную страницу языка программирования Python. Сайт автоматически распознает операционную систему компьютера и предлагает скачать актуальную версию. Поэтому можно убедиться, что система предложила версию для macOS и смело нажимать большую кнопку «Download Python».

В блоке Releases можно увидеть все версии Python, которые доступны для скачивания.

![](https://raw.githubusercontent.com/qa-guru/getting-started-python/prepare-for-intro-lesson/src/img/python/python_version_1.jpg)

Но если вдруг вам нужна конкретная версия, то можно выбрать ее в списке.

![](https://raw.githubusercontent.com/qa-guru/getting-started-python/prepare-for-intro-lesson/src/img/python/python_version_2.jpg)

**Шаг 2 — запускаем установщик**

Двойным кликом открываем скачанный файл и проходим по шагам установки. 

![](https://raw.githubusercontent.com/qa-guru/getting-started-python/prepare-for-intro-lesson/src/img/python/mac-1.png)

![](https://raw.githubusercontent.com/qa-guru/getting-started-python/prepare-for-intro-lesson/src/img/python/mac-2.png)

![](https://raw.githubusercontent.com/qa-guru/getting-started-python/prepare-for-intro-lesson/src/img/python/mac-3.png)

Система попросит принять лицензионное соглашение. Нужно нажать кнопку «Принять» и согласиться с условиями.

![](https://raw.githubusercontent.com/qa-guru/getting-started-python/prepare-for-intro-lesson/src/img/python/mac-4.png)

Кликнуть на кнопку «Установить» и ввести пароль от учетной записи macOS.

![](https://raw.githubusercontent.com/qa-guru/getting-started-python/prepare-for-intro-lesson/src/img/python/mac-5.png)

Установка может занять некоторое время:

![](https://raw.githubusercontent.com/qa-guru/getting-started-python/prepare-for-intro-lesson/src/img/python/mac-6.png)

В конце установки необходимо нажать кнопку «Закрыть» и установка завершена.

![](https://raw.githubusercontent.com/qa-guru/getting-started-python/prepare-for-intro-lesson/src/img/python/mac-7.png)


**Шаг 3 — проверяем корректность установки Python**

Теперь надо проверить правильно ли отработал установщик и распознается ли Python компьютером.  Для этого следует открыть терминал, ввести команду `python3 -V` и нажать Enter. Если все установилось правильно, то в командной строке появится версия Python.

![](https://raw.githubusercontent.com/qa-guru/getting-started-python/prepare-for-intro-lesson/src/img/python/mac.jpeg)

**Шаг 4 — проверяем корректность установки pip**  

Pip — система управления пакетами, используемая для управления программных пакетов, написанных на Python. Pip упрощает процесс установки дополнительных библиотек и инструментов.

В терминале вводим команду `pip3 --version` и нажимаем Enter. Если все было установлено правильно, то в терминале появится версия pip, путь до файла и информация о том, для какой версии Python установлен pip.

![](https://raw.githubusercontent.com/qa-guru/getting-started-python/prepare-for-intro-lesson/src/img/py/pip_mac.jpeg)