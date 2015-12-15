# **Implemented algorithm**

Algorithm is based on http://www.evolbio.mpg.de/~garcia/preprints/11.pdf paper.


### Input parameters:
* **&delta;** - game continuation probability
* **&alpha;** - population structure probability
* **iterations_number** - how many times an evolution will be repeated.

### Pseudocode:
``` c++
    init_population()
    for(i=0; i<iterations_number; i++) {
        match_players()
        play_repeated_game() 
        reproduction()
        mutation()
    }
```
### Description:

#### 1. init_population()

Creates initial population. Every player is created with a default strategy **Always Defect.**

#### 2. play_repeated_game()

Plays a repeated game. First round is always played, next is played with a probability **&delta;**. 
Used payoff matrix (per one round):

 | Cooperate | Defect 
----|------|----
**Cooperate** | 2  | 0
**Defect** | 3  | 1

#### 3. reproduction()



#### 4. mutation()

Mutates players' strategies. Strategy is represented as finite state machine. During mutation state can be either added or deleted with equal probability, except strategy with one state - then state is added.

If a state is added, it is located after randomly selected state from strategy. If a state is deleted, all transitions to and from this state are randomly relinked.
Happens with fixed probability for all players.

# **Simulation results**