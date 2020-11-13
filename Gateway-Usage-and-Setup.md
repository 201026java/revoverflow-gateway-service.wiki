## Usage
In the final deployment of our product the gateway is not used.  Instead we use Kubernetes with Ingress.  This gateway can, however, be used to spin up a microservice on a local setup, making testing easier. 

The gateway is also responsible for CORS, and can be accessed via application.yml.

Finally, the gateway is also included with a default circuit breaker, which will trigger if a service is unavailable or inaccessible. 

## Setup
The gateway is intended to be used with Spring Cloud Consul, and will automatically connect upon running.  Therefore an image of consul needs to be active for the microservice to operate properly. Similarly, each service needs to have Consul added as a dependency in their pom.xml for them to be registered with Consul(excluding the gateway - it is already there). Click [here](https://www.consul.io/) to learn more about Consul, and how to set up the discovery service.

Once Consul is active, simply run the service.  The port for communication is on 8080.