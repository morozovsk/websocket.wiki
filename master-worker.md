master-worker example: https://github.com/morozovsk/websocket-examples/tree/master/chat2
master.php create server socket with telnet protocol on port "localsocket"
worker.php create server socket with websocket protocol on port "websocket", also it connect to socket "master"
i.e master.php:localsocket = worker.php:master

worker.php receives data from websocket-clients and sends data to the master. Master forwards data to other workers. Other workers forwarded data to websoket-client.