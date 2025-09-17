# CST8915 — Lab 1

## Sebastien Dunne — 040938887

[Link to video demo](https://youtu.be/DF0MQqAm9Tk)

### Order Service

The order service is written in JavaScript. It uses
[Express](https://expressjs.com/) which is an unopinionated Node.js framework.
The service has a single POST route: `/orders`. When the service receives a POST
request on the route, it attempts to connect to RabbitMQ. Once connected, it
sends the body of the request to the `order_queue` message queue.

The frontend is responsible for sending the order to the order service. Since
the CORS middleware is configured to allow all origins, the request is not
blocked by the browser. There is also no validation that the order is properly formatted.

RabbitMQ is responsible for receiving the messages from the order service. This
decouples the service that receives orders, and the eventual service that allows
the company to fulfil their orders. This decoupling lets the order service scale
independently from the other services. Using a message broker like RabbitMQ
simplifies the process of extending the functionality, as one just needs to connect
the senders and receivers of the messages from one centralized location. This is
much easier to manage in a growing application than having each service talk to
each other directly.

### Product Service

The product service is written in Rust. It uses the [warp](https://docs.rs/warp/latest/warp/)
web server framework. The service has a single GET route: `/product`. When the
service receives a request on this route, it returns the hard-coded products
as JSON.

The frontend is connected to the service through the one route. When the user
loads the page, the frontend makes a request to the product service to get
information about the products. The CORS filter prevents the browser from blocking
the cross-origin request. Having the product service decoupled from the frontend
allows the service to scale independently from the other services. If another frontend
is created (like a mobile app), it just needs to make a request on the route in
order to get the products

### Store Front

The store webpage uses [Vue.js](https://vuejs.org/) which is a frontend web framework.
When the order form component loads, it sends a GET request to the product service.
Once the client has received the response containing the product information,
the internal state of the component is updated with the products.

When the user submits the order, it sends a POST request to the order service. The
body of the request contains the products, quantity and total cost of the order.
If there is an error sending the order, an alert pops up to indicate the error.
