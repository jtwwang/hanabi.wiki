In the paper [The Hanabi Challenge: A New Frontier for AI Research](
https://arxiv.org/abs/1902.00506), the authors describe Learning Agents for Hanabi. Among them, Rainbow Agent is described as follow:

"Rainbow [36] is a state of the art agent architecture for
deep RL on the Arcade Learning Environment. It combines some of the key
innovations that have been made to Deep Q-Networks (DQN) [37] over the last
few years, resulting in a learning algorithm that is both sample efficient and
achieves high rewards at convergence. In our benchmark we use a multi-agent
version of Rainbow, based on the Dopamine framework [38]. In our code the
agents controlling the different players share parameters. 

Our Rainbow agent is feedforward and does not use any observation stacking outside of the last action,
which is included in the current observation.
Our Rainbow agent uses a 2-layer MLP of 512 hidden units each to predict
value distributions using distributional reinforcement learning [39]. Our batch
size, i.e., the number of experience tuples sampled from the replay buffer per
update, is 32, and we anneal the *epsilon* of our *epsilon*-greedy policy to 0 over the course
of the first 1000 training steps. We use a discount factor, *gamma*, of 0.99 and apply
prioritized sampling [40] for sampling from the replay buffer. Finally, our
value distributions are approximated as a discrete distribution over 51 uniformly
spaced atoms."

### References

[36] M. Hessel, J. Modayil, H. van Hasselt, T. Schaul, G. Ostrovski, W. Dabney,
D. Horgan, B. Piot, M. G. Azar, D. Silver, Rainbow: Combining improvements
in deep reinforcement learning, CoRR abs/1710.02298.

[37] V. Mnih, K. Kavukcuoglu, D. Silver, A. A. Rusu, J. Veness, M. G.
Bellemare, A. Graves, M. Riedmiller, A. K. Fidjeland, G. Ostrovski,
et al., Human-level control through deep reinforcement learning, Nature
518 (7540) (2015) 529{533.

[38] P. S. Castro, S. Moitra, C. Gelada, S. Kumar, M. G. Bellemare, Dopamine:
A research framework for deep reinforcement learning, arXiv.

[39] M. G. Bellemare, W. Dabney, R. Munos, A distributional perspective on
reinforcement learning, in: Proceedings of the International Conference on
Machine Learning, 2017.

[40] T. Schaul, J. Quan, I. Antonoglou, D. Silver, Prioritized experience replay,
in: International Conference on Learning Representations, 2016.
