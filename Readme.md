# HTTP Load Balancer

A load balancer helps distribute incoming requests and traffic across multiple servers using different algorithms.

![alt text](image.png)

## Backends

Docker is used to set up multiple backends, with each backend running in a separate container.

In the Docker Compose configuration, `build: .` tells Docker Compose to build an image from the current directory.

## Requests

The `requests` library sends HTTP requests to the backend servers.

## Host-based routing

Host-based routing directs incoming web traffic to different backend servers or services based on the domain name in the HTTP `Host` header.

This project has a basic host-based reverse proxy with random backend selection:

- For `www.mango.com`, `loadbalancer.py` randomly chooses `localhost:8081` or `localhost:8082`.
- For `www.apple.com`, it randomly chooses `localhost:9081` or `localhost:9082`.
- The proxy sends a new request to the chosen backend and returns its response body and status code.
- An unrecognized host receives a `404 Not Found` response.


## Health Checks
It is one of the most important component of a load balancer because it distinguishes between healthy and unhealthy backend servers.

## Manipulating the HTTP Request
One of the feature of Load balancer is to manipulate parts of HTTP request before it is sent to the backend servers.

