# AI Method 2 -Monte Carlo Tree Search
——

# Justification Technique Selected
Problem modeling: Model the Splendor game as a decision tree problem, where each node represents a game state and the edge represents an action. Evaluate current decisions by simulating future game states. MCTS combines UCB and heuristic methods to efficiently search and make high-quality decisions in complex state spaces, making it suitable for complex games like Splendor.    

1. Upper confidence bound (UCB):

Design decision: Use the UCB algorithm to balance exploration and utilization in the selection phase to ensure that new actions can be explored while existing high-value actions can be utilized.  

Implementation details: For each action, calculate the upper confidence bound value and select the action with the largest value for expansion. The upper confidence bound is calculated based on the estimated value of the action and the number of choices.

2.MCTS algorithm:

Design decisions: Optimize decisions by building a search tree and performing the four steps of selection, expansion, simulation, and backtracking.  

Implementation details: In the selection phase, the UCB algorithm is used to select nodes, in the expansion phase, new successor nodes are generated, in the simulation phase, the future game state is randomly simulated and the results are calculated, and in the backtracking phase, the value and number of visits of the node are updated.  

3. Heuristic methods:

Design decision-making: When the state space cannot be fully explored, heuristic methods are used to evaluate the pros and cons of actions and provide additional decision-making guidance.  

Implementation details: Design a heuristic function to evaluate the merits of different actions and use this function during the simulation and selection phases to improve decision quality.   



# Advantages & Disadvantages 
--Advantage  

(1) Balance exploration and utilization:

MCTS balances exploring new actions and utilizing existing high-value actions through the UCB algorithm, and can effectively explore large state spaces.  

(2) Asymptotic optimality:

As the number of simulations increases, the decision-making quality of MCTS will gradually improve, and theoretically it can converge to the optimal strategy.  

(3) No complete model is required:

MCTS can search without fully understanding the state transition model, and is suitable for complex and high-uncertainty environments.   


——Disadvantages:

(1) Computing resource consumption is large:

MCTS requires a large number of simulations and consumes large computing resources, especially in applications with high real-time requirements.  

(2) Performance depends on the number of simulations:

The performance of MCTS depends on the number of simulations, and a smaller number of simulations may lead to suboptimal decisions.  

(3) Complex implementation:

Implementing the MCTS algorithm and its optimization (such as UCB, heuristic methods) is relatively complex, requires a large amount of code, and is difficult to debug.



# Solved Challanges

(1) Challenge 1: Status information transformation

Problem: How to convert the state information of the Splendor game into a computable data format is an initial challenge.  

Solution: Read the relevant code of the Splendor system in detail, sort out the various information formats of the game state, and write corresponding functions to organize this information into a data format that is easy to call and read.  

Analysis: This process requires an in-depth understanding of the game system, but by effectively transforming state information, it provides a basis for the implementation and optimization of subsequent algorithms, ensuring that the algorithm can correctly process and evaluate the game state.  

(2) Challenge 2: Search algorithm selection

Problem: The original plan was to use the deep Q learning network, but due to the complexity of the Splendor system code, it was difficult to build an automatic multiple-run training environment, so MCTS was finally chosen.  

Solution: MCTS was chosen mainly because it is more familiar with its mathematical principles, and MCTS does not require a large amount of pre-training data and is suitable for direct application in complex environments. Although MCTS code takes time to write, it is more concise and direct than deep Q learning.  

Analysis: By choosing MCTS, we avoid the difficulties of deep Q learning in environment construction and large data requirements, and use the efficient search characteristics of MCTS in uncertain environments to ensure that the agent can make reasonable decisions in complex state spaces. 


# Future improvements

(1) Improvement suggestion 1: Enhanced UCB algorithm

Improvement content: Explore the use of other enhanced UCB algorithms, such as UCB-tuned or Bayesian UCB, to improve the accuracy of node selection.  

Implementation Plan:  

Algorithm research: In-depth study of different UCB variant algorithms to understand their theoretical basis and applicable scenarios.  

Code implementation: Implement these enhanced UCB algorithms in the existing MCTS framework and perform parameter tuning.  

Performance evaluation: Compare the performance of each UCB algorithm through multiple simulations and select the optimal UCB variant.  

Feasibility: The enhanced UCB algorithm can more accurately balance exploration and utilization, improving the overall performance of MCTS.  

(2) Improvement suggestion 2: Parallelize MCTS
Improvement content: Parallelize the MCTS algorithm to improve search efficiency and simulation times.  

Implementation Plan:  

Parallel framework selection: Choose an appropriate parallel computing framework, such as multi-threading or GPU parallel computing.  

Code rewriting: Refactor the MCTS code to support parallel simulation and node expansion.  

Synchronization mechanism: Design an efficient synchronization mechanism to ensure the consistency and reliability of data during parallel computing.  

Performance optimization: Optimize for parallel implementation and maximize the use of computing resources.  

Feasibility: Parallelizing MCTS can significantly increase the number of simulations and search speed, thereby improving the quality of decision-making.

