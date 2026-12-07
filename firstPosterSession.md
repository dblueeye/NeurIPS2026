2720: not really for sampling but some robotics? Maybe some ideas for sampling? Talked about stability of fine tuning. 

205 GP:  Vecchia approximation. Another ICLR , on dynamical system. This one basically is just use GP as their modeling class (and no neural net)

204 many benchmark problem, close to adjoint matching. Need to see what’s going on, but the presenter don’t even know how the weight should be time-dependent (via Doob-*h*). They may have just tried and somehow it work — might be related to 4311 with some very similar principles

213 (Doucet): It’s interesting to think how to do MALA on discrete models? They are using the score estimate to integrate to obtain the density ratio, but that depends crucially on the score being conservative. 

309 transport NTK. Using the kernel as the acquisition function. Not particularly interesting but whatever 

1613: bullshit uneducated stuff

1717: backpropagate the reward on the same tree that had been generated before? How is that a thing?  Check what diffusion tree sampling  is about. Sounds like garbage. 

2300: breaking up the Jacobian estimation (something like the Jacobean-free normalizing flow using the estimator, Hutchinson estimator F? model). Claim this reduces the variance but that means many more epsion needs to be generated. Unclear what the contributions are. 

4305: drift field is not curl free so they define something called a sharp kernel which leads to some decomposition. Not sure how relevant this is as the whole drift field is new and not really validated yet, all cherry-picked results it seemed. Does it related to the gradient-free+curl field idea?

4307: somewhat related to LFIS. Claimed to have a vectorized way to solve the divergence/Jacobian estimation problem. Sounds too good to be true. 

4311 from Vanden-Eijnden.  Highly relevant. Use flow matching to estimate the Doob-h function! Related to Energy reweighed FM but with diffusion?  

4316: from our summer student Joel. Not impressed by their stuff actually

4425: contrast learning by looking at the loss function, one plus and one minus. Looks very standard, but it’s also rewards tilting.
