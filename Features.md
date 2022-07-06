

# Scenario Collecting

* Каждый тестовый сценарий имеет свой статус, который обрабатывается при сборке, для запуска тестовых сценариев 

## Scenario statuses:

```xml
<active="true">
<active="false">
<onlyThis="true">
<variations="name">
```


***


```xml
<active="true">
```
* Статус активного сценария
* Каждый новый созданный тестовый сценарий по дефолту имеет статус `active=""true"`
* Не обязателен к проставлению

![activeTrue.png](https://github.com/Gibiscus/wiki/blob/main/activeTrue.png)

------------

```xml
<active="false">
```

* Статус неактивного сценария
*  Тестовый сценарий со статусом `<active="false">` - не будет запускаться при сборке

![activeFalse.png](https://github.com/Gibiscus/wiki/blob/main/activeFalse.png)

------------

```xml
<onlyThis="true">
```
* Статус активного сценария
* При статусе сценария `<onlyThis="true">` - будет запускаться только данный сценарий вне зависимости от активности других тестовых сценариев
* Имеется возможность назначать данный статус для нескольких тестовых сценариев, для выборочного запуска

![onlyThisTrue.png](https://github.com/Gibiscus/wiki/blob/main/onlyThisTrue.png)

------------

```xml
<variations="">
```

* Статус вариаций
* `<variations="">` - статус обозначающий что в данном сценарии используются csv - вариации 

> * Присваивается дополнительно к вышеперечисленным статусам:


![variations_status.png](https://github.com/Gibiscus/wiki/blob/main/variations_status.png)

------------




##  Work description


При запуске тестовых сценариев в COTT - `Scenario Collector` собирает все тестовые сценарии находящиеся в рабочей директории и делает проверку на статусы сценариев

Проверка на статус `onlyThis=""true`

> * При сборке тестовых сценариев к запуску, определив статус `onlyThis=""true` - Scenario Runner - запустит только те сценарии которые находятся в данном статусе, и проигнорирует запуск остальных активный сценариев в статусе `<active="true">`
> * `onlyThis=""true` - является самым независимым статусом сценария


➖➖➖➖➖➖➖➖➖➖

























# Run scenario by `<tag>`

# Oauth2 Authentication

# Locators Plugin

# Comparison

# Logs

# Scenario failure 



