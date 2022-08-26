# RoadMap Apparat

## ru_RU
### 0.0.1+ Alpha (**Готово**)
- ~~Наброски дизайна .NET WPF~~
- ~~Первичный функционал трассировки хоста.~~
- ~~Миграция старых наработок анализа ответа ICMP.~~
- ~~Подключение библиотеки NetObserver~~
- ~~Тестовое подключение фреймворков с графиком.~~
- ~~Настройка и тест sqllite~~

### 0.1.0+ Alpha (**Готово**).
- ~~Многопоточная трассировка.~~
- ~~Добавление юнит-тестов.~~
- ~~Подключение библиотеки Material Desing~~
- ~~Сохранение хостнеймов.~~
- ~~Рефакторинг кода.~~
- ~~Добавление логирования.~~
- ~~Автоматическое создание папок для окружения.~~
- ~~Иные запросы пользователей.~~

Желательно:
- Миграция Services классов в отдельную библиотеку.
- Написание тестов на отдельный "Бизнес" слой.

### 1.0.0+ (переход из Beta -> Release) -> **В процессе тестирования**
- ~~Изменение интерфейса главного окна справа.~~
- ~~Добавление вкладки анализа, с информацией о текущей трассировки (_пример: время когда был максимальный пинг последний раз. Время последнего потерянного пакета_). **концепция уточняется**.~~
- ~~Сохранение в левой панели уже добавленных хостов (погрузка не истории, а самих объектов).~~
- ~~Прелоадер в datagrid пока идет получение данных в таблицу.~~
- ~~Внедрение отдельной библиотеки "NetWorkersAnalyst" для анализа данных в потоке.~~
- ~~Подсветка "хопа" с процентом потерь более 2%.~~
- ~~Иные запросы пользователей.~~

Желательно:
- ~~Создание боковой панели в виде "дерева".~~
- ~~Создание папок в левой панели.~~
- ~~Подключение графика (без динамического обновления) и связывание его с данными БД.~~

### (концепт) 2.0.0+ 
- Миграция с платформы WPF на .NET MAUI
- Миграция Services классов в отдельную библиотеку.(если не была сделана ранее).

### 2.1.0 +
- Введение новых функций "NetWorkersAnalyst" как оповещение о потерях на хопе.
- Удаленное обновление.
- Смена языка Ru/En.
- Темная тема.
- Иные запросы пользователей.
- Разработка концепции хранения данных о потерях в БД.
- Нагрузочные трассировки.

Желательно:
- Миграция Services классов в отдельную библиотеку.(если не была сделана ранее).
- Написание тестов на отдельный "Бизнес" слой.
- Добавление информации о whoip по каждому хопу.
- Добавление инсталляции ПО.
***

## en-US
### 0.0.1+ Aplha (**Done**)
- ~~Design sketches .NET WPF~~
- ~~Primary host tracing functionality.~~
- ~~Migration of old developments of ICMP response analysis.~~
- ~~Connecting the NetObserver library~~
- ~~Test connection of frameworks with a graph.~~
- ~~sqllite setup and test~~

### 0.1.0+ Alpha (**Done**)
- ~~Multithreaded tracing.~~
- ~~Adding unit tests.~~
- ~~Connecting the Material Desing library~~
- ~~Saving hostnames.~~
- ~~Code refactoring.~~
- ~~Adding logging.~~
- ~~Automatic creation of folders for the environment.~~
- ~~Other user requests.~~

Preferably:
- Migration of Services classes to a separate library.
- Writing tests on a separate "Business" layer.

### 1.0.0+ (transition from Beta -> Release) -> **In Testing**
- ~~Changing the interface of the main window on the right.~~
- ~Adding an analysis tab with information about the current trace (_example: the time when the maximum ping was last. The time of the last lost packet). **concept is being clarified**.~
- ~~Saving already added hosts in the left panel (loading not the history, but the objects themselves).~~
- ~~Preloader in datagrid while data is being received into the table.~~
- ~~Illumination of the "hop" with a loss percentage of more than 2%.~~
- ~~Implementation of a separate library "NetWorkersAnalyst" for data analysis in a stream.~~
- ~Connecting the graph (without dynamic updating) and linking it to the database data.~
- Other user requests.

Preferably:
- ~~Creating a sidebar in the form of a "tree"~~.
- ~~Create folders in the left panel.~~

### (concept)2.0.0+
- Migration from the WPF platform to .NET MAUI
- Migration of Services classes to a separate library.(if it has not been done before).

### 2.1.0 +
- Introduction of new "NetWorkersAnalyst" functions as a notification of losses on hop.
- Remote update.
- Language change Ru/En.
- Dark theme.
- Other user requests.
- Development of the concept of storing data about losses in the database.
- Load traces.

Preferably:
- Migration of Services classes to a separate library.(if it has not been done before).
- - Writing tests on a separate "Business" layer.
- Adding information about whoip for each hop.
- Adding software installation.
***
