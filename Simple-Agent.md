A simple rule-based provided by Deepmind and already present in [deepmind-learning-environment](https://github.com/deepmind/hanabi-learning-environment). It performs poorly on Hanabi, with average score of 0, taking an average of 13 steps in a two-players game. It follows these rules:
* plays a card if it is strictly playable - the exact rank and color must be in the fireworks.
* if not card can be played, give hints to others if they have a card that is strictly playable
* if no card can be hinted, discard the oldest card
* otherwise, play the oldest card.

# Action distribution
![Action distribution of Simple Agent](http://aidavis.org/img/hanabi-repo/SimpleAgentDistribution.png)