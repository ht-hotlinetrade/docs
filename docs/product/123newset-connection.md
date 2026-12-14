# Кастомные сеты 123new

## Видео

#### YouTube
<iframe
  width="560"
  height="315"
  src="https://www.youtube.com/embed/NYS6i6ZCzIY?si=UbtnP67dcA8_C-UB"
  title="Подключение сетов 123new"
  frameborder="0"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
  referrerpolicy="strict-origin-when-cross-origin"
  allowfullscreen>
</iframe>

#### VK Видео
<iframe
  src="https://vkvideo.ru/video_ext.php?oid=-205905941&id=456239022&hash=116977b80865c016&hd=3"
  width="560"
  height="315"
  title="Подключение сетов 123new"
  allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;"
  frameborder="0"
  allowfullscreen>
</iframe>

## Как это работает

Товар даёт игроку стартовый сет или скин мода CustomSpawnPlayer (автор 123new / Axel) на несколько дней. Магазин дописывает строку со SteamID в `profiles/CustomSpawnPlayerConfig.txt`, а когда срок выйдет, убирает её.

## Настройка

1. Создайте товар: название, цена, сервера.
2. На вкладке «Наполнение товара» выберите **«Кастомный сет от < 123new(Axel) >»**.

| Поле | Что указать |
|---|---|
| **Количество дней аренды** | Повторная покупка продлевает срок |
| **Скин игрока** | Класснейм персонажа, например `SurvivorM_Oliver`. `0`: скин не менять |
| **Номера сетов** | Номера из конфига мода. Можно несколько. `0`: без сета |
| **Spawn points** | Точки X, Y, Z, где игрок будет появляться. Можно не заполнять |

Активные аренды лежат в [планировщике](/docs/product/rental).
