<h1 align="center">Let's write the first test script in COTT 🚀 </h1>
<h3 align="center">Automation is easy</h3>

On this page, we'll take a look at how easy it is:


- ⚙️ Set up a global configuration file
- ▶️ Run scripts
- 🔧 Create the first UI script
- ⛏ Create an API script
- 🛠 Create merge script
- 🔍 View script logs


> Recommended development environment for COTT - IntelliJ IDEA


***
#  Set up a global configuration file

Шаг 1:

* Указать дефолтный путь к XSD - схеме используя тег <globalTestConfiguration>


![global_config.png](https://github.com/Gibiscus/wiki/blob/main/global_config.png)


Шаг:2

* Раскрыть тег:

```xml
 <stopScenarioOnFailure>false</stopScenarioOnFailure> - для управление ScenarioRunner при exception
```

`true` ( при запуске нескольких или одного тестового сценария, и обнаружении exception в одном из, - стартер будет остановлен, с выводом ошибки, в конкретном сценарии, и на конкретном шаге )

`false` ( при запуске нескольких или одного тестового сценария, и обнаружении exception, стартер не будет остановлен, все сценарии и шаги будут выполняться до завершения работы стартера, с дальнейшим выводом exception для всех сценариев которые были пройдены, и получили exception.
***





# Create UI test-script



## Run UI script





# Create REST - API script





## Run REST script




# Mixed test (UI/REST)

 