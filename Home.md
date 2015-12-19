# **Implemented algorithm**

Algorithm is based on http://www.evolbio.mpg.de/~garcia/preprints/11.pdf paper.


### Input parameters:
* **&delta;** - game continuation probability
* **&alpha;** - population structure probability
* **steps_number** - how many times an evolution will be repeated.

### Pseudocode:
``` c++
    init_population()
    for(i=0; i<steps_number; i++) {
        match_players()
        play_repeated_game() 
        reproduction()
        mutation()
    }
```
### Description:

#### 1. init_population()

Creates initial population. Every player is created with a default strategy **Always Defect.**

#### 2. match_players()

Matches players into pairs - every player on the odd position is matched with his right side neighbour.

#### 3. play_repeated_game()

Plays a repeated game. First round is always played, next is played with a probability **&delta;**. 
Used payoff matrix (per one round):

 | Cooperate | Defect 
----|------|----
**Cooperate** | 2  | 0
**Defect** | 3  | 1

#### 4. reproduction()

Individuals for next generation are created in pairs. For the first individual in pair, every player from a parent population can be a parent with a probability proportional to payoff. With probability **&alpha;** a parent of the first individual is also a parent of the second individual. With probability **1-&alpha;** parent of the second individual is chosen analogously as for the first one.

#### 5. mutation()

Mutates players' strategies. Strategy is represented as finite state machine. During mutation state can be either added or deleted with equal probability, except strategy with one state - then state is added.

If a state is added, it is located after randomly selected state from strategy. If a state is deleted, all transitions to and from this state are randomly relinked.
Happens with fixed probability for all players.

# **Simulation results**

[[images/cooperation_30_runs_avg_10000_iters.png]]

Every pixel describes an average results for:
* 10000 steps,
* 1000 as population size,
* 0.001 mutation probability

### Average payoffs

Results of simulations with parameters:

* 200 as population size
* 100000 steps
* 0.001 mutation probability

<img src="/astanisz/ipd/wiki/images/alpha02delta02.jpg" align="left" height="47%" width="47%" >
<img src="/astanisz/ipd/wiki/images/alpha031_delta031.jpg" align="left" height="47%" width="47%" >


 <img src="/astanisz/ipd/wiki/images/alpha02delta055.jpg"  height="47%" width="47%" > 

<img src="/astanisz/ipd/wiki/images/alpha05delta08.jpg" align="left" height="47%" width="47%" >
<img src="/astanisz/ipd/wiki/images/alpha035delta08.jpg" align="left" height="47%" width="47%" >



# **2D idea**


We want to fit algorithm described above  to be used by [http://www.scalamas.agh.edu.pl/](scala-mas). This platform is designed for concurrent simulations. 

In basic implementation it uses "Arena" to manage individuals meetings. Individuals are situated on line and every one joins to the Arena. What we want to add to this implementation is to keep individuals in a grid and create more Arenas - one for part of a grid.

There will be no problem with comunication between Arenas - to reproduction we need only individual's right side neighbour - it will be in the same Arena.

### Basic implementation:

[[images/basic_impl.PNG]]


### 2D implementation:

[[images/enhanced_impl.PNG]]