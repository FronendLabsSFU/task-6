# Короткая справка к заданию 6

Это не готовое решение. Здесь собраны маленькие примеры механизмов, которые уже
можно перенести в основную работу.

## Containing block

```css
.card {
  position: relative;
}

.card__badge {
  position: absolute;
  top: 16px;
  right: 16px;
}
```

Абсолютный элемент ищет ближайшего подходящего позиционированного предка.

## Sticky

```css
.sidebar {
  position: sticky;
  top: 24px;
}
```

Одного `position: sticky` недостаточно: нужен порог, например `top`.

## currentColor

```html
<a class="icon-link" href="#">
  Перейти
  <svg aria-hidden="true" viewBox="0 0 24 24">
    <path stroke="currentColor" d="..." />
  </svg>
</a>
```

```css
.icon-link {
  color: #6847f5;
}
```

SVG использует текущее значение свойства `color`.

## Переход

```css
.card {
  transition: transform 180ms ease, box-shadow 180ms ease;
}

.card:hover {
  transform: translateY(-4px);
}
```

Перечисляйте конкретные свойства вместо `transition: all`.

## Уменьшение движения

```css
@media (prefers-reduced-motion: reduce) {
  .decoration {
    animation: none;
  }
}
```
