Welcome to the wiki wiki!


### Hi there 👋, my name is Arturs
#### I am GitHub Readme Generator's creator
![I am GitHub Readme Generator's creator](https://arturssmirnovs.github.io/github-profile-readme-generator/images/banner.png)

I made this project just for fun, it allows you to create nice and simple GitHub Readme files that you can copy/paste and use in your profile.

Skills: VUE JS / REACT / JS / HTML / CSS

- 🔭 I’m currently working on this page.df 
- 🌱 I’m currently learning f 
- 👯 I’m looking to collaborate on df 
- 🤔 I’m looking for help with df 
- 💬 Ask me about df 
- 📫 How to reach me: df 
- 😄 Pronouns: df 
- ⚡ Fun fact: df 







![GitHub stats](https://github-readme-stats.vercel.app/api?username=df&show_icons=true)  


![GitHub metrics](https://metrics.lecoq.io/df)  














![](https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Gibiscus&theme=solarized_dark)

![Jokes Card](https://readme-jokes.vercel.app/api)



Фреймворк End2End — идеальный инструмент для менее опытных тестировщиков, которые хотят перейти от ручного к автоматизированному тестированию.
 Они могут начать создавать автоматизированные тесты в течение нескольких дней без знания языка программирования. Для написания тестового сценария, вашему специалисту достаточно ознакомится со списком тегов (команд) - которые находятся под капотом нашего фреймворка. 
Для составления тестового сценария мы выбрали XML
Почему?
Язык не зависит от операционной системы и среды обработки. XML служит для представления неких данных в виде структуры, которую мы разработали для вас, чтобы ваши QA - специалисты писали скрипты которые будут понятны абсолютно всем членам вашей команды. 

Плюсы:

* Легкость чтения, подача в простой форме;
* Стандартный вид кодировки;
* Возможность обмена данными между любыми платформами;





Структура каждого < тега > - имеет однообразный стандарт написания, за счет которого и визуализируется восприятие тестового сценария. 
Также мы добавили обязательное поле описания к каждому шагу теста, чтобы поощрять не только разработку, но и поддержку теста. 
( ----- image ----- ) 

Встроенный и простой алгоритм тегов End2End framework
 - позволяет более опытным инженерам-тестировщикам вводить тестовый код и создавать абсолютно любые действия для качественного тестирования вашего ПО.


Use video instruction UI testing ( Write testing scripts ) + Run test


Как мы видим визуальная часть тестового сценария очень проста и читабельна, что позволяет без затруднения разобраться в структуре теста любому члену команды.







## Structure E2E


Для начала работы с E2E - testing tool вам необходимо создать директорию с ресурсами вашего проекта. В которой будут находится основные папки вашей директории и global-config - file с глобальными настройками конфигураций вашего проекта.
Так как E2E - требует наличие обязательных папок которые должны лежать в структуре ваших ресурсов. В данных папках  будут лежать данные для тестирования, и сами тестовые сценарии.



### Folder structure


Для этого структура ресурсов вашего проекта обязательно должна иметь такие папки как:


* `credentials` - Папка для хранения данных системных пользователей для авторизации в рамках тестового сценария
* `javascript` - ?
* `locators` - Папка в которой храняться локаторы - в структуре XML файлов (Элементы взаимодействия с UI )
* Внутри папки locators должны быть такие папки как:

   * `component` - Папка для хранения локаторов которые относятся к footer, header элементам страниц. (Рекомендуется разделять данные локаторы для структурированности и удобства использования)

   * `pages` - Папка в которой храняться локаторы конкретной страницы

_(В xml файл с локаторами, который находится в папке pages - имеется возможность вызывать нужный компонент footer и header с помощью тега <include>_






* patches - Папка для хранения данных для тестирования ( датасеты в формате SQL, CSV, Excel)  

* report  - Папка в которой будет генерироваться отчет о пройденных тестах

* scenarios - Папка в которой создаются и лежат тестовые сценарии проекта. Для еще большего удобства использования рекомендуется разделять ваши тестовые сценарии на папки Private & Public чтобы поддерживать структуру тестов. Внутри папки scenarios - вы можете сами создавать любую удобную для вас структуру папок.

* shell - Папка для хранения Shell - скриптов ?


* Variations - Папка в которой хранятся данные для тестирования в csv файлов (применимо для UI тестирования )






### Global config file structure


После создания системных папок, вам необходимо создать global-config.xml - file в котором будут находится основные настройки конфигураций вашего проекта.
Вы имеете возможность создавать несколько файлов конфигураций.У вас имеется возможность разделять environment тестирования
Например:
global-config-local.xml
global-config-dev.xml
global.config.jenkins.xml

global-config.xml - файл имеет в себе набор автоматизированных тегов - которых с легкостью выполнит вызов необходимой функции или метода который требуется выполнить для реализации используемых возможностей end2end 






Теги для составления `global-config.xml`:


`* <stopScenarioOnFailure> `
`* <filterTags>`
`* <ui>`
`* <integrations>`




`<stopScenarioOnFailure>`    - тег который контролирует прохождение ваших тестовых сценариев. 

Имеет флаг:

* true ( при запуске нескольких или одного тестового сценария, и обнаружении exception в одном из, - стартер будет остановлен, с выводом ошибки, в конкретном сценарии, и на конкретном шаге )

* false ( при запуске нескольких или одного тестового сценария, и обнаружении exception, стартер не будет остановлен, все сценарии и шаги будут выполняться до завершения работы стартера, с дальнейшим выводом exception для всех сценариев которые были пройдены, и получили exception.

```sh
 `   <http comment="Re-login to get a new JWT token" alias="SHOPIZER">`
        `<post url="/api/v1/customer/login">`
            `<response code="200" file="expected_28.json"/>`
            `<body>`
                `<from file="request_28.json"/>`
            `</body>`
        `</post>`
    `</http>`
```


- ✨Magic ✨


| Plugin | README |
| ------ | ------ |
| Dropbox | [plugins/dropbox/README.md][PlDb] |
| GitHub | [plugins/github/README.md][PlGh] |
| Google Drive | [plugins/googledrive/README.md][PlGd] |
| OneDrive | [plugins/onedrive/README.md][PlOd] |
| Medium | [plugins/medium/README.md][PlMe] |
| Google Analytics | [plugins/googleanalytics/README.md][PlGa] |


```sh
<karma test>
```



```sh
cd dillinger
```

```sh
cd
```


`${package.json.version}`


```sh
<youruser>
```

```sh
<546537576456>
```



```sh
<ui>
<tag>
<magrate>
<auth>
<click>
<input>
<assert>
<http>
```


```sh
"blue:color"
'blue'
"{
html}"
```


```sh
{
  "id": 2,
  "emailAddress": "vaishali.kanjariya@gmail.com",
  "billing": {
    "postalCode": "364240",
    "countryCode": null,
    "firstName": "vaishali",
    "lastName": "kanjariya",
    "bilstateOther": null,
    "company": "2018-12-12",
    "phone": "8888888888",
    "address": "123 street",
    "city": "Toronto",
    "stateProvince": null,
    "billingAddress": false,
    "latitude": null,
    "longitude": null,
    "zone": "QC",
    "country": "AL"
  },
  "delivery": {
    "postalCode": "364240",
    "countryCode": null,
    "firstName": "vaishali",
    "lastName": "kanjariya",
    "bilstateOther": null,
    "company": "2018-12-12",
    "phone": "8888888888",
    "address": "123 street",
    "city": "Toronto",
    "stateProvince": null,
    "billingAddress": false,
    "latitude": null,
    "longitude": null,
    "zone": "QC",
    "country": "AL"
  },
  "gender": null,
  "language": null,
  "firstName": "vaishali",
  "lastName": "kanjariya",
  "provider": null,
  "storeCode": null,
  "userName": "testuser",
  "rating": 0,
  "ratingCount": 0,
  "password": "Qwerty12@",
  "attributes": null,
  "groups": [
    {
      "name": ""
    }
  ]
}

```
```sh

> Note: `--capt-add=SYS-ADMIN` is required for PDF rendering.
```

> [!div class="op_single_selector"]
> - [Universal Windows](../articles/notification-hubs-windows-store-dotnet-get-started/)
> - [Windows Phone](../articles/notification-hubs-windows-phone-get-started/)
> - [iOS](../articles/notification-hubs-ios-get-started/)
> - [Android](../articles/notification-hubs-android-get-started/)
> - [Kindle](../articles/notification-hubs-kindle-get-started/)
> - [Baidu](../articles/notification-hubs-baidu-get-started/)
> - [Xamarin.iOS](../articles/partner-xamarin-notification-hubs-ios-get-started/)
> - [Xamarin.Android](../articles/partner-xamarin-notification-hubs-android-get-started/)





Hello Hello Hello Hello <sub>This is subscript!</sub>





|This is   |a simple   |table header|
|----------|-----------|------------|
|table     |data       |here        |
|it doesn't|actually   |have to line up nicely!|






<h1 align="center">Hi there, It's <a href="https://daniilshat.ru/" target="_blank">Open sourse</a> 
<img src="https://github.com/blackcater/blackcater/raw/main/images/Hi.gif" height="32"/></h1>
<h3 align="center"> IT news writer from Ukraine🇺🇦</h3>






😃






[![Typing SVG](https://readme-typing-svg.herokuapp.com?color=%2336BCF7&lines=<navigate+to+end2end+testing+tool)](https://github.com/Gibiscus/wiki/wiki/%23-About-end2end-testing-tool)

***

[![Typing SVG](https://readme-typing-svg.herokuapp.com?color=%2336BCF7&lines=Welcome+to+end2end+testing+tool)](https://git.io/typing-svg)











```json
{
  "Имя": "Robert",
  "фамилия": "Salles",
  "возраст": 25
}
```





<h1 align="center">Hi 👋, I'm end2nd tool</h1>
<h3 align="center">A passionate frontend developer from India</h3>

<h3 align="left">Connect with me:</h3>
<p align="left">
</p>

<h3 align="left">Languages and Tools:</h3>
<p align="left"> <a href="https://aws.amazon.com" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/amazonwebservices/amazonwebservices-original-wordmark.svg" alt="aws" width="40" height="40"/> </a> <a href="https://www.gnu.org/software/bash/" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/gnu_bash/gnu_bash-icon.svg" alt="bash" width="40" height="40"/> </a> <a href="https://www.docker.com/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original-wordmark.svg" alt="docker" width="40" height="40"/> </a> <a href="https://www.elastic.co" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/elastic/elastic-icon.svg" alt="elasticsearch" width="40" height="40"/> </a> <a href="https://git-scm.com/" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/git-scm/git-scm-icon.svg" alt="git" width="40" height="40"/> </a> <a href="https://grafana.com" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/grafana/grafana-icon.svg" alt="grafana" width="40" height="40"/> </a> <a href="https://www.java.com" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/java/java-original.svg" alt="java" width="40" height="40"/> </a> <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-original.svg" alt="javascript" width="40" height="40"/> </a> <a href="https://www.jenkins.io" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/jenkins/jenkins-icon.svg" alt="jenkins" width="40" height="40"/> </a> <a href="https://kafka.apache.org/" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/apache_kafka/apache_kafka-icon.svg" alt="kafka" width="40" height="40"/> </a> <a href="https://www.elastic.co/kibana" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/elasticco_kibana/elasticco_kibana-icon.svg" alt="kibana" width="40" height="40"/> </a> <a href="https://kubernetes.io" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/kubernetes/kubernetes-icon.svg" alt="kubernetes" width="40" height="40"/> </a> <a href="https://www.mongodb.com/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mongodb/mongodb-original-wordmark.svg" alt="mongodb" width="40" height="40"/> </a> <a href="https://www.mysql.com/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mysql/mysql-original-wordmark.svg" alt="mysql" width="40" height="40"/> </a> <a href="https://www.oracle.com/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/oracle/oracle-original.svg" alt="oracle" width="40" height="40"/> </a> <a href="https://www.postgresql.org" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original-wordmark.svg" alt="postgresql" width="40" height="40"/> </a> <a href="https://www.rabbitmq.com" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/rabbitmq/rabbitmq-icon.svg" alt="rabbitMQ" width="40" height="40"/> </a> <a href="https://reactjs.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original-wordmark.svg" alt="react" width="40" height="40"/> </a> <a href="https://redis.io" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/redis/redis-original-wordmark.svg" alt="redis" width="40" height="40"/> </a> <a href="https://www.selenium.dev" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/detain/svg-logos/780f25886640cef088af994181646db2f6b1a3f8/svg/selenium-logo.svg" alt="selenium" width="40" height="40"/> </a> <a href="https://spring.io/" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/springio/springio-icon.svg" alt="spring" width="40" height="40"/> </a> <a href="https://vuejs.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/vuejs/vuejs-original-wordmark.svg" alt="vuejs" width="40" height="40"/> </a> </p>


```json
   code for coloring
```
