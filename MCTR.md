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