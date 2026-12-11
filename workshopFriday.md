# OPT

### Steepest Descent (Cohen, Antrhopic)

- Somehow the gradient descent stays at the edge of stability
- Third-order Taylor expansion (someone else', 2023) oscillation leads to reduction of Hessian. $\frac{1}{2} x^2 \nabla_{x^\ast} \left[ {\bf u}^T \cdot H \left( w \right) {\bf u}\right ] = \frac{1}{2} x^2 \nabla S\left(w \right)$. So an oscillation actually reduces the sharpness.
- Revisiting the traditional theory: 
  - Traditional theory doesn't properly capture cause and effect
  - Gradient descent doesn't converge because the curvature is small: it works by pushing it to be small. 
- There are fr4equently multiple unstable eigenvalues, leading to "chaotic" dynamics 
- They argue the exact oscillatory GD doesn't matter
- Rather what matters is the macroscopic long-term path
- To characterize the path, deriving a differential equation called central flow 
- When oscillating: GD and gradient flow are not the same, there is an additional term $\dot{w} = -\eta \left[ \nabla L(w) + (1/2) \nabla \left \langle H(w), \Sigma(w) \right \rangle \right]$
  - Only one $\Sigma$ makes sense: semidefinite complementarity problem
  - Can be considered as a projected gradient flow
  - Dynamics is unpredicatable (chaotic) but the average quantities are
  - [Understanding optimization in deep learning with central flows](https://centralflows.github.io/)

### A solvable model for adaptive learning rate rescaling (Itay, stability AI)

- Sharpness: how fast, largest Hessian eigenvalue
- One sharp direction constrains the optimization speed for all other directions: a problem can be ill conditioned
- Adaptive methods use a preconditioner to improve the conditioning and achieve better results
  - Changing *magnitude* and *direction*, grafting makes this decomposition explicit   
- There exists a width-batch phase diagram
  - Edge of stochastic stability (EoSS), collective mini-batch fluctuations leads to EoSS, $\eta_{eff}^\infty=2 \min \left\{ B/Tr[\Lambda], something \right\}$
  - Width limited 
  - Edge of stability (EoS)


### Defense for quadratic model

- Two simple approaches: quadratic expansion for both the model and loss or...?


# Several interesting posters:

- physics is best teacher: putting in some flow-based self consistent equation and use the equation as the velocity. claimed to be consistency model. 

- treeSBM: some applications of protein evolution. 

- steering diffusion to rare events with SMC: I think they just imposed the standard field. mentioned diffusion posterior sampling. 

- latent neural bootstraps: could be of interest of the MZ project. question is if MZ brings the benefit to it. 

- scale Gaussian process flow: seems to be RFF relevant , finite-feature kernel decomposition ("conditional GP on almost everything (this year), random feature for large scale kernel machines (NeurIPS 2007))

- Normalizing flow maps: very similar to our idea of using diffusion like stochastic training but has a flow structure) claimed to have higher quality samples. definitely check for Alex's DR. 

- score based langevin surrogates miss escape rates: practically our idea for the failure papers. 

# AI for stochastic dynamics


### Gary Foryland 

- Prtty standard Koopman stuff, on ENSO cycles. 
- Learning more data-adaptive space $\mathcal{V}$
- Single Autoencoder Basis operator networks: an architecture that seems to be quite amenable to our MZ program
- Sinai-Ruelle-Bowen measure

### Watermark removal

- [SHIFT](https://arxiv.org/pdf/2603.29742)

### Neuro-symbolic learning for complex engineering systems (Yuntian Chen)

- Semantic space and vector space (data) 
- Knowledge embedding --> and Knowledge discovery <--
- Cooperative game theory: multiple constraints, knowledge in the training strategies
  
### Ni Hao

- SPDE:
  - ML accelerates simulations
  - SPDEs guide model design
  - Controlled testbed for physics informed-NN

- SPDEBench, AutoSPDEBench

- too theoretical that has no idea what she's talking about. Data-science and  

### SDE as latent process

$d z_t = f_\theta(z_t, t) dt + g_\theta(z_t, t) dW_t$

$x_t \sim p_\theta \left( \cdot \vert z_t \right)$

- example surfact quasi-geostrophic ODE

  $d z_t = f_\theta(z_t, t) dt + I dW_t$

  $x_t \sim \mathcal{N}(x_t; \mu(z_t), \Sigma(z_t))$

- Typical ELBO, but mentioned computational problem; talking about SDE matching. 

- Actually use ODE

- SDECast: 
  - Gausssian observational noise
  - Some learable 'in-between' like a learnable bridge. 

### directed diffusion models to rare events:

[code](https://aavashsubedi.github.io/diresmc/)

### Flow-matching flow maps

- Sample quality of flow-based models but with cheap and accurate log-likelihood estimation

- MLE trained normalizing flows struggle with high-dimensional data

- Noise augmentation and Tweedie denoising: add noise to data as regularize: do Tweedie, and then get a clean version. 

- pixel meanFlow
- likelihood-based training

[paper](https://arxiv.org/abs/2610.22711)

- Reinforcement post-training RL

- **Can we leverage it on sampling?**: they claim they can. Claimed some success for unseen mode. 

Uros, Andre,

  It was nice to have lunch with you; once again thanks so much for the invitation.

  Just to drop a few notes before I forget:

  - The poster I mentioned was from https://openreview.net/forum?id=2lO3V0sYmV#discussion from Sahani Pathiraja; I think it's a reasonable first step

  - [Transition path theory & large deviations] 
  
  - I've also attached our preprint (which got trashed so badly by the ICLR reviewers; one of who claimed that they "don't care about mathematical correctness and rather, they only care about practical implications") showing these mode weight equilibrating problems is also there for adjoint sampling. 
   
  - Uros please give me your Venmo or other payment methods -- it's not OK for a grad student to pay!

