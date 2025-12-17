## Type Systems

- used for:
    - describing when programs make sense
    - preventing certain kinds of errors
    - structuring programs
    - guiding language design

- ideallly, well-typed programs don't get stuck

### Run-time errors

- Trapped errors: cause execution to halt immediately.
    - Eg. jumping to an illegal address, raising a top-level exception. etc. Innocuous? much better for programmer usability. Semantics never broken

- Untrapped errors: May go unnoticed for a while and later cause arbitrary behaviour. e.g accessing data past end of array. C calls this undefined behaviour. Once an error occurs, you can no longer follow the defined semantics. Insidioud!

- Given a precise definition of what constitutes an untrapped run-time error, then a language is safe if all it's syntactically legal programs cannot cause such errors.
(essentially, a language is safe if all syntactically valid programs can't cause untrapped errors (errors that doesn't cause execution to stop))

- Safety is usually desirable. We'd like as few trapped errors as possible.

## Formal type systems

- We define a ternary relation $\Gamma \vdash e:\text{T}$
    - read as 'expression `e` has type `T` under assumption $\Gamma$ on the types of locations that may occur in $e'$.
    - Eg:
        - $\{\} \quad \vdash if \ true \ then \ 2 \ else \ 3+4 \ : \ int$
        - $l_1:intref \quad \vdash if \ !l_1 \ >= 3 \ then !l_1 \ else \ 3 \ : \ int$

### Types for L1

- Types of expressions:
    - $\text{T} ::= int | bool | unit$
- Types of locations:
    - $\text{T}_loc ::= intref$

Write $\text{T}$ and $\text{T}_loc$ for the set of all terms of these grammars.

- Let $\Gamma$ range over $\text{TypeEnv}$, the finite partial functions from locations $\text{L}$ to $\text{T}_loc$.
 - $\Gamma$ written as $l_1:intref, ... l_k:intref$.
    - above denoting $\{l_1 \mapsto intref, ... l_k \mapsto intref\}$
    - think of $\Gamma$ as what type the location has.

### Defining the type judgement (1 of 3)

- $\Gamma \vdash e:\text{T}$

- (int): $\Gamma \vdash n:int \ for \ n \in \text{Z}$
- (bool): $\Gamma \vdash b:bool \ for \ b \in \{true, false\}$
- Similar for all other inference rules under $\Gamma$

### Defining the type judgement (2 of 3)

- $\Gamma \vdash e:\text{T}$

- (assign): 
    $$
        \frac{\Gamma(l) = intref \quad \Gamma \vdash \ e:int}
            {\Gamma \vdash \ l := \ e:unit}
    $$

- (deref):
    $$
        \frac{\Gamma(l) = intref}
            {\Gamma \vdash \ !l:int}
    $$

- (skip): 
    $\Gamma \vdash skip:unit$
- (seq): 
    $$
        \frac{\Gamma\vdash \ e_1:unit \quad \Gamma \vdash e_2:\text{T}}
            {\Gamma \vdash e_1;e_2:\text{T}}
    $$

- (while): 
    $$
        \frac{\Gamma\vdash \ e_1:bool \quad \Gamma \vdash e_2:unit}
            {\Gamma \vdash while \ e_1 \ do \ e_2:unit}
    $$


### Properties

Properties we want the type system to satisfy.

- Theorem (progress): if $\Gamma \vdash e:\text{T}$ and $dom(\Gamma) \subseteq dom(s)$ then either `e` is a value or there exists `e'`, `s'` such that $\langle e, s \rangle \longrightarrow \langle e', s' \rangle$

- Theorem (preservation):
    - if $\Gamma \vdash e:\text{T}$ and $dom(\Gamma) \subseteq dom(s)$ and $\langle e, s \rangle \longrightarrow \langle e', s' \rangle$ then  $\Gamma \vdash e':\text{T}$ and $dom(\Gamma) \subseteq dom(s')$
- from the above 2, we get programs that don't get stuck. Cos a well typed program will make progress. When it makes progress, the result of the said progress will be well typed too.
- Theorem (safety): if we don't get stuck, we can reduce to a value or continue executing.


