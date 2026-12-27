# Java CI/CD Pipeline & Docker Image (Skillfactory)

Проект `string-helper` на Java 17 (Maven) с автоматической сборкой JAR-артефакта и публикацией многоэтапного Docker-образа в GitHub Container Registry (GHCR).

## Запуск опубликованного Docker-образа

Скачать образ из GHCR:
```bash
docker pull ghcr.io/mydeepfire/java-ci-homework:v1.0.0
```

Запустить контейнер:
```bash
docker run --rm ghcr.io/mydeepfire/java-ci-homework:v1.0.0
```

Ожидаемый вывод в консоли:
```text
Result: Skillfactory devops pipeline
```
