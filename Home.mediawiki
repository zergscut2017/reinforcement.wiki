Welcome to the reinforcement wiki!
MC policy evaluation

![](http://incompleteideas.net/book/ebook/pseudotmp3.png)

policy to be evaluated: e.g. 
`_# policy for player_`
`_policyPlayer = np.zeros(22)_`
`_for i in range(12, 19):_`
    `_policyPlayer[i] = ACTION_HIT_`
`_#for i in range(17, 21):_`
`_#    policyPlayer[i] = ACTION_STAND_`
`_policyPlayer[20] = ACTION_STAND_`
`_policyPlayer[21] = ACTION_STAND_`
`_# function form of target policy of player_`
`_def targetPolicyPlayer(usableAcePlayer, playerSum, dealerCard):_`
    `_return policyPlayer[playerSum]_`


![](http://incompleteideas.net/book/ebook/pseudotmp8.png)