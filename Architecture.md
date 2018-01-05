## Game Server Discovery
A Server Discovery part implemented on the LAN scope by using multicast communication for continuous (every 2 seconds) sending packages and listening to those packages by the client. We receive the location information from available servers taking a server name distinction into account.    

## Request/response to/from server
We use rabbitMQ RPC indirect communication paradigm for the first and third task. This paradigm simulated an RPC call using queues. There are two queues, one for the request and the other for the responses from the server.

![RPC](https://www.rabbitmq.com/img/tutorials/python-six.png)

Figure 1- demonstration of the RabbitMQ RPC call

As it is depicted in the Fig. 1  clients put their requests in the queue and server processes individual requests and puts the corresponding answer to the response queue where it is read by each client. In order to distinguish each clients request and response, a universal identifier is used for individual users. 

We use this paradigm to handle client requests for following operations on the server:
- Connect
- Nickname
- Create session (or a game board)
- Join session (or a game board)
- Get current sessions (or a game board)
- Update a game (inserting a new value for a cell in the sudoku)

As depicted in Fig. 2 we only use one RPC between server and clients. Every client uses same RPC. In order to be able to respond to clients in real-time we increase number of threads who read from the request thread on the server side.

![](https://github.com/hannesrandow/DS-homework-2/blob/master/images/Architecture.png)

Figure 2 - Demonstration of usage of RabbitMQ in our Sudoku implementation

This paradigm abled us to use almost same message encodings that we used from the previous homework to patch and dispatch on the other ends meaning that we only altered the communication means.

## Game Updates

We keep track of the game by sharing the alterations among players at the time that it occurred. We keep the global state on the server side. Alteration to the global state of the game can be made with following operations:
- New player joins
- A player leaves
- A player make a change to game (inserts new value to a cell)
- Game ends (either because nobody's left on the board or no cells left to fill in)

In order to receive results in real time we use a publish/subscriber paradigm of the RabbitMQ. As demonstrated on on Fig. 3 a queue is assigned to every client which contains the game updates published by the server at the time of changes.

![PublishSubscriber](https://www.rabbitmq.com/img/tutorials/python-three-overall.png)

Figure 3 - Game server publishing new game states to the players (clients)