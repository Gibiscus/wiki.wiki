# Websocket


## Required config  🔧 
***

To test websockets, you need to add <websocket> to the config in the `<integration>`. Integration is a command located in the global.config.file structure which is responsible for integration settings.
   
```xml
<integrations>
        <websockets>
            <api alias="TESTER" url="ws://localhost:8080/ws-app" enabled="true" stomp="true"/>
            <api alias="DISABLED" url="http://example" enabled="true" stomp="false"/>
        </websockets>
 </integrations>
 ```

When command <websocket> opened you should have arguments 
* `api alias="myAlias"` -  Alias of websocket config what you add in config 

* `url="https://Link of the resource.com/"` - Link of the resource you want to subscribe to

* `enabled="false/true"` - Gives the ability to enable or disable the given config

* `stomp="false/true"` - Specify true or false depending on whether the resource you are subscribe to uses stomp protocol



***

***


## Standart (Without useng stomp protocol) websocket command in scenario  

To interact with a websocket - The main (parent) command in which all commands are executed, 
The disconnect argument specifies whether to disconnect the connection after closing the main tag (default disconnect="true")
The alias argument is the same as in websocket integration config.     

Inside main command `<websocket>...</websocket>` command you can use commands:

```xml
<receive comment="Check there are no other messages" count="1" timeoutMillis="3000">
   <message>[]</message> 
</receive> 
```

* Receive command use to checking the receipt of messages from the server. The command have arguments: 
 > * `comment="Your comment"` - Which used to comment your command.
 
 > * `count="1" - Indicates` the number of first messages that you want to compare.

 > * `timeoutMillis="3000"` - The maximum time to wait before receiving a message, specified in milliseconds.

 > * `<message>[]</message>`- Massage what you will get from server or File where will be massage what you will get from server `<file>expected_25.json</file>` 


***


```xml
<send comment="Send 'subscribe' message">
            <message>
                {
                "event" : "subscribe"            
               }
            </message>
        
       </send>
```




* Send command you use to send message to server. The command have arguments: 
 > * `comment="Your comment"` - Which used to comment your command.

 > * `<message>[]</message>` - Massage what you will send to  server or File where will send massage what you will get from server 
     <file>expected_35.json</file> 


***

 
* Sample script for testing web sockets:

```xml
<websocket comment="Send and receive messages via websocket" alias="TESTER" disconnect="true">

        <receive comment="Check there are no other messages">
            <message>[]</message>
        </receive>

        <send comment="Send 'subscribe' message">
            <message>
                {
                "event" : "subscribe",
                "pair" : [ "XBT/EUR" ],
                "subscription" : { "name" : "ticker"}
                }
            </message>
        
       </send>
        
       <receive comment="Receive 'subscription response' message" count="1">
            <file>expected_25.json</file>
       </receive>
    </websocket> 
```

***

⤵️

[![Typing SVG](https://readme-typing-svg.herokuapp.com?color=%2336BCF7&lines=<navigate+to+YouTube+demonstration)](https://www.youtube.com/watch?v=Y5PoWW3Nl-c)

⤴️

------------------------------------------------
## Scenario for resource what use stomp protocol

To interact with a websocket - The main (parent) command in which all commands are executed, 
The disconnect argument specifies whether to disconnect the connection after closing the main tag (default disconnect="true")
The alias argument is the same as in websocket integration config.

If the resource you want to test against uses the Stomp protocol, all commands inside the `<websocket>...</websocket>` command must be placed in the `<stomp>...</stomp>` subcommand, after it you can use commands:


```xml
 <subscribe comment="Subscribe to topic" topic="/topic/server"/>
```

* Subscribe used to subscribe to a specific topic from which you want to receive messages The command have arguments:
 > * `comment="Your comment"` - which used to comment your command.

 > * `topic=" "` - Here you specify the topic from which you want to receive messages.

```xml
<receive comment="Receive 'ping response' message" topic="/topic/ping" count="1" timeoutMillis="100">
      <message>[{"value" : "ping message"}]</message>
 </receive>
```

* Receive command use to checking the receipt of messages from the server. The command have arguments: 
 > * `comment="Your comment"` - Which used to comment your command.

 > * `topic="/topic/ping"` - Here you specify the topic from which you want to receive messages.

 > * `count="1" - Indicates` the number of first messages that you want to compare.

 > * `timeoutMillis="3000"` - The maximum time to wait before receiving a message, specified in milliseconds.

 > * `<message>[]</message>`- Massage what you will get from server or File where will be massage what you will get from server 
     `<file>expected_28.json</file>` 
 
```xml
 <send comment="Send 'ping' message" endpoint="/app/ping">
          <message>ping message</message>
 </send>
```

* Send command you use to send message to server. The command have arguments: 
 > * `comment="Your comment"` - Which used to comment your command.

 > * `endpoint="/app/ping"` - Here you specify the endpoint where you want to send messages.

 > * `<message>[]</message>` - Massage what you will send to  server or File where will send massage what you will get from server 
     <file>expected_35.json</file>

* Sample script for testing websockets of reresource what use stomp protocol:
```xml
  <websocket comment="Connect to stomp websocket api" alias="TESTER" disconnect="false">
        <stomp>

            <subscribe comment="Subscribe to topic" topic="/topic/server"/>

            <receive comment="Receive 'server periodic' messages" topic="/topic/server" count="3">
                <file>expected_3.json</file>
            </receive>

            <send comment="Send 'ping' message" endpoint="/app/ping">
                <message>ping message</message>
            </send>
            
        </stomp>
    </websocket>
```
***

⤵️

[![Typing SVG](https://readme-typing-svg.herokuapp.com?color=%2336BCF7&lines=<navigate+to+YouTube+demonstration)](https://www.youtube.com/watch?v=z3NDzOebvqs)

⤴️
***
