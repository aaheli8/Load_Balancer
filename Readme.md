## HTTP Load Balancer
Load balancer helps in distributing incoming requests and traffic across multiple servers.
It distributes the traffic across multiple sercers across various algorithms.

![alt text](image.png)

To setup multiple backends, docker is used. Each backend will run in a separate container.

build: . tells Docker Compose to build an image from the current directory.

Using request library to send HTTP requet to the backend server.

Host-based routing directs incoming web traffic to different backend servers or services based on the domain name (the HTTP Host header) in the request.