

# Scenario Collecting

* Каждый тестовый сценарий имеет свой статус, который обрабатывается при сборке, для запуска тестовых сценариев 

Статусы сценариев:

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

![activeFalseStatus.png](https://github.com/Gibiscus/wiki/blob/main/activeFalseStatus.png)

------------

```xml
<onlyThis="true">
```
* Статус активного сценария
* При статусе сценария `<onlyThis="true">` - будет запускаться только данный сценарий вне зависимости от активности других тестовых сценариев
* Имеется возможность назначать данный статус для нескольких тестовых сценариев, для выборочного запуска

![onlyStatus.png](https://github.com/Gibiscus/wiki/blob/main/onlyStatus.png)

------------

```xml
<variations="">
```

* Статус вариаций
* `<variations="">` - статус обозначающий что в данном сценарии используются csv - вариации 

> * Присваивается дополнительно к вышеперечисленным статусам:


![variations_status.png](https://github.com/Gibiscus/wiki/blob/main/variations_status.png)

------------






➖➖➖➖➖➖➖➖➖➖➖➖➖➖➖
* Описание работы :


При запуске тестовых сценариев в COTT - `Scenario Collector` собирает все тестовые сценарии находящиеся в рабочей директории и делает проверку на запуск























# Run scenario by `<tag>`

# Oauth2 Authentication

# Locators Plugin

# Comparison

# Logs

# Scenario failure 



