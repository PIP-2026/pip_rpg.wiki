## Basic Structure
The client makes calls to the API, which generates responses.
```mermaid
architecture-beta
  group api(cloud)[REST API]

  service server(server)[Response Server] in api 
  service client(disk)[Client] in api

  client:R -- L:server

```

## RESTful Specifications
As a RESTful API, the endpoints follow a uniform and predictable pattern.
- `/statistics/session`
- `/statistics/input`
- `/statistics/interaction/npc`
- `/statistics/time`


Servers implementing the API should be able to seamlessly communicate with each other and maintain a clear and traceable chain of communication between each node.

```mermaid
architecture-beta
  group api(cloud)[REST API]

  service gateway(internet)[Gateway] in api 
  service server(server)[Response Server] in api
  service client(disk)[Client] in api

  client:R -- L:gateway
  gateway:R -- L:server

```
Following these principles, the api is made arbitrarily extensible, with servers able to specialize and handle specific tasks, such as security, routing, or data retrieval.
```mermaid
architecture-beta
  group api(cloud)[REST API]

  service gateway(internet)[Gateway] in api 
  service server(server)[Response Server] in api
  service client(disk)[Client] in api
  service db(database)[Database] in api

  client:R -- L:gateway
  gateway:R -- L:server
  server:R -- L:db

```
Example of a branched architecture where the API is accessed via a gateway server.
```mermaid
architecture-beta
  group api(cloud)[REST API]

  service gateway(internet)[Gateway] in api 
  service server(server)[Response Server] in api
  service bserver(server)[Business Server] in api
  service cserver(server)[Response Server] in api
  service client(disk)[Client] in api
  service db(database)[Database] in api
  service bdb(database)[Database] in api

  client:R -- L:gateway
  gateway:R -- L:server
  gateway:B -- T:bserver
  bserver:R -- L:cserver
  server:R -- L:db
  cserver:R -- L:bdb
```
