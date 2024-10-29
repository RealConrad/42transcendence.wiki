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