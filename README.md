### Hi, I'm Jonathan! 🐼

I'm a graduate from the University of Washington who majored in computer science and minored in applied mathematics. My interests span several theoretical and applied disciplines, including computational complexity theory, logic and programming languages, and formal methods. I am also interested in various other applications of math across computer science, both in and out of the aforementioned topics.

### What I'm Up To

As of December 2025, I am working at [Synthego](https://www.synthego.com/) as a software engineer! 

I've also recently begun to do some independent research on cardinality estimation in databases. My focus has been on the tractability of algorithms for finding certain tight upper bounds given various table statistics.

### How to Reach Me

You can find links to my LinkedIn and email on [my website](https://jly02.github.io/).

### A Cool Theorem
**Theorem** (Law of the Excluded Middle, Model Theoretic Version). For any predicate $A$ and structure $M$ on a language $\mathcal{L}$,
$$M \vDash (A(x) \lor \neg A(x))$$

_Proof_. Let $s$ be a variable assignment. Note that $|M| = A^M \cup (|M| - A^M)$, $A$ is modelled by some subset of $|M|$. Suppose we have $\text{Val}_s^M(x) = x_s^M$ ($x$ is interpreted as $x_s^M$ in the meta-language). Then there are two cases:

1. $x_s^M \in A^M$. By definition, we have that $M,s \vDash A(x)$.
2. $x_s^M \in |M| - A^M$. Then, $x_s^M \notin A^M$, and so we have $M, s \nvDash A(x)$. By definition, $M,s \vDash \neg A(x)$.

So it is the case that $M, s \vDash (A(x) \lor \neg A(x))$. Since $s$ was arbitrary, we may disregard it, giving us the claim. $\qquad \square$

<!--
**jly02/jly02** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
