# Завдання 06 — Інтерактивна панель кастомізації

## Що вже є

`index.html` — сторінка з:
- Заголовком, парою кнопок і карточкою
- **Панеллю керування** (`.controls`) з:
  - Кольоровим інпутом `<input type="color" id="accent-picker">` — вибір акценту
  - Кнопкою `<button id="theme-toggle">` — перемикач теми
  - Кнопкою `<button id="reset">` — скидання

## Що зробити

Створити **два** файли:
- `solution.css` — стилі і змінні для тем
- `solution.js` — JS-логіка (HTML вже підключає його через `<script>` в кінці `<body>`)

### Частина 1 — CSS (тема + акцент)

У `solution.css`:

1. **Базова тема (light)** в `:root`:
   ```css
   :root {
     --bg: ...
     --surface: ...
     --text: ...
     --accent: #3498db;
   }
   ```

2. **Темна тема** через `[data-theme="dark"]`:
   ```css
   [data-theme="dark"] {
     --bg: ...
     --surface: ...
     --text: ...
     /* --accent НЕ перевизначаємо тут — він керується пікером */
   }
   ```

3. Стилі для `body`, `.header`, `.card`, `.btn` — **усі кольори** через змінні. Аналогічно до уроку 04.

4. `.btn` має використовувати `var(--accent)` як фон.

### Частина 2 — JS

У `solution.js` потрібно реалізувати **три** функції:

#### 1. Перемикач теми

При кліку на `#theme-toggle`:
- Прочитати поточне значення `data-theme` з `<html>`
- Якщо `light` → поставити `dark`. Якщо `dark` → поставити `light`
- Зберегти вибір у `localStorage` під ключем `theme`

#### 2. Вибір акцентного кольору

При зміні `#accent-picker` (подія `input`):
- Взяти значення з пікера (`event.target.value`)
- Записати його у CSS-змінну `--accent` на `<html>` через `setProperty`
- Зберегти в `localStorage` під ключем `accent`

#### 3. Скидання

При кліку на `#reset`:
- Прибрати інлайн-`--accent` з `<html>` через `removeProperty` (повернеться значення з CSS)
- Прибрати атрибут `data-theme` з `<html>`
- Очистити збережені значення в `localStorage` (`removeItem('theme')`, `removeItem('accent')`)
- Скинути значення пікера на дефолт (`#3498db` або яке в тебе в CSS)

#### Бонус — відновлення при завантаженні

На початку `solution.js` (без обгортки в `DOMContentLoaded` — скрипт уже в кінці `body`):
- Перевірити `localStorage.getItem('theme')` → якщо є, поставити `data-theme`
- Перевірити `localStorage.getItem('accent')` → якщо є, поставити змінну і виставити в пікер

## Критерії «зроблено правильно»

### CSS
- [ ] У `:root` є мінімум 4 змінні (включно з `--accent`)
- [ ] Темна тема через `[data-theme="dark"]` перевизначає `--bg`, `--surface`, `--text` (але **не** `--accent`)
- [ ] Усі кольори у компонентах через `var(...)`

### JS
- [ ] Клік на `#theme-toggle` міняє `data-theme` між `light` і `dark`
- [ ] Зміна `#accent-picker` миттєво змінює акцент на сторінці
- [ ] Клік на `#reset` скидає все до дефолтів
- [ ] Усе зберігається в `localStorage` і відновлюється після `Reload`

### Загалом
- [ ] **Жодних прямих змін стилів через JS** окрім `setProperty`/`removeProperty` для змінних і `setAttribute`/`removeAttribute` для теми. Не пиши `el.style.background = ...` — це антипаттерн у цьому уроці

## Підказки

- `getElementById('id')` — як знаходити елементи
- `addEventListener('click', () => { ... })` для кнопок
- `addEventListener('input', (e) => { ... })` для color-пікера
- `document.documentElement` — це `<html>`
- `localStorage.setItem(key, value)`, `localStorage.getItem(key)`, `localStorage.removeItem(key)`

## Як здати

Коли готово — пиши **«перевір 06»**.
