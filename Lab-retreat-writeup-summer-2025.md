# Population growth
To investigate the role of endogenous feedbacks on spatial coexistence, 
we expanded a simple Lotka-Volterra model (ref) to describe an example case study of two annual grass species \emph{Avena} and Medusahead, $N_i \in {1,2}$, that respond to grass litter accumulation via different vital rates. 
For simplicity, the population of $N_i$ at time $t+1$ depends on its intrinsic growth $\lambda_i$, and interspecific competition $\beta_{ij}$. 
$N_{i,t+1} = N_{i,t} \cdot \lambda_i \cdot \left(1 - N_{i,t} - \beta_{ij} \cdot N_{j,t} \right)$

# Space and dispersal
We allow for environmentally biased dispersal.
Let $N_i(x,t)$ be the abundance of species $i$ in cell $x$ at time $t$,  
$D_i$ the proportion of the population dispersing per time step,  
$E(x)$ the environmental value at cell $x$,  
$\theta$ the bias strength parameter,  
and $\mathcal{N}(x)$ the set of neighboring cells of $x$.

Let:
- $N_i(x,t)$ = abundance of species $i$ in cell $x$ at time $t$
- $D_i$ = fraction of the population dispersing per time step
- $E(x)$ = environmental value at cell $x$
- $\theta$ = bias strength parameter
- $\mathcal{N}(x)$ = set of neighboring cells of $x$
- $\mathcal{N}(o)$ = set of neighboring cells of origin $o$ (can include $o$ itself if self-retention is allowed)


### 1. Destination weights
For each destination cell $d \in \mathcal{N}(o)$ of origin cell $o$, assign an unnormalized weight:

$w(d) = \exp\big( \theta \, E(d) \big).$

### 2. Movement probability
The probability of moving from origin $o$ to destination $d$ is:

$p_{o \to d} = \frac{w(d)}{\sum\limits_{y \in \mathcal{N}(o)} w(y)}
= \frac{\exp\big( \theta E(d) \big)}
{\sum\limits_{y \in \mathcal{N}(o)} \exp\big( \theta E(y) \big)}.$

Note that:

$\sum_{d \in \mathcal{N}(o)} p_{o \to d} = 1$

for each origin $o$.


\paragraph{3. Biased diffusion update}
The biased diffusion step for species $i$ is:

$N_i(x, t+1) = (1 - D_i) \, N_i(x, t) 
+ D_i \sum_{o \in \mathcal{N}(x)} N_i(o, t) \, p_{o \to x}.$


Substituting $p_{o \to x}$:

$N_i(x, t+1) = (1 - D_i) \, N_i(x, t) 
+ D_i \sum_{o \in \mathcal{N}(x)} 
\frac{N_i(o, t) \, \exp\big( \theta E(x) \big)}
{\sum\limits_{y \in \mathcal{N}(o)} \exp\big( \theta E(y) \big)}.$

English explanation:

For each patch $x$, there are neighbors $o$, that are the \emph{origin} of inflow to $x$. 
The inflow to $x$ is, for each possible neighboring origin
$o$, the population density of $o$ weighted by the 
environmental attraction of $x$ [$\exp(\theta E(x))$] that is 
scaled by the environmental attraction of the neighbors of 
$o$. Note that when $\theta=0$, $p$ is uniform across neighbors and dispersal is unbiased.


### Litter
Across space, Avena and Medusahead are boosted in high litter patches, although, differently, though different stage-structured vital rates. 
In our case study, litter is created endogenously and feed back to influence population dynamics. Litter at time $t+1$, is simply a scalar multiple, $l_i$ of $N_i$ at time $t$. The scalar, $l_i$ represents a fatal conversion of living grass individuals to unit of litter. 

$L_{t+1} = \sum l_i \cdot N_{i,t}$

Yes, this is really simply and doesn't allow accumulation and decay. I have toyed with accumulation at time $t+2$ as litter at time $t+1$ multiplied by $d$, a decay constant. So $L_{t+2} = \sum l_i \cdot N_{i,t+1} + d \cdot L_{t+1}$.
#### Litter differences
We chose to define litter feedbacks as a function of neighbor litter differences, $\Delta_L,x$. 

$\Delta_L(x,t) = \sum_{x' \in \mathcal{N}(x)}L(x',t)-L(x,t)$

So a patch, $x$ with high $\Delta_L$ means that it has more litter than its (8) neighbors. 

#### Litter boost $\lambda$ in species 1
When litter is high, Medusahead is boosted in seed production. 
We used a logistic function to model how its baseline $\lambda_1^0$ is modifed by litter. Precisley, the modification depends on $\Delta_L,x$, the summed difference between the current patch and neighboring patches, such that a patch with more litter on average that its neigbors, $\lambda_1$ will be boosted greater than $\lambda_1^0$. But a patch with less litter on average than its neighbors will reduce $\lambda_1$ to less than $\lambda_1^0$. 
The logistic function is ideal in that it is naturally asymptotic and bounded between zero and the numerator. The rate at which it reaches the asymptotes is defined by $\rho$, which in our example represents the degree in which litter influences $\lambda_1$.

$\lambda_1(\Delta_L) = \frac{(\lambda_1^0-1)2}{1+e^{-\rho \Delta_L}}$

The numerator, $(\lambda_1^0-1)2$, maintains $\lambda_1^0$ at $\Delta_L=0$.
#### Litter attracts germinants of sp2
For species 1 and all no litter models, $\theta=0$ in the dispersal function, indicating non-environmentally
biased dispersal. But for species 2, $\theta>0$ and its germinants are attracted to litter, 
as shown for Avena (Mariotte 2016). We define $E_x$ as the sum of relativised neighbor litter ranking. 
