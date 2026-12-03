🐛 WormSurve – Worm Survival
A grid-based survival arcade game inspired by classic Snake, built with a live visual tracker of the worm's body coordinates using a Queue (FIFO — First-In, First-Out) data structure.

👨‍💻 Author Details
- Name: Swarali Sanjay Thanedar
- Roll No.: EC2307
- Class: SY-C
- Subject- DSA
  
🎮 Game Description
WormSurve (Worm Survival) challenges players to navigate a growing worm across a checkered grid arena while dodging static brick obstacles and avoiding collisions. Along with tracking real-time gameplay stats, the application visually demonstrates how a Queue (FIFO) data structure powers the worm's movement step-by-step.

✨ Key Features
- Grid-Based Survival Gameplay: Control the worm across a 2D checkered arena, collect red food targets to grow longer, and avoid crashing into brown brick obstacles or walls.
- Live Queue (FIFO) Visualization: Displays the worm's active grid coordinates in real time (e.g., (5,10) → (6,10) → (7,10)), showing how new head positions are added and old tail positions are removed.
- Real-Time HUD Metrics: Continuously tracks your Score, Worm Length, and Survival Time (in seconds).
- Interactive Controls: Includes Start Game and Restart buttons along with directional controls for responsive gameplay.
🧠 How the Queue (FIFO) Data Structure Works Here
The worm's body is stored and updated using First-In, First-Out (FIFO) logic:

1. Enqueue (Head Movement): Every time the worm moves forward, the new coordinate of its head is added to the queue.
2. Dequeue (Tail Movement): When moving normally without eating food, the oldest coordinate at the tail end is removed so the worm stays the same length.
3. Growth: When the worm eats food, the tail segment is retained while the new head coordinate is enqueued—increasing both the worm's length and your score.
🚀 How to Run
1. Clone or download this repository to your computer.
2. Open the project folder and launch index.html in any modern web browser.
3. Click Start Game and use the directional controls to play.
