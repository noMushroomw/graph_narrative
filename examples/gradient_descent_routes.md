# Example: when gradient descent reaches the minimum value

Two different assumptions lead from the same descent estimate to convergence in value. Each route gives its own rate.

## Question

When is gradient descent guaranteed to reach the minimum value of a smooth loss?

## Input: a dense draft answer, written as a lecture-note paragraph

Take a loss $f$ that is $L$-smooth, meaning its gradient is $L$-Lipschitz, $\|\nabla f(x) - \nabla f(y)\| \le L\|x - y\|$ for all $x$ and $y$, and bounded below, and write $f^*$ for its lowest value. Run gradient descent, $x_{t+1} = x_t - \eta \nabla f(x_t)$, with a step size $0 < \eta \le 1/L$. The descent lemma then gives $f(x_{t+1}) \le f(x_t) - (\eta/2)\|\nabla f(x_t)\|^2$, so the loss goes down at every step until the gradient vanishes. Two extra assumptions each turn this decrease into convergence to $f^*$, and either one is enough on its own. If $f$ is also convex and has a minimizer $x^*$, combining the descent lemma with the convexity inequality and summing over the steps gives $f(x_t) - f^* \le \|x_0 - x^*\|^2 / (2\eta t)$ for every $t \ge 1$, so the gap closes at rate $1/t$. Alternatively, suppose $f$ satisfies the Polyak-Lojasiewicz (PL) inequality, $\frac{1}{2}\|\nabla f(x)\|^2 \ge \mu (f(x) - f^*)$ for some $\mu > 0$ and all $x$. Plugging it into the descent lemma gives $f(x_{t+1}) - f^* \le (1 - \eta\mu)(f(x_t) - f^*)$, hence $f(x_t) - f^* \le (1 - \eta\mu)^t (f(x_0) - f^*)$, a geometric rate. The PL inequality does not require convexity: some nonconvex functions satisfy it. Liu, Zhu and Belkin (2022) argue, for instance, that sufficiently wide neural networks satisfy a version of it in a ball around the random initialization, though that is a statement about a region of parameter space, not a global guarantee. Without one of the two assumptions, the decrease alone does not reach $f^*$: gradient descent can come to rest at a stationary point that is not a global minimum, such as a local minimum. So, to sum up, smoothness, a small enough step, and convexity or PL together get you to the minimum value.

## Output

For a smooth, lower-bounded loss and a sufficiently small fixed step size, **either of two conditions suffices**. Convexity with a minimizer gives a $1/t$ bound on the error. A global Polyak–Łojasiewicz (PL) inequality gives a geometric bound, even for some nonconvex losses. Both guarantee that the loss approaches its global optimum. Neither promises to reach it in finitely many steps.

### What smoothness gives both routes

Let $f^*=\inf_x f(x)>-\infty$, and suppose $\|\nabla f(x)-\nabla f(y)\|\le L\|x-y\|$ for all $x,y$, with $L>0$. Write $g_t=\nabla f(x_t)$ and take $x_{t+1}=x_t-\eta g_t$ with $0<\eta\le 1/L$. The smoothness bound along this step gives

$$
f(x_{t+1})\le f(x_t)-\eta(1-L\eta/2)\|g_t\|^2
\le f(x_t)-\frac{\eta}{2}\|g_t\|^2.
$$

Thus the gap $\Delta_t=f(x_t)-f^*$ never increases. But if $g_t=0$ at a nonglobal local minimum, the update leaves $x_t$ there forever.

### Convexity lets us sum the gaps

Suppose $f$ is convex and $f(x^*)=f^*$. Convexity gives $\Delta_t\le\langle g_t,x_t-x^*\rangle$. Substituting this bound into the decrease above and expanding the squared distance after the step gives

$$
\begin{aligned}
2\eta\Delta_{t+1}
&\le 2\eta\langle g_t,x_t-x^*\rangle-\eta^2\|g_t\|^2\\
&=\|x_t-x^*\|^2-\|x_{t+1}-x^*\|^2.
\end{aligned}
$$

Sum over the first $t$ steps. The intermediate distances cancel, and each gap in the sum is at least the last one. Hence

$$
t\Delta_t\le\sum_{k=1}^t\Delta_k
\le\frac{\|x_0-x^*\|^2}{2\eta},
\qquad
\Delta_t\le\frac{\|x_0-x^*\|^2}{2\eta t}
\quad(t\ge1).
$$

### PL closes a fixed fraction of the gap

Alternatively, suppose $\tfrac12\|\nabla f(x)\|^2\ge\mu(f(x)-f^*)$ for every $x$ and some $\mu>0$. We can take $\mu\le L$ by weakening the bound if needed. The same decrease now gives

$$
\Delta_{t+1}\le\Delta_t-\frac{\eta}{2}\|g_t\|^2
\le(1-\eta\mu)\Delta_t.
$$

Since $0\le1-\eta\mu<1$, repeating the bound gives $\Delta_t\le(1-\eta\mu)^t\Delta_0$. A PL inequality confined to a neighborhood only supports this argument while the iterates stay there.

Either bound forces $\Delta_t\to0$, so $f(x_t)\to f^*$.

```mermaid
flowchart TD
  A["Smooth, lower-bounded loss and prescribed step size"] -->|descent bound| B["Squared gradient norm sets a lower bound on the loss decrease"]
  B -->|plus convexity and a minimizer| C["Squared distances telescope to bound total gap"]
  B -->|plus global PL| D["Each step contracts the gap"]
  C -->|1/t bound| E["Loss converges to the global optimum"]
  D -->|geometric bound| E
  B -->|alone| F["May stall above the optimum"]
```

## How the graph was built

The shared step bounds the loss decrease in terms of the gradient. The convex route converts that bound into a difference of squared distances, so successive terms cancel. The PL route turns the same bound into a contraction. Either route suffices. The branch for a stationary point explains why the shared estimate alone cannot guarantee a global optimum.

See [distinguishing alternatives](../references/graph.md) and [tracking a substitution](../references/formal_sources.md).
