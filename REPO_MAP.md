# SCRIM-ROOM — карта репозитория

Организатор приватных игр Wild Rift с Android-клиентом и сервером. Карта охватывает основные точки входа ветки `main`.

## Где искать по задаче

| Задача | С чего начать |
|---|---|
| Профиль и подключение к серверу | [ProfileValidator.kt](app/src/main/java/dev/lolokeksu/scrimroom/model/ProfileValidator.kt) → [RemoteClient.kt](app/src/main/java/dev/lolokeksu/scrimroom/data/RemoteClient.kt) → [RemoteClientIntegrationTest.kt](app/src/androidTest/java/dev/lolokeksu/scrimroom/RemoteClientIntegrationTest.kt) |
| Подбор команд и очередь | [MatchEngine.kt](app/src/main/java/dev/lolokeksu/scrimroom/match/MatchEngine.kt) → [QueueWatchService.kt](app/src/main/java/dev/lolokeksu/scrimroom/QueueWatchService.kt) → [core-tests/](core-tests) |
| Сервер и готовность к пилоту | [server/](server) → [RELEASE-RC.md](docs/RELEASE-RC.md) → [server-container.yml](.github/workflows/server-container.yml) |

## Дерево ключевых файлов

- [.github/workflows/](.github/workflows)
  - [server-container.yml](.github/workflows/server-container.yml)
- [app/src/](app/src)
  - [androidTest/java/dev/lolokeksu/scrimroom/RemoteClientIntegrationTest.kt](app/src/androidTest/java/dev/lolokeksu/scrimroom/RemoteClientIntegrationTest.kt)
  - [main/java/dev/lolokeksu/scrimroom/](app/src/main/java/dev/lolokeksu/scrimroom)
    - [data/RemoteClient.kt](app/src/main/java/dev/lolokeksu/scrimroom/data/RemoteClient.kt)
    - [match/MatchEngine.kt](app/src/main/java/dev/lolokeksu/scrimroom/match/MatchEngine.kt)
    - [model/ProfileValidator.kt](app/src/main/java/dev/lolokeksu/scrimroom/model/ProfileValidator.kt)
    - [QueueWatchService.kt](app/src/main/java/dev/lolokeksu/scrimroom/QueueWatchService.kt)
- [core-tests/](core-tests)
- [docs/RELEASE-RC.md](docs/RELEASE-RC.md)
- [README.md](README.md)
- [server/](server)

## Как продолжить работу

Чтобы посмотреть остальные отслеживаемые файлы выбранной части проекта, выполните из корня:

```sh
git ls-files -- app/src/main/java/dev/lolokeksu/scrimroom/model
```

Структура сверена с коммитом `0ef1131f5dec`. Чтобы найти добавленные, перенесённые и удалённые файлы после этой ревизии:

```sh
git diff --name-status --diff-filter=ADR -M 0ef1131f5dec HEAD
```

При переносе указанного файла или появлении нового основного модуля обновите его маршрут в карте вместе с изменением.
