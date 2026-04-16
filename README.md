# Treasure Hunt: PathFinding Viz

Hey there! 👋 Welcome to my pathfinding visualization project.

I originally built this because I wanted a fun, visual way to see how different search algorithms work behind the scenes. Instead of a boring, generic grid, I decided to turn it into a pirate-themed treasure hunt. Because why not? 🏴‍☠️

### What does it do?
It lets you paint a custom map with different terrains, place a starting ship, hide some treasure, and watch AI pathfinding algorithms try to navigate their way to the loot!

I've implemented two algorithms so far:
* **Uniform Cost Search (UCS):** This one is steady and reliable. It expands nodes based on cumulative cost, so it's guaranteed to find the absolute best, most optimal path through the varying terrains.
* **Greedy Best-First Search:** This one is a bit more reckless. It uses a heuristic to rush straight toward the treasure. It's usually faster computationally, but it doesn't always find the cheapest route.

### Features
- **Paint your own map:** You can drag your mouse to paint different terrains.
  - 🏜️ **Sand (cost 1):** Easy to walk on.
  - 🌊 **Ocean (cost 2):** Takes a bit more time.
  - 🌿 **Jungle (cost 3):** Now we're slowing down.
  - 🪨 **Rocky (cost 5):** Tough terrain!
  - ⛰️ **Cliff (Blocked):** Impassable.
- **Side-by-side comparisons:** Once you run multiple algorithms on the same map, a stats bar pops up so you can compare the nodes explored and the final path cost.
- **Adjustable speeds:** You can speed up or slow down the animations depending on what you want to observe.
- **100% Vanilla:** Built using just HTML, CSS, and plain JavaScript. No heavy frameworks needed!

### How to run it
It's just a simple static file approach! All you have to do is clone this repo and open `index.html` in your favorite web browser.

### What I learned
Building this helped me solidify my understanding of priority queues and graph traversal techniques. Figuring out the DOM manipulation to keep the animations smooth and tracking the different visualization states was also an interesting challenge.

Feel free to play around with it, test its limits, or fork it and add your own algorithms (A* would be an awesome feature to add next)!
