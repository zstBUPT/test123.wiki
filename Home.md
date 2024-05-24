# UoM COMP90054 Contest Project

This Wiki can be used as external documentation to the project.
1. [Home and Introduction](Home)
2. [Design Choices (Offense/Defense)](Design-Choices)

    2.1 [Approach One](AI-Method-1)

    2.2 [Approach Two](AI-Method-2)

    2.3 [Approach Three](AI-Method-3)
3. [Evolution and Experiments](Evolution)
4. [Conclusions and Reflections](Conclusions-and-Reflections)


:这个github仓库包含了我们在完成[COMP90054 AI Planning for Autonomy](https://handbook.unimelb.edu.au/subjects/comp90054)课程的代码文件，设计三种agent来解决Splendor游戏。

Splendor游戏涉及复杂的决策和策略，要求玩家在有限的资源下进行最优的卡片购买和宝石获取，以达到最高分。我们的任务是开发一个自主的agent，通过至少三种AI技术来实现这一目标。
1.状态空间复杂性：
游戏状态包括当前可用的卡片、玩家拥有的宝石和贵族等信息。每个状态变化都可能导致大量的后续状态，需要有效的搜索和决策算法来处理。
2.决策难题：
代理需要在探索新动作和利用已知高价值动作之间进行平衡。动作选择不仅影响当前得分，还影响未来的策略和资源积累。
3.不确定性和对抗性：
对手的动作是不可预测的，对抗性决策增加了问题的复杂性。代理需要考虑对手可能的策略，并相应地调整自己的策略以最大化得分。
4.计算效率：
游戏状态空间巨大，纯粹的暴力搜索方法可能导致计算时间过长。需要结合启发式方法和高效的搜索算法来减少计算时间，提高决策效率。
通过详细和系统的分析，我们确定了使用三种AI技术（如Reinforcement Learning、MCTS和盲目搜索算法）来处理这些问题，以开发一个高效的自主Splendor代理团队。


## Team Members

List here the full name, email, and student number for each member of the team:

* Student 1's Full Name - Student email - UoM Student number
* Student 2's Full Name - Student email - UoM Student number
* Student 3's Full Name - Student email - UoM Student number

