# AI Method 3 -Reinforcement Learning
——

# Justification Technique Selected
Problem modeling: Model the Splendor game as a Markov decision process (MDP), where the state represents the current situation of the game, the actions represent the actions that the player can take, the reward represents the immediate score of the game, and the goal is to learn a strategy that makes accumulation The biggest reward. DQN processes high-dimensional state spaces through deep learning methods, can automatically extract features and learn optimal strategies, and is suitable for complex game environments. The design of experience replay and exploration strategies further enhances training effects and decision-making quality.    

Implement the design:

1. Deep neural network:

Design decision: Build a deep Q network (DQN) to estimate the value (Q-value) of each state-action pair.  

Implementation details: Design a neural network whose input is the game state and whose output is the Q value of all possible actions, and use the experience replay mechanism for training.

2. Experience playback:

Design decision: Use the experience replay mechanism to store the agent's experience, and randomly extract small batches of data from it during training to break data correlation and improve training effects.  

Implementation details: Maintain a fixed-size experience pool. After each action, the current experience (state, action, reward, next state) is stored in the pool. During training, a batch of experiences are randomly selected for network update.  

3. Explore strategies:

Design decision: Use the ε-greedy strategy to balance exploration and utilization during the training process, that is, randomly select actions (exploration) with a certain probability, and select the action with the highest Q value (exploitation) the rest of the time.  

Implementation details: Gradually reduce the ε value, so as to explore more in the early stage and make more use of learned knowledge in the later stage.


# Advantages & Disadvantages 
--Advantage:  

(1) Automatic feature extraction:

Deep Q-learning can automatically extract features from high-dimensional inputs and is suitable for complex state spaces.  

(2) Online learning ability:

Agents can continuously improve their strategies and adapt to changes in the environment through continuous learning.  

(3) High performance potential:

DQN can effectively stabilize the training process through technologies such as experience replay and target network, and has high performance potential.  

——Disadvantages:

(1) Training is complex and time-consuming:

The training process of DQN is complex and time-consuming, requiring a large amount of computing resources and time to train deep neural networks.  

(2) Difficulty in balancing exploration and utilization:

How to balance exploring new actions and leveraging existing knowledge is a challenge, and the ε-greedy strategy may require frequent adjustments.  

(3) Rely on a large amount of data:

DQN requires a large amount of training data to learn effective policies and may perform poorly when there is insufficient data.  

(4) Overfitting risk:

During the training process, if there is not enough diverse data, DQN may overfit the training data, resulting in unstable performance in the actual environment.



# Solved Challanges
(1) Challenge 1: Complex environment construction

Problem: The complexity of the Splendor system makes it difficult to build and run a reinforcement learning environment, requiring the necessary code to be extracted to automatically run multiple trainings.  

Solution: Through detailed analysis of the Splendor system code, extract the necessary environment interaction interfaces, and build a simulation environment to ensure that the deep Q learning algorithm can automatically run and train in this environment.  

Analysis: Although the initial environment construction takes a long time, once the construction is completed, the subsequent training process can be run automatically, providing a solid foundation for DQN training and optimization.  

(2) Challenge 2: Slow convergence speed

Problem: The training convergence speed of deep Q-learning network is slow, and it may take a long time to train to achieve satisfactory results.  

Solution: Optimize the training process by adjusting hyperparameters such as learning rate and batch size. At the same time, experience replay and target network mechanisms are introduced to stabilize the training process and avoid overfitting.  

Analysis: These optimization measures significantly improve training efficiency and model stability, ensuring that DQN can converge and learn effective strategies within a reasonable time. At the same time, the experience replay mechanism breaks the data correlation and further improves the training effect. 



# Future improvements
(1) Improvement suggestion 1: Double DQN

Improvement content: The double DQN algorithm is introduced to reduce overestimation bias and stabilize the training process by using two Q networks.  

Algorithm research: In-depth study of the principles and implementation details of the double DQN algorithm.  

Model building: Add a target network to the existing DQN framework and regularly update the parameters of the target network.  

Code implementation: Implement the training and update mechanism of dual DQN, and perform hyperparameter tuning.  

Experimental verification: Verify the effect of double DQN through experiments and compare its performance difference with the original DQN.  

Feasibility: Double DQN has been proven in theory and practice to effectively reduce overestimation bias and improve training effects.  

(2) Improvement suggestion 2: Prioritize experience playback

Improvement content: Use the priority experience playback mechanism to prioritize experiences with high TD errors for training to improve learning efficiency.  

Algorithm research: Study the theoretical basis and implementation methods of priority experience playback.  

Data structure design: Design data structures that support priority scheduling, such as priority queues.  

Code implementation: Introduce priority scheduling into the existing experience playback mechanism, and adjust the sampling and update strategies.  

Experimental verification: Evaluate through experiments the impact of priority experience replay on training speed and effect, and adjust relevant parameters.  

Feasibility: Prioritized experience replay has been widely used in deep reinforcement learning, which can significantly improve learning efficiency and performance. 


