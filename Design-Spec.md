### Redis

The orderbook is stored in redis, and the orders are automatically sorted lexicographically. This makes it easy to retrieve the best order, as it is always "next."

The orderbook and ticker can also be read directly out of redis by the API, providing an easy caching method. Indeed, redis is often used as a cache for web services, and the fact that we're actually processing these orders is a beautiful synergy.

##### Lexicographical sorting

```
# the following line is taken from the redis_keys.RKEY definition.
'book_member': '%s' + SEP + '%s' + SEP + '%s' + SEP + '%s',

# the following is in a different file, using redis_keys.RKEY to define the above
def create_order_key(order):
    return redis_keys.RKEY['book_member'] % (order.priority, order.time, order.amount, order.id)
```

The best order for either side of the book can then be retrieved with `zrevrange`.

### Wallet

For payments and wallet functionality, de-exchange-node uses [desw](https://github.com/deginner/desw). When creating an order, the de-exchange-node instance will ask for proof of payment to it's account at the paired desw instance. Similarly, when paying out a trade, de-exchange-node will make a request to desw to send payment.

![overview](http://i.imgur.com/PiCSA34.jpg)

### API

This project should use the bitjws + swagger API framework. That is, it will implement a flask-bitjws API, and publish notifications to a bitjws-sockjs-server.

![framework](http://i.imgur.com/aaVOJ6I.jpg)

### Data Models and Storage

As usual with flask-bitjws, sqlalchemy will be used to store the data in the sql database of the administrator's choice.

![API Framework](http://i.imgur.com/WwsfkV6.jpg)
