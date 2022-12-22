#  Websocket testing  #
## Required config ##

To test websockets, you need to add <websocket> to the config in the <integration> tag
   
``` <integrations>
        <websockets>
            <api alias="TESTER" url="ws://localhost:8080/ws-app" enabled="true" stomp="true"/>
            <api alias="DISABLED" url="http://example" enabled="true" stomp="false"/>
        </websockets>
 </integrations> ```

When tag <websocket> opened you should add 
* api alias="myAlias" Your alias
* url="https://Link of the resource.com/" - Link of the resource you want to connect to
* enabled="false/true" нужно будет уточнить
* stomp="false/true" - Specify true or false depending on whether the resource you are connecting to uses stomp

## Websocket tag in scenario ##

To interact with a websocket - The main (parent) tag in which all commands are executed, The disconnect argument specifies whether to disconnect the connection after closing the main tag (default disconnect="true")
The alias argument is the same as for all integrations
for one particular websocket connection,if the resource you want to connect to uses a stomp, open the <stomp> tag inside the <websocket> tag

 >* <websocket comment="Connect to stomp websocket api" alias="TESTER" disconnect="false">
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
