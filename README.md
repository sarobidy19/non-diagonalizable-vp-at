# Supplementary SageMath code for non-diagonalizable vertex-transitive arc-transitive digraphs

First, load the contents (functions) in the file code.sage.

```python
def find_connection_set(q):
    G = PSL(2,q)
    act1 = lambda y : (y,y^-1)
    act2 = lambda y : (y,y^2)
    act3 = lambda y : (y^-2,y^-1)
    p = q.prime_factors()[0]
    CC = G.conjugacy_classes_representatives()
    for x in CC:
        if x.order() == p:
            break
    h = x
    U = list(G.conjugacy_class(h))
    T = []
    for x in U:
        T += [act1(x),act2(x),act3(x)]
    return T

def matrix_permutation_representation(q):
    G = PSL(2,q)
    S = find_connection_set(q)
    T = {}
    for (x,y) in S:
        for i in [1..q+1]:
            for j in [1..q+1]:
                a = T.get(((q+1)*(i-1)+j-1,(q+1)*(x(i)-1)+y(j)-1),0)
                T[((q+1)*(i-1)+j-1,(q+1)*(x(i)-1)+y(j)-1)] = a + 1   ## Computation are done in [1..q+1] and indices need to be be shifted into [0..q]
    A = Matrix(ZZ,(q+1)^2,(q+1)^2,T,sparse=False)
    return A
```

Then, run t

```python
	sage: for q in [1..31]:
	      	if q.is_prime_power():
		         A = matrix_permutation_representation(q)
		         f = A.minimal_polynomial()
		         print("q=",q,", ",q%4,"mod 4 ",", gcd=",gcd(f,f.derivative()),", rank(B_q)=",rank(A),", rank(B_q^2)=",rank(A^2))

```
