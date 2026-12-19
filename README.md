# Проект «Сложно сосредоточиться»

Проект выполнен на основе стартовой заготовки
[`yandex-praktikum/slozhno-sosredotochitsya-ad`](https://github.com/yandex-praktikum/slozhno-sosredotochitsya-ad).

## Что сделано

- Свёрстана страница по макету: шапка с меню темы, декоративными уголками
  и надписью REC, четыре секции контента и галерея, подвал с заголовком.
- Стили разнесены по файлам:
  - `styles/variables.css` — переменные цветов, отступов и размеров;
  - `styles/globals.css` — глобальный сброс;
  - `styles/style.css` — основная вёрстка (mobile-first) и медиазапросы;
  - `styles/light.css` — светлая тема (`:root.theme-light`);
  - `styles/dark.css` — тёмная тема (`:root.theme-dark`).
- Тёмная тема задана как основная в `:root`; `light.css` содержит
  `@media (prefers-color-scheme: light)` для автоматического переключения,
  когда тема не выбрана вручную (селектор `:root:not(.theme-dark)`).
- Кнопки меню («день», «авто», «неон») переключают тему через классы
  `theme-light` / `theme-dark` на `<html>` (скрипт `scripts/script.js`
  из заготовки), активная кнопка получает `header__theme-menu-button_active`
  и `disabled`. В светлой теме надпись REC скрыта.
- Адаптив через `@media (width >= 768px)` и `@media (width >= 1024px)`:
  сетки секций, галерея в 3 колонки с объединёнными ячейками (картинки
  1, 2, 3 и 5 занимают по две ячейки), горизонтальное меню на десктопе.
- Типографика через `clamp()` для заголовков `.header__title` и `.footer__title`.
- Шапка и подвал: `min-block-size: 668px` и `block-size: 100vh`.
- Состояния ссылок и кнопок: `:hover`, `:focus-visible`, активная кнопка.

## Запуск

Откройте `index.html` в браузере или через локальный сервер:

```bash
python -m http.server 8000
```
