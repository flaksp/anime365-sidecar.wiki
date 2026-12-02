# Настройка Jellyfin

На этой странице описаны два способа запуска Jellyfin и сайдкара: Windows со службой Servy и Docker Compose. Для работы нужен аккаунт Anime 365 с активной премиум-подпиской. Один экземпляр сайдкара работает только с одним медиасервером.

## Windows

### Установка и настройка Jellyfin

1. [Установите Jellyfin Server](https://jellyfin.org/downloads/), откройте `http://localhost:8096` и пройдите мастер первоначальной настройки. Создайте пользователя для просмотра.
2. Создайте отдельный каталог для загрузок, например `D:\anime365-jellyfin`. Предоставьте пользователям, от имени которых работают Jellyfin и служба сайдкара, права чтения и записи в этот каталог.
3. Создайте медиатеку «Anime 365» с типом «Сериалы» и укажите созданный каталог. Отключите автоматическую загрузку текстовых метаданных, которыми управляет сайдкар. Извлечение кадров и загрузку изображений при необходимости можно оставить включёнными. В медиатеке должен быть ровно один каталог.
4. Получите API-ключ, идентификатор медиатеки и идентификатор пользователя по инструкции в разделе [Ключ API и идентификаторы](#ключ-api-и-идентификаторы).

### Запуск сайдкара через Servy

Скачайте исполняемый файл сайдкара для Windows из вложений последнего [релиза](https://github.com/flaksp/anime365-sidecar/releases) и установите [Servy](https://github.com/aelassas/servy).

В Servy Manager создайте новый сервис. В поле **Service Name** укажите `Sidecar`, а в поле **Process Path** выберите исполняемый файл сайдкара. На вкладке **Advanced** в поле **Environment Variables** добавьте следующие переменные: одна переменная — одна строка, имя отделяется от значения знаком `=` без пробелов.

```dotenv
SIDECAR_MEDIA_SERVER=jellyfin
SIDECAR_ANIME365_BASE_URL=https://smotret-anime.app
SIDECAR_ANIME365_ACCESS_TOKEN=your_anime365_access_token
SIDECAR_JELLYFIN_BASE_URL=http://localhost:8096
SIDECAR_JELLYFIN_API_KEY=your-api-key
SIDECAR_JELLYFIN_LIBRARY_ID=11111111222233334444555555555555
SIDECAR_JELLYFIN_USER_ID=aaaaaaaaaaaa4aaa8aaaaaaaaaaaaaaa
SIDECAR_LIBRARY_DIRECTORY=D:\anime365-jellyfin
```

Получите [токен Anime 365](Переменные-окружения#sidecar_anime365_access_token) и подставьте его вместе со своими API-ключом и идентификаторами. Путь в `SIDECAR_LIBRARY_DIRECTORY` должен совпадать с каталогом, который вы добавили в медиатеку. Для Jellyfin обязательно укажите `SIDECAR_MEDIA_SERVER=jellyfin`. Переменные `SIDECAR_EMBY_*` для этого экземпляра задавать нельзя.

Нажмите **Install**, затем **Start**. При проблемах откройте вкладку **Console** в Servy Manager. Для сохранения логов на диск задайте **Stdout File Path** и **Stderr File Path** на вкладке **Logging**.

## Docker Compose

Сохраните следующий пример в `compose.yaml`. Медиасервер и сайдкар используют общий каталог медиафайлов. Внутри Docker сайдкар обращается к Jellyfin по имени сервиса `jellyfin`.

```yaml
services:
  jellyfin:
    image: jellyfin/jellyfin:latest
    container_name: jellyfin
    restart: unless-stopped
    pull_policy: weekly
    user: "1000:1000"
    volumes:
      - ./jellyfin/config:/config
      - ./jellyfin/cache:/cache
      - ./jellyfin/media/anime365:/mnt/anime365
    ports:
      - "8096:8096"
    healthcheck:
      test: ["CMD", "curl", "--fail", "--silent", "http://localhost:8096/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 30s

  sidecar:
    image: ghcr.io/flaksp/anime365-sidecar:latest
    container_name: sidecar
    restart: unless-stopped
    pull_policy: weekly
    user: "1000:1000"
    volumes:
      - ./jellyfin/media/anime365:/mnt/anime365
    environment:
      SIDECAR_MEDIA_SERVER: jellyfin
      SIDECAR_ANIME365_BASE_URL: https://smotret-anime.app
      SIDECAR_ANIME365_ACCESS_TOKEN: your_anime365_access_token
      SIDECAR_JELLYFIN_BASE_URL: http://jellyfin:8096
      SIDECAR_JELLYFIN_API_KEY: your-api-key
      SIDECAR_JELLYFIN_LIBRARY_ID: "11111111222233334444555555555555"
      SIDECAR_JELLYFIN_USER_ID: "aaaaaaaaaaaa4aaa8aaaaaaaaaaaaaaa"
      SIDECAR_LIBRARY_DIRECTORY: /mnt/anime365
    depends_on:
      jellyfin:
        condition: service_healthy
```

### Первоначальный запуск

Создайте каталоги и запустите только медиасервер:

```sh
mkdir -p jellyfin/config jellyfin/cache jellyfin/media/anime365
docker compose up -d jellyfin
```

Оба контейнера запускаются с UID/GID `1000:1000`. Если ваши идентификаторы другие, замените `user` в обоих сервисах. Узнать UID и GID своего пользователя можно командами `id -u` и `id -g`. Каталоги должны быть доступны выбранным пользователям для чтения и записи.

1. Откройте `http://localhost:8096` на компьютере с Docker или `http://<адрес-сервера>:8096` с другого устройства. Пройдите мастер настройки и создайте пользователя для просмотра.
2. Создайте медиатеку «Anime 365» с типом «Сериалы» и каталогом `/mnt/anime365`. Отключите автоматическую загрузку текстовых метаданных, которыми управляет сайдкар. Извлечение кадров и загрузку изображений при необходимости можно оставить включёнными. В медиатеке должен быть ровно один каталог.
3. Получите API-ключ и идентификаторы по инструкции ниже. Подставьте их в `SIDECAR_JELLYFIN_API_KEY`, `SIDECAR_JELLYFIN_LIBRARY_ID` и `SIDECAR_JELLYFIN_USER_ID` в `compose.yaml`.
4. Получите [токен Anime 365](Переменные-окружения#sidecar_anime365_access_token) и укажите его в `SIDECAR_ANIME365_ACCESS_TOKEN`. Сохраните файл и запустите сайдкар:

```sh
docker compose up -d sidecar
docker compose logs -f sidecar
```

Для Jellyfin обязательно укажите `SIDECAR_MEDIA_SERVER=jellyfin`. Переменные `SIDECAR_EMBY_*` для этого экземпляра задавать нельзя. Не добавляйте настройки другого медиасервера в конфигурацию этого экземпляра.

Вместо тега `latest` для образа сайдкара можно использовать конкретную версию из раздела [Packages](https://github.com/users/flaksp/packages?repo_name=anime365-sidecar). Тег `beta` собирается после каждого пуша в `main` и менее стабилен.

## Ключ API и идентификаторы

### `SIDECAR_JELLYFIN_API_KEY`

В панели управления Jellyfin откройте раздел API-ключей и создайте ключ для сайдкара. Ключ должен позволять читать библиотеку, пользовательские данные и активные сеансы, изменять метаданные и запускать сканирование.

### `SIDECAR_JELLYFIN_LIBRARY_ID`

Откройте созданную медиатеку Jellyfin и скопируйте её UUID из параметра `topParentId` или `parentId` адресной строки. Его также можно получить через API `GET /Library/VirtualFolders`, из поля `ItemId`.

### `SIDECAR_JELLYFIN_USER_ID`

В панели управления Jellyfin откройте нужного пользователя и скопируйте его UUID из параметра `userId` адресной строки. Для UUID пользователя и медиатеки разрешён формат с дефисами или без них. Данные этого пользователя используются для синхронизации просмотров с Anime 365 и определения времени последнего воспроизведения при очистке.

## Другие способы запуска и дополнительные настройки

На странице [Releases](https://github.com/flaksp/anime365-sidecar/releases) доступны исполняемые файлы для разных операционных систем. Сайдкар можно запускать напрямую или через другой менеджер служб, передав те же переменные окружения. Также поддерживается файл `.env` в рабочем каталоге приложения.

Все параметры, включая необязательные настройки загрузки, очистки и уведомлений, описаны на странице [Переменные окружения](Переменные-окружения). Публичный адрес для ссылок в Telegram может отличаться от внутреннего адреса медиасервера в Docker.

## Ограничения и хранение состояния

Состояние загрузок Jellyfin хранится в `manifest-jellyfin.json` в каталоге медиафайлов. Этот формат использует поля `jellyfin_item_id` и обязательный маркер `media_server: jellyfin`. Отображение и группировка нескольких переводов одной серии зависят от Jellyfin и могут отличаться от Emby.

Переключение существующей библиотеки между Emby и Jellyfin не поддерживается. Форматы манифестов несовместимы; при обнаружении чужого манифеста запуск прерывается. Для другого медиасервера нужен независимый экземпляр с собственным каталогом и медиатекой. Не изменяйте вручную имена и расположение загруженных файлов, на которые опирается сайдкар.
