# Supplementary SageMath code for non-diagonalizable vertex-transitive arc-transitive digraphs

First, load the contents (functions) in the file code.sage. Then, run the following in your sage prompt.

```python
sage: for q in [1..31]:
      	if q.is_prime_power():
	         A = matrix_permutation_representation(q)
	         f = A.minimal_polynomial()
	         print("q=",q,", ",q%4,"mod 4 ",", gcd=",gcd(f,f.derivative()),", rank(B_q)=",rank(A),", rank(B_q^2)=",rank(A^2))

```
