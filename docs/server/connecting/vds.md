# Выделенный или домашний сервер

Магазин кладёт покупки на сервер по FTP. Здесь мы поднимаем FTP на самой машине с игрой через FileZilla Server и добавляем сервер в магазин.

::: warning
Нужен именно **FileZilla Server**, а не Client. Всё делается на машине, где стоит DayZ, лучше от администратора.
:::

## Установка

Скачайте FileZilla Server [по этой ссылке](https://disk.yandex.ru/d/SiwNfAwoHPgIxw) (версия та же, что на скриншотах) и установите, ничего не меняя: везде `Next`.

## Вход в админку

После установки откроется окно подключения. Нажмите **CONNECT**, поля не трогайте.

<img src="https://2736139429-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fjvo3AGQPnOqkRb0uDmnc%2Fuploads%2Fmj83HXBaJaPH79u2lUO2%2Fimage.png?alt=media&token=affc93a5-491c-4677-93c0-17eb363398d2" />

## Пассивный режим

Откройте **Edit → Settings → Passive mode settings**, отметьте **Use the following IP**, впишите IP сервера без порта и нажмите **OK**.

![](https://2736139429-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fjvo3AGQPnOqkRb0uDmnc%2Fuploads%2FSNuL5LwXZMtLXpVgm5Nz%2Fimage.png?alt=media&token=ce9f68f2-249a-46ac-89fd-091c624508ae)
![](https://2736139429-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fjvo3AGQPnOqkRb0uDmnc%2Fuploads%2FwxqG5iubQORxK4wOSx7Q%2Fimage.png?alt=media&token=e6c9d308-6d5e-4ddb-990f-36de1333129b)
![](https://2736139429-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fjvo3AGQPnOqkRb0uDmnc%2Fuploads%2FYQKoqu5iLK7cefJRZNCJ%2Fimage.png?alt=media&token=cf73296e-46bc-47ff-af25-c43f2df1c47e)

## Пользователь FTP

**Edit → Users → Add**. Логин любой, латиницей и без пробелов.

![](https://2736139429-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fjvo3AGQPnOqkRb0uDmnc%2Fuploads%2FragZv4l5CrcIzVRnR42t%2Fimage.png?alt=media&token=c45e212d-4d22-4389-a71d-5edaf6f60b57)
![](https://2736139429-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fjvo3AGQPnOqkRb0uDmnc%2Fuploads%2FSSo8rHzUi1oyGAZGNRFs%2Fimage.png?alt=media&token=afbe0775-3e93-4ec7-b579-8ab940a39ace)
![](https://2736139429-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fjvo3AGQPnOqkRb0uDmnc%2Fuploads%2FnZvyTxsVSwlSYa46EDlM%2Fimage.png?alt=media&token=07739476-df0c-4980-893c-5e68a7b4efa3)

## Доступ к папке

На вкладке **Shared Folders** слева нажмите **Add** и укажите полный путь до корня сервера DayZ. Именно до корня, не до `profiles`. Отметьте все права.

![](https://2736139429-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fjvo3AGQPnOqkRb0uDmnc%2Fuploads%2FBtuYSxrkhvyCppxBQUV2%2Fimage.png?alt=media&token=f605c0e9-93ea-4bb0-a634-1d982f9f3a8e)
![](https://2736139429-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fjvo3AGQPnOqkRb0uDmnc%2Fuploads%2FmgBjBYsy97vy4BB28a6s%2Fimage.png?alt=media&token=95ea55e1-2a52-4c80-8d93-85993ff7c699)
![](https://2736139429-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fjvo3AGQPnOqkRb0uDmnc%2Fuploads%2Fl0iPP5mlMna7x4Cq8DKG%2Fimage.png?alt=media&token=ec3197b5-334c-4af2-bfc8-b0ff439dbb17)

## Пароль

На вкладке **General** отметьте **Password**, задайте пароль и сохраните. Он понадобится в магазине.

![](https://2736139429-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fjvo3AGQPnOqkRb0uDmnc%2Fuploads%2Fxc2TMfT7XCiPteqD7OtA%2Fimage.png?alt=media&token=5c07cf4c-bacb-447c-9199-00a421405b67)

## Порт 21 в брандмауэре

Откройте брандмауэр Windows → «Правила для входящих подключений» → «Создать правило» → «Для порта». Укажите TCP, порт 21, и доведите мастер до конца. Повторите то же для UDP.

![](https://2736139429-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fjvo3AGQPnOqkRb0uDmnc%2Fuploads%2FHudloEOenZnHOapJJJhE%2Fimage.png?alt=media&token=bd2299c3-94d1-46d0-9936-8c8877a8a14d)
![](https://2736139429-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fjvo3AGQPnOqkRb0uDmnc%2Fuploads%2FVEAVH5yV8KCaGaR7IkH4%2Fimage.png?alt=media&token=b9d48f3a-addd-47de-8aa8-1f0433478172)
![](https://2736139429-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fjvo3AGQPnOqkRb0uDmnc%2Fuploads%2FTDNa9bFyFuWibew4CcLZ%2Fimage.png?alt=media&token=de84b0a0-1f9b-46a6-90c7-9dadd345f352)
![](https://2736139429-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fjvo3AGQPnOqkRb0uDmnc%2Fuploads%2F4QHnP9ogRhBm4eRmCSgw%2Fimage.png?alt=media&token=4c005777-5d06-4a89-8721-2803b6a8118b)
![](https://2736139429-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fjvo3AGQPnOqkRb0uDmnc%2Fuploads%2FSQ7sX8eKafn1PdujuPfT%2Fimage.png?alt=media&token=c6f1e751-3785-442e-866b-413717f9c2d1)
![](https://2736139429-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fjvo3AGQPnOqkRb0uDmnc%2Fuploads%2FPM9BsSBg8ymQA3lE3Lff%2Fimage.png?alt=media&token=c4ba2cc5-5b7f-4f6d-bd02-7c75836005e4)
![](https://2736139429-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fjvo3AGQPnOqkRb0uDmnc%2Fuploads%2FC1u0GGq75LshnW7EyBoF%2Fimage.png?alt=media&token=ceda037c-4871-4441-8e67-19b237b9cf1c)

## Добавить сервер в магазине

| Поле | Что указать |
|---|---|
| **FTP Имя пользователя** и **Пароль** | Те, что вы создали |
| **FTP Порт** | `21` |
| **FTP Адрес** | IP сервера без порта |
| **Путь до корневой папки** | `/` |
| **Путь до папки profiles** | `profiles/` |
| **FTP Pasv** | выключен |

![](https://i.postimg.cc/05CjfX9K/image.png)
![](https://i.postimg.cc/52XtfxLB/image.png)

Сохраните и нажмите у сервера **«Проверить подключение»**, см. [параметры сервера](/docs/server/settings).
