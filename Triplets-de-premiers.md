Notations 
>[!info] Théorie de décomposition
>Tout nombre naturel positif strictement supérieur à $1$ est un produit de nombre premiers

La forme standard:
Soit $\left(p_k\right)_{k \in {[1,N]}}$: 
$$\forall n \in \mathbb{N}~,~ n = \prod_{k = 1}^{k=N} p_k^{\alpha_k}$$


>[!info] Théorème fondamental de l'arithmétique
>La forme standard est unique à un arrangement près des facteurs.

>[!info] Premier théorème d'Euclide
>$\forall(a,b) \ \mathbb{N}^2~,~(p \in \mathbb{N}_P \wedge p | ab) \Rightarrow  (p|a \vee p|b)$

>[!info] Deuxième théorème d'Euclide
>- Il existe une infinité de nombres premiers.
>- L'ensemble des nombres premiers n'est pas borné.
> $$\text{Card}(\mathbb{N}_P) = \infty \Leftrightarrow \forall M \in \mathbb{N}, \exists p \ \mathbb{N}_p | p > M$$   

>[!info] Théorème d'intervalles infinis
>Il existe des intervalles dans $\mathbb{N}$ aussi large que l'on veut qui ne contiennent aucun nombre premier

Démonstration:
Soit la suite croissante des nombres premiers construite par la bijection: $\mathbb{N}_P \mapsto \left(p_k\right)_{k \in \mathbb{N}}~:~k_2> k_1 \Leftrightarrow p_{k_2} > p_{k_1}$ 

Soit $p_{k},p_{k+1}$ dans $(p_k)_{k \in \mathbb{N}}$ on considère $(p_{k-1}-p_k)$. Si la suite est bornée, alors il existe une limite $l \in \mathbb{N}$: $l = \lim_{k \rightarrow \infty} p_{k+1}-p_{k}$ ce qui implique que la suite est de Cauchy, c-à-d:
$$\forall \epsilon \in \mathbb{R}^{+}\setminus \set{0}, \exists N \in \mathbb{N}~|~ \forall n \in \mathbb{N}, n > N \Rightarrow |p_{k+2}-p_{k}| < \epsilon$$

Pour $\epsilon=0.5$ on a bien $p_{n+2}=p_{n},\forall n > N$. Mais, $p_{n+2}>p_{n+1}>p_{n}$ donc $p_{n+2}=p_{n+1}=p_{n},\forall n > N$. Ce qui implique que les nombres premiers sont bornés par un plus grand nombre premier. Or, l'ensemble $\mathbb{N}_p$ est infini.

# N-uplets premiers
# Premier point facile à demontrer

Dans le triplet $(p,p+2,p+4)$, on a $p+2$ ou $p+4$ divisible par 3 !

En effet, il suffit de transcrire les nombres premiers modulo 3. On ne trouve qu'une suite de $1$ et de $2$. Ce qui est logique, si les nombres premiers ne sont pas divisibles par $3$, le reste de la division est soit $1$ soit $2$.

Prenons le triplet: $(p,p+2,p+4)$. 
- Si $p \mod 3 = 1$ alors $p+2 \mod 3 = 0$ donc $3|p+2$
- Si $p \mod 3 = 2$ alors $p+2 \mod 3 = 1 \rightarrow p+4 \mod 3 = 3$ donc $3|p+4$

Les configurations possibles sont :
- $(p_1,p_2,3|n)$, par exemple : $(11,13,15)$
- $(p_1,3|n,p_2)$, par exemple : $(13,15,17)$

On n'a évidemment jamais
- $(p,3|n_1,3|n_2)$: $(19,21,23)$
- $(p_1,p_2,p_3)$: $(19,21,23)$

## Questions ouvertes

>[!info] Il existe une infinité de couples $(p,p+2)$

> [!note]
> There are $1224$ such pairs $(p,p+2)$ below $10000$ and $8169$ below $100000$.

>[!info] Il existerait une infinité de triplets $(p,p+2,p+6) \in \mathbb{N}_p^{3}$ ou  $(p,p+4,p+6) \in \mathbb{N}_p^{3}$


