#  Websocket testing  
## Required config 

To test websockets, you need to add <websocket> to the config in the `<integration>`
   
```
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

## Standart (Without useng stomp protocol) websocket command in scenario  

To interact with a websocket - The main (parent) command in which all commands are executed, 
The disconnect argument specifies whether to disconnect the connection after closing the main tag (default disconnect="true")
The alias argument is the same as in websocket integration config.     

Inside main command `<websocket>...</websocket>` command you can use commands:

* Receive command use to checking the receipt of messages from the server. The command have arguments: 
 > * `comment="Your comment"` - Which used to comment your command.
 > * `count="1" - Indicates` the number of first messages that you want to compare.
 > * `timeoutMillis="3000"` - The maximum time to wait before receiving a message, specified in milliseconds.
 > * `<message>[]</message>`- Massage what you will get from server or File where will be massage what you will get from server `<file>expected_25.json</file>` 

```
<receive comment="Check there are no other messages" count="1" timeoutMillis="3000">
   <message>[]</message> 
</receive> 
```

* Send command you use to send message to server. The command have arguments: 
 > * `comment="Your comment"` - Which used to comment your command.
 > * `<message>[]</message>` - Massage what you will send to  server or File where will send massage what you will get from server 
     <file>expected_35.json</file> 
 

```
<send comment="Send 'subscribe' message">
            <message>
                {
                "event" : "start"
                }
            </message>
</send>
```
* Sample script for testing web sockets:

```  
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
------------------------------------------------
## Scenario for resource what use stomp protocol

To interact with a websocket - The main (parent) command in which all commands are executed, 
The disconnect argument specifies whether to disconnect the connection after closing the main tag (default disconnect="true")
The alias argument is the same as in websocket integration config.

If the resource you want to test against uses the Stomp protocol, all commands inside the `<websocket>...</websocket>` command must be placed in the `<stomp>...</stomp>` subcommand, after it you can use commands:

* Subscribe used to subscribe to a specific topic from which you want to receive messages The command have arguments:
 > * `comment="Your comment"` - which used to comment your command.
 > * `topic=" "` - Here you specify the topic from which you want to receive messages.

```
 <subscribe comment="Subscribe to topic" topic="/topic/server"/>
```
* Receive command use to checking the receipt of messages from the server. The command have arguments: 
 > * `comment="Your comment"` - Which used to comment your command.
 > * `topic="/topic/ping"` - Here you specify the topic from which you want to receive messages.
 > * `count="1" - Indicates` the number of first messages that you want to compare.
 > * `timeoutMillis="3000"` - The maximum time to wait before receiving a message, specified in milliseconds.
 > * `<message>[]</message>`- Massage what you will get from server or File where will be massage what you will get from server 
     `<file>expected_28.json</file>` 
 
```
<receive comment="Receive 'ping response' message" topic="/topic/ping" count="1" timeoutMillis="100">
      <message>[{"value" : "ping message"}]</message>
 </receive>
```






```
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
 **You have a choice of three types of websocket interaction :**
 
 > * `<subscribe comment="" topic=""/>` - Used to connect to a specific topic from which you want to receive messages

 > * `<receive comment="Some comment to this tag" timeoutMillis="300" count="1" topic="topic/ping">
                <message>My massage</message>
            </receive>`
Used to get information from a resource, <receive> has :
`timeoutMillis=" "` -The timeoutMillis argument is the maximum number of milliseconds
if necessary, it is necessary to wait to receive the declared one
number of messages (default timeoutMillis="5000")

`count=" "` - With it you can set how many messages from the server you want to receive

`topic=" "` - Here you write the topic from which you want to receive messages

`<message>My massage</message>` - Here you specify the message that you should receive from the server, this can also be done using the tag 

`<file>expected_13.json</file>` inside which you specify the message received from the server

 > * ` <send comment="Send 'ping' message" endpoint="/app/ping">
                <message>ping message</message>
            </send>` 

Used to send a message to the server
`endpoint="/app/ping"` - Specify the endpoint to which we will contact
`<message>ping message</message>` - You use this to send a message to the server, you can also do this using the file `<file>body_12.json</file>`
