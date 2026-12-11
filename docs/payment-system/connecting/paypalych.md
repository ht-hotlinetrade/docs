# PayPalych

## 1. Регистрация

Зарегистрируйтесь на pally.info и войдите в личный кабинет.

## 2. Магазин в PayPalych

**«Магазины» → «Добавить магазин»**.

| Поле | Что вписать |
|---|---|
| Вид деятельности | IT Телеком |
| Описание магазина | Подробно, чем занимается ваш сайт |
| URL магазина, Success URL, Fail URL | Адрес вашего магазина, например `https://demo.hotlinetrade.net` |
| Result URL | Оранжевая ссылка из блока PayPalych в настройках магазина |

![](https://i.postimg.cc/2yShPgxn/image.png)

## 3. Проверка сайта

Выберите «Подтверждение с помощью текстового файла» и скопируйте код в кавычках или имя файла (выделено на скриншоте). Он понадобится на шаге 6.

![](/images/payment-system/connecting/paypalych/verif.png)

## 4. Активация кассы

В «Основных настройках» кассы включите **«Активен»**.

![](https://i.postimg.cc/XNrwk6pb/image.png)

## 5. Ключи

**Настройки кассы → API интеграция**: скопируйте Shop ID и API Token.

## 6. Настройки в магазине

В блоке PayPalych:

- Shop ID — в поле «Paypalych shop id»;
- Token — в поле «Paypalych api key»;
- код из шага 3 — в «Код верификации».

![](https://i.postimg.cc/qMtCysbP/image.png)

Сохраните.

## 7. Белый список IP

В левом меню PayPalych: «API интеграция» → «WhiteList» → «Добавить». Впишите [IP магазина](/docs/product/webhook/additional-info) и нажмите «Обновить».

![](/images/payment-system/connecting/paypalych/ip.jpg)

## Если оплата не проходит

Проверьте ссылку уведомлений, Shop ID и Token, активна ли касса и включены ли способы оплаты.
