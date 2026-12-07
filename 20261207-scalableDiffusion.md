### Subham Sahoo
- Uno model
- Transformer, attention, autoregressive mechanisms beyond diffusions
- Greedy decoding/speculative sampling
- Some duality
- Combining reverse KL, MSE, and weird loss functions. Claimed to have better results with reverse KL 
- Drafting stage then verified by rejection-sampling, claimed in the future can be "refined" instead of rejection. 
- **What if we consider PDE premitives**
- OpenThroughts3 as the dataset
- **Diffusion adaptors** speed-up RL post-training
- Check the final slide: takeaway 

## Chieh-Hsin (Jesse) Lai
- (The principle of diffusion models)[https://arxiv.org/abs/2510.21890](the test)
- **InfoNoise** has some close idea to our noise scheduling idea
- *Consistency Trajectory Model*; basically learning the one-step flow map
- Using Gaussian to predict token probability. Cross entropy o fhte discrete distribution then. 
- CFM is not catching up with the AR or masked diffusion. 
- Consistency Mid-Training, *ICLR 2026*

## Q & A
- Stefano Ermon: different processes like the hierarchical processes which might be related to the multiscale diffusion 