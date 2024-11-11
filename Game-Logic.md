# Game Development Principles
### Decoupling Rendering from Game State Updates:
- Principle: In game development, rendering loops should run independently of game logic updates to ensure smooth animations.
- Application: By using a rendering loop that updates at the screen's refresh rate, we can interpolate object positions between game state updates.
### Client-Side Interpolation and Prediction:
- Principle: Interpolation smooths out animations by calculating intermediate frames between known states.
- Prediction: Extrapolation or prediction estimates future states based on current velocities, which is helpful when dealing with network latency.
### Time-Based Movement:
- Principle: Using delta time (deltaTime) ensures consistent movement regardless of frame rate variations.
- Application: Update positions based on velocities and the time elapsed since the last frame.

# Solution
### Implementing frontend rendering loop
By using `requestAnimationFrame()`, we can render frames at browsers frame-rate, decoupled from backend updates. This allows for smooth rendering, regardless of how frequently the backend sends updates.

### Interpolating positions based on velocities
With velocities provided by backend, we can calculate the positions of game objects in real time on the frontend



# Backend logic
## Matchmaking
Make use of `channels-redis` for `layers/groups` and make use of `redis` for connections.

## Why do we need `redis` and `channels-redis`
### Redis Server (Docker Image)
- What is it? A running instance of Redis. This will be our temporary DB
- What is the purpose? It provides shared data storage for the game, this enables us to store/retreive data from different instances (consumers) - essentially different players.

### Channels-Redis
- What is it? A Django Channels backend that uses `redis` to implement the channel layer.
- What is the purpose? It allows different consumer instances to communicate via `channels` and `groups`. Django will use this to establishe connections to the `redis docker image` to manage the channel layer communications.

### Redis Client in Consumer (`aioredis.Redis(...)`)
- What is it? Establishes its own connection to `redis` server (same as `channel-redis`). An instance of a `redis client` to interact with `redis`.
- What is the purpose? Allows the consumer to perform `redis` operations, e.g. manipulating matchmaking queue.

We need both conenctions as `channel-redis` will handle all group/layer connections for us and each consumer will need an "entry point" or instance of redis to interact with those layers/groups.


<img width="916" alt="image" src="https://github.com/user-attachments/assets/c214a6d0-3717-4a6c-858a-ea785634d085">

- Players (or clients): Connect to server via WebSocket.
- Consumers: Each client connection is handled by a separate MatchmakingConsumer instance.
- Redis Connections: Each consumer establishes its own connection to the `redis` server to interact with the matchmaking queue.
- Redis Server: Tempoary database. Accessible by all consumers through `redis` connection.
- Background service: Responsible for matching players and creating game lobby's. This will also have a connection to the `redis-server`


### What Is Django Channels?
Django Channels extends Django to support handling WS connections and other asynchronous stuff.
We can do asynchronous consumers (similar to views) that can handle events like WebSocket messages properly. Consumers are used to receive/send messages to and from clients.

### What Is a Channel Layer?
A channel layer is a system that allows multiple instances of your application (consumers) to communicate with each other. (e.g. We have multiple players connecting to the backend, each player would be its own instance). It allows us to communicate between different consumers/instances on the server-side. \
It provides send and receive functionality, allowing 1 consumer to send a message to another. We need this for matchmaking as we need to _**group**_ 2 players together

- **Channels:** An inidivdual "player" that consumers can send messages to and receive messages from.
- **Groups:** Named collections of channels (so basically a group of "players"). A message sent to a group goes to all channels in that group.

