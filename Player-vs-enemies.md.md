## Problem
The player and enemies need to react differently to different damage types. Examples:

**Bowser**
1. Instakill: collapse and trigger victory
2. Inmolation: sink and trigger victory
3. Hurt: lose health, collapse if zero health
4. Kick and stomp: nothing

**Mario**
1. Instakill: die
2. Inmolation: die with special effect
3. Hurt: lose health, die if zero health
4. Kick and stomp: nothing

## Different strategies
### Maurice's original
In Maurice's repo, the interaction between Mario and a koopa is handled as follows:
* The koopa has data-only components hurtsByContact, stompable and kickable, and the active component truffleShuffle which reacts to the kick event
* Mario has the active counterparts of those components: isHurtByContact, stomps and kicks
* Mario reacts by himself to the events and merely sends events to the koopa
#### Potential drawbacks
* The stompable and kickable components are duplicates. This separates the development effort.