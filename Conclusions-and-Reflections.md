## Challenges  

## Conclusions and Learnings
Technical performance comparison:

(1) Compared with blind search/heuristic search: MCTS has significantly improved search efficiency and decision-making quality, mainly reflected in higher average scores and relatively shorter search time. This is because MCTS can effectively explore the state space and evaluate various possible actions through simulation to make more optimal decisions.  

(2) DQN relative to MCTS: DQN is slightly ahead of MCTS in average score, but the search time is longer. This indicates that DQN may be more flexible in the balance between exploration and exploitation and can better adapt to complex game environments. However, long searches of DQN may cause large performance fluctuations.


Analysis of the impact of hyperparameter tuning:

(1) Number of simulations of MCTS: By adjusting the number of simulations of MCTS, it is found that increasing the number of simulations within a certain range can improve the average score. However, when the number of simulations is too large, the search time may increase significantly and the performance improvement gradually slows down.  

(2) DQN learning rate: An appropriate learning rate can help DQN quickly converge to a stable strategy and improve the average score. However, too large a learning rate may lead to unstable training, overfitting and other problems, so appropriate adjustments are required.

Stability analysis:

In the stability test, it was found that MCTS and DQN performed relatively stably with small fluctuations, indicating that they have good adaptability to different game scenarios and state changes. However, blind search/heuristic search performs unstable in certain scenarios, which may be affected by insufficient heuristic function design or search strategy limitations.