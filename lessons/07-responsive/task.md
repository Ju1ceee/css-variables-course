# Завдання 07 — Responsive layout через змінні

## Що вже є

`index.html` — типова структура сторінки:
- `<header class="hero">` — великий заголовок, підзаголовок
- `<main class="container">` — обгортка з відступами
- Всередині `<section class="grid">` з 6 елементами `<article class="grid-item">` (картки)

## Що зробити

Створи `solution.css`. Усі параметри розмірів і відступів керуються через змінні, а responsive-поведінка — **тільки** через перевизначення цих змінних у media queries.

### 1. Базові змінні в `:root` (mobile-first)

```css
:root {
  --container-padding: 16px;     /* відступ контейнера від краю */
  --hero-title-size: 28px;       /* розмір заголовка hero */
  --hero-subtitle-size: 16px;    /* розмір підзаголовка */
  --grid-columns: 1;             /* кількість колонок у гріді */
  --grid-gap: 12px;              /* відстань між картками */
  --card-padding: 16px;          /* внутрішні відступи картки */
}
```

Це значення для **мобілки** (екрани < 768px).

### 2. Tablet (≥ 768px)

```css
@media (min-width: 768px) {
  :root {
    --container-padding: 32px;
    --hero-title-size: 40px;
    --hero-subtitle-size: 18px;
    --grid-columns: 2;
    --grid-gap: 20px;
    --card-padding: 20px;
  }
}
```

### 3. Desktop (≥ 1200px)

```css
@media (min-width: 1200px) {
  :root {
    --container-padding: 64px;
    --hero-title-size: 56px;
    --hero-subtitle-size: 20px;
    --grid-columns: 3;
    --grid-gap: 28px;
    --card-padding: 28px;
  }
}
```

### 4. Стилі компонентів — **один раз**, з var()

```css
.container {
  padding-left: var(--container-padding);
  padding-right: var(--container-padding);
  /* ... */
}

.hero-title {
  font-size: var(--hero-title-size);
}

.hero-subtitle {
  font-size: var(--hero-subtitle-size);
}

.grid {
  display: grid;
  grid-template-columns: repeat(var(--grid-columns), 1fr);
  gap: var(--grid-gap);
}

.grid-item {
  padding: var(--card-padding);
  background: #f0f0f0;
  border-radius: 8px;
}
```

**Важливо:** у файлі `solution.css` **не має бути жодного media query**, який перевизначає `padding`, `font-size`, `grid-template-columns` напряму. Усі media queries чіпають **тільки змінні в `:root`**.

## Перевірка

Відкрий `index.html` у браузері і ресайзь вікно (або в DevTools перемикай розміри пристроїв):

- **< 768px**: 1 колонка, малий заголовок, невеликі відступи
- **768–1199px**: 2 колонки, середній заголовок, середні відступи
- **≥ 1200px**: 3 колонки, великий заголовок, великі відступи

Перехід має бути миттєвим при перетині breakpoint'у.

## Критерії «зроблено правильно»

- [ ] У `:root` оголошено всі 6 базових змінних з мобільними значеннями
- [ ] Два media queries (`min-width: 768px` і `min-width: 1200px`) перевизначають **усі** ці змінні
- [ ] У стилях компонентів усі responsive-властивості (`padding`, `font-size`, `gap`, `grid-template-columns`) — через `var(...)`
- [ ] Жодного media query для конкретних селекторів (типу `@media ... { .container { padding: ... } }`)
- [ ] Сторінка коректно адаптується на трьох breakpoints

## Бонус (необов'язково)

Замість media query для `--hero-title-size` спробуй `clamp()`:

```css
:root {
  --hero-title-size: clamp(28px, 5vw, 56px);
}
```

І прибери `--hero-title-size` з обох media queries. Заголовок буде плавно тягнутись замість стрибків.

## Як здати

Коли готово — пиши **«перевір 07»**.
