### Matching

The matching engine should perform at at least 1000 trades per second. It should sort orders by price, time, amount, and an arbitrary 'priority' parameter. Matched orders should be updated in the database and both trades and order updates published for user consumption by websocket and http callback.

### Wallet

For payments and wallet functionality, de-exchange-node uses [desw](https://github.com/deginner/desw). When creating an order, the de-exchange-node instance will ask for proof of payment to it's account at the paired desw instance. Similarly, when paying out a trade, de-exchange-node will make a request to desw to send payment.

![overview](http://i.imgur.com/PiCSA34.jpg)

### API

This project should use the bitjws + swagger API framework. That is, it will implement a flask-bitjws API, and publish notifications to a bitjws-sockjs-server.

![framework](http://i.imgur.com/aaVOJ6I.jpg)
