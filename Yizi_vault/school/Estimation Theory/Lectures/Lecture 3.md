## Least Squares Solution - Non-linear system models

[[Lecture 2#Time Delay estimation (TDE) Problem | link to previous lecture]]

In previous lecture we observed the model :
$$\underline x = \underline h (\underline \theta) + \underline v \ : \ \underline x \in \mathbb{R}^N, \underline \theta \in \mathbb{R}^M ,\underline h : \mathbb{R}^M \to \mathbb{R}^N $$

And we wanted to find an estimator of the form :
$$\hat \theta_{WLS}(\underline x) = \underset{Q(\theta)}{argmin}\left\{ (\underline x - \underline h(\underline \theta))^T \cdot W \cdot (\underline x - \underline h(\underline \theta))\right\} $$
We would like to have an iterative solution for finding the optimal estimator. 
The following is a method from the **Newton-Raphson** family.

- We denoted $\theta^*$ - the current estimation of the optimal parameter vector.
- We derive the first-order Taylor series of the $\underline h (\underline \theta)$ around $\theta^*$.
$$\underline h (\underline \theta) = \underline h (\underline \theta^*) + \underbrace{\left.\frac{ d\underline h (\underline \theta)}{d\theta}\right|_{\theta = \theta^*} }_{:=H(\theta^*)}\cdot (\theta - \theta*) + \mathcal{o}\left(||\theta - \theta^*||^2\right) : [H(\theta^*)]_{i,j} = \frac{\partial h_i(\theta^*)}{d\theta_j}$$
- We get that our estimator is :
$$\hat \theta_{WLS}(\underline x) = \underset{Q(\theta)}{argmin}\left\{ (\underline x - \underline h(\underline \theta))^T \cdot W \cdot (\underline x - \underline h(\underline \theta))\right\}  = $$$$ = \left(\underbrace{\underline x - \underline h (\underline \theta^*)}_{\underline {\tilde x}} -H(\theta^*)  \cdot \underbrace{(\theta - \theta*)}_{\underline{\tilde \theta}}\right)^T \cdot W \cdot \left(\underbrace{\underline x - \underline h (\underline \theta^*)}_{\underline {\tilde x}} -H(\theta^*)  \cdot \underbrace{(\theta - \theta*)}_{\underline{\tilde \theta}}\right)$$
$$ = \left(\underline{\tilde x} - H(\underline \theta^*)\cdot \underline{\tilde \theta}\right)^T \cdot W \cdot \left(\underline{\tilde x} - H(\underline \theta^*)\cdot \underline{\tilde \theta}\right)$$
- Now we get a linear problem that its solution we've already derived in previous lectures :
$$\hat\theta_{WLS}(\underline{\tilde x}) = \left[H(\underline \theta^*)^T WH(\underline \theta^*)\right]^{-1}H(\underline \theta^*)^T W \cdot \underline{\tilde x}$$
$$\implies \hat\theta_{WLS}(\underline{x}) - \underline {\theta^*} = \left[H(\underline \theta^*)^T WH(\underline \theta^*)\right]^{-1}H(\underline \theta^*)^T W \cdot (\underline{\tilde x} - \underline h (\underline \theta))$$

> [!success] Result
> We derive the explicit form of the iterative equation :
> $$\hat\theta^{k+1} = \hat\theta^{k} + \left[H(\underline \theta^*)^T WH(\underline 
> \theta^*)\right]^{-1}H(\underline \theta^*)^T W \cdot (\underline{\tilde x} - \underline h (\underline \theta))$$
> > [!info] Notice
>  We notice that the estimator $\hat {\underline \theta}$ might not be linearly dependent in $\underline x$ Since the former steps are also dependent on $\underline x$. Therefore, we cannot state that the estimator is linear.


## Least Squares - given a prior 

In this case we will keep using the linear model of the data samples
$$\underline x = H \cdot \underline \theta + \underline v$$
But this time, we are given a prior statistical model of the parameters :
$$\mathbb{E}[\theta] = \underline \mu \ , \ Cov(\underline \theta) = \Lambda$$

> [!question] Taking prior in consideration
> A question arises, how do we consider the information about the distribution of the parameters in our estimator?


We will define a new measurement vector $\tilde x$ that encapsulates the statistical information of both $\underline v$ and $\underline \theta$ :

- First, we define the new vector $\underline \varepsilon_\theta$ as follows to measure the distance between the measured vector $\theta$ and the what we have expected $\theta$ to be based on the prior statistical model of it :
$$\theta = \mu + \underbrace{(\theta - \mu)}_{:= \varepsilon_\theta}$$
- We notice the statistical properties of $\varepsilon_\theta$ :
$$\mathbb E[\varepsilon_\theta] = 0 , \quad Cov(\varepsilon_\theta) = Cov(\theta) = \Lambda$$
- For the sake of the argument, we will assume no correlation between $\theta$ and $v$ $\implies \theta \perp v$
- We will construct the new expression for the new measurement vector $\tilde x$ :
$$\begin{rcases} x = H \cdot \theta + v \\ \theta = (\mathbb I_M) \cdot \mu + \varepsilon_\theta \end{rcases} \implies \tilde x : = \begin{pmatrix} x \\ \theta \end{pmatrix} = \underbrace{\begin{pmatrix} H \\ \mathbb I_M \end{pmatrix}}_{\tilde H} \cdot \theta + \underbrace{\begin{pmatrix} v \\ \varepsilon_\theta \end{pmatrix}}_{\tilde v}$$
- We will find the appropriate WLS estimator, for that we want to find the correlation matrix of the noise $\tilde v$ :
$$\tilde R = \mathbb E[\tilde v \cdot \tilde v^T] = \mathbb E\begin{bmatrix} v \cdot v^T \quad \varepsilon_\theta \cdot v^T \\ v \cdot \varepsilon_\theta^T \quad \varepsilon_\theta \cdot \varepsilon_\theta^T \end{bmatrix} = \begin{bmatrix} R \quad\quad 0 \\ 0 \quad\quad \Lambda \end{bmatrix}$$
$$\implies \tilde R ^{-1} = \begin{bmatrix} R^{-1} \quad\quad 0 \\ 0 \quad\quad \Lambda^{-1} \end{bmatrix}$$
- We plug everything in to get the expression for the WLS estimator for our problem :
$$\hat\theta_{WLS}(\tilde x) = (\tilde H^T \tilde R^{-1} \tilde H)^{-1} \tilde H ^T \tilde R ^{-1} \cdot \tilde x $$
- We calculate the matrices inside the expression separately :
$$\tilde H^T \tilde R ^{-1} = \begin{bmatrix} H^T  \quad \mathbb I_M \end{bmatrix} \begin{bmatrix} R^{-1} \quad\quad 0 \\ 0 \quad\quad \Lambda^{-1} \end{bmatrix} = \begin{bmatrix} H^T R^{-1}  \quad \Lambda^{-1} \end{bmatrix} $$
$$ \implies \tilde H^T \tilde R ^{-1} \tilde H = \begin{bmatrix} H^T R^{-1}  \quad \Lambda^{-1} \end{bmatrix} \begin{bmatrix} H^T  \\ \mathbb I_M \end{bmatrix} =  H^T R^{-1} H + \Lambda^{-1} $$
$$ \implies \tilde H^T \tilde R ^{-1} \tilde H = \begin{bmatrix} H^T R^{-1}  \quad \Lambda^{-1} \end{bmatrix} \begin{bmatrix} x  \\ \mu \end{bmatrix} =  H^T R^{-1} x + \Lambda^{-1}\mu $$
$$ \implies \quad \hat\theta_{WLS}(\tilde x) = (H^T R^{-1} H + \Lambda^{-1})(H^T R^{-1} x + \Lambda^{-1}\mu) $$


> [!NOTE] Key Insights 
> We cannot explicitly say that a matrix is "greater than" another but we can compare the eigenvalues of both when we want to do so.
> $\Lambda$ is "small" - meaning that if we rely strictly on the prior model of $\theta$ we have great assurance of our results.
> 
> We consider both cases :
> 
> - $\Lambda$ is "great" $\implies$ $\Lambda^{-1}$ is "small" $\implies \hat\theta_{WLS} \approx (H^TR^{-1}H)^{-1}H^TR^{-1} \cdot x$
> we get that WLS estimator of the samples without the prior. 
> Meaning that we will heavily rely on the **new samples** rather that the prior!
> 
> - $\Lambda$ is "small" $\implies$ $\Lambda^{-1}$ is "great" $\implies \hat\theta_{WLS} \approx \mu$
> We get the expected value of the prior. 
> Meaning that we will heavily rely on the **prior** rather that the new samples!

