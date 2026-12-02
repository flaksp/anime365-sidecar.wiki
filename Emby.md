# Настройка Emby

На этой странице описаны два способа запуска Emby и сайдкара: Windows со службой Servy и Docker Compose. Для работы нужен аккаунт Anime 365 с активной премиум-подпиской. Один экземпляр сайдкара работает только с одним медиасервером.

## Windows

### Установка и настройка Emby

1. [Установите Emby Server](https://emby.media/download.html), откройте `http://localhost:8096` и пройдите мастер первоначальной настройки. Создайте пользователя для просмотра.
2. Создайте отдельный каталог для загрузок, например `D:\anime365-emby`. Предоставьте пользователям, от имени которых работают Emby и служба сайдкара, права чтения и записи в этот каталог.
3. Создайте медиатеку «Anime 365» с типом «ТВ-шоу» и укажите созданный каталог. В настройках медиатеки отключите все флажки и переключатели, кроме «Включить отслеживание в реальном времени» и «Эпизод отборщики рисунков» (Image Capture).
4. Получите API-ключ, идентификатор медиатеки и идентификатор пользователя по инструкции в разделе [Ключ API и идентификаторы](#ключ-api-и-идентификаторы).

### Запуск сайдкара через Servy

Скачайте исполняемый файл сайдкара для Windows из вложений последнего [релиза](https://github.com/flaksp/anime365-sidecar/releases) и установите [Servy](https://github.com/aelassas/servy).

В Servy Manager создайте новый сервис. В поле **Service Name** укажите `Sidecar`, а в поле **Process Path** выберите исполняемый файл сайдкара. На вкладке **Advanced** в поле **Environment Variables** добавьте следующие переменные: одна переменная — одна строка, имя отделяется от значения знаком `=` без пробелов.

```dotenv
SIDECAR_ANIME365_BASE_URL=https://smotret-anime.app
SIDECAR_ANIME365_ACCESS_TOKEN=your_anime365_access_token
SIDECAR_EMBY_BASE_URL=http://localhost:8096/emby
SIDECAR_EMBY_API_KEY=your-api-key
SIDECAR_EMBY_LIBRARY_ID=3
SIDECAR_EMBY_USER_ID=aaaaaaaaaaaa4aaa8aaaaaaaaaaaaaaa
SIDECAR_LIBRARY_DIRECTORY=D:\anime365-emby
```

Получите [токен Anime 365](Переменные-окружения#sidecar_anime365_access_token) и подставьте его вместе со своими API-ключом и идентификаторами. Путь в `SIDECAR_LIBRARY_DIRECTORY` должен совпадать с каталогом, который вы добавили в медиатеку. Emby выбирается по умолчанию. Переменные `SIDECAR_JELLYFIN_*` для этого экземпляра задавать нельзя.

Нажмите **Install**, затем **Start**. При проблемах откройте вкладку **Console** в Servy Manager. Для сохранения логов на диск задайте **Stdout File Path** и **Stderr File Path** на вкладке **Logging**.

## Docker Compose

Сохраните следующий пример в `compose.yaml`. Медиасервер и сайдкар используют общий каталог медиафайлов. Внутри Docker сайдкар обращается к Emby по имени сервиса `emby`.

```yaml
services:
  emby:
    image: emby/embyserver:latest
    container_name: emby
    restart: unless-stopped
    pull_policy: weekly
    volumes:
      - ./emby/config:/config
      - ./emby/media/anime365:/mnt/anime365
    ports:
      - "8096:8096"
      - "8920:8920"
    environment:
      UID: "1000"
      GID: "1000"
      GIDLIST: "1000"
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--output-file", "/dev/null", "http://localhost:8096/System/Ping"]
      interval: 30s
      timeout: 10s
      retries: 3

  sidecar:
    image: ghcr.io/flaksp/anime365-sidecar:latest
    container_name: sidecar
    restart: unless-stopped
    pull_policy: weekly
    volumes:
      - ./emby/media/anime365:/mnt/anime365
    user: "1000:1000"
    environment:
      SIDECAR_ANIME365_BASE_URL: https://smotret-anime.app
      SIDECAR_ANIME365_ACCESS_TOKEN: your_anime365_access_token
      SIDECAR_EMBY_API_KEY: d505e9041faf4447935aedd336224b05
      SIDECAR_EMBY_BASE_URL: http://emby:8096/emby
      SIDECAR_EMBY_LIBRARY_ID: 3
      SIDECAR_EMBY_USER_ID: 9283b8ae8bee4ccba61174e310ff0ab1
      SIDECAR_LIBRARY_DIRECTORY: /mnt/anime365
    depends_on:
      emby:
        condition: service_healthy
```

### Первоначальный запуск

Создайте каталоги и запустите только медиасервер:

```sh
mkdir -p emby/config emby/media/anime365
docker compose up -d emby
```

Emby использует UID/GID из переменных `UID`, `GID` и `GIDLIST`, сайдкар — из поля `user`. В примере везде указано `1000:1000`. Если ваши идентификаторы другие, замените соответствующие значения в обоих сервисах. Узнать UID и GID своего пользователя можно командами `id -u` и `id -g`. Каталоги должны быть доступны выбранным пользователям для чтения и записи.

1. Откройте `http://localhost:8096` на компьютере с Docker или `http://<адрес-сервера>:8096` с другого устройства. Пройдите мастер настройки и создайте пользователя для просмотра.
2. Создайте медиатеку «Anime 365» с типом «ТВ-шоу» и каталогом `/mnt/anime365`. В настройках медиатеки отключите все флажки и переключатели, кроме «Включить отслеживание в реальном времени» и «Эпизод отборщики рисунков» (Image Capture).
3. Получите API-ключ и идентификаторы по инструкции ниже. Подставьте их в `SIDECAR_EMBY_API_KEY`, `SIDECAR_EMBY_LIBRARY_ID` и `SIDECAR_EMBY_USER_ID` в `compose.yaml`.
4. Получите [токен Anime 365](Переменные-окружения#sidecar_anime365_access_token) и укажите его в `SIDECAR_ANIME365_ACCESS_TOKEN`. Сохраните файл и запустите сайдкар:

```sh
docker compose up -d sidecar
docker compose logs -f sidecar
```

Emby выбирается по умолчанию. Переменные `SIDECAR_JELLYFIN_*` для этого экземпляра задавать нельзя. Не добавляйте настройки другого медиасервера в конфигурацию этого экземпляра.

Вместо тега `latest` для образа сайдкара можно использовать конкретную версию из раздела [Packages](https://github.com/users/flaksp/packages?repo_name=anime365-sidecar). Тег `beta` собирается после каждого пуша в `main` и менее стабилен.

## Ключ API и идентификаторы

### `SIDECAR_EMBY_API_KEY`

В панели управления Emby откройте «Advanced» → «API Keys» → «New API Key» и создайте ключ, например «Anime 365 Sidecar».

### `SIDECAR_EMBY_LIBRARY_ID`

Откройте созданную медиатеку Emby. В адресе вида `http://localhost:8096/web/index.html#!/tv?serverId=...&parentId=3` значение `parentId` — идентификатор медиатеки. В этом примере укажите `3`.

### `SIDECAR_EMBY_USER_ID`

В панели управления Emby откройте «Users» и выберите нужного пользователя. Скопируйте его идентификатор из адресной строки. Данные этого пользователя используются для синхронизации просмотров с Anime 365 и определения времени последнего воспроизведения при очистке.

## Другие способы запуска и дополнительные настройки

На странице [Releases](https://github.com/flaksp/anime365-sidecar/releases) доступны исполняемые файлы для разных операционных систем. Сайдкар можно запускать напрямую или через другой менеджер служб, передав те же переменные окружения. Также поддерживается файл `.env` в рабочем каталоге приложения.

Все параметры, включая необязательные настройки загрузки, очистки и уведомлений, описаны на странице [Переменные окружения](Переменные-окружения). Публичный адрес для ссылок в Telegram может отличаться от внутреннего адреса медиасервера в Docker.

## Ограничения и хранение состояния

Состояние загрузок Emby хранится в `manifest.json` в каталоге медиафайлов.

Переключение существующей библиотеки между Emby и Jellyfin не поддерживается. Форматы манифестов несовместимы; при обнаружении чужого манифеста запуск прерывается. Для другого медиасервера нужен независимый экземпляр с собственным каталогом и медиатекой. Не изменяйте вручную имена и расположение загруженных файлов, на которые опирается сайдкар.
