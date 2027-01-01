Пишу серверы на Go, фронтенд на React, иногда прошивки и CAD-скрипты.

![krot, туннели к localhost](https://raw.githubusercontent.com/YoungOver/krot/main/docs/hero.png)

### Go

- [krot](https://github.com/YoungOver/krot): туннели к localhost, аналог ngrok. Свой протокол поверх TCP, кабинет с инспектором запросов. [Открыть демо](https://youngover.github.io/krot/)
- [logbroker](https://github.com/YoungOver/logbroker): брокер сообщений с журналом на диске, 1,22 млн сообщений в секунду по 100 байт
- [tsdb-gorilla](https://github.com/YoungOver/tsdb-gorilla): база временных рядов, около 3 байт на точку вместо 16
- [orderbook-engine](https://github.com/YoungOver/orderbook-engine): биржевая книга заявок, после падения восстанавливается из журнала
- [geo-dispatch](https://github.com/YoungOver/geo-dispatch): поиск ближайших курьеров, проверен на 500 тысячах объектов

Скорость мерил на ноутбуке с i7-13620H, нагрузка шла с той же машины. Команды для повторения есть в каждом README.

### Веб

- [nailkatuha](https://github.com/YoungOver/nailkatuha): сайт студии маникюра с 3D-ногтями и примеркой лака по камере. [Открыть демо](https://youngover.github.io/nailkatuha/)
- [web-studio](https://github.com/YoungOver/web-studio): десять демо-сайтов на React и Tailwind
- [threejs-viz](https://github.com/YoungOver/threejs-viz): квартира и электрошкаф на Three.js, запись сцен в видео
- [web-qa-autotests](https://github.com/YoungOver/web-qa-autotests): скрипт, который ищет ошибки на готовых страницах
- [html5-pipe-puzzle](https://github.com/YoungOver/html5-pipe-puzzle): головоломка с трубами на Canvas

### Железо и чертежи

- [foc-g431](https://github.com/YoungOver/foc-g431): управление бесколлекторным двигателем без датчиков, STM32G4 на регистрах. Пока проверено только на модели двигателя
- [esp32-greenhouse](https://github.com/YoungOver/esp32-greenhouse): контроллер теплицы с веб-страницей и MQTT
- [cad-engineering](https://github.com/YoungOver/cad-engineering): детали, чертежи и развертки, которые строятся скриптом на Python

### Python

- [python-automation](https://github.com/YoungOver/python-automation): бот для записи клиентов, парсер каталога, Google Sheets
- [data-analytics](https://github.com/YoungOver/data-analytics): финансовая модель в Excel и отчет по продажам
- [shorts-factory](https://github.com/YoungOver/shorts-factory): вертикальные видео из текста
