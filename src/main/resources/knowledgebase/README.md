# offer

[![pipeline status](https://gitlab.cdek.ru/expresscourier5/offer-group/offer/badges/master/pipeline.svg)](https://gitlab.cdek.ru/expresscourier5/offer-group/offer/-/commits/master)

## Общая информация

Оркестратор создания договора оферты

Представлен в виде модуля:

- [Оркестратор договора оферты](https://gitlab.cdek.ru/expresscourier5/offer-group/offer)

### Ссылки на документацию

- [Техническая документация](https://gitlab.cdek.ru/expresscourier5/offer-group/offer/-/tree/master/docs)
- [Backstage offer](https://backstage.cdek.ru/catalog/default/component/offer)
- [Swagger API dev2](http://dev2.offer.service.cdek.tech:27500/swagger-ui.html)
- [APICURIO API prod](http://apicurio.production.k8s-local.cdek.ru/ui/artifacts/offer/OpenAPI/versions/latest)
- [Инструкция по конфигу](https://gitlab.cdek.ru/expresscourier5/offer-group/offer/-/blob/master/docs/development/%D0%BF%D1%80%D0%BE%20%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D1%83/configuration_instruction.adoc)

### Ссылки на дашборды

- [Grafana(Metrics)](https://grafana.cdek.ru/d/c7fdf733-48ed-41e9-8e86-8ebeced05530/offer-k8s)
- [Consul(Deployment information)](http://consul.service.cdek.tech:8500/ui/atlas-nsk/services/offer/instances)
- [Opensearch(Logs)](https://opensearch.cdek.ru/app/discover#/view/b4a79130-d54e-11ee-94ae-d9b3cecd2773)
- [Jaeger(Tracing)](https://jaeger.k8s-local.cdek.ru/)
- [Sonar(Qaulity gate)](https://sonarqube.cdek.ru/dashboard?id=com.cdek%3Aoffer)
- [Artifactory(Repository)](https://repo.cdek.ru/ui/repos/tree/General/cdek-releases/com/cdek/offer)
- [Srping Boot Admin](http://cdek-spring-boot-admin.production.k8s-local.cdek.ru/login)

## Локальный запуск

### Настройка IDE

В Run/Debug configurations нужно указать переменную среды:
**VM options**:`-Dstage=dev2`.

В проекте используется Lombok. Поэтому нужно установить плагин и выбрать чек-бокс enable annotation
processing [в настройках IDE.](https://www.jetbrains.com/help/idea/annotation-processors-support.html#d2662aa3)

### Настройка локального окружения для k8s

Для локальной разработки с использованием k8s потребуется установить Minikube - кластер из одного пода, где будет
запускаться приложение.

Также потребуется установить Skaffold для автоматизации сборки образа и его деплоя в Minikube.

Для локальной отладки можно использовать плагин Cloud code для IntelliJ IDEA.

При локальном запуске в minikube вместо `config/application.properties` используется конфигурационный
файл `k8s/deployment.yaml`. Для сборки используется `skaffold.yaml`.

[Подробная инструкция по настройке окружения](https://confluence.cdek.ru/pages/viewpage.action?pageId=44799971)

## Техническая документация

### Отображение

Для рендеринга aDoc в IDEA можно установить плагин [AsciiDoc](https://plugins.jetbrains.com/plugin/7391-asciidoc) и
расширение Kroki для рендеринга PlantUML (в настройках AsciiDoc, либо во всплывающем окне при открытии файла с
диаграммой)

Также потребуется установить [graphviz](https://plantuml.com/ru/graphviz-dot). Команда для установки в Ubuntu:

```shell
sudo apt install graphviz
```

### Автогенерация документации по API

Для агрегирования информации об API развёрнут сервис [APICURIO](https://confluence.cdek.ru/pages/viewpage.action?pageId=107252318) в который документация прогружается автоматически при прохождении пайплайнов в gitLab.
При этом сама документация генерируется локально запуском verify с профилем doc
```shell
./mvnw clean verify -Pdev -Pdoc -Dstage=dev2 -DskipTests
```
По завершении генерации, в директориях docs/http-api, docs/async-api обновятся файлы, которые останется добавить в коммит.

### Ссылки на информацию о документации

* [Техническая документация СДЭК](https://confluence.cdek.ru/pages/viewpage.action?pageId=91561496)
* [Техническая документация в трайбе Коммерции](https://docs.google.com/document/d/1_R5iokT5K5Vc_hwbbXGCY1zWeCpT-Mpe7VzeODCSQWk)
* [Синтаксис PlantUML](https://plantuml.com/ru/guide)

## Контакты

[Наш канал в Mattermost](https://talk.cdek.ru/cdek/channels/contract_team)