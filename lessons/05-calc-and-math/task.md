# Завдання 05 — Дизайн-система зі скейлами

## Що вже є

`index.html` — статтю-демо з різними рівнями заголовків і блоків:
- `<h1 class="title-xl">`
- `<h2 class="title-lg">`
- `<h3 class="title-md">`
- `<p class="body">`
- `<small class="caption">`
- `<section class="card">` всередині — заголовок і текст
- Кілька блоків з різними `.spacer-{xs,sm,md,lg,xl}` між ними

Все підготовано так, щоб ти міг побудувати **скейли через calc()** і застосувати їх.

## Що зробити

Створи `solution.css`. Все мають бути **обчислені** з двох базових змінних — `--font-base` і `--space-base` — через `calc()`.

### 1. Типографічний скейл

У `:root`:

```css
:root {
  --font-base: 16px;
  --type-ratio: 1.25;   /* модульний скейл — на скільки кожен рівень більший */

  --font-caption: ?
  --font-body: ?        /* = --font-base */
  --font-md: ?          /* base × ratio */
  --font-lg: ?          /* base × ratio × ratio */
  --font-xl: ?          /* base × ratio × ratio × ratio */
}
```

Заповни `?` через `calc(var(--font-base) * ...)`.
Підказка: для `--font-caption` поділи на `--type-ratio`.

### 2. Spacing-скейл

Аналогічно:

```css
:root {
  --space-base: 8px;

  --space-xs: ?    /* base / 2 = 4px */
  --space-sm: ?    /* = base = 8px */
  --space-md: ?    /* base × 2 = 16px */
  --space-lg: ?    /* base × 3 = 24px */
  --space-xl: ?    /* base × 5 = 40px */
}
```

Усі через `calc(var(--space-base) * <число>)` або `/`.

### 3. Застосування

| Селектор        | Властивість    | Значення               |
| --------------- | -------------- | ---------------------- |
| `.title-xl`     | `font-size`    | `var(--font-xl)`       |
| `.title-lg`     | `font-size`    | `var(--font-lg)`       |
| `.title-md`     | `font-size`    | `var(--font-md)`       |
| `.body`         | `font-size`    | `var(--font-body)`     |
| `.caption`      | `font-size`    | `var(--font-caption)`  |
| `.spacer-xs`    | `height`       | `var(--space-xs)`      |
| `.spacer-sm`    | `height`       | `var(--space-sm)`      |
| `.spacer-md`    | `height`       | `var(--space-md)`      |
| `.spacer-lg`    | `height`       | `var(--space-lg)`      |
| `.spacer-xl`    | `height`       | `var(--space-xl)`      |
| `.card`         | `padding`      | `var(--space-lg)`      |
| `.card`         | `margin-bottom`| `var(--space-md)`      |

Зроби `.spacer-*` видимими (легкий фон, типу `background: #eee`), щоб ти бачив різницю висот візуально.

### 4. Перевірка скейлу

Тимчасово зміни `--font-base: 16px;` на `--font-base: 20px;` — усі заголовки мають пропорційно збільшитися. Зміни `--space-base: 8px;` на `12px` — усі spacer'и виростуть.

Після перевірки поверни базові значення.

## Критерії «зроблено правильно»

- [ ] Усі похідні шрифтові розміри обчислюються через `calc()` з `--font-base` і `--type-ratio`
- [ ] Усі похідні spacing-розміри обчислюються через `calc()` з `--space-base`
- [ ] Жодного «магічного» числа в `font-size` чи `height` — все через `var(...)`
- [ ] Зміна `--font-base` пропорційно змінює всі заголовки
- [ ] Зміна `--space-base` пропорційно змінює всі spacer'и і відступи карток
- [ ] Сторінка візуально показує різницю між рівнями (можна відрізнити title-xl від title-md)

## Бонус (необов'язково)

Спробуй для `.title-xl` зробити responsive-розмір через `clamp()` зі змінними:

```css
.title-xl {
  font-size: clamp(var(--font-lg), 4vw, var(--font-xl));
}
```

Поресайз вікно — побачиш, як заголовок плавно тягнеться, але не виходить за межі.

## Як здати

Коли готово — пиши **«перевір 05»**.
