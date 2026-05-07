# Урок 06 — CSS-змінні і JavaScript

## Чому це важливо

CSS-змінні **на відміну від змінних Sass/Less** — це повноцінні **рантайм** значення. Це означає, що JavaScript може їх читати і змінювати **під час роботи сторінки**. Браузер автоматично пере-рендерить усе, що від цієї змінної залежить.

Це дозволяє робити інтерактивні штуки **без переписування CSS**:
- Перемикач теми по кліку
- Користувацький вибір акцентного кольору
- Анімації, керовані JS
- Динамічні layout-параметри (типу resize-handle на панелях)

## Прочитати значення змінної

```js
const root = document.documentElement;   // <html>
const value = getComputedStyle(root).getPropertyValue('--accent');
console.log(value);   // " #3498db" (зверни увагу на пробіл на початку!)
```

Кілька деталей:
- `getComputedStyle(element)` — це універсальний спосіб дістати **обчислений** стиль будь-якого елемента
- `.getPropertyValue('--name')` повертає значення **як рядок**
- На початку часто є пробіл (CSS зберігає форматування) — зазвичай роблять `.trim()`

```js
const value = getComputedStyle(root).getPropertyValue('--accent').trim();
```

## Записати значення змінної

```js
document.documentElement.style.setProperty('--accent', '#e74c3c');
```

Це встановлює змінну **інлайн-стилем** на елементі (як `style="--accent: #e74c3c"`). Через каскад, цей інлайн-стиль перебиває все інше.

Можна задавати на будь-якому елементі, а не лише на `<html>`:

```js
const card = document.querySelector('.card');
card.style.setProperty('--card-bg', 'lightblue');
```

Ця зміна вплине на сам `.card` і на всіх його нащадків (через успадкування).

## Видалити змінну

```js
element.style.removeProperty('--accent');
```

Інлайн-значення зніметься, повернеться значення з CSS-каскаду.

## Типовий патерн: перемикач теми

```html
<button id="theme-toggle">Перемкнути тему</button>
```

```js
const btn = document.getElementById('theme-toggle');
const root = document.documentElement;

btn.addEventListener('click', () => {
  const current = root.getAttribute('data-theme');
  root.setAttribute('data-theme', current === 'dark' ? 'light' : 'dark');
});
```

Тут JS не торкається безпосередньо змінних — він просто перемикає `data-theme`, а CSS уже знає, які змінні застосувати (як в уроці 04).

Це **найкращий патерн для тем**: JS міняє один атрибут, CSS робить решту. Чисто.

## Типовий патерн: вибір акцентного кольору

Коли значення приходить **з UI** (color picker, input), легше задавати змінну напряму:

```html
<input type="color" id="accent-picker" value="#3498db">
```

```js
const picker = document.getElementById('accent-picker');

picker.addEventListener('input', (e) => {
  document.documentElement.style.setProperty('--accent', e.target.value);
});
```

Все, що в CSS використовує `var(--accent)`, миттєво оновиться.

## Збереження вибору в localStorage

Щоб тема не скидалась при перезавантаженні:

```js
// зберегти
localStorage.setItem('theme', 'dark');

// відновити при завантаженні
const saved = localStorage.getItem('theme');
if (saved) {
  document.documentElement.setAttribute('data-theme', saved);
}
```

Це базовий прийом, але він робить продукт значно «дорослішим».

## Тонкощі і пастки

### 1. `setProperty` приймає рядок

```js
root.style.setProperty('--size', 16);     // ❌ нічого не зробить (треба рядок)
root.style.setProperty('--size', '16px'); // ✅
root.style.setProperty('--size', 16 + 'px');  // ✅ якщо є число — конкатенуй
```

### 2. Імена з мінусами — у лапках

```js
root.style.setProperty('--main-bg', 'red');   // ✅
root.style.--main-bg = 'red';                  // ❌ синтаксична помилка
```

Не можна звертатись через крапку — лише через `setProperty`/`getPropertyValue`.

### 3. Зміна змінної ≠ перерахунок layout, якщо її ніхто не використовує

Якщо `var(--unused)` ніде не використовується — `setProperty` нічого не робить візуально (але змінна зберігається).

### 4. `getComputedStyle` — повільна операція

Якщо викликати її **багато разів за кадр** (наприклад в обробнику `mousemove`), сторінка лагатиме. Для пишучих операцій (`setProperty`) проблеми менше.

## Резюме

1. CSS-змінні — рантайм-значення, JS їх читає і пише
2. Читання: `getComputedStyle(el).getPropertyValue('--name').trim()`
3. Запис: `el.style.setProperty('--name', value)` (значення — **рядок**)
4. Найкращий паттерн для тем: JS міняє атрибут/клас, CSS робить решту
5. Для динамічних значень з UI (color picker) — пиши змінну напряму
6. Збереження вибору — `localStorage`

Готовий — `task.md`.
