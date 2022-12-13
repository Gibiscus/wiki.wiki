# Mobile Testing 

## Android local testing

### Native Configuration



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
> *  NATIVE config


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
* Ability to run different applications on any emulators

* It is possible to create several devices in the global config file

***



**`native tag's`**

>* input
>* click
>* assert 
>* wait  
>* clear 
>* image   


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

```xml
<native>
```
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
 
 > * `<device platformName` - gives you ability to choose android/iOS device

 > * `enable` -  ability to turn on/off your device

 > * `udid` - unique identifier of your device, you can get it in terminal

 > * `deviceName` - the name of your device, can see it in Android studio or get from terminal

  **App you can write here path to your app and Appium will install it for you on current device**

 > * `appPackage` - We use for application todoist **com.todoist** and you can use another application

 > * `appActivity` - We use for application **com.todoist.alias.HomeActivityDefault** and you can use another application

***


About: mobile settings

* You also have the opportunity to run mobile tests using Appium server and Android Studio or Xcode.
* Convenient separation between app testing and mobile browser testing using an emulator . 
* Clearly adding information about devices in the global configuration. using settings global config file.
* Multiple tags can be used in one test script
* Using different android emulators in Android Studio
* Easy setup and use of appium settings
* Using multiple emulators in one test case when using `global-config-file`

 **Install Android Studio**
  > 1. Install Android studio 
     https://developer.android.com/studio
   or download Xcode from AppStore)


 * Сreate the emulator in Android Studio, choose emulator, example Pixel 6

***

 ![firstAndroidStudio.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/firstAndroidStudio.png)



 * Next step need choose Android Version

***

 ![secondAndroidStudio.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/secondAndroidStudio.png)



 * Choose name emulator and click finish

***

 ![thirdAndroidStudio.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/thirdAndroidStudio.png)

 
 * After these steps, you will see an emulator with the name you chose
 * We launch the emulator and download the application from the Play Market or download it from third-party resources

***

 ![oneEmulator.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/oneEmulator.png)



 * Run the downloaded application and open Logсat

 * Clear logs on the left

 * Enter the command in the search engine **.*android.intent.action.MAIN.***

 * Find in the logs the value **cmp=com** We need this value in the config file 

***
 
 ![androidSettings.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/androidSettings.png)

 **Install Appium server** 

  2. Install the Appium server:  https://github.com/appium/appium-desktop/releases/tag/v1.22.3-4  you can choose the version for Mac OS Windows and Linux

  * Here you can select any host or port connection

  * Pave the path to the SDK folder

  * Choose the `chromeDriver` that suits you in the emulator

  * We use the default value host:0.0.0.0
  The default port is 4723, but you can choose another port that is convenient for you
  Need to go to change configuration

***

![appiumFirst.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/appiumFirst.png)

* Specify the path Android_Home, we need the final path / home / admin / Android / SDK

* This folder can be found after installing Android Studio

* Click after adding the path Save and Restart

***

![appiumSecond.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/appiumSecond.png)

***

**If there is a driver error when launching the emulator for a mobile browser, the following will help you**

* You need to go to the site  https://chromedriver.chromium.org/downloads and download your version of your chrome driver in the emulator

* The downloaded chrome driver needs to be thrown into this path 

 `/home/admin/node_modules/appium/node_modules/appium-chromedriver/chromedriver/linux/chromedriver_linux64_v74.0.3729` 

***

![path.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/path.png)

* Now save your changes `Save As Preset` and your saved config will show up in `Preset`

***

![savePreset.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/savePreset.png)

***

 * After this step we need to download Appium server

***

 ![serverLoading.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/serverLoading.png)


 
### Run native test

## Scenario for native tag

 * The structure of the script file is very simple, the same as a WEB or API test
 * All you need to do is open the `native` tag and you can start writing
 * Convenient selection of tags for application testing
 * Testing any android applications of your choice
 * Easy connection through the global config file
 * 

 ![scenarioNative.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/scenarioNative.png)
  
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

 ![deviceScreenshot.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/deviceScreenshot.png)
 
 **After taking a screenshot of the screen, you have the opportunity to select locators**


 * For `<id>` locator select `resource-id` just need to copy and paste it into the locator


 ![locatorId.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/locatorId.png)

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
 ![contentDesc.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/contentDesc.png)

 2. Using `//` with `class` with `[@text='name']`.

  ```xml
    <locator locatorId="name">
         <xpath>//android.widget.nameClass[@text='name']</xpath>
    </locator>
  ```
 ![xpathText.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/xpathText.png)


* An example test case can be viewed on our YouTube channel.

⤵️

[![Typing SVG](https://readme-typing-svg.herokuapp.com?color=%2336BCF7&lines=<navigate+to+YouTube+channel/>)](https://www.youtube.com/watch?v=kQzk40y7mrs)

⤴️

***

### mobileBrowser Configuration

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

* WEB
* native
* mobileBrowser

This is exactly how we implement the interaction between the locator and tags.

Now let's learn more about all the tags that will help you test the software qualitatively.

***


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

### Run mobileBrowser test


With a tag `mobileBrowser` can connect directly to the mobile emulator and use tests in chrome, going to sites to test them.

* The structure of the script file is very simple, the same as a WEB or API test
* Connect any android emulator
* Using any version of chrome using `chromedriver`
* All you need to do is open the `mobileBrowser` tag in the `global-config` and you can start writing
* To run, only need to specify <baseUrl> and can move on to writing the test
* Using API, WEB and database validation in one scenario

![mobileBrowser.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/mobileBrowser.png)


  * Set up your docker and specify your local connection settings: `10.0.2.2:yourHost`

 ![newDocker.png](https://github.com/Gibiscus/wiki/blob/main/data_version_2/newDocker.png)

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

























