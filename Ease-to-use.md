
***

COTT is the perfect testing tool for less experienced testers who want to switch from manual to automated testing.
They can start creating automated tests within several days without knowing a programming language. To write a test scenario, a QA specialist just needs to get familiar with the list of tags (commands), which are under the hood of the framework.


We chose XML to form the test scenario


The language does not depend on the operating system and processing environment. XML serves to represent some data in the form of a structure, which we continue to develop for you, so that QA specialists could write scripts that will be understandable to all team members.
 

Advantages:
* Easy-to-read, simple form;
* Standard coding type;
* Ability to exchange data between any platforms;

The structure of each < tag > has a uniform writing standard, due to which the perception of the test scenario is visualized. 

We have also added a mandatory description field to each test step to encourage not only test development but also its maintenance.



***




# Structure COTT
To start working with COOT, you need to create a directory with your project's resources which will contain the main folders of your directory and `global-config` - file with global configuration settings for your project.
As COOT requires the presence of mandatory folders that must be in the structure of your resources, these folders will contain the data for testing, and the test scenarios themselves.



***


## `Folder structure`

```sh
'Mandatory folders':
```

|folderName   |Extension|
|----------|------------|
|credentials|JSON | 
|csv        |CSV | 
|excel      |EXCEL | 
|javascript |JS|
|locators   |XML|
|component  |XML|
|pages      |XML|
|patches    |SQL|
|report     |Reporting Toll |
|scenarios  |XML|
|shell      |sh|
|Variations |CSV|





***
```sh
'Purpose' ⤵️
```


* `credentials` - Folder for storing system user data for authorization within the test scenario 

```json
{
  "username": "Test",
  "password": "Qwerty12@"
}
```


***


* `javascript` - Folder to create and store javascript 

```javascript
var greeating = 'Hello, World';
console.log(greeating)
```

***



* `locators` - Folder where element locators are stored (For interaction with UI) 

* Inside of locators folder there should be such folders as:
* > `component` - a folder for storing locators that refers to the `footer`, `header` elements of the pages. (It is recommended to separate these locators for structuredness and ease of use)

* > `pages` - a folder in which the locators of a particular page are stored
* (In the xml file with locators, which is located in the pages folder, it is possible to request the desired footer and header component using the tag:
`<include>`


![component.png](https://github.com/Gibiscus/wiki/blob/main/component.png)

```xml
<locator locatorId="registerButton">
            <id>registerLink</id>
        </locator>
```


This way we will be able to pass locators that are in the component folder to the scenarios through the xml file pages



***


`patches` - Folder to store data for testing( datasets in the SQL format)  

```sql
INSERT INTO t_role (id, name, description, enabled)
VALUES (1, 'ADMIN', 'Owner company', true),
       (2, 'USER', 'Admin company', true),
       (3, 'SUPERUSER', 'Lawyer company', true);
```
***

`report`  - Folder where the test pass report will be generated

***

`scenarios` - Folder for creating and storing test scenarios

```xml
<scenario xmlns="http://www.knubisoft.com/e2e/testing/model/scenario">

    <overview>
        <description>Demonstration of the work of the 'assert' tag</description>
        <name>Assert</name>
    </overview>

    <tags>
        <tag>UI</tag>
    </tags>
```

***

`shell` - Folder for storing Shell - scripts


```sh
var="\"The content after crated a file.\""
echo "{ \"content\":" " $var }" > ./shell-1.json
rm -f ./shell-1.json
```

***

`Variations` - Folder in which a data set is created and stored for interacting with the UI 

***

***


## `Global config file structure`



`global-config.xml` - is a file which will contain the main configuration settings of your project
You have the ability to create multiple configuration files and divide the testing environment.


For example:
* `global-config-local.xml`
* `global-config-dev.xml`
* `global.config.jenkins.xml`

global-config.xml - is a XSD schema of which has an optional set of tags out-of-the-box, which extremely simplifies the settings configuration process.


The set of basic tags for configuration global.config.xml:

```xml
<stopScenarioOnFailure> 
<runScenariosByTag>
<ui>
<integrations>
```

***


`<stopScenarioOnFailure>` - is a tag that controls the passage of your test scenarios. 
 


```xml
<stopScenarioOnFailure>false</stopScenarioOnFailure>
```


Contains a flag:

`true` ( when running several or one test scenario, and detecting an exception in one of them, the starter will be stopped with an error output in a specific scenario and at a specific step )

`false` ( when running several or one test scenario, and detecting an exception in one of them, the starter will not be stopped, all scenarios and steps will be executed until the starter finishes, with a further output of an exception for all scenarios that have been passed and received an exception.


***


`<runScenariosByTag>` - allows you to be able to implement a global launch of test scenarios for a specific tag. It is designed to separate the launch of test scenarios.


* _Create your own `filterTag` for your convenience_

*  _ Set a unique tag for each scenario_


```xml
    <runScenariosByTag enable="true">
        <tag name="UI" enable="true"/>
        <tag name="API" enable="false"/>
    </runScenariosByTag>
```


When configuring `<runScenariosByTag>` - you have the ability to create your own set of tags and give them names that will be used to separate and run test scenarios by tag. 


***


`<ui>`  -  is intended to set configurations of the UI part

When this tag is opened, a list of internal UI tags appears that must be filled in, to set the configuration.
Tags inside UI:

```xml
<browserSettings>
<takeScreenshotOfEachUiCommand>
<webElementAutowait>
<browsers>
<chrome>
<opera>
<safari>
<edge>
<firefox>
<browserType>
<localBrowser>
<browserInDocker>
<<remoteBrowser>
<chromeOptionsArguments>
<capabilities>
<baseUrl>
```


> *  UI config


***


![config_ui 2 (1).gif](https://github.com/Gibiscus/wiki/blob/main/config_ui%202%20(1).gif)



***


`<integrations> ` - is made to set up integrations with API, Database




Inside of integration tag there is a set of integrations out-of-the-box:

```xml

<apis>
<clickhouse>
<dynamo>
<elasticsearch>
<kafka>
<mongo>
<mysql>
<oracle>
<postgres>
<rabbitmq>
<redis>
<s3>
<sendgrid>
<ses>
<sqs>
```


> *  integration config



***
![integration_conf.gif](https://github.com/Gibiscus/wiki/blob/main/integration_conf.gif)
***



When you select a specific tag, a list of parameters that must be filled in to implement integrations, will be revealed

By automating these tags, you can easily configure your global-config.xml – file by substituting the necessary values for a quick start with the project

After the installation is completed and the global-config.xml file is formed, you can start studying the tags used for testing and writing the first test scenario.





***


***


# `UI - Scripts`



## Locators


Before describing the `UI` related tags, it is necessary to know how to create a locator and connect it to a scenario


Available types of locators:

* id
* class
* xpath



To create locators you need:

* To create a file with the name of the page or component (e.g:loginPages.xml)
* Inside loginPages.xml open `<locators>` tag
* To give a unique name to the locator’s element
* To set a type of the locator ( id, xpath, class )
* Place content in the selected locator





Example ( быстрое видео создания локатора ) Animation






***


Structure of the tag:

```xml
<locator locatorId="firstName">   - a unique name of the locator
      <id>register_account_first-name_input</id>   - selected value of interaction
 </locator>
```

Do you wonder how there is a connection between the locator and tags?




Let's demonstrate the locator connection using the tag ```<click>```


 The tag that executes the ‘click’ command on the selected page element


```xml
     <click comment = "Click on 'Login' button"  - a comment of the action performed
        locatorId="locators.firstName"/>  - path to desired element
```



> After the element `locatorId= ""` - we’re paving the way to the locator we need

We already know that all created locators are stored in a folder called: locators, respectively, we enter the name of the folder we need, and then use the unique name of the locator

In our case it is: 
```sh
'firstName'
```
This is exactly how we implement the interaction between the locator and tags.

***



> Now let's learn more about all the tags that will help you test the software qualitatively.



## `Global tag`


The <ui> tag is the main interpreter, containing a set of all tags for interacting with the user interface, which will be described below.


An example of using the <ui> tag:


```xml
 <ui comment="Start UI scripts">

        <navigate command="to" comment="Go to base page"
                  path="/shop/"/>
        
        <wait comment="Wait for visualize a click"
              time="2" unit="seconds"/>
        
        <click comment="Click on the 'Shopizer' website link which opens in a new window" 
               locatorId="shopizer.webSiteShopizer"/>

    </ui>
```

***



### `UI tag's`:

>* click
>* input
>* dropDown
>* navigate
>* assert
>* scrollTo
>* scroll
>* javascript
>* include
>* wait
>* clear
>* closeSecondTab
>* repeat
>* hovers


***





```xml
 <input>
```


 A tag that executes a command to enter a value in the selected field



```xml
 <input comment="Input first name" 
     `locatorId="ownerRegistration.firstName" 
 value="Mario"/>`   -  в value -  in value there is the value of entering 'Mario'

```


Also, using the  `<input>` tag, we have the opportunity to insert an image file of the desired format (for example, add an account photo)

To implement this function, the desired image must be located in the same folder as your test scenario, for example, in a folder called _scenario_

```xml
<input comment="Add profile photo" 
     locatorId="userPhoto.addProfilePhotoButton" -  selected element of interaction
  value="file:Firmino.jpg"/>   -  Inside of `value` we’re indicating that we want to insert a file using `file:` , after that we enter the name of the file (which is located in the scenario folder)

i.e. Firmino.jpg.
```



***


```xml
 <DropDown>
```

Tag of interaction with `select` function

< This tag is used for `select` and `deselect` function, with the ability to interact with multiselect


1. Select One Value 

> Selects one value from the list

```xml
   <dropDown comment="Select 'Country'" locatorId="registration.country">
            <oneValue type="select" by="text" value="Spain"/>
        </dropDown>
```


2. deSelect One Values

> Drops one value from the list


```xml
   <dropDown comment="Deselect 'Country'" locatorId="registration.country">
            <oneValue type="deselect" by="text" value="Spain"/>
        </dropDown>
```

Параметр `by= ""` - parameter offers a choice of interaction:
* text
* value
* index



3. Deselect All Values

> Drops all values from the list

```xml
<dropDown comment="Deselect all values'" locatorId="registration.country">
            <allValues type="deselect"/>
        </dropDown>
```




***



```xml
<navigate>
```
A tag that allows you to navigate through UI pages using a `URL`


> To use, you only need to add the path to the desired page, as by default your base URL will be used, which is specified in the configuration settings.


It’s got 3 commands:

* to
* back
* reload


 1.NavigateTo

> Navigation to the page mentioned in path=""

```xml
 <navigate comment="Go to register account page" 
                  command="to" 
                  path="/registerAccount"/>  - path URL
```


2. NavigateBack

> Return to the previous page of the scenario

```xml
<navigate comment="Go to register account page"
                  command="back"/>
```


3. NavigateReload

> Reloading the current scenario page

```xml
<navigate comment="Go to register account page"
                  command="reload"/>
```



***

```xml
<assert>
```

The tag that allows you to confirm:

That the previous action led to the desired result

* Example:
> You used the `<navigateBack>` - tag to return to the previous page

To confirm the execution of this function, the `<assert>` tag is used


As a confirmation, you will need to create element’s `locatorId` of the needed page and forward it to the `<assert>` tag


```xml
 <assert comment="Verify that the transition to the previous page was successful" 
       locatorId="billing.billingPositiveAssert"  - the name of element locator of the needed page
           attribute="id">    - attribute choice ( id, class, xpath, html )
           <content>
                   register_profile-photo_input    - the element itself 
          </content>
  </assert>
```


***


```xml
<scrollTo>
```
A tag that allows you to scroll the page to a specific element



```xml
 <scrollTo comment="Scroll to element" 
                  locatorId="footer.registerButton"/>
```


***


```xml
<scroll>
```

> Scroll Up or Down by `pixel`
* value="" - takes default value in pixels

```xml
    <scroll comment="Scroll Down" value="1024" direction="down"/>

    <scroll comment="Scroll UP" value="976" direction="up"/>
```


>Scroll Up or Down by `percent`
* value="" - has a maximum value of 100 (when scrolling as a percentage)

```xml
    <scroll comment="Scroll Down in percent" value="60" measure="percent" direction="down"/>

    <scroll comment="Scroll Up in percent" value="80" measure="percent" direction="up"/>
```



***


```xml
<javascript>
```

The tag that calls the code that is in the folder 'javascript'

```xml
<javascript comment="Apply javascript function" file="function.js"/>
```




***





```xml
 <include>
```


 A tag that allows you to run a ‘scenario inside a scenario’ (often used to bundle different scenarios)


> Implemented by passing the path to the scenario, which is located in a specific folder


> The beginning of the path always starts with the `scenarios` folder, since all folders with created scenarios must be stored in this folder



```xml
 <include comment="Add scenario for login to the system"
       scenario="/nameOfScenarioFolderWithSlash"/> - a path to the scenario you need to launch
```





***


```xml
 <wait>
```


A tag that allows you to freeze the passage of the scenario to perform a certain function that requires a wait. Afterwards, the scenario will run at its normal pace



```xml
 <wait comment="Waiting for loading Dashboard page" 
      time="1" unit="seconds"/>  - There is a choice: `seconds` or `milliseconds`
```



***


```xml
 <clear>
```


 A tag that allows you to clear the entered data in the fields


```xml
 <clear comment="Clear name field"  
   locatorId="updateProfile.name"/> 
```


***


```xml
 <closeSecondTab>
```

A tag that allows you to close the current browser tab

```xml
 <closeSecondTab comment="Check if closing 'second tab' works correctly"/>
```



***

```xml
 <repeat>
```


A tag that allows you to repeat any action used in the tags above

> Used both inside and outside the `UI` tag


```xml
   <repeat comment="Repeat action" times="5">  - the number of repetitions 
          <click comment="Click on 'Send button'"
            locatorId="locator.clickButton"/>
  </repeat>`
```


***

```xml
 <hovers>
```

A tag that allows you expand the list `dropdown` which supports the function `hover` 
```xml
        <hovers comment="Open dropdown list with 'hover' function">
            <hover comment="Open drop down 'Novels' tab" locatorId="locator.novels"/>
        </hovers>
```



***


***

# `Variations`


Что такое ‘variations’ в COTT? 

CSV - файл, который содержит составленные QA - данные для тестирования


>Variations - выполняют важную роль в написании UI автоматизированных тестов.
Когда ваши QA - специалисты столкнутся с тестированием функциональности работы полей и селекторов, - с использованием ‘variations’ они смогут за короткое время подготовить необходимый набор данных, который будет находится в табличном виде внутри csv - файла, и с легкостью протестировать валидацию и основной функционал полей и селекторов.


* Variations — эффективны для проведения «Позитивного» и «Негативного» тестирование

* Данные очень часто упаковывают именно в таблицы, поэтому CSV-файлы очень просты и эффективны в использовании.


Пример использования:

У нас есть форма регистрации нового пользователя, которая состоит из полей:

* First name
* Last name
* EmailAddress
* Password
* Repat Password


> Структура данного csv - файла будет иметь уникальные имена полей, с перебором значений под каждое из них.


***


![variations.png](https://github.com/Gibiscus/wiki/blob/main/variations.png)



***



Когда мы свяжем наш `csv` - файл со сценарием, - сценарий запустится 5 раз подряд, так как в таблица состоит из 5 столбцов с разными данными внутри. Каждый запуск сценария будет выполнять перебор всех значений которые находятся в данной файле.

>Для того чтобы протестировать функционал и валидацию каждого поля вручную, понадобилось бы немало времени на составление тестовой документации и проведения мануального тестирования,
с помощью Variations - это займет намного меньше времени, а эффективность возрастет.


Составить такой csv - файл с данными для тестирования довольно просто, так как:

CSV-файл состоит из строк с данными и разделителей, которые обозначают границы столбцов.
В одном таком файле, позитивном или негативном QA - специалисты смогут перебрать все возможные наборы значений, который помогут эффективно протестировать данный функционал.


***

## `Use of variation`



To include variations in a script, add the value to the schema path 'variations="fileName"


***

![regfow.png](https://github.com/Gibiscus/wiki/blob/main/regfow.png)

> registerN - имя вызываемого `csv` файла


***


Пример использования `variations` в сценарии


```xml
 <input comment="Input first name"
    locatorId="registerAccount.firstName" 
     value="{{firstName}}"/>  в ‘value’ - использование variation


 <input comment="Input lastname" 
    locatorId="registerAccount.lastName"
     value="{{lastName}}"/>  - использование variations


 <input comment="Input email" 
    locatorId="registerAccount.emailAddress"
     value="{{emailAddress}}"/>   - использование variations


 <input comment="Input password" 
    locatorId="registerAccount.password"
     value="{{password}}"/>   - использование variations


 <input comment="Repeat password" 
    locatorId="registerAccount.repeatPassword"
     value="{{repPassword}}"/>   - использование variations
```



***

***



# Integrations tag's



###  `Database tag's`: 

>* Postgres 
>* Mongo 
>* Oracle
>* MySQL
>* Dynamo
>* ClickHouse 
>* Redis


```xml
<postgres>
```

Теги взаимодействия с базой данных:

```xml
   <postgres comment="Get all user's from system" alias="shopDb" file="expected_1">
        <query>SELECT * FROM t_user</query>
   </postgres>
```

***

```xml
<mongo>
```

```xml
  <mongo comment="Get all user's from system" alias="shopDb" file="expected_1">
      <query>SELECT * FROM t_user</query>
  </mongo>
```


***

```xml
<oracle>
```

```xml
   <oracle comment="Get all user's from system" alias="shopDb" file="expected_1">
      <query>SELECT * FROM t_user</query>
   </oracle>
```


***


```xml
<mysql>
```

```xml
   <mysql comment="Get all user's from system" alias="shopDb" file="expected_1">
       <query>SELECT * FROM t_user</query>
   </mysql>
```



***

```xml
<dynamo>
```

```xml
   <dynamo comment="Get all user's from system" alias="shopDb" file="expected_1">
       <query>SELECT * FROM t_user</query>
   </dynamo>
```


***

```xml
<clickhouse>
```

```xml
   <clickhouse comment="Get all user's from system" alias="shopDb" file="expected_1">
       <query>SELECT * FROM t_user</query>
   </clickhouse>
```


***

```xml
<redis>
```

```xml
   <redis comment="Get all user's from system" alias="shopDb" file="expected_1">
       <query></query>
   </redis>
```



***


### `Queue tag's`:

>* Rabbit
>* Kafka
>* SQS


```xml
<rabbit>
```
```xml
    <rabbit comment="Receive 2 times and send 1 time"
            alias="rabbit-one">
        <receive queue="queue">
            <file>expected_1.json</file>
        </receive>

        <receive queue="queue">
            <message>[]</message>
        </receive>

        <send routingKey="queue">
            <file>body_1.json</file>
        </send>
    </rabbit>
```


***


```xml
<kafka>
```


```xml
  <kafka comment="Receive then send and receive 2 time"
           alias="kafka-one">
        <send topic="queue2" correlationId="343gfrvs-dh4aakgksa-cgo60dmsw-sdf4gj62">
            <file>body_2.json</file>
        </send>

        <send topic="queue3" correlationId="dfskogdfa9sd-rekjdfnkv-sdfkjewnd8-erkfdn">
            <file>body_4.json</file>
        </send>

        <receive topic="queue2" timeoutMillis="1200">
            <value>
                [ {
                "key" : null,
                "value" : "{\n \"squadName\": \"Still rule cool\",\n \"homeTown\": \"Metro Tower\",\n \"formed\":
                2018,\n \"secretBase\": \"Rower\",\n \"active\": false\n}",
                "correlationId" : "343gfrvs-dh4aakgksa-cgo60dmsw-sdf4gj62",
                "headers" : { }
                } ]
            </value>
        </receive>
```

***


```xml
<sqs>
```

```xml

  <sqs comment="Compare message from empty queue with file content"
         alias="queue_one"
         queue="queue">
        <receive>expected_1.json</receive>
  </sqs>
```


***



### `Email Services`:

>* SES
>* Sendgrid


```xml
<ses>
```

```xml
   <ses comment="Sending a message to the email"
         alias="ses_one">
        <destination>example@gmail.com</destination>
        <source>examplehello@gmail.com</source>
        <message>
            <body>
                <html>Amazon SES test</html>
                <text>Hello World</text>
            </body>
            <subject>TITLE</subject>
        </message>
    </ses>
```

***


```xml
<sendgrid>
```

```xml
    <sendgrid comment="Sending a message to the email from file"
              alias="sendgrid_one">
        <post url="mail/send">
            <response code="202"/>
            <body>
                <from file="body1.json"/>
            </body>
        </post>
    </sendgrid>
```



***


### `Object storage`:

>* S3

```xml
<s3>
```


```xml

   <s3 comment="Upload json file to the bucket"
        alias="bucket"
        key="/com/tool/integration-testing/expected_2.json">
        <upload>expected_2.json</upload>
    </s3>

```

***


### `Search system`:

> * ElasticSearch


```xml
<elasticsearch>
```

```xml

    <elasticsearch comment="Execute elasticsearch commands - get list of indexes"
                   alias="elastic_one">
        <get url="/_cat/indices">
            <response file="expected_1.json">
                <header name="content-length" data="0"/>
            </response>
        </get>
    </elasticsearch>

```

***

***



# Multidatasets

> COOT - имеет возможность выполнять накатку данных в базу данных, используя такие расширения как:

Все тестовые данные хранятся в папке `Dataset`

>* `sql`
>* `csv`
>* `xlsx`
>* `partiql`
>* `bson`


## Migrations

### Migration tag's:

* `migrate`
* `csv`
* `excel`



```xml
<migrate>
```

> *  Тег `migrate` взаимодействует со всеми существующими реляционными базами данных

```xml
    <migrate comment="Add data for database" alias="mySql">
        <patches>dataset.sql</patches>
    </migrate>
```



***

```xml
<csv>
```

```xml
    <csv comment="Add CSV dataset to db" alias="postgres">
        <csvFile>datasetPostgres.csv</csvFile>
    </csv>
```



***


```xml
<excel>
```


````xml
<excel comment="Add data for database" alias="oracle">
    <excelFile>central.xlsx</excelFile>
</excel>
````



***

***


# `REST API - Scripts`

* `<var>`
* `<http>`
* `<auth>`




## `Var`




Переменная -  поименованная или адресуемая иным способом область памяти, которую можно использовать для доступа к данным.Переменная простыми словами — это хранилище данных. Сюда можно положить какое-то значение (например, число, строку или другой тип данных).
В переменных хранятся определенные данные, которые можно впоследствии использовать в программе.


Переменная гибка:

* в ней можно хранить информацию;
* можно из неё извлекать информацию, что не повлияет на значение самой переменной;
* в неё можно записать новые данные.


 > Для того, чтобы создать переменную, необходимо ее объявить (зарезервировать ячейку памяти под определенные данные)


### How to create a variable in COTT?


> * Предположим, в нашем тестовом сценарии имеется шаг `<postgres>` когда мы обращаемся в базу данных для того чтобы отобразить данные из определенной таблицы и вытащить токен авторизации.


```xml
  <postgres comment="Get token and user_id from t_one_time_token table" file="expected_7.json" alias="central">
        <query>SELECT token, user_id
            FROM t_user_one_time_token ORDER BY ID DESC LIMIT 1
        </query>
    </postgres>
```

> * После выполнения данного запроса мы получим actual_file_1.json c ответом базы, и перенесем его в expected_1json


Объявление переменной с излечением данных:

```xml
     <var comment="Created token var" name="TOKEN"> 
          <jpath>$.[0].content.[0].token</jpath> - внутренний тег с помощью которого мы извлекаем нужные нам данные из expected_file
     </var>
```

> * `name="TOKEN"` - Имя обьявленной переменной
`<jpath>$.[0].content.[0].token</jpath>` - способ извлечения данных из json (expected file)



 Пример передачи переменной в http - запросе


```xml
<http comment="Get user profile" alias="API">
        <get url="/api/v1/profile">
            <response code="200" file="expected_1.json"/>
            <header name="Authorization" data="Bearer {{TOKEN}}"/> - использование переменной
        </get>
   </http>
```




***





## Structure HTTP

Структура `HTTP` запроса имеет в себе все основные возможности инструментов для тестирования API.


HTTP в тестовом сценарии


```xml
  <http comment="Check the ability login system" alias="API">  - описание действия + alias API
      <post url="/api/v1/login"> - указание вида запроса + используемый эндпоинт
        <response code="200" file="expected_1.json"/>  - код ответа + ожидаемый результат
          <body> 
                  <from file="request_1.json"/> - передача request body
          </body>
       </post>
   </http>

   <var comment="Get JWT token from previous expected_file" - создание переменной
         name="profile"
         path="$.body.token"/>

   <http comment="Get user profile" alias="API">
        <get url="/api/v1/profile">
            <response code="200" file="expected_1.json"/>
            <header name="Authorization" data="Bearer {{profile}}"/> - использование переменной
        </get>
   </http>


```


 ### Methods:

*  GET
*  POST
*  PUT
*  PATCH
*  DELETE
*  OPTIONS
*  HEAD
*  TRACE


***

 ### Response code

* 1xx
* 2xx
* 3xx
* 4xx
* 5xx



***

 ### Request file

```json
{
  "attributes": [
    {
      "id": 4
    }
  ],
  "product": 1,
  "quantity": 1
}
```


***


### Expected Result


```json
{
  "body": null,
  "errors": {
    "code": [
      "Forbidden"
    ],
    "message": [
      "Access is denied"
    ]
  },
  "debugInfo": {
    "requestId": "p(any)",
    "stackTrace": null
  }
}
```


***

### Comparison


![actual.png](https://github.com/Gibiscus/wiki/blob/main/actual.png)




***

После выполнения каждого HTTP - запроса, comparison генерирует actual_file в котором содержится ответ API в json формате с кодом ответа и данными.


> `actual_file` - генерируется для того чтобы QA - специалист на лету понимал как система отреагировала на данную проверку. Если актуальный результат устраивает QA, то все данные из actual_file - тестировщик переносит в файл под названием expected_file ( который стоит в структуре http - запроса как ожидаемый результат проверки, для того чтобы данный тест проходил успешно.



HTTP - в COTT, дает возможность в считанные минуты провести смоук (и убедиться, что ничего важного не сломалось),проводить модульное и интеграционное тестирование,  выполнить одни и те же тесты с разнообразными наборами входных данных или быстро проделать какие-либо вспомогательные действия по созданию тестовых данных и ситуаций.


***


## `Create HTTP - scripts`

![gif.gif](https://github.com/Gibiscus/wiki/blob/main/gif.gif)















***







##  `Function authentication`



In progress









***

***
