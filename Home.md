Welcome to the reinforcement wiki!
MC policy evaluation

![](http://incompleteideas.net/book/ebook/pseudotmp3.png)

policy to be evaluated: e.g. 1 blackjack player should take action hit when its cards on hand sums less than 20 and take action stand when its cards on hand sums is 20 or 21
State value function: e.g. 
An episode e.g.: play blackjack game for 10000 times or 500000 times

### Monte Carlo ES: A Monte Carlo control algorithm assuming exploring starts
![](http://incompleteideas.net/book/ebook/pseudotmp4.png)

- starts that include all possibilities. In this case one simply picks the dealer's cards, the player's sum, and whether or not the player has a usable ace, all at random with equal probability. 
- As the initial policy we use the policy evaluated in the previous blackjack example, that which sticks only on 20 or 21.
- The initial action-value function can be zero for all state-action pairs.

![](http://incompleteideas.net/book/ebook/pseudotmp8.png)