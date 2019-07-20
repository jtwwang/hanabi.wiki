The SecondAgent is a rule-based agent with a average score in self-play around 14 pts. It is based on a very simple set of rules.
* If one of the cards in its hand is playable, it plays it.
* Otherwise, if any card on the hands of the other players is playable, it hints at that card
* If no card is playable or hintable, then it discards the oldest card
* Otherwise, it plays the oldest card.

# Action distribution
![Action distribution of the SecondAgent](http://aidavis.org/img/hanabi-repo/SecondAgentDistribution.png)