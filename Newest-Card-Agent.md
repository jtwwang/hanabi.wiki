The Newest Card Agent operates on the following simple heuristic:

* If agent receives a new hint, plays the newest card affected by the most recent hint.
* Otherwise, gives a hint about playable cards if the newest card affected is playable.
* Otherwise, discards oldest card.

Source: https://github.com/chikinn/hanabi/blob/master/players/newest_card_player.py

# Action Distribution
![](http://aidavis.org/img/hanabi-repo/NewestCardAgent.png)