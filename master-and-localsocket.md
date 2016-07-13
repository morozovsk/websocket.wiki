"websocket" creates server socket support websocket protocol.
"localsocket" creates server socket with telnet protocol.
"master" connects to "localsocket" with telnet protocol.

Examples:
1) master-worker https://github.com/morozovsk/websocket-examples/tree/master/chat2
master.php create server socket with telnet protocol on port "localsocket"
worker.php create server socket with websocket protocol on port "websocket", also it connects to socket "master"
i.e master.php:localsocket = worker.php:master

worker.php receives data from websocket-clients and sends data to the master. Master forwards data to other workers. Other workers forwarded data to websoket-client.

2) websocket-database
websocket.php create server socket with websocket protocol on port "websocket", also it creates server socket with telnet protocol on port "localsocket"
database.php connects to socket "master"
i.e websocket.php:localsocket = database.php:master

websocket.php receives data from websocket-clients and sends data to the "localsocket". 
database.php reads asynchronously from "master" data, does synchronously query to database and sends asynchronously result from database to "master".
websocket.php reads asynchronously from "master" data and sends to websoket-clients.