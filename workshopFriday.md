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


# AI for stochastic dynamics