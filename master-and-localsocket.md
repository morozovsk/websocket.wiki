**websocket** is used for generale use, **localsocket** and **master** are used for advanced use.

"**websocket**" creates server socket support **websocket** protocol.<br>
"**localsocket**" creates server socket with **telnet** protocol.<br>
"**master**" connects to "localsocket" with **telnet** protocol.

**telnet** is used for a simple internal communication between scripts

### Examples:

1) **master-worker** https://github.com/morozovsk/websocket-examples/tree/master/chat2<br>
master.php create server socket with telnet protocol on port "**localsocket**"<br>
worker.php create server socket with websocket protocol on port "**websocket**", also it connects to socket "**master**"

i.e master.php:**localsocket** = worker.php:**master**

worker.php receives data from "**websocket**" and sends data to the "**master**".<br>
master.php receives data from "**localsocket**" and forwards data to other workers.<br>
worker.php other workers receives data from "**master**" and forwards data to "**websocket**".

2) **websocket-database**<br>
websocket.php create server socket with websocket protocol on port "**websocket**", also it creates server socket with telnet protocol on port "**localsocket**"<br>
database.php connects to socket "**master**"

i.e websocket.php:**localsocket** = database.php:**master**

websocket.php receives data from websocket-clients and sends data to the "**localsocket**". <br>
database.php reads asynchronously from "**master**" data, does synchronously query to database and sends asynchronously result from database to "**master**".<br>
websocket.php reads asynchronously from "**master**" data and sends to "**websocket**".