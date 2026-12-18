Random Quote Generator

Приложение, которое показывает случайную цитату из открытого API. Интерфейс сделан по макету из Figma.

Сайт: https://nurbol-jake.github.io/Random-Quote-Generator/
Репозиторий: https://github.com/nurbol-jake/Random-Quote-Generator
Макет: https://www.figma.com/design/geWYyE2onGmqeDVdf1jotJ

Возможности
Случайная цитата при открытии страницы
Имя автора выводится под цитатой
Кнопка «New Quote» с иконкой обновления
Состояние загрузки («Loading...») во время запроса
Понятное сообщение об ошибке, если API недоступен

Работа с API
Запрос отправляется по адресу:

https://dummyjson.com/quotes/random

Ответ содержит поля quote и author. Если текст пустой или запрос не прошёл, показывается сообщение «Failed to load quote. Please try again.».
