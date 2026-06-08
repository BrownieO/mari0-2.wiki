# Purpose
This page will review previous strategies to deal with entity interactions and then derive a complete solution

# Problem
The player and enemies need to react differently to different damage types. Examples:

**Bowser**
1. Instakill: collapse
2. Inmolation: sink
3. Hurt: lose health, collapse if zero health
4. Kick and stomp: nothing

**Mario**
1. Instakill: die
2. Inmolation: die with special effect
3. Hurt: lose health, die if zero health
4. Kick and stomp: nothing

## Previous strategies
### Maurice's original
In Maurice's repo, the interaction between Mario and a koopa shell is handled as follows:
* The shell has data-only components hurtsByContact, stompable and kickable, and the active component truffleShuffle which reacts to the kick event
* Mario has the active counterparts of those components: isHurtByContact, stomps and kicks
* Mario reacts by himself to the events and merely sends events to the shell
### Advantages
* Only Mario lifts the heft of the game
* Components are independent
* Mix-and-match possible
#### Drawbacks
* The stomps and kicks components are duplicates. This separates the development effort.
#### Solutions
* Delete the duplicate stomp block and listen to both kicked and getStomped events inside truffleShuffle

### Brownie's first additions
- New getHurt event triggered by isHurtByContact and other components
- New getKilled event triggered by new isKilledByLava and lucky star
- New is X on hurt components
- New losesLifeOn component
- New enemyHealth component which also handles getKilled

### Drawbacks
* This system was made ad-hoc, is inconsistent and not scalable
* The getHurt event is too broad

## Useful elements
The elements needed are all implemented. The only thing needed is a proper usage of them. These are:
- Tag components
- Active components
- Damage events
- Component parameters to specify cause and effect (found in transform)

# Proposal 1
## Backend
Entities and systems don't know each other. Components simply fire events on certain cases, e.g. fire a "hurtPlayer" event on contact.
Receiving components handle the effect of each event. E.g. Mario collapses with a "crush" event or Bowser loses life with a "playerProjectile" event.
## Frontend
An Excel sheet is made to find the most common effects of each event and the results are used to make the defaults of the acting components (with metatables?).
## Potential improvements
- Make players fire the events to themselves and only leave a tag table to enemies (what about obstacles such as skewers?)

