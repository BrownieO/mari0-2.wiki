## Different strategies
### Maurice's original
In Maurice's repo, the interaction between Mario and a koopa is handled as follows:
* The koopa has data-only components hurtsByContact, stompable and kickable, and the active component truffleShuffle which reacts to the kick event
* Mario has the active counterparts of those components: isHurtByContact, stomps and kicks
* Mario reacts by himself to the events and merely sends events to the koopa
#### Potential problems
* The stompable and kickable components are duplicates. This separates the development effort.