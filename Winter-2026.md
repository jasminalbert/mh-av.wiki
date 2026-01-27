Going through Shurin et al 2004.

#### From abstract
They found that abiotic heterogeneity due to spatial variation in resource supply ratios generate local-scale alternative stable equilibria and ensures regional coexistence with sufficiently broad environmental gradients.

But biotically generated heterogeneity by habitat modification that favors further invasion by conspecifics results in regional exclusion of one species at equilibrium.

My goal is:
To show that biotically generated heterogeneity can in fact support regional coexistence through *local-scale bistable equilibria*. The difference is that the *endogenous feedbacks help both species*.

Can I modify their models?

**Simple model of two species engaged in pre-emptive competition**\
$$\frac{dP_i}{dt} = c_iP_i\left( 1- P_i-P-j \right) - eP_i$$

$P_i$ is the fraction of patches occupied by species $i$
$c_i$ is the species-specific colonization rate
$e_i$ is the species-specific extinction rate

Pre-emptive competitive in a spatially homogenous environment prevents regional coexistence of multiple species.
**The isoclines if $i$ are**\
$$P_i = 1-P_j-\frac{e_i}{c_i}$$

The isoclines are parallel and the lower value of $\frac{e_i}{c_i}$ excludes the other (lower extinction and/or higher colonization). This winning species reduces the availability of patches to the lower level. No spatial niche partitioning.

**Metapopulatioin with biotically generated heterogeneity**
Several proposed cases of alternative stable equilibria (ASE) involve positive feedbacks where species modify the environment in ways that favor conspecifics. For example, litter of \emph{Poa annua} suppresses invasion by other species and allows regrowth of \emph{Poa} in previously occupied site (Bergelson 1990). 

If species compete for heterogenous resources, the resource level in a patch may recover slowly following extinction of a resident species. A recently vacated patch may be uninvasible if the previous occupant reduced resource levels below what is required for invasion by another species. Thus, species may alter the local environment in ways that favor later colonization by conspecifics.

This assumes a species stays in a patch until it reduces resources but also modifies it so that when resources regenerate only the same species can come back..

In my case, the species wont be there long enough to reduce resources to be so low. And the modification actually encourages the other to come in.

Latency period = a species becomes extinct but the empty patch can only be invaded by conspecifics.

Five patch types (empty(1), occupied(2), and latent(2)):
- 1. Empty
- 2. Occupied by $i$
- 3. Occupied by $j$
- 4. Previously occupied by $i$
- 5. Previously occupied by $j$

**Metapopulatioin with biotically generated heterogeneity**\
$$\frac{dP_i}{dt} = c_iP_i\left( 1- P_i-P_j-L_j \right) - eP_i$$\
$$\frac{dL_i}{dt} = e_iP_i-L_i\left(r_i+ c_iP_i \right)$$

$P_i$ fraction of patches occupied by species $i$
$L_i$ fraction of latent patches from which species $i$ has recently become extinct and are only invasible by its conspecifics
$r$ recovery rate of latent patches; when a patch "recovers" it becomes invasible by either species

Patches leave the latent state when they have recovered, $-r_iL_i$, or when conspecifics re-colonize it, $-c_iL_i$.

To modify this I need to think about what patches are available for each of my species to invade
- is $e_i$ same as dispersal? or rather regional extinction
mh: empty, and latent patches of av
-if include negative psf, cannot invade its own latent patches
$$c_iP_i(1-P_i-P_j-L_i) - e_iP_i$$

av: empty, and latent patches of mh
-can it invade its own latent patches? 
-I think I might need different colonization rates for different types of patches
-because av particularly loves latent patches of mh
-$(1-P_i-P_j-L_j-L_i)$ is only empty patches so $c_iP_i(1-P_i-P_j-L_j-L_i)$ is colonization of $i$ into empty patches

$$c_jP_j(1-P_i-P_j-L_j) - e_jP_j$$

**My version of the model**\
$$\frac{dP_i}{dt} = c_iP_i\left( 1- P_i-P_j-L_i \right) - eP_i$$\
$$\frac{dL_i}{dt} = e_iP_i-L_i\left(r_i+ c_jP_j \right)$$

Patches leave the latent state when they have recovered, $-r_iL_i$, or when the other species colonizes it, $-c_jP_jL_i$.

**Coexistence criteria**
-species $j$ can invade when species $i$ is at equilibrium abundance
-provided the dominant eigenvalue of the Jacobian matrix evaluated at the edge equilibrium (i.e., with $P_j =0$ and $L_j=0$,$L_{i*}$,$P_{i*}$ set at the single-species equilibrium) is positive. This gives:\
$$\frac{r_i\left(c_je_i-c_ie_j\right) + c_ie_i\left(e_i - c_i\right)}{c_i\left(c_i+r_i-e_i\right)} < 0.$$

They show that this system is mutually non-invasible.


### Spatial modification
- spatial lattice
- discrete time
- stochastic
- converts rate to probability
- neighbors are subsetted matrix from grid [i-1:i+1, j-1:j+1]
- - no wrapping in edge cases

##### colonization probability (patch level)
$p_i = 1 - \exp{-c_i * P_{i,local}}$

comes from assuming *Poisson arrival of propagules*
$p_i = 1 - e^{-\lambda_i}$ with $\lambda_i = c_i P_{i,local}$

Why $\exp{-\lambda}$?

Assumption: Colonization events arrive at a patch as a poisson process with rate:
$\lambda = c_i P_{i,local}$
Poisson fact
Probability of zero arrivals in time $\Delta t$:
$P(0) = \exp{-\lambda\Delta t}$ *This is the definition of Poisson Probability Mass Function (PMF)
So probability of at least one arrival:
$p = 1-\exp{-\lambda\Delta t}$
At least one is enough because colonization is a binary state, so we collapse "$leq$ 1 arrival into a Bernoulli event. 

#### Time step size to match ODE
- $\Delta t = 0.05-0.1$, so that
- Multiple events per patch per step are rare
- Discrete time probabilities approximate continuous time rates
- Lattice converges to ODE in the well-mixed limit
