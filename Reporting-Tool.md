<h1 align="center">Reporting Tool 📊 </h1>
<h3 align="center">System Stability Monitoring</h3>


Peculiarities:

* Convenient dashboard with graphs of the results of passing test scenarios
* Using the Reporting Tool locally and on the server
* Step-by-step analysis of each step of the test script
* Full stacktrace of each step
* Access to view screenshots of each step



***

```sh
'To see how the Reporting Tool works, click on the ticker'
```

⤵️

[![Typing SVG](https://readme-typing-svg.herokuapp.com?color=%2336BCF7&lines=<navigate+to+YouTube+channel/>)](https://youtu.be/qJ8di220Ytk)

⤴️


***


## Using the Reporting Tool locally and on the server

 COTT дает вам возможность просматривать статистику прохождения ваших тестовых сценариев:

* Локально
* На Сервере

Для настройки конфигураций Reporting Tool:
> * Сконфигурируйте `<report>` в global.config.file

------------

![reportConf.png](https://github.com/Gibiscus/wiki/blob/main/reportConf.png)


> * `<extentReports projectName=`""> - Указание имени проекта
> * `<htmlReportGenerator enable=""/>` - Включение/Выключение - локального `htmp` - репорта ( true | false )
> * `<klovServerReportGenerator enable="">` - Включение/Выключение - репорта на сервере ( true | false )
> * ` <mongoDB host="localhost" port="27017"/>` - передача вашего `host` и `port` для генерации репорта на сервере
> * `<klovServer url="http://localhost:1010"/> ` - указание `url` серввера


***


### Local report generation

1. Для запуска локального `html` -  репорта, убеддитесь что `<htmlReportGenerator enable="true"/>`
2. Запустите ваши тесовые сценарии
3. Откройте папку `report`
4. Откройте сгенерированный репорт в предложенном браузере: 

------------

![browserReport.png](https://github.com/Gibiscus/wiki/blob/main/browserReport.png)




* Dashboard `html` - Report 📈

------------

![htmlDashboard.png](https://github.com/Gibiscus/wiki/blob/main/htmlDashboard.png)


***

На странице дашборда имеется информация о:

* The report dashboard contains all the necessary information about the tests passed

> Количество запущенных тестов

> Время, дата запуска

> Результаты пройденных тестов

> Количество пройдены/не пройденных степов

> Log events

> Timeline

> Tags


***


* Detailed report Exception

> * Исключения по каждому степу тестового сценария

------------

![htmlStep.png](https://github.com/Gibiscus/wiki/blob/main/htmlStep.png)



***


***


*  Возможность детального просмотра каждого шага тестового сценария
*  Открытие скриншота каждого UI степа 

------------

![detailHtmlStep.png](https://github.com/Gibiscus/wiki/blob/main/detailHtmlStep.png)



***

***



***

### Report generation on the server

* > Для генерации репорта на сервере, у вас должен быть создан и сконфигурирован docer-compose-report.file


* Launching a report


1. Для запуска репорта на сервере -   убедитесь что ` <klovServerReportGenerator enable="true">`
2. Запустите ваш docker-compose-report.file
3. Перейдите на указанный `host` в global.config.file - внутри тега `<klovServer url="http://localhost:1010"/>`
4. Запустите тестовые сценарии


Dashboard Server Report

------------

![dashboardServerReport.png](https://github.com/Gibiscus/wiki/blob/main/dashboardServerReport.png)


***

На странице дашборда имеется информация о:

> Общем количестве запусков

> Результат последнего запуска

> Количество пройденных тестов

> Количество не пройденных тестов

> A general overview of your launches in the form of a graph

> Performance graph

> Возможность отсортировать все запуски

> Возможность поиска определенного тестового сцеенария




* Отображение всех запусков:


------------


![allRunServer.png](https://github.com/Gibiscus/wiki/blob/main/allRunServer.png)



***


* Возможность просмотра каждого шага тестового сценария

------------
![StepServerReport.png](https://github.com/Gibiscus/wiki/blob/main/StepServerReport.png)





***

* Детальное отображение с использованием функционала 'Comparison'

------------

![comparisonServer.png](https://github.com/Gibiscus/wiki/blob/main/comparisonServer.png) 





***

Возможность просмотра скриншота каждого `UI` степа

------------


![screenServerReport.png](https://github.com/Gibiscus/wiki/blob/main/screenServerReport.png)



***


* Full stackTrace

------------

![stackTraceServer.png](https://github.com/Gibiscus/wiki/blob/main/stackTraceServer.png)





***



