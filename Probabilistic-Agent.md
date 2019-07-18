# Probabilistic Agent
The probabilistic agent (PA) is a heuristic-based agent that makes the choice of the move accordingly to the probability of each card in its hand. By looking at its own observations, the agent takes into consideration the cards of the other player(s), the fireworks, the discard pile and the hints received. The agent uses these information to compute the probability of each card in its hand. 

Once each card in its hand is represented as a probability distribution over the possible cards, the agent computes whether is playable. In this way it obtains a single scalar number that represent the likelihood of each card to be playable. In the case of a tie between the probabilities of two cards, the oldest card is chosen. The agent consider the card with the maximum and minimum probability. Once it has these information, the agent chooses a move to take.

## Playing cards
If the card with maximum probability has a probability over 70%, and all life tokens, the agent play said card. The threshold is 80% if the agent has 2 tokens, while it's 100% with only 1 token remaining. If the probability is lower than the threshold, the card is not played (unless it cannot do otherwise).

## Giving hints
If no card can be played and there is a card that is playable in the hands of other players, a hint is given unless it's an illegal move.

## Discard cards
If no hint can be given, the agent discards the card that has the lowest probability of being playable. In the case of a tie, the oldest card is chosen. If the agent has all the information tokens, then it cannot discard any card and thus it plays a card. The card with highest probability is played.

## Action distribution
The image below represents the action distribution for the agent in self-play games. This visualization allows us to better compare the strategies of the different agents.
![Action distribution of the Probabilistic Agent](http://aidavis.org/img/hanabi-repo/ProbabilisticAgent.png)