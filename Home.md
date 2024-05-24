# UoM COMP90054 Contest Project

This Wiki can be used as external documentation to the project.
1. [Home and Introduction](Home)
2. [Design Choices (Offense/Defense)](Design-Choices)

    2.1 [Approach One](AI-Method-1)

    2.2 [Approach Two](AI-Method-2)

    2.3 [Approach Three](AI-Method-3)
3. [Evolution and Experiments](Evolution)
4. [Conclusions and Reflections](Conclusions-and-Reflections)


This github repository contains the code files we completed the [COMP90054 AI Planning for Autonomy] (https://handbook.unimelb.edu.au/subjects/comp90054) course, designing three agents to solve the Splendor game。

The Splendor game involves complex decisions and strategies, requiring players to make optimal card purchases and gem acquisitions with limited resources to achieve the highest score. Our task is to develop an autonomous agent that achieves this goal through at least three AI technologies.
1. State space complexity:
The game state includes information such as currently available cards, gems and nobles owned by the player. Each state change may lead to a large number of subsequent states, requiring efficient search and decision-making algorithms to handle.
2. Decision-making problems:
Agents need to balance exploring new actions and exploiting known high-value actions. Action selection not only affects the current score, but also affects future strategies and resource accumulation.
3. Uncertainty and confrontation:
The opponent's actions are unpredictable, and adversarial decision-making increases the complexity of the problem. The agent needs to consider the possible strategies of its opponent and adjust its own strategy accordingly to maximize the score.
4. Computational efficiency:
The game state space is huge, and purely brute force search methods may result in too long computation times. Heuristic methods and efficient search algorithms need to be combined to reduce calculation time and improve decision-making efficiency.  

Through detailed and systematic analysis, we identified three AI technologies (Reinforcement Learning, MCTS, and blind search algorithms) to use to deal with these problems to develop an efficient autonomous Splendor agent team.


## Team Members

List here the full name, email, and student number for each member of the team:

* Student 1's Full Name - Student email - UoM Student number
* Student 2's Full Name - Student email - UoM Student number
* Student 3's Full Name - Student email - UoM Student number

