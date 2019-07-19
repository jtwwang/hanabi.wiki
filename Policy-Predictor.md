# The Ad-Hoc Challenge
The goal of this challenge is to create an agent that can observe 10 games of another unknown agent's self-play, and then replace one of the unknown agents with itself and attempt to maximize the score. One of the main obstacles of this challenge is "understanding" how the unknown agent thinks before devising a policy to cooperate with it.

# Purpose
In a cooperative game, it is important to adjust to the policies of your teammates. Assume, for example, that there is an optimal agent that scores perfectly every time in self-play. However, let's pair the optimal agent with a naive agent that only gives color hints about *unplayable* cards. The optimal agent, who is only equipped with a policy (how to respond to certain situations), will still respond to the random hints as if they were optimal, and likely playable. Quite obviously, this is a quick way to end the game with zero points. A policy predictor is necessary to understand the partner's intention and then adapt to it.

## Architecture
Our current policy predictor is a standard convolutional neural network with batch normalization and max pooling. The convolutional network is particularly effective because it takes advantage of spatial locality. Cards in a hand are encoded in bytes that are adjacent to each other, which are taken into consideration together because of the large filter.

## Performance
Our policy predictor predicts the provided Simple Agent (rule-based) with a 92% accuracy, and the Rainbow Agent (NN based) with 70% accuracy. [Insert image of accuracy graph]. For a basic prototype, this performance is satisfactory.

## Future Improvements
Another promising architecture is the Convolutional LSTM, which takes advantage of the time-series nature of the game. In order to efficiently predict an agent's policy in a limited 10 games, the network should be pre-trained on a diverse, larger dataset and then use transfer learning to learn the unknown agent.