# Group 26 – Interview Prep

## 1. The interview (from the brief)

- **Length:** 10 minutes, recorded.
  - **5 min:** group presentation and live product demo
  - **5 min:** questions from the assessors
- **The presentation should:**
  - briefly introduce the problem
  - explain the chosen algorithm (A*) and its role in the product
  - demonstrate the most important product features
- **The demo should:**
  - use **prepared test cases**
  - be **self-contained**: no reliance on external services unless there's a reliable fallback
- **Everyone must attend, present and answer questions.**
- **Questions may cover:**
  - the algorithm and its complexity
  - implementation
  - testing
  - limitations
  - individual contributions
  - use of generative AI
- **Assessors may ask any of us to explain any part of the source code.**

## 2. What's being marked

| Criterion | Marks |
|---|---|
| Clarity, organisation and effectiveness of the presentation and live demo, including visual aids and everyone's contribution to delivery | 15 |
| Understanding of the algorithm: principles, correctness, time and space complexity, assumptions and limitations | 15 |
| Explaining and justifying implementation, product-design and testing decisions **using evidence from the submitted work** | 10 |
| Responses to questions, including reflection on contribution, challenges and improvements | *(marks not in our copy of the brief)* |

**What this means for us:**
- The demo has to run smoothly.
- Everyone has to know the complexity.
- Every claim should point at something real: our code, our tests or our README.

## 3. A* – what everyone should know

**What it does:** finds the cheapest route between two nodes in a weighted graph. In our product that's the depot → house roads.

**How it works:**
- Each node gets a score **f(n) = g(n) + h(n)**:
  - **g(n)** is the real cost from the start to n so far
  - **h(n)** is the *heuristic*: an estimate of the remaining cost from n to the goal, e.g. straight-line distance
- **Open set:** nodes found but not yet explored. It always expands the node with the **lowest f** next (a priority queue).
- **Closed set:** nodes already explored.
- **Came-from map:** records how we reached each node, so the path can be rebuilt backwards from the goal.
- It stops when the goal is taken from the open set.

**Correctness:**
- If the heuristic is **admissible** (never *over*estimates the real remaining cost), A* is guaranteed to find the **shortest** path.
- If it's also **consistent** (h(a) ≤ cost(a→b) + h(b)), each node is expanded at most once.
- With **h = 0**, A* becomes **Dijkstra's algorithm**. The heuristic only makes it faster by steering it toward the goal.

**Complexity (V = nodes, E = edges):**
- **Time:** O((V + E) log V) with a binary-heap priority queue. If the open set is a plain array that's scanned for the minimum, it's O(V²).
- **Space:** O(V) for the open/closed sets, the g scores and the came-from map.
- **In practice:** worst case is the same as Dijkstra, but a good heuristic means far fewer nodes are explored.

**Why A* fits the product:** every node has x/y coordinates, so straight-line distance gives a natural, cheap heuristic.

**Limitations to mention:**
- **Random weight mode:** the road cost has nothing to do with distance, so the straight-line heuristic is less useful. It may need to be scaled down or set to 0 to stay admissible.
- **Several parcels:** finding the best order to visit several houses is a travelling-salesman-style problem (NP-hard). A* finds the best route *between two points*, not the best delivery order.

## 4. Map generator – key facts (n = nodes, E = roads)

| Step | Time |
|---|---|
| Seed → random numbers (`makeRandom`) | O(seed length) |
| Place nodes, checking every earlier node, up to 30 tries | O(n²) |
| Connect each node to its closest earlier node | O(n²) |
| Add extra roads: list every missing pair, then sort | **O(n² log n)** ← dominates |
| Weights / parcels | O(E) / O(n) |

- **Overall:**
  - **Time:** O(n² log n)
  - **Space:** O(n²) while running (the list of pairs)
  - **Output size:** O(n + E)
- **Evidence:** about 1.3 s at 2,000 nodes; instant at our normal sizes.
- **Guarantees:**
  - exactly one depot
  - every house reachable from the depot
  - unique ids
  - all weights ≥ 1
  - every parcel goes to a house
  - every node inside the map bounds
- **Same seed → same map**, so the demo and tests are reproducible.

## 5. Individual sections

### Alistair
[add text here]

### Sam
The map for the algorithms is made by the function `getMap()`, which takes the settings from the website and uses them to generate the map. First, the seed text is turned into a starting number, and a Linear Congruential Generator (LCG) uses it to produce random numbers between 0 and 1. Because the same seed always gives the same numbers, results can be reproduced. Next, the function reads the website's inputs and runs safety checks: the number of houses is capped at nodes − 1 so there is room for the depot, and the number of roads is at least nodes − 1 so everything can be connected. The map is then sized: width = max(1000, √n × 150), so it grows with the number of nodes while keeping roughly the same number of nodes per area, and height = width × 0.62, which gives a widescreen rectangle close to the golden ratio. Nodes are placed at least 50 from the edge so the layout stays clean and visible, and at least 60 apart where possible. The first node is the depot, then the houses, then the junctions. To connect the map, every new node joins the closest node placed before it, so every node can be reached from the depot. The shortest missing roads are then added to create loops, giving the algorithms a choice of routes. Each road's weight is calculated either from its length (length ÷ 10, minimum 1) or as a random number from 1 to 100, depending on the weight mode. Finally, there is one parcel per house, with contents chosen from a predefined list of 8. Parcels have no x, y position; they store the house's id, which points to the house's stored location.

### Ted
[add text here]

### Chase
[add text here]

### Oli
[add text here]
