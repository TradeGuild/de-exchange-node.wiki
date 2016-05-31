The matching engine should perform at at least 1000 trades per second. It should sort orders by price, time, amount, and an arbitrary 'priority' parameter. Matched orders should be updated in the database and both trades and order updates published for user consumption by websocket and http callback.

Payments will be made and received using transaction networks like Bitcoin, Dash, and Crypto Capital (fiat).

Both REST and websocket APIs will be provided, but a UI is out of the scope of this project.

![simple overview](http://i.imgur.com/BDtuyIL.jpg)