# Mobile Testing 

## Android local testing

With easy setup and connection, you can use mobile testing using emulators or a mobile browser:

* You also have the option to run mobile tests using Appium server and Android Studio.
* Convenient separation between app testing and mobile browser testing using an emulator . 
* Clearly adding information about devices in the global configuration. using settings global config file.
* Multiple tags can be used in one test script
* Using different android emulators in Android Studio
* Easy setup and use of appium settings
* Using multiple emulators in one test case when using `global-config-file`

***

### Native Configuration


> *  NATIVE config


* Open `<native>` tag to configure mobile application

`<native>` is intended to set configurations of the mobile application part

When this tag is opened, a list of internal mobile application tags appears that must be filled in, to set the configuration.
Tags inside mobile application:

```xml
<appiumServerUrl>
<deviceSettings>
<takeScreenshots>
<elementAutowait>
<devices>
<device>
<udid>
<deviceName>
<appPackage>
<appActivity>
```

***

* Ability to run different applications on any emulators

* It is possible to create several devices in the global config file

 ```xml
 <native enabled="true">
        <appiumServerUrl>http://127.0.0.1:4723/wd/hub</appiumServerUrl>
        <deviceSettings>
            <takeScreenshots enable="true"/>
            <elementAutowait seconds="300"/>
            <devices>
                <device platformName="android" enabled="true">
                    <udid>emulator-5554</udid>
                    <deviceName>Pixel 5 API 30</deviceName>
                    <appPackage>com.todoist</appPackage>
                    <appActivity>com.todoist.alias.HomeActivityDefault</appActivity>
                </device>
            </devices>
        </deviceSettings>
    </native>
 ```

 > * `<native enabled="true/false“>`- add the ability to turn on/off all native configurations in general

 > * `<appiumServerUrl>`- path to the port where your Appium server is running

 **DEVICE tag where you specify your emulator/real device information:**
 
 > * `<device platformName` - gives you ability to choose android device

 > * `enable` -  ability to turn on/off your device

 > * `udid` - unique identifier of your device, you can get it in terminal

 > * `deviceName` - the name of your device, can see it in Android studio or get from terminal

  **App you can write here path to your app and Appium will install it for you on current device**

 > * `appPackage` - We use for application todoist **com.todoist** and you can use another application

 > * `appActivity` - We use for application **com.todoist.alias.HomeActivityDefault** and you can use another application

***

The `NATIVE` tag are the main interpreter containing the set of all tags for interacting with the user interface, which will be described below. You can use third-party link navigation.

Tag's usage example:

An example of using the tag:

```xml

<native comment="Start running tests in mobile app">

        <wait comment="wait 5 sec"
              time="5"/>

        <click comment="Click 'Continue with email' the page"
               locatorId="native.chooseContinue"/>

</native>

```

***


 **NATIVE TAG'S**

>* input
>* click
>* assert 
>* wait  
>* clear 
>* image   
>* dragAndDrop
>* refresh
>* scrollTo
>* swipe
>* webView
>* navigate


```xml
 <input>
```


 A tag that executes a command to enter a value in the selected field



```xml
 <input comment="Input first name" 
     `locatorId="native.firstName" 
 value="Name"/>`   -  в value -  in value there is the value of entering 'Name'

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
   locatorId="updateClear.name"/> 
```


***

```xml
  <image>
```

A tag that allows you to take screenshots full screen
> compareWithFullScreen ,
```xml
        <image comment="Add screenshot" file="page.png" highlightDifference="true">
            <compareWithFullScreen/>
        </image>
```

Also, using the tag, you can check the display of the image of some element 
> compareWith locator="image.picture" ,
```xml
        <image comment="Compare image" file="picture.png" highlightDifference="true">
            <compareWith locator="image.picture"/>
        </image>
```

***

```xml
<assert>

```
A tag that allows you to check whether the data is entered or the element is displayed on the page


> content  The `id` locator is used or `xpath`
```xml

 <content>com.todoist:id/view_option_description</content> 

```

```xml

<assert comment="Assert plus element"
                locatorId="nativeAssert.assertOptions" attribute="resource-id">
            <content>com.todoist:id/view_option_description</content>
        </assert>
```

***


We use `W3C` setting for these tags, at the moment it only supports for linux android 11 and 12 in the emulator:

> * dragAndDrop
> * scrollTo
> * scroll
> * swipe
> * refresh



```xml
<dranAndDrop>

```
A tag that allows you to check by clicking on an object and dragging it to another location


```xml

<dragAndDrop comment="Drag and drop action"
                     fromLocatorId="nativeDrag.dragFirst"
                     toLocatorId="nativeDrag.dropSecond"/>

```
***


```xml
<scrollTo>

```
A tag that allows you to check if you scroll to the selected object locator


```xml

<scrollTo comment="Scroll the element"
                  locatorId="nativeScroll.data"/>

```

***

```xml
<scroll>

```

***

A tag that allows you to check whether the page is scrolled by the specified parameter with the selected locator


```xml

<scroll comment="Scroll the element"
                type="page" value="50"
                locator="nativeScroll.scroll"/>

```

***


```xml
<swipe>

```
A tag that allows you to check whether the device swipe left or right


```xml

<swipe comment="Swipe on the left"
               direction="left"/>

```

***

```xml
<refresh>
```

The tag that allows you to refresh the page

```xml

<refresh comment="Refresh the page"/>

        <wait comment="wait 5 second" time="5"/>
```
***

```xml
<webView>
```

A tag that allows data to be changed in another open window, inside the tag hybred app, you can use tags that are used in the mobile browser and on the web.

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
>* closeTab
>* repeat
>* hovers
>* image
>* switchToFrame
>* hotKey

```xml
<webView comment="Open webView the page">
            
            <input comment="Input 'test' name"
                   locatorId="webView.txt"
                   value="test"/>

        </webView>

```

***

```xml
<navigate>
```

A tag that allows you to interact with default buttons on android

>* back
>* home
>* overview

```xml
<navigate comment="Use navigate button home"
                  destination="home"/>
```



***


Before describing the `native` related tags, it is necessary to know how to create a locator and connect it to a scenario

Available types of locators:

* id
* xpath


To create locators you need:

* To create a file with the name of the page or component (e.g:native.xml)
* Inside native.xml open `<locators>` tag
* To give a unique name to the locator’s element
* To set a type of the locator ( id, xpath)
* Place content in the selected locator


Structure of the tag:

```xml

<locator locatorId="native">   - a unique name of the locator
      <id>com.google:id/btn_welcome_email)</id>   - selected value of interaction
 </locator>
```

Do you wonder how there is a connection between the locator and tags?

Let's demonstrate the locator connection using the tag <clear>

The tag that executes the ‘click’ command on the selected page element

```xml

     <click comment = "Clear 'login' the application"  - a comment of the action performed
        locatorId="locators.native"/>  - path to desired element

```

> After the element `locatorId= ""` - we’re paving the way to the locator we need



***


***

 

 
### Run native test

**Install Android Studio**
  > 1. Install Android studio 
     https://developer.android.com/studio
   or download Xcode from AppStore)


 * Сreate the emulator in Android Studio, choose emulator, example Pixel 6

***

 ![androidStudio.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/androidStudio.png)



 * Next step need choose Android Version

***

 ![androidStudio1.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/androidStudio1.png)



 * Choose name emulator and click finish

***

 ![androidStudio2.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/androidStudio2.png)

 
 * After these steps, you will see an emulator with the name you chose
 * We launch the emulator and download the application from the Play Market or download it from third-party resources

***

 ![emulators.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/emulators.png)



 * Run the downloaded application and open Logсat

 * Clear logs on the left

 * Enter the command in the search engine **.*android.intent.action.MAIN.***

 * Find in the logs the value **cmp=com** We need this value in the config file 

***
 
 ![itentAction.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/itentAction.png)

 **Install Appium server** 

  2. Install the Appium server:  https://github.com/appium/appium-desktop/releases/tag/v1.22.3-4  you can choose the version for Mac OS Windows and Linux

  * Here you can select any host or port connection

  * Pave the path to the SDK folder

  * Choose the `chromeDriver` that suits you in the emulator

  * We use the default value host:0.0.0.0
  The default port is 4723, but you can choose another port that is convenient for you
  Need to go to change configuration

***

![appiumSettings.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/appiumSettings.png)

* Specify the path Android_Home, we need the final path / home / admin / Android / SDK

* This folder can be found after installing Android Studio

* Click after adding the path Save and Restart

***

![home.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/home.png)

***

**If there is a driver error when launching the emulator for a mobile browser, the following will help you**

* You need to go to the site  https://chromedriver.chromium.org/downloads and download your version of your chrome driver in the emulator

* The downloaded chrome driver needs to be thrown into this path 

 `/home/admin/node_modules/appium/node_modules/appium-chromedriver/chromedriver/linux/chromedriver_linux64_v74.0.3729` 

***

![byPath.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/byPath.png)

* Now save your changes `Save As Preset` and your saved config will show up in `Preset`

***

![presets.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/presets.png)

***

 * After this step we need to download Appium server

***

 ![AppuimStart.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/AppuimStart.png)

***

## Scenario for native tag

 * The structure of the script file is very simple, the same as a WEB or API test
 * All you need to do is open the `native` tag and you can start writing
 * Convenient selection of tags for application testing
 * Testing any android applications of your choice
 * Easy connection through the global config file

Step:1

> * Create a folder with the name of the test scenario inside the `scenarios` folder

> * Create a file `scenario.xml` inside of the folder

![nativeFolder.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/nativeFolder.png)


***

Step:2

> * Open `locators` folder

> * Create a file called `native` page in the format: `registration.xml`

> * Inside the created file - open the `<page>` tag - fill in the data

 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖


![nativeLocators.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/nativeLocators.png)

 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

> *  Open the tag `<locators>` 

> *  Create the necessary number of locators 


***


Step:3

> * Open the created file `scenario.xml`

> * Open `<scenario>` tag

> * Populate the list of dropdown tags


![native.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/native.png)



```xml
 <description>
```
*  A description of the tested scenario

 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

```xml
<name>
```

* A name of the tested scenario

 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖


```xml
<tags>
```

* Setting the tag written in `global-config-file.xml` ( _To run the scenario by tags_ )



 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

⤵️⤵️⤵️



> * Open up `native` tag in `scenario.xml` and start writing your tested scenario


![nativeScenario.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/nativeScenario.png)



***
  
 **How use uiautomatorviewer**

 * To interact, you will need to run the file `uiautomatorviewer`
 * The file path is in the Android folder `/home/admin/Android/Sdk/tools/bin`
 * For linux users, you need to enable the feature in order for it to run as an application

 ![linuxUser.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/linuxUser.png)

***

 Thanks to `uiautomatorviewer` you can select locators by simply clicking on one of the elements, you can also:

 * 📂You сan upload saved screenshots from folder.
 * 📲You can take a screenshot of the screen, provided that Android Studio is running.
 * 🗂You can save screenshots in folders

 After launching the emulator and application the Android Studio in `uiautomatorviewer` need to take a screenshot of the device

 ![avtomatorUI.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/avtomatorUI.png)
 
 **After taking a screenshot of the screen, you have the opportunity to select locators**


 * For `<id>` locator select `resource-id` just need to copy and paste it into the locator


 ![recourseID.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/recourseID.png)

 * Example of using resource `<id>` locator:

 ```xml
     <locator locatorId="name">
          <id>com.todoist:id/fab</id>
     </locator>

 ```

 * It is also possible to use `<xpath>` this locator is divided into two types:
 
 1. Using `//` with `class` with `[@content-desc='name']`.

  ```xml
    <locator locatorId="name">
         <xpath>//android.widget.nameClass[@content-desc='name']</xpath>
    </locator>

  ```
 ![classWithContentDesc.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/classWithContentDesc.png)

 2. Using `//` with `class` with `[@text='name']`.

  ```xml
    <locator locatorId="name">
         <xpath>//android.widget.nameClass[@text='name']</xpath>
    </locator>
  ```
 ![textWithClass.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/textWithClass.png)


* An example test case can be viewed on our YouTube channel.

⤵️

[![Typing SVG](https://readme-typing-svg.herokuapp.com?color=%2336BCF7&lines=<navigate+to+YouTube+channel/>)](https://www.youtube.com/watch?v=kQzk40y7mrs)

⤴️

***

### mobileBrowser Configuration


> *  MOBILEBROWSER config


`<mobileBrowser>` is intended to set configurations of the mobile browser part

When this tag is opened, a list of internal mobile Browser tags appears that must be filled in, to set the configuration.
Tags inside mobile browser:

```xml
<baseUrl>
<appiumServerUrl>
<deviceSettings>
<takeScreenshots>
<elementAutowait>
<devices>
<device>
<udid>
<deviceName>
```

***

* Ability to run different applications on any emulators

* It is possible to create several devices in the global config file

 ```xml
<mobilebrowser enabled="true">
        <baseUrl>http://10.0.2.2:4000</baseUrl>
        <deviceSettings>
            <takeScreenshots enable="false"/>
            <elementAutowait seconds="300"/>
            <devices>
                <device platformName="android" enabled="true">
                    <udid>emulator-5554</udid>
                    <deviceName>Pixel 5 API 29</deviceName>
                </device>
            </devices>
        </deviceSettings>
    </mobilebrowser>
 ```

 > * `<mobilebrowser enabled="true/false“>`- add the ability to turn on/off all native configurations in general

 > * `<baseUrl>`- specify the path to your local port

 **DEVICE tag where you specify your emulator/real device information:**
 
 > * `<device platformName` - gives you ability to choose android device

 > * `enable` -  ability to turn on/off your device

 > * `udid` - unique identifier of your device, you can get it in terminal

 > * `deviceName` - the name of your device, can see it in Android studio or get from terminal

***

mobileBrowser

Before describing the `mobileBrowser` related tags, it is necessary to know how to create a locator and connect it to a scenario

Available types of locators:

* id
* xpath


To create locators you need:

* To create a file with the name of the page or component (e.g:loginPages.xml)
* Inside mobileBrowser.xml open `<locators>` tag
* To give a unique name to the locator’s element
* To set a type of the locator ( id, xpath,)
* Place content in the selected locator


Structure of the tag:

```xml
<locator locatorId="mobileBrowser">   - a unique name of the locator
      <xpath>//android.widget.ImageView[@content-desc='More options']</xpath>   - selected value of interaction
 </locator>

```
Do you wonder how there is a connection between the locator and tags?

Let's demonstrate the locator connection using the tag <click>

The tag that executes the ‘click’ command on the selected page element

```xml

     <click comment = "Click on 'Login' button"  - a comment of the action performed
        locatorId="locators.mobileBrowser"/>  - path to desired element

```
> After the element `locatorId= ""` - we’re paving the way to the locator we need

We already know that all created locators are stored in a folder called: locators, respectively, we enter the name of the folder we need, and then use the unique name of the locator

In our case it is:

* mobileBrowser

This is exactly how we implement the interaction between the locator and tags.

Now let's learn more about all the tags that will help you test the software qualitatively.

***

`Tag's`


The mobileBrowser tag's are the main interpreter containing the set of all tags for interacting with the user interface, which will be described below. You can use third-party link navigation.

Tag's usage example:


An example of using the <mobileBrowser> tag:

```xml
 <mobileBrowser comment="Start web scripts">
        
        <wait comment="Wait for visualize a click"
              time="5" unit="seconds"/>
        
        <click comment="Log in email the mobile browser" 
               locatorId="mobileBrowser.email"/>

    </mobileBrowser>
```

***



 **mobileBrowser tag**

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
>* closeTab
>* repeat
>* hovers
>* image
>* switchToFrame
>* hotKey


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
A tag that allows you to navigate through WEB pages using a `URL`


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
           attribute="id">    - attribute choice ( type, autocomplete, name, placeholder )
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
    <scroll comment="Scroll Down" value="1024" direction="down" measure="pixel" type="page"/>

    <scroll comment="Scroll UP" value="976" direction="down" measure="pixel" type="page"/>
```


>Scroll Up or Down by `percent`
* value="" - has a maximum value of 100 (when scrolling as a percentage)

```xml
    <scroll comment="Scroll Down in percent" value="60" direction="down" measure="percent" type="page"/>

    <scroll comment="Scroll Up in percent" value="80" direction="up" measure="percent" type="page"/>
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
 <closeTab>
```

A tag that allows you to close the current browser tab

```xml
 <closeTab comment="Check if closing 'second tab' works correctly"/>
```



***

```xml
 <repeat>
```


A tag that allows you to repeat any action used in the tags above

> Used both inside and outside the `WEB` tag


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

```xml
  <image>
```

A tag that allows you to take screenshots full screen
> compareWithFullScreen ,
```xml
        <image comment="Add screenshot" file="page.png" highlightDifference="true">
            <compareWithFullScreen/>
        </image>
```

Also, using the tag, you can check the display of the image of some element 
> compareWith locator="image.picture" ,
```xml
        <image comment="Compare image" file="picture.png" highlightDifference="true">
            <compareWith locator="image.picture"/>
        </image>
```

***

```xml
<switchToFrame>
```
A tag that allows you to connect to an external API on the page

> switchToFrame - when a tag is open, the full global tag set can be used with `web tag's` 
* After closing the tag, you can continue to use locators inside the page

```xml

 <switchToFrame comment="Open api frame on the site"
                       locatorId="frame.page">

        <input comment="Add email the page"
               locatorId="frame.email"
               value="test@gmail.com"/>

               <clear comment="Clear email"
                      locatorId="frame.clear"
                      highlight="true"/>

                      <click comment="Click button"
                             locatorId="frame.button"/>

        </switchToFrame>

```

***

```xml
<hotKey>
```

A tag responsible for individual keys or their combinations that are on the keyboard

> hotKey - when a tag is open, the full global tag set can be used with `hotKey tag's` 
* After closing the tag, you can continue to use locators inside the page
* There is a division of tags without locators and with locators
> Tags are used with locators

* copy - Allows you to copy the selected item
* cut - Allows you to cut the selected element
* past - Allows you to insert the selected element
* highlight - Allows you to highlight the selected element

```xml
<hotKey comment="Paste the password">
            <paste comment="Paste the password"
                   locatorId="hotKey.password"/>
        </hotKey>
```

> and the same example without using a locator

* tab - Allows you to move to the next line
* space - Allows for a space on the current line
* backspace - Allows you to delete the current character on the page
* escape - Allows you to click on escape
* enter - Allows you to click on enter

```xml
 <hotKey comment="click enter">
            <enter comment="click enter"/>
        </hotKey>

```

***

### Run mobileBrowser test


With a tag `mobileBrowser` can connect directly to the mobile emulator and use tests in chrome, going to sites to test them.

* The structure of the script file is very simple, the same as a WEB or API test
* Connect any android emulator
* Using any version of chrome using `chromedriver`
* All you need to do is open the `mobileBrowser` tag in the `global-config` and you can start writing
* To run, only need to specify <baseUrl> and can move on to writing the test
* Using API, WEB and database validation in one scenario

Step:1

> * Create a folder with the name of the test scenario inside the `scenarios` folder

> * Create a file `scenario.xml` inside of the folder

![mobileBrowser.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/mobileBrowser.png)


***

Step:2

> * Open `locators` folder

> * Create a file called `mobileBrowser` page in the format: `registration.xml`

> * Inside the created file - open the `<page>` tag - fill in the data

 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖


![mobileBrowserLocator.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/mobileBrowserLocator.png)

 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

> *  Open the tag `<locators>` 

> *  Create the necessary number of locators 


***


Step:3

> * Open the created file `scenario.xml`

> * Open `<scenario>` tag

> * Populate the list of dropdown tags


![mobileBrowserScenario.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/mobileBrowserScenario.png)



```xml
 <description>
```
*  A description of the tested scenario

 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

```xml
<name>
```

* A name of the tested scenario

 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖


```xml
<tags>
```

* Setting the tag written in `global-config-file.xml` ( _To run the scenario by tags_ )



 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

⤵️⤵️⤵️



> * Open up `mobileBrowser` tag in `scenario.xml` and start writing your tested scenario


![mobileBrowserTags.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/mobileBrowserTags.png)




***


  * Set up your docker and specify your local connection settings: `10.0.2.2:yourHost`
  * Also in the settings you can specify a different port to run web and mobile tests

 ![dockerUrl.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/dockerUrl.png)

* After connecting, you will be able to access the site specified in your settings.
* Here you can use the set of locators from the regular web version
* Locators are used the same as in the `WEB` is the `id, class, xpath` 

![mobileConnect.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/mobileConnect.png)
 
* You can look at an example of our created test script

**Test video mobile browser**

⤵️

[![Typing SVG](https://readme-typing-svg.herokuapp.com?color=%2336BCF7&lines=<navigate+to+YouTube+channel/>)](https://www.youtube.com/watch?v=oW6sciYYAN4)

⤴️






## Android Remote testing
in progress

### In progress


## iOs local testing


### Native Configuration
### mobileBrowser Configuration



## iOs Remote testing
### In progress

























