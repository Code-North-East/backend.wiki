# Tech Design Documentation for Backend
(Draft Mode)

This wiki page will contain all the technical documentation along with designs related to the backend engineering concepts. No more documentation will be kept in the [backend](https://github.com/Code-North-East/backend) repository.

- High Level Design
    - Content Delivery Network
    - Blob Storage
    - Load Balancers
    - Caching
    - Logging and Monitoring
    - CI/CD pipelines
    - Relational Databases
    - Mongo
    - Vector Databses
    - Redis
    - Other databases

- Low Level Design
    - Creational Design Patterns
    - Concurrency
    - Multi-threading and asynchronous programming

- Language Fundamentals
    - Golang
    - Python

- Project architecture
    - Cidaas Sherpa

## Content Delivery Network
CDN is a network of edge servers that serve content from a location near to the user. The architecture has four components:
- Point of presence: These are data centers which have cluster of edge servers which delivers the content to the nearby users.
- Edge servers:Edge servers stays inside Point of Presence stores the content, so that it does not have to pull from the main source.
- Routing layer: Which is responsible for sending each request to the edge server.
- Caching layer: Which will decide what should be cached and for how long it should be cached. 

## Blob Storage (S3)

## Low level design concepts:

### Creational Design Patterns

#### Singleton pattern

Go example:

```go
```