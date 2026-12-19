# Посмотри в окно

Проектная работа Спринта 3 курса «Фронтенд-разработчик» Яндекс Практикума («Вёрстка. Доступность и подходы к организации стилей»).

## Ссылка на репозиторий

https://github.com/AmgalanDanzhurov/posmotri-v-okno-ad

## Реализовано

- Лейаут приложения «Посмотри в окно» (`.page`, `.content`, `.result`, `.content__details`) на Flexbox
- Стилизация медиаконтейнера и миниатюр карточек через `object-fit: cover` и `object-position: center`
- Стилизация формы поиска, текстового поля (`appearance: none`), кастомных чекбоксов через `.visually-hidden` и псевдоэлемент `::after`
- Все интерактивные состояния (`:hover`, `:active`, `:focus`, `:focus-visible`, `:has(:focus-visible)`, `.content__card-link_current`)
- Обработка переполнения текста в карточках (`text-overflow: ellipsis`, `line-clamp`)
- Корректное относительное позиционирование контейнеров для прелоадеров и блока ошибок
