###

- Goal/reward function, behavior/policy, knowledge/world model
- Reward is enough: cooperation, self-sacrifice and deception all emerged as subgoals to maximize one narrow falg reward. 
- Problem is: the reward function is not specified correctly. Just bad reward function.  
- The challenge: design and build rich long term reward function that encompass powerful abstraction over state and time. Rewards with wide scope that care about the long term consequences of behavior

- Thesis 2: need to separate policy and world model. 
  - LLM should be considered as policy: generate actions based on past histories
  - To generate surprises, we need *counter factuals*

- Policy $\pi(a\vert h )$ the agent emits the action
- World model $P(o\vert h, a)$ the environment emits observations
- Compounding LLM playing both

#### Separate knowledge (world models) from behaviour (policies)
- LLM as behavior/policies discourages diversity in training data
- LLM as knowledge/world model needs exploration in training data
- Leads to a whack-a-mole fixes of knowledge mixing into behavior
- WE should
  - continually train separate world models, that needs far greater experiential learining with exploration
  - fully embrace RL, i.e., plan/reason for goals/rewards using knowledge/world models

#### Research agenda 1: where should reward function come from (2009 paper)
- Reward is generated inside the organism as a separate internal environment (to generate dopamin etc)
- Different timescale; outer loop is evolutionary timescale and the inner loop is animal's life timescale
- Optimal reward maximizes expected fitness
- Deep history RNN outputs as the Agent's entire reward 

- PPO, GRPO

- Good reward does not need good knowledge of the environment or the agent's architecture

- Core human values: space/dimension of reward functions
  - Wisdom
  - Honesty...

#### Research agenda 2: Separate world models from policies
- AI builds the world model on the fly
- Long-term planing: with persistent reward function
- Language code may be right generative representation eveen in visual or physical world 
- Pixels are still needed to provide a dense auxiliary learning signal (and for video based products) 

#### relevant related work on alignment
- Stuart Russels very compatible view of 
  - Emphasizes explicitly representing uncertainty over reward functions
  - Can be derived from optimal rewards framework
- Amanda Askell's very compatible view of constitutional AI
- LeCun's compatible recent emphasis on world models
- Schmidhuber's decades of work on intrinsic rewards, world models and everything else
- Bengio's opposition to persistent rewards
