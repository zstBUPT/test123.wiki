# Evolution of the approach

Experimental goals: Evaluate the performance of each technology in the Splendor game, including search efficiency, decision-making quality and stability.  


(1) Environment configuration:

Build the Splendor game environment to ensure that the agent can interact with the game system. Set game parameters, such as the number of players, card pile size, etc., to ensure the consistency of experimental conditions.

(2) Benchmark test:

Evaluate its performance in the game Splendor using the original algorithm under default settings (e.g. Random Action) as a baseline. The search efficiency, average score and decision accuracy of the benchmark algorithm are tested as a reference for comparison.  


(3) Single technology experiment:

Run the agent for each technique (blind search/heuristic search, MCTS, DQN) separately and record its performance. Test the performance of each technology in different game scenarios, including different numbers of players, different card pile sizes, etc.

(4) Comparative experiment:

Comparatively analyze the performance indicators of each technology, including search time, average score, winning rate, etc. Use statistical methods (such as t test, ANOVA analysis, etc.) to conduct significance analysis on the results to ensure the credibility of the experimental results.

(5) Hyperparameter tuning:

For hyperparameters that need to be adjusted (such as the number of simulations of MCTS and the learning rate of DQN), perform parameter search and tuning. Through methods such as grid search and Bayesian optimization, the optimal hyperparameter combination is found to improve algorithm performance.

(6) Stability test:

Conduct long-term stability tests for each technology to evaluate its stability and reliability in different scenarios. Analyze the performance fluctuations of the agent during long-term operation to ensure its reliability in practical applications.  

(7) Evaluation of experimental results:

Compare the performance of each technology under different indicators, including search efficiency, decision accuracy, stability, etc. Analyze the experimental results to find out the advantages and disadvantages of each technology and provide guidance for further optimization and improvement. Combined with actual application requirements, select the most suitable technology or technology combination to build an autonomous agent system.

Experimental results display:


Comparison of decision-making efficiency:
| Methods | Speed|
|-----------------|:-------------|
| Blind Search Algorithms | 3 Mov/Sec  |
| Monte Carlo Tree Search | 3.5 Mov/Sec|
| Reinforcement Learning | 1.5 Mov/Sec          |

Game winning rate comparison:
| Methods | winning rate|
|-----------------|:-------------|
| Blind Search Algorithms | 35%  |
| Monte Carlo Tree Search | 50%|
| Reinforcement Learning | 50%         |