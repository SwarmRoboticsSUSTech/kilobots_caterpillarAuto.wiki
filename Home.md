# A PSO (Particle Swarm Optimization) inspired automatic caterpillar chain based on Kilobots

kilobots_caterpillarAuto is a PSO (Particle Swarm Optimization) inspired automatic caterpillar chain based on Kilobots. The final result is that a chain of Kilobots move automatically like a caterpillar.

[![PSO-Caterpillar-Kilobot Demo Video]](https://www.youtube.com/watch?v=n_EGaZvJwH)

This work is done by the OPAL Laboratory, SUSTech, China. And a wiki is accessible for this project.


## Form a chain.

To let a swarm of kilobts resemble a capterpillar to move in one direction automatically, each Kilobot needs to identify its forerunner or leader and its follower. That is to say, each Kilobot must have the sense of direction. On the other hand, a real caterpillar always moves its tail first, and then its front part. In this sense, the tail is like a motivator which motivate the caterpillar's movement. In another word, the front part of a caterpillar is motivated by its rear part. So, in the following and the codes, we call a Kilobot's follower "**motivator**", and its leader or forerunner "**motivated**".

### Mechanism

Set the "kilo_uid" of one specific Kilobot to be 0 through the Kilobots Toolkit "kilogui". Put it at the faremost tail of the Kilobots caterpillar. We can call this specific Kilobot the "SEED".

Let the gradient of SEED to be 0. Then the gradient of the nearest Kilobot to SEED is 1. And the gradient of the second nearest Kilobot to SEED is 1, until the foremost Kilobot of the caterpillar chain whose gradient is the maxest one, say n. In this way, a Kilobot can identify its motivator and motivated. 

In the codes, once the SEED is put at the tail end of the line, the gradient order can be formed automatically and can recover itself with Kilobots member added, deleted or position changed.


## A PSO (Particle Swarm Optimization) [1, 2] inspired caterpillar chain.

Each Kilobot in the caterpillar chain can been seen as a particle in PSO, X = [*x_1*, *x_2*, ..., *x_n*] where *x_i* is the position of the *i*-th Kilobot. In PSO, the particles are manipulated according to the following equations [2]:
``` 
v_i = w * v_i + c_1 * rand() * (p_i - x_i) + c_2 * Rand() *  (p_g - x_i)  (1)

x_i = x_i + v_i (2)
```
where *v_i* is the changing rate of the *i*-th particle's position, i.e. its velocity,  *p_i* is the best previous position (the position giving the best fitness value) of the *i*-th particle, *p_g* is the best position of all the particles in the population X, c_1 and c_2 are two constants, rand() and Rand() are two random functions that generate random numbers, and *w* is the inertia weight which is used to balance the local and global searching in the Particle Swarm Optimization (PSO).

However, in this Kilobot based automatic caterpillar project, there is not the shared global best position information *p_g* among Kilobots. Thus, in the first equation (1) *w* = 1 and the third part is eliminated as this: 

``` 
v_i = v_i + c_1 * rand() * (p_i - x_i)  (1)

x_i = x_i + v_i (2)
```

In particular, in the Kilobots caterpillar chain, *x_i* represents the position of the *i*-th Kilobot, *v_i* represents the specific motion of the *i*-th Kilobot, and *p_i* is the best previous position of the *i*-th Kilobot. Thus, 

* The first part of equation (1) means that the next motion of the *i*-th Kilobot is based on its current motion; 
* The second part of equation (1) means that the next motion of the *i*-th Kilobot is affected by the difference between its current position and its previous best position.
* The equation (2) means that the next position of the *i*-th Kilobot is determined by its current position and its next motion.

Specifically, to a Kilobot, 

* The motion *v_i* can be encoded as a set {LEFT, FORWARD, RIGHT};
* The position *x_i* can be encoded as a vector [*distance_to_motivated*, *distance_line*], where *distance_line = distance_to_motivated + distance_to_motivator*. So, the previous best position *p_i* can be represented as [*distance_to_motivated_best*, *distance_line_best*]. 

Noting that the relation among *v_i*, *x_i*, and *p_i* are not quantative but qualitative based on the above encoding. Thus these two equations are further modified as this:

``` 
v_i = f_1(v_i, f_diff(p_i - x_i))  (1)

x_i = f_2(x_i, v_i) (2)
```

The above equations means that the next motion of the *i*-th Kilobot is determined by its current motion and the difference between its current position and its previous best position where the difference function is defined by f_diff, while the next position of the *i*-th Kilobot is determined by its current position and its next motion. Further, the functions f_1, f_diff and f_2 is defined based on the following 6 * 6 decision-making matrix.

### Note:
The position *x_i* is encoded as a vector [*distance_to_motivated*, *distance_line*]. This is because in practice, we find that the hardest thing for the Kilobot caterpillar to move automatically is to keep each Kilobot follow its motivated and do not get lost. If only the motivated exists in each Kilobot's eye, the middle Kilobot easily get in front of or to the side of its motivated and thus too far away from its motivator since a Kilobot has no sense of direction. In this way, the caterpillar chain can be easily damaged. Therefore, each Kilobot has to consider the existence of both its motivated and motivator in the same time. That is to say, each Kilobot has two dependent objectives: 
1. Getting closer to the motivated (represented as distance_to_motivated); 
2. Keep in the line formed by its motivated and motivator (represented as distance_line). 



## 6 * 6 decision-making matrix:

The motion of one specific Kilobot is determined by its current state to its motivator and motivated.

1. The first logic is represented as "logic_1", which has three values:
* **NEARER** (distance_to_motivated < distance_to_motivated_best)
* **EQUAL** (distance_to_motivated == distance_to_motivated_best)
* **FARER** (distance_to_motivated > distance_to_motivated_best)

2. The second logic is represented as "logic_2", which has two values:
* **INLINE** (distance_line <= distance_line_best)
* **OUTLINE** (distance_line > distance_line_best)

3. If logic = logic_1 && logic_2, then "logic" have six values:
* **NEARER_INLINE** (NEARER && INLINE)
* **NEARER_OUTLINE** (NEARER && OUTLINE)
* **EQUAL_INLINE** (EQUAL && INLINE)
* **EQUAL_OUTLINE** (EQUAL && OUTLINE)
* **FARER_INLINE** (FARER && INLINE)
* **FARER_OUTLINE** (FARER && OUTLINE)

Further, the difference between the best position *p_i* and the current position *x_i* of the *i*-th Kilobot is defined as the transfer logic between the last_logic to the current_logic.
Thus, we can obtain the decision-making matrix as a 6 * 6 matrix.

* The diagonal elements are "remain".     
```javascript
// The situation keeps unchanged, no good, no bad. So keep it as it is.
// The diagonal elements are "remain".
if (current_logic == last_logic)
    remain_move();
```

last_logic -> | current_logic | | | | | |
---------- | -------------| - | - | - | - | - |
~ | NEARER_INLINE | NEARER_OUTLINE | EQUAL_INLINE | EQUAL_OUTLINE | FARER_INLINE | FARER_OUTLINE 
NEARER_INLINE | remain |  |  |  |  | 
NEARER_OUTLINE |  | remain |  |  |  |  |
EQUAL_INLINE |  |  | remain | |  |  |
EQUAL_OUTLINE |  |  |  | remain |  |  |
FARER_INLINE |  |  |  |  | remain |  |
FARER_OUTLINE |  |  |  |  |  | remain |

* The first column elemtns are "remain".
``` javascript
if (current_logic == last_logic)
    remain_move();
// My current situation is the best NEARER_INLINE.
// Thus what I need to do is to keep it.
// The first column elemtns are "remain".
else if (current_logic_1 = NEARER_INLINE)
    remain_move();
```

last_logic -> | current_logic | | | | | |
---------- | -------------| - | - | - | - | - |
~ | NEARER_INLINE | NEARER_OUTLINE | EQUAL_INLINE | EQUAL_OUTLINE | FARER_INLINE | FARER_OUTLINE 
NEARER_INLINE | remain |  |  |  |  | 
NEARER_OUTLINE | remain | remain |  |  |  |  |
EQUAL_INLINE | remain |  | remain | |  |  |
EQUAL_OUTLINE | remain |  |  | remain |  |  |
FARER_INLINE | remain |  |  |  | remain |  |
FARER_OUTLINE | remain |  |  |  |  | remain |

* The last column  elements are "opposite" except the last one.
``` javascript
if (current_logic == last_logic)
    remain_move();
else if (current_logic == NEARER_INLINE)
    remain_move();
// My current situation is the worset FARER_OUTLINE.
// Thus what I need to do is to opposite my movement to improve it, 
// except my last state is also FARER_OUTLINE.
// The last column  elements are "opposite" except the last one.
else if (current_logic == FARER_OUTLINE)
    opposite_move();
```

last_logic -> | current_logic | | | | | |
---------- | -------------| - | - | - | - | - |
~ | NEARER_INLINE | NEARER_OUTLINE | EQUAL_INLINE | EQUAL_OUTLINE | FARER_INLINE | FARER_OUTLINE 
NEARER_INLINE | remain |  |  |  |  | opposite
NEARER_OUTLINE | remain | remain |  |  |  | opposite 
EQUAL_INLINE | remain |  | remain | |  | opposite
EQUAL_OUTLINE | remain |  |  | remain |  | opposite
FARER_INLINE | remain |  |  |  | remain | opposite
FARER_OUTLINE | remain |  |  |  |  | remain | 

* The first row elements except the first one is "opposite".
``` javascript
if (current_logic == last_logic)
    remain_move();
else if (current_logic == NEARER_INLINE)
    remain_move();
else if (current_logic == FARER_OUTLINE)
    opposite_move();
// The last situation is the best NEARER_INLINE.
// Thus the situation is becoming worse. So I need to opposite my movement.
// The first row elements except the first one is "opposite".
else if (last_logic == NEARER_INLINE)
    opposite_move();
```

last_logic -> | current_logic | | | | | |
---------- | -------------| - | - | - | - | - |
~ | NEARER_INLINE | NEARER_OUTLINE | EQUAL_INLINE | EQUAL_OUTLINE | FARER_INLINE | FARER_OUTLINE 
NEARER_INLINE | remain | opposite | opposite | opposite | opposite | opposite
NEARER_OUTLINE | remain | remain |  |  |  | opposite 
EQUAL_INLINE | remain |  | remain | |  | opposite
EQUAL_OUTLINE | remain |  |  | remain |  | opposite
FARER_INLINE | remain |  |  |  | remain | opposite
FARER_OUTLINE | remain |  |  |  |  | remain | 

* The last row elements are "remain".
``` javascript
if (current_logic == last_logic)
    remain_move();
else if (current_logic == NEARER_INLINE)
    remain_move();
else if (current_logic == FARER_OUTLINE)
    opposite_move();
else if (last_logic == NEARER_INLINE)
    opposite_move();
 // My last situation is the worset FARER_OUTLINE.
 // Thus what I can do is keep to it 
 // to prevent the fluctuation caused by frequently changing my movement
 // if "remain" is replaced by "opposite".
 // Meanwhile keeping my movement unchanged means 
 // I am circling around hoping to improve the current situation.
// The last row elements are "remain".
else if (last_logic == FARER_OUTLINE)
    remain_move();
```

last_logic -> | current_logic | | | | | |
---------- | -------------| - | - | - | - | - |
~ | NEARER_INLINE | NEARER_OUTLINE | EQUAL_INLINE | EQUAL_OUTLINE | FARER_INLINE | FARER_OUTLINE 
NEARER_INLINE | remain | opposite | opposite | opposite | opposite | opposite
NEARER_OUTLINE | remain | remain |  |  |  | opposite 
EQUAL_INLINE | remain |  | remain | |  | opposite
EQUAL_OUTLINE | remain |  |  | remain |  | opposite
FARER_INLINE | remain |  |  |  | remain | opposite
FARER_OUTLINE | remain | remain | remain | remain | remain | remain | 

* Other elements: definite ones.
``` javascript
if (current_logic == last_logic)
    remain_move();
else if (current_logic == NEARER_INLINE)
    remain_move();
else if (current_logic == FARER_OUTLINE)
    opposite_move();
else if (last_logic == NEARER_INLINE)
    opposite_move();
else if (last_logic == FARER_OUTLINE)
    remain_move();
// One logic keeps unchanged while the other one is changing.
else if (last_logic_1 == current_logic_1)
    // The situation is definitely getting better.
    if (last_logic_2 >= current_logic_2)
        remain_move();
    // The situation is definitely getting worse.
    else
        opposite_move();
else if (last_logic_2 == current_logic_2)
    // The situation is definitely getting better.
    if (last_logic_1 >= current_logic_1)
        remain_move();
    // The situation is definitely getting worse.
    else
        opposite_move();
```

last_logic -> | current_logic | | | | | |
---------- | -------------| - | - | - | - | - |
~ | NEARER_INLINE | NEARER_OUTLINE | EQUAL_INLINE | EQUAL_OUTLINE | FARER_INLINE | FARER_OUTLINE 
NEARER_INLINE | remain | opposite | opposite | opposite | opposite | opposite
NEARER_OUTLINE | remain | remain |  | opposite |  | opposite 
EQUAL_INLINE | remain |  | remain | opposite | opposite | opposite
EQUAL_OUTLINE | remain | remain | remain | remain |  | opposite
FARER_INLINE | remain |  | remain |  | remain | opposite
FARER_OUTLINE | remain | remain | remain | remain | remain | remain | 

* Other elments: subjectively determined ones.
``` javascript
if (current_logic == last_logic)
    remain_move();
else if (current_logic == NEARER_INLINE)
    remain_move();
else if (current_logic == FARER_OUTLINE)
    opposite_move();
else if (last_logic == NEARER_INLINE)
    opposite_move();
else if (last_logic == FARER_OUTLINE)
    remain_move();
else if (last_logic_1 == current_logic_1)
    if (last_logic_2 >= current_logic_2)
        remain_move();
    else
        opposite_move();
else if (last_logic_2 == current_logic_2)
    if (last_logic_1 >= current_logic_1)
        remain_move();
    else
        opposite_move();
// One logic is getting better while the other one is getting worse.
// This situation is recognized as getting worse.
// So opposite my movement. 
else
    opposite_move();
```

last_logic -> | current_logic | | | | | |
---------- | -------------| - | - | - | - | - |
~ | NEARER_INLINE | NEARER_OUTLINE | EQUAL_INLINE | EQUAL_OUTLINE | FARER_INLINE | FARER_OUTLINE 
NEARER_INLINE | remain | opposite | opposite | opposite | opposite | opposite
NEARER_OUTLINE | remain | remain | opposite | opposite | opposite | opposite |
EQUAL_INLINE | remain | opposite | remain |opposite | opposite | opposite |
EQUAL_OUTLINE | remain | remain | remain | remain | opposite | opposite |
FARER_INLINE | remain | opposite | remain | opposite | remain | opposite |
FARER_OUTLINE | remain | remain | remain | remain | remain | remain |

In the end, the above matrix is the final 6 * 6 decision-making matrix.

## References:

[1] Kennedy, J., and R. C. Eberhart. "(1995). Particle Swarm Optimization." IEEE International Conference on Neural Networks (Perth, Australia), IEEE Service Center, Piscataway, NJ. 1942.

[2] Shi, Yuhui, and Russell Eberhart. "A modified particle swarm optimizer." Evolutionary Computation Proceedings, 1998. IEEE World Congress on Computational Intelligence., The 1998 IEEE International Conference on. IEEE, 1998.


## Acknowledgements

Thanks to the tutorial labs for the Kilobot platform at https://www.Kilobotics.com/labs and the whole codes except the main source file "caterpillarAuto.c" are provided by https://github.com/SSR-Harvard/Kilobotics-labs.
