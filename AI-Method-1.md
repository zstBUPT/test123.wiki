# AI Method 1 -Blind or Heuristic Search Algorithms
——

# Justification Technique Selected
Blind search or heuristic search algorithm
Problem modeling: Model the Splendor game as a search problem, where each node represents a game state and the edge represents an action. The goal is to find the optimal action sequence through search so that the final score is the highest. The following design decisions and implementation details can effectively find optimal solutions in complex state spaces, ensuring that agents can make decisions within a reasonable time.  

1. Breadth-first search:

Design decision: When the state space is small, use breadth-first search to ensure that the optimal solution is found.  

Implementation details: Use a queue to store nodes to be expanded, take one node from the queue at a time, expand all its possible successor nodes, and add them to the queue.  

2. Depth first search:

Design Decision: Use depth-first search to reduce memory consumption when the state space is large.  

Implementation details: Use a stack to store nodes to be expanded. Each time a node is taken out of the stack, one of its successor nodes is expanded, and the new node is added to the stack.  

3. Heuristic search:

Design decision: The design heuristic function evaluates the pros and cons of different states to guide the search direction and improve search efficiency.  

Implementation details: Based on factors such as resource distribution and player position in the game state, design a heuristic function and use this function to evaluate and sort nodes during the search process.  


# Advantages & Disadvantages 
--Advantage  

(1) Simple and easy to implement:

Blind search and heuristic search algorithms are simple in concept and easy to implement and debug.  

(2) Strong certainty:

These algorithms can provide deterministic search paths, especially in small-scale state spaces, to find optimal solutions.  

(3) Heuristic search efficiency is high:

Heuristic functions can effectively narrow the search scope and improve search efficiency.  

——Disadvantages:

(1) The efficiency is low when the state space is large:

When the state space is very large, blind search is inefficient and may require a lot of computing resources and time.  

(2) Dependence on heuristic function quality:

The effectiveness of heuristic search is highly dependent on the design quality of the heuristic function. If the heuristic function is not accurate enough, it may lead to suboptimal solutions.  

(3) Large memory consumption:

In particular, breadth-first search requires a large amount of memory to store all nodes to be expanded.


# Solved Challanges

--Advantage  

(1) Simple and easy to implement:

Blind search and heuristic search algorithms are simple in concept and easy to implement and debug.  

(2) Strong certainty:

These algorithms can provide deterministic search paths, especially in small-scale state spaces, to find optimal solutions.  

(3) Heuristic search efficiency is high:

Heuristic functions can effectively narrow the search scope and improve search efficiency.  

——Disadvantages:

(1) The efficiency is low when the state space is large:

When the state space is very large, blind search is inefficient and may require a lot of computing resources and time.  

(2) Dependence on heuristic function quality:

The effectiveness of heuristic search is highly dependent on the design quality of the heuristic function. If the heuristic function is not accurate enough, it may lead to suboptimal solutions.  

(3) Large memory consumption:

In particular, breadth-first search requires a large amount of memory to store all nodes to be expanded.  


# Future improvements

(1) Improvement suggestion 1: Dynamic heuristic function

Improvement content: The current heuristic function is based on predefined rules. In the future, dynamic heuristic functions can be considered to adjust the heuristic evaluation in real time according to the game process.  

Implementation Plan:  

Data collection: Collect actual performance data in each state during the game, and analyze the relationship between the characteristics and results of different states.  

Model training: Use the collected data to train a dynamic heuristic model, which can use regression algorithms or machine learning methods such as random forests or neural networks.  

Real-time update: During the game, the evaluation value of the heuristic function is updated in real time based on the current state and the output of the dynamic heuristic model.  

Feasibility: By dynamically adjusting the heuristic function, the state can be evaluated more accurately, improving search efficiency and decision-making quality. 

(2) Improvement suggestion 2: Combined search strategy

Improvement content: Combine different search strategies and dynamically select the most suitable search method according to the game status.  

Implementation Plan:  

Strategy collection: implements multiple search strategies, such as breadth-first search, depth-first search, A* search, etc.  

Strategy selection mechanism: Design a strategy selection mechanism to dynamically select the most suitable search strategy based on factors such as the complexity of the current state and the remaining search time.  

Integrated implementation: Integrate different strategies during the search process, and monitor and adjust strategy selection in real time to ensure the efficiency of the search process.  

Feasibility: The combined search strategy can flexibly respond to different situations and improve overall search efficiency and decision-making accuracy.
