# Свой JavaScript

Страницы магазина переключаются без перезагрузки (это Inertia), и элементы появляются и перерисовываются по ходу дела. Если просто написать код в редакторе, он может выполниться раньше, чем появится нужная кнопка. Поэтому оборачивайте его в обработчик события.

```js
// DOM первой страницы готов
document.addEventListener("DOMContentLoaded", () => {
    console.log("DOM загружен");
});

// начался переход на другую страницу магазина
document.addEventListener("inertia:navigate", () => {
    console.log("Переход");
});

// страница загрузилась после перехода
document.addEventListener("inertia:finish", () => {
    console.log("Страница готова");
});
```

Основную логику обычно кладут в `inertia:finish`. `DOMContentLoaded` подходит для того, что нужно сделать один раз, `inertia:navigate` — чтобы следить за переходами.

## Если элемент появляется позже

Помогает `MutationObserver`:

```js
const observer = new MutationObserver(() => {
    console.log("DOM изменился");
});

observer.observe(document.body, { childList: true, subtree: true });
```

Следите только за тем, что действительно нужно. Неаккуратный наблюдатель ест память и тормозит сайт.
