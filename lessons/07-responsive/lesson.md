# Урок 07 — Змінні в media queries

## Без змінних — типовий біль

У звичайному responsive CSS повторюється купа правил під різні breakpoints:

```css
.container { padding: 16px; }
.title { font-size: 24px; }
.gap { gap: 8px; }

@media (min-width: 768px) {
  .container { padding: 32px; }
  .title { font-size: 32px; }
  .gap { gap: 16px; }
}

@media (min-width: 1200px) {
  .container { padding: 48px; }
  .title { font-size: 48px; }
  .gap { gap: 24px; }
}
```

Кожен breakpoint має повторити імена селекторів і властивостей. Якщо завтра з'явиться `.section { padding: ...}` — треба додати її в **усі три** блоки.

## Зі змінними — DRY

Перевизначуй **тільки змінні** в media queries. Стилі компонентів пишуться **один раз**:

```css
:root {
  --container-padding: 16px;
  --title-size: 24px;
  --gap: 8px;
}

@media (min-width: 768px) {
  :root {
    --container-padding: 32px;
    --title-size: 32px;
    --gap: 16px;
  }
}

@media (min-width: 1200px) {
  :root {
    --container-padding: 48px;
    --title-size: 48px;
    --gap: 24px;
  }
}

/* Стилі компонентів — один раз: */
.container { padding: var(--container-padding); }
.title { font-size: var(--title-size); }
.gap { gap: var(--gap); }
```

Додаси нову `.section { padding: var(--container-padding); }` — **жодних змін** у media queries не треба.

## Як цей патерн працює всередині

Media query на `:root` каскадом перевизначає змінні. CSS-движок при resize миттєво перераховує значення і оновлює всі властивості, що використовують `var(...)`.

Це **той самий механізм**, що й перемикання тем — просто триггер інший (розмір екрана замість атрибута).

## Альтернатива: clamp()

Іноді замість трьох breakpoints можна обійтись `clamp()` для плавної адаптації:

```css
:root {
  --title-size: clamp(24px, 4vw, 48px);
}
```

Заголовок плавно тягнеться між 24 і 48px залежно від ширини. Без media queries.

**Коли що використовувати:**
- `clamp()` — для плавних, безперервних змін (типографіка, відступи)
- Media queries зі змінними — коли потрібні **дискретні** зміни, або взагалі змінити layout (грід, кількість колонок)

Часто в реальних проєктах беруть **обидва**.

## Контейнер-queries (бонус)

Modern CSS має `@container` queries — це media queries не для розміру екрана, а для розміру контейнера. Працюють зі змінними так само:

```css
.card {
  container-type: inline-size;
  --card-padding: 12px;
}

@container (min-width: 600px) {
  .card {
    --card-padding: 24px;
  }
}
```

Це окрема велика тема — згадую тут, щоб ти знав, що такий механізм існує.

## Класичні breakpoints

Не існує «правильних» breakpoints — кожен проєкт свій. Поширені орієнтири:

```
mobile:    < 640px       (без min-width)
tablet:    >= 640px
desktop:   >= 1024px
wide:      >= 1280px
```

Я в завданні даю прості дві точки: **768px** і **1200px**.

## Mobile-first vs desktop-first

**Mobile-first** (рекомендую):
- Базові значення в `:root` — для мобілки
- `@media (min-width: ...)` додає більші значення для більших екранів

**Desktop-first**:
- Базові значення — для десктопу
- `@media (max-width: ...)` зменшує значення для мобілки

Mobile-first зараз стандарт, бо мобільного трафіку більше і простіше прогресивно додавати.

## Резюме

1. Перевизначай у media queries **тільки змінні**, не стилі компонентів
2. Стилі компонентів пишуться **один раз** і використовують `var(...)`
3. Mobile-first: базові значення для мобілки, `min-width` додає більші екрани
4. `clamp()` — для плавних змін без breakpoints
5. Цей патерн робить responsive CSS **DRY** і легким для підтримки

Готовий — `task.md`.
