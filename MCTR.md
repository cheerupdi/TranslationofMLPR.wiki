# MCTR
## 1. 소개

 몬테카를로는 decision space에서 랜덤 샘플들을 통해 얻어진 도메인의 최적의 결정을 찾기 위한 방법이며 결과에 따른 search tree를 만들게 됩니다. 특히 게임이나 계획문제처럼 연속적인 결정문제로서 표현될 수 있는 AI분야에서 이미 심오한 영향을 끼치고 있습니다.
 MCTS가 처음 발견된 이후 5년동안은 AI 연구에 좀더 초점이 맞춰져 있었습니다. Computer Go 도전 과제의 성과에 자극받은 연구자들은 현재 MCTS가 성공하고 실패 할 때를 이해하고 기본 알고리즘을 확장하고 수정하는 과정에 있습니다. 이러한 개발은 MCTS가 선택의 도구로써 게임 및 기타 의사 결정 응용 프로그램의 범위를 크게 넓히고 성능을 한 단계 높여주도록 합니다. MCTS는 더 많은 컴퓨팅 성능으로 인해 일반적으로 더 나은 성능을 제공하는 statistical anytime algorithm입니다. 또한 도메인 지식이 거의 또는 전혀없는 상태에서 사용할 수 있으며 다른 기술이 실패한 어려운 문제에 성공했습니다. 여기에서 우리는 MCTS를 사용하여 새로운 문제를 해결하는 방법과 tree와 directed graph를 검색하는 이 강력한 접근법을 조사해 볼 것입니다.

### 1.1 개요
 기초적인 MCTS 프로세스는 개념적으로 봤을 때 Fig.1 처럼 매우 간단합니다. 트리는 노드가 증가하는 비대칭 형태를 가지고 있습니다. 알고리즘이 반복할때마다 현재 tree의 most urgent node를 찾는 tree policy가 사용됩니다. tree policy는 exploration 고려사항을 맞추기 위한 시도를 합니다.(그림을 보면 아직 샘플들이 잘 모이지 않은걸 볼 수 있습니다.) 그리고 exploitation도 고려하려는 시도도 하죠.(look in areas which appear to be promising). 선택된 노드로부터 simulation은 시작되고 search tree는 결과에 맞춰서 업데이트 됩니다. 여기에는 선택된 노드로부터 얻어진 action과 일치하는 자식 노드의 추가, 조상노드의 statistics 내용을 업데이트 하는 내용이 포함되어 있습니다. 이동들(Moves)은 몇 기본정책(default policy)에 따라 simulation동안 만들어집니다. 가장 간단한 경우에는 uniform random moves를 만듭니다. MCTS의 가장 큰 이점은 요구되는 도메인 지식의 양을 크게 줄이는 depth-limited minimax search 처럼 중간 상태의 값을 평가할 필요가 없다는 것입니다. 오직 말단 상태의 각 끝자락 simulation의 값이 필요합니다.

### 1.2 의의(Importance)
 몬테카를로 방법은 수치적 알고리즘에서 오래된 역사를 가지고 있으며 게임플레잉 AI 같은 곳에서 큰 성공을 거두었습니다. 특히 Scrabble게임, Bridge게임 같은 불비정보게임(imperfect information games)에서 그렇습니다. 하지만 MCTS에 대한 관심의 상당 부분을 담당하고있는 tree-building 과정에서 MC 방법의 재귀적 적용을 통해 바둑에서도 실제로 성공했습니다. 이것은 바둑이 인간 플레이어가 컴퓨터 플레이어보다 훨씬 앞서있는 몇 안되는 고전 게임 중 하나이기 때문입니다. MCTS는 인간과 컴퓨터플레이어의 갭을 줄이는데 큰 공헌을 하였고 이제는 바둑 고수와도 비견이 되는 수준입니다. 바둑은 컴퓨터가 플레이하기 참 어려운 게임입니다. 왜냐면 높은 가지 요인, 깊은 트리를 가지고 있으며 non-terminal 보드 위치에 대해 알려진 신뢰성있는 휴리스틱 값 기능이 없기 때문입니다.
 요 몇년동안, MCTS는 일반적인 게임, real-world planning, 최적화 및 제어 문제에서 구체적인 성과를 거두었으며. AI 연구자들의 중요한 분야로서 자리매김하고 있습니다. 아주 작은 특정 도메인 지식으로도 의사결정 할 수 있는 에이전트를 제공할 수 있으며 선택적인 샘플링 접근법은 어떻게 다른 알고리즘이 결합될 수 있고 잠재적으로 발전할 수 있는지에 대한 시각을 제공해줄 것입니다. 앞으로 다가올 10년뒤에 우리는 많은 연구자들에게 MCTS가 더욱 포커스가 맞춰지리라 전망하고 있으며, 다양한 종류의 분야에서 많은 문제들의 해결방법으로 쓰여지리라 보고 있습니다.

### 1.3 목표(Aim)
 이 논문은 2011년도 MCTS연구의 포괄적인 서베이입니다. 이 논문은 MCTS의 배후에 깔려있는 수학적인 내용도 포함하여, 알고리즘 그 자체, 다양한 변화와 향상, 그리고 특정 분야(domain)에서의 성능까지 기재합니다. 우리는 MCTS연구의 깊고 넓은 내용과 미래 발전을 위한 놀라운 잠재능력을 전달하려고 하며, 지금까지 발생해 온 흔한 테마를 준비했습니다.

### 1.4 구조(Structure)
Section 2에서 우리는 MCTS를 위한 단계를 설정하는 표기법과 용어를 소개하며 AI와 게임의 중점적인 개념을 제시합니다.

Section 3에서 MCTS 알고리즘과 그것의 핵심 컴포넌트들이 자세하게 기술될 것입니다.

Section 4는 지금까지 제시되온 주요 변종(Variations)을 설명할 것입니다.

Section 5에서는 search tree의 경로를 찾고 구축하는 tree policy의 개선 사항을 고려해보도록 하죠.

Section 6에서는 다른 개선 사항, 특히 시뮬레이션 및 역전파 단계를 고려합니다.

Section 7에서는 게임과 다른 영역 모두에서 MCTS가 적용된 주요 응용 프로그램을 조사합니다.

Section 8에서는 MCTS의 장단점을 알아보고 MCTS가 적용된 분야를 더 살펴보며 요약정리 하겠습니다.

1. Introduction
    Overview; Importance; Aim; Structure

2. Background
    1. Decision Theory: MDPs; POMDPs
    2. Game Theory: Combinatorial Games; AI in Games
    3. Monte Carlo Methods
    4. Bandit-Based Methods: regret; UCB

3. MonteCarlo Tree Search
    1. Algorithm
    2. Development
    3. UCT: Algorithm; Convergence to Minimax
    4. Characteristics: Aheuristic; Anytime; Asymmetric
    5. Comparison with Other Algorithms
    6. Terminology

4. Variations
    1. Flat UCB
    2. Bandit Algorithm for Smooth Trees
    3. Learning in MCTS: TDL; TDMC(λ); BAAL
    4. Single-Player MCTS: FUSE
    5. Multi-player MCTS: Coalition Reduction
    6. Multi-agent MCTS: Ensemble UCT
    7. Real-time MCTS
    8. Nondeterministic MCTS: Determinization; HOP; Sparse UCT; ISUCT; Multiple MCTS; UCT+; MC; MCCFR; Modeling; Simultaneous Moves
    9. Recursive Approaches: Reflexive MC; Nested MC; NRPA; Meta-MCTS; HGSTS
    10. Sample-Based Planners: FSSS; TAG; RRTs; UNLEO; UCTSAT; ρUCT; MRW; MHSP

5. Tree Policy Enhancements
    1. Bandit-Based: UCB1-Tuned; Bayesian UCT; EXP3; HOOT; Other
    2. Selection: FPU; Decisive Moves; Move Groups; Transpositions; Progressive Bias; Opening Books; MCPG; Search Seeding; Parameter Tuning; History Heuristic; Progressive History
    3. AMAF: Permutation; α-AMAF Some-First; Cutoff; RAVE; Killer RAVE; RAVE-max; PoolRAVE
    4. Game-Theoretic: MCTS_Solver; MC-PNS; Score Bounded MCTS
    5. Pruning: Absolute; Relative; Domain Knowledge
    6. Expansion

6. Other Enhancements
    1. Simulation: Rule-Based; Contextual; Fill the Board; Learning; MAST; PAST; FAST; History Heuristics; Evaluation; Balancing; Last Good Reply; Patterns
    2. Backpropagation: Weighting; Score Bonus; Decay; Transposition Table Updates
    3. Parallelisation: Leaf; Root; Tree; UCT-Treesplit; Threading and Synchronisation
    4. Considerations: Consistency; Parameterisation; Comparing Enhancements

7. Applications
8. Summary

## 2. BACKGROUND
이 섹션에서는 MCTS 기술의 발전의 주요한 배경 이론들을 서술 할 것입니다. 여기서는 결정이론(decision theory), 게임이론(game theory), 몬테카를로 그리고 bandit-based methods 를 다룹니다. 게임이론을 특히 강조합니다! 게임이론은 MCTS가 가장 많이 사용되는 도메인입니다!

### 2.1. Decision Theory
결정이론(Decision theory)은 확률이론(probability theory)과 효용이론(utility theory)의 결합이며 불확실함 속에서 의사결정을 하기위한 형식적(formal)이고 완전(complete)한 framework를 제공합니다. 효용성(utility)이 결정의 연속에 의해 정의 된 문제는 operation research와 마르코프 결정 과정의 연구에서 추구되었습니다.

#### 2.1.1. Markov Decision Processes (MDPs)
마코프 결정 과정(Markov decision process; MDP)은 4개의 컴포넌트를 이용해 충분히 관측가능한 환경에서 연속적인 결정문제를 모델링합니다.
S: 상태 집합(set of states), ![equation](https://latex.codecogs.com/gif.latex?%7B%20s%20%7D_%7B%200%20%7D)는 최초의 상태값 입니다.

A: 행동 집합(set of actions)

![equation](https://latex.codecogs.com/gif.latex?T%28s%2Ca%2C%7B%20%7B%20s%20%7D%5E%7B%20%27%20%7D%20%7D%29) : ![equation](https://latex.codecogs.com/gif.latex?%7B%20s%20%7D_%7B%200%20%7D) 상태에 닿을 확률을 결정하는 변환 모델

R(s) : 보상 함수(reward function)

전반적인 결정은 (state, action)쌍의 연속으로서 모델링됩니다. 다음 상태 ![equation](https://latex.codecogs.com/gif.latex?%7B%20s%20%7D_%7B%200%20%7D) 은 현재 상태 s와 선택된 행동 a에 의존하는 확률 분포에 의해 결정됩니다. 정책은 어떤 행동이 S안의 각 상태로부터 선택될지 명시되있는 상태(states)로부터 행동(action)으로의 매핑입니다. 궁극적인 목표는 가장 높은 기대보상치(expected reward)를
 산출하는 policy ![equation](https://latex.codecogs.com/gif.latex?%5Cpi)를 찾는 것입니다.

#### 2.1.2. 개별적으로 관측 가능한 Markov Decision Processes
각각의 상태가 충분히 관측 가능하지 않다면 POMDP(Partially Observable Markov Decision Process)모델이 대신 사용되어야 합니다. 이것은 더 수식이 복잡하며 추가적으로 요구되는것이 있습니다.
    -![equation](https://latex.codecogs.com/gif.latex?O%28s%2Co%29) : 상태 s에서 관측값 o를 인지 할 확률을 지정하는 관측 모델
많은 MDP와 POMDP 접근법은 이 논문의 범위를 벗어나지만 각 상태는 행동들을 벗어나는 확률분포보다는 단일 행동에 매핑된다는 점에서 모든 경우에 최적의 policy는 결정적(deterministic)입니다.

### 2.2. Game Theory
게임이론은 결정이론(decision theory)을 다수 에이전트들의 상호작용으로 확대한 개념입니다. 게임이란 한명 혹은 그 이상의 플레이어의 상호작용을 통해 명시된 성과를 얻을 수 있도록 하는 규칙들의 집합으로 정의됩니다. 게임은 다음의 컴포넌트들로 구성되어있습니다.

  -![equation](https://latex.codecogs.com/gif.latex?S) : 상태 집합(set of states), ![equation](https://latex.codecogs.com/gif.latex?%7B%20s%20%7D_%7B%200%20%7D)는 최초의 상태값 입니다.

  -![equation](https://latex.codecogs.com/gif.latex?%7B%20S%20%7D_%7B%20T%20%7D%5Csubseteq%20S) : 말단 상태의 집합(The set of terminal states.)

  -![equation](https://latex.codecogs.com/gif.latex?n%5Cin%20%5CNu) : 플레이어의 수

  -![equation](https://latex.codecogs.com/gif.latex?A) : 행동들의 집합(The set of actions)

  -![equation](https://latex.codecogs.com/gif.latex?f%3AS%5Ctimes%20A%5Cquad%20-%3E%5Cquad%20S) : 상태변화함수(The state transition function)

  -![equation](https://latex.codecogs.com/gif.latex?R%3AS-%3E%7B%20%5CRe%20%7D%5E%7B%20k%20%7D) : 효용함수(The utility function).

  -![equation](https://latex.codecogs.com/gif.latex?%5Crho%20%5Cquad%20%3A%5Cquad%20S%5Cquad%20-%3E%5Cquad%20%280%2C1%2C...%2Cn%29) : 각 상태에서 행동하려고 하는 플레이어

각 게임은 상태 ![equation](https://latex.codecogs.com/gif.latex?%7B%20s%20%7D_%7B%200%20%7D)에서 시작하여 어떤 터미널 상태에 도달 할 때까지 시간 t = 1,2,... 에 걸쳐 진행합니다. 각 플레이어 ![equation](https://latex.codecogs.com/gif.latex?%7B%20k%20%7D_%7B%20i%20%7D)는 함수  ![equation](https://latex.codecogs.com/gif.latex?%u3139)를 경유하여 다음 단계  ![equation](https://latex.codecogs.com/gif.latex?%7B%20s%20%7D_%7B%20t&plus;1%20%7D)로 가는 행동(예:영화 만들기)을 취합니다. 각 플레이어는 그들의 performance에 값을 할당하는 보상(효용함수 R로 정의된)을 받습니다. 이 값들(금전적 혹은 포인트수를 나타내는 양의 숫자, 발생 비용을 나타내는 음의 수)은 임의의 수입니다. 하지만 많은 게임에서 비 단말(non-terminal) 상태에 0의 보상을 할당하고 이겼을때는 +1, 비겼을 때는 0, 졌을 때는 -1을 각각 할당해 주는것이 일반적입니다. 이것들은 단말상태(terminal state)의 게임 이론적 값들 입니다. 각각의 플레이어들의 전략(혹은 정책(policy))은 상태 s가 주어졌을 때 행동 a를 선택할 확률을 결정하는 역할을 합니다. 만약 어떤 플레이어도 일방적으로 전략을 바꿈으로써 이익을 취할 수 없다면 해당 플레이어 전략들의 조합(Combination)은 내쉬 균형(Nash equilibrium)을 형성하게 됩니다. 그러한 균형(equilibrium)은 항상 존재하지만, 실제 게임에서 그것을 계산하는 것은 일반적으로 굉장히 어렵습니다.

#### 2.2.1. 조합 게임(Combinatorial Games)

게임은 다음의 특성에 따라 분류됩니다.

  -제로섬(Zero-sum): 모든 플레이어들의 보상의 합이 0가 되는 경우입니다.(서로가 엄격하게 경쟁하는 경우)

  -정보(Information): 게임의 상태가 플레이어에게 완전히 또는 부분적으로 관찰 가능한지 여부

  -결정론(Determinism): 기회 요소가 부분적으로 작용하는지 여부 (완전성, 즉 보상에 대한 불확실성)

  -연속성(Sequential): 행동이 연속적이고 동시적으로 적용 되는지에 대한 여부

  -이산형(Discrete): 행동들이 이산형이거나 실시간으로 적용될 수 있는지에 대한 여부

위의 특성을 전부 만족시키며 두명이 플레이하는 게임은 조합 게임(Combinatorial Games)로 기술됩니다. 이것들은 바둑, 체스, Tic-Tac-Toe 등과 같은 게임을 포함합니다. 솔리테르 퍼즐(solitaire puzzles)는 퍼즐 디자이너와 puzzle solver간에 combinatorial game으로 묘사 될 수 있지만, 2 인 이상의 게임은 게임 도중 발생 할 수 있는 연합의 사회적 측면으로 인해 조합으로 간주되지 않습니다. Combinatorial 게임은 AI 실험을 위한 우수한 마루타를 만듭니다. 이것들은 단순한 규칙에 의해 정의 된 환경들로 제어되는 것으로 보일 것입니다. 하지만 Go에 의해 입증 된 바와 같이 상당한 연구 과제를 제시 할 수 있을 정도로 일반적으로는 상당히 심오하고 복잡합니다.

#### 2.2.2. 실제 게임에서의 인공지능(AI in Real Games)
실세계의 게임들은 일반적으로 지연적 보상 구조(delayed reward structure)를 수반하게 됩니다. 단말들(terminal states)에서 얻어지는 이 보상들은 각 플레이어들이 얼마나 잘 하고 있는지를 정확하게 묘사합니다. 그러므로 게임들은 일반적으로 다음과 같은 결정트리의 형태로 설계됩니다.  

  -미니맥스(Minimax)는 각 상태에서 상대의 최대 보상을 최소화 하는 시도를 합니다. 그리고 이것은 두 플레이어의 combinatorial games를 위한 전통적인 탐색 접근법입니다. 탐색은 일반적으로 시기상조적으로 중단하게 되며, 게임의 성과를 측정하는데 사용되는 value function을 사용합니다. 일반적으로 ![equation](https://latex.codecogs.com/gif.latex?%5Calpha%20-%5Cbeta)휴리스틱이 트리를 가지치기하는데 사용하게 됩니다. 그리고 ![equation](https://latex.codecogs.com/gif.latex?max%5E%7B%20n%20%7D)알고리즘은 비제로섬게임의 미니맥스와 흡사합니다.(사이트 참고 http://www.aistudy.com/ai/game_rich.htm)

  -익스펙티맥스(expectimax)는 어떤 상태에서 다른 상태로의 전환이 확률론적(probabilistic)인 확률적(stochastic) 게임에 대한 minimax를 일반화된 형태입니다. chance node의 값은 확률에 따라 매겨진 자식노드들의 가중치 합으로 정의됩니다. 그렇지 않다면 검색방법은 ![equation](https://latex.codecogs.com/gif.latex?%7B%20max%20%7D%5E%7B%20n%20%7D)과 동일합니다. 가지치기 전략들은 chance node들의 영향으로 인해 더 어려워집니다.

  -Miximax는 single-player expectimax 와 유사하며 주로 완전한 정보를 얻을 수 없는 게임에서 사용됩니다. 상대 결정 노드(opponent decision node)를 chance node로 취급하기 위해 미리 정의 된 상대 전략(opponent strategy)을 사용합니다.

### 2.3. Monte Carlo Methods
  몬테카를로 방법은 난해한 적분에 대한 근사치를 구하기 위해 사용 된 통계 물리학에 뿌리를 두고 있으며 게임 연구를 비롯한 다양한 영역에서 사용되었습니다. Abramson은 샘플링 방법이 게임 이론적 이동 값을 구하는데 유용함을 증명하기도 하였습니다. Gelly와 Silver가 사용하는 노테이션을 적용하면 행동의 Q-value는 단순히 그 액션에 대한 기대보상(expected reward)입니다:

![equation](https://latex.codecogs.com/gif.latex?Q%28s%2Ca%29%3D%5Cfrac%7B%201%20%7D%7B%20N%28s%2Ca%29%20%7D)![equation](https://latex.codecogs.com/gif.latex?%5Csum%20_%7B%20i%3D1%20%7D%5E%7B%20N%28s%29%20%7D%7B%20%7B%20%5CIota%20%7D_%7B%20i%20%7D%28s%2Ca%29%7B%20z%20%7D_%7B%20i%20%7D%20%7D)

  - ![equation](https://latex.codecogs.com/gif.latex?N%28s%2Ca%29) : 상태 s에서 선택되온 행동 a의 횟수입니다. 

  - ![equation](https://latex.codecogs.com/gif.latex?N%28s%29) : 는 상태 s로부터 발생해온 게임의 횟수입니다.

  - ![equation](https://latex.codecogs.com/gif.latex?%7B%20z%20%7D_%7B%20i%20%7D) : s로부터 발생한 i번째 시뮬레이션의 결과입니다.

  - ![equation](https://latex.codecogs.com/gif.latex?%7B%20%5CIota%20%7D_%7B%20i%20%7D%28s%2Ca%29) : i 번째 시뮬레이션 동안 에지 (s, a)가 횡단되었는지 여부를 1과 0으로 나타내는 지시함수라 보시면 됩니다.

균일하게 샘플링되어 주어진 상태의 행동에서 몬테카를로 접근법은 플랫 몬테카를로(flat monte carlo)로 기술됩니다. 플랫 몬테카를로의 성능은 Ginsberg와 Sheppard에 의해 증명이 됬습니다. Ginsberg와 Sheppard는 Bridge게임과 Scrabble게임에서 세계 챔피온으로 우뚝서는데  이러한 접근법을 사용했습니다. 하지만 상대 모델(opponent model)을 고려하지 않았기 때문에 플랫 몬테카를로가 실패한 사례를 만드는 것은  간단합니다.
 Althofer는 non-tight 상황에서 플랫 몬테카를로의 laziness(게으름)을 설명하였습니다. 또한 발생할 수 있는 예기치 않은 basin 동작에 대해 설명합니다. 이 동작은 주어진 문제에 대해 최적의 UCT 검색 매개 변수를 찾는 데 도움이 될 수 있습니다.
 과거 경험에 기초한 편향된 행동 선택으로부터 게임 이론적 추정량(game-theoretic extimates)의 신뢰성을 향상시키는것이 가능합니다. 지금까지 수집 된 추정치를 사용하여 중급 보상(intermediate reward)이 높은 이동으로 이동 선택을 바이어스하는 것이 현명합니다.

### 2.4 Bandit-Based Methods
Bandit problems는 최적의 행동을 끊임없이 취함으로써 축적되는 보상을 최대화 하기 위하여 K개의 행동들중에 하나를 선택해야 할 필요가 있을 때의 연속적인 결정문제(decision problems)로 잘 알려져 있습니다. 보상의 분포가 어떻게 생긴지 잘 모를뿐더러 과거 관측치에 따르면 잠재적인 보상이 측정될수 있기때문에 어떤 행동을 선택하는건 참 어렵습니다. 이건 활용-탐험 딜레마(exploitation-exploration dilemma)를 야기합니다. 현재 최적 상태라고 여겨지는 행동을 활용할지와 현재는 부차적인 것으로 보이지만 장기적으로는 우월 할 수 있는 다른 행동을 탐험할지 여부를 균형을 맞추는게 필요한 문제가 활용-탐험 딜레마(exploitation-exploration dilemma) 입니다.
 K-armed bandit은 i가 bandit의 arm을 가리키며 ![equation](https://latex.codecogs.com/gif.latex?1%5Cle%20i%5Cle%20K%2C%5Cquad%20n%5Cge%201)인 확률 변수 ![equation](https://latex.codecogs.com/gif.latex?%7B%20X%20%7D_%7B%20i%2Cn%20%7D)에 의해 정의됩니다. 연속적인 bandit i번의 행위를 통해 알려지지 않은 법칙과 알수없는 expectation ![equation](https://latex.codecogs.com/gif.latex?%7B%20%5Cmu%20%7D_%7B%20i%20%7D) 에 따라 형성된 iid한 분포를 가지는 ![equation](https://latex.codecogs.com/gif.latex?%7B%20X%20%7D_%7B%20i%2C1%20%7D%2C%7B%20X%20%7D_%7B%20i%2C2%20%7D%2C%7B%20X%20%7D_%7B%20i%2C3%20%7D%2C...) 들을 산출할 수 있습니다. 과거의 보상을 토대로 플레이할 반딧을 결정하는 정책을 사용함으로써 K-armed bandit problem 에 접근 할 수 있습니다.

#### 2.4.1. Regret
policy는 플레이어의 regret을 최소화 하는 방향으로 설계됩니다. n 번의 플레이를 하고나서의 regret 함수는 다음과 같이 정의됩니다.

![equation](https://latex.codecogs.com/gif.latex?%7B%20R%20%7D_%7B%20N%20%7D%3D%7B%20%5Cmu%20%7D%5E%7B%20*%20%7Dn-%7B%20%5Cmu%20%7D_%7B%20j%20%7D%5Csum%20_%7B%20j%3D1%20%7D%5E%7B%20K%20%7D%7B%20%5CEpsilon%20%5B%7B%20T%20%7D_%7B%20j%20%7D%28n%29%5D%20%7D)

![equation](https://latex.codecogs.com/gif.latex?%7B%20%5Cmu%20%7D%5E%7B%20*%20%7D) : 가능성들중에 최고의 expected reward입니다.

![equation](https://latex.codecogs.com/gif.latex?%5CEpsilon%20%5B%7B%20T%20%7D_%7B%20j%20%7D%28n%29%5D) : n개의 플레이중에 j번째 arm이 플레이될 expected number 입니다.

다른말로 regert은 best bandit을 플레이 하지 않았을 때 나타날 expected loss라고 볼 수 있습니다. 0이 아닌 확률을 모든 arm에 붙이는게 필요함을 강조하는게 중요한데 왜냐면 덜 optimal한 arm에서 일시적인 promising reward 때문에 레알 optimal한 arm을 잃어버리지 않기 위해서입니다. 그런 사태를 막으려면 지금까지 관찰된 보상에서 UCB(upper confidence bound)를 설정하는게 중요합니다.
학회논문에서 보면 Lai와 Robbins는 reward distribution의 큰 class 에서 빅오 O(ln n)보다 느리게 성장하는 regret을 쓰는 policy는 없다고 보여주고 있습니다. 만약 regret의 성장이 이 비율의 상수인자랑 비슷하다면 policy는 나중에 exploration-exploitation problem 을 해결 할 수 있다고 보여집니다.