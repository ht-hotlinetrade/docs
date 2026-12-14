# Уведомления

Магазин может писать о покупках и пополнениях в Discord, Telegram или Lolka. Каналы настраиваются в **Управление → Настройки → Уведомления**.

#### YouTube
<iframe
  width="560"
  height="315"
  src="https://www.youtube.com/embed/zPnBQn_5x7M?si=GpfwaNUaFgJMxZ8-"
  title="Discord Notification (YouTube)"
  frameborder="0"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
  referrerpolicy="strict-origin-when-cross-origin"
  allowfullscreen>
</iframe>

#### VK Видео
<iframe
  src="https://vkvideo.ru/video_ext.php?oid=-205905941&id=456239020&hash=19c357a585395796&hd=3"
  width="560"
  height="315"
  title="Discord Notification (VK)"
  allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;"
  frameborder="0"
  allowfullscreen>
</iframe>

## Discord

1. В настройках нужного канала (шестерёнка) откройте «Интеграция → Вебхуки».

![](https://i.postimg.cc/VL0g8Lgw/image.png)
![](https://i.postimg.cc/C1t8PkWx/image.png)

2. Нажмите «Новый вебхук», при желании задайте имя и картинку, потом «Копировать URL вебхука».

![](https://i.postimg.cc/2jb4R2dM/image.png)

3. В магазине нажмите **«Создать»**, назовите канал, отметьте типы уведомлений, тип канала Discord и вставьте URL.

## Telegram

1. Напишите [@BotFather](https://t.me/BotFather) команду `/newbot`, задайте имя и username. Он пришлёт токен вида `123456789:AAH...`.
2. Добавьте бота в группу или канал. В канале сделайте его администратором с правом публиковать.
3. Узнайте Chat ID: проще всего добавить в группу [@getmyid_bot](https://t.me/getmyid_bot) или переслать ему сообщение из канала. У групп и каналов ID начинается с `-100`.
4. Если уведомления нужны в конкретную тему группы, скопируйте ссылку на любое сообщение в ней. В `https://t.me/c/1234567890/15/100` число `15` и есть ID темы.
5. В магазине нажмите **«Создать»**, выберите тип Telegram и заполните **Telegram Bot Token**, **Telegram Chat ID** и, если нужно, **ID топика**.

## Lolka

Выберите тип канала Lolka и вставьте **Lolka Webhook URL**.

## О чём можно получать сообщения

| Тип | Когда приходит |
|---|---|
| Покупка | Игрок купил товар |
| Перевод | Перевод между игроками |
| Пополнение | Пополнение баланса |
| Выдача администратором | Админ выдал товар |
| Использование промокода | Активирован промокод |
| Ежедневная статистика | В 00:05 сводка за прошлый день |
| Wargm: выдача товара | Выдан товар с WARGM |
| Ручное изменение баланса администратором | Админ поменял баланс |

Каналов может быть несколько: покупки в один чат, статистика в другой.

У канала в списке есть действие отправки тестового сообщения. Если оно не пришло, проверьте токен или вебхук, Chat ID и права бота.
