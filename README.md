# Fixed-prime height criterion · Reproducibility checks

[**A fixed-prime height criterion and actual Hodge generation**](https://hexagonmath.org/2701.00271v1)  
An Ju · Hexagon 2701.00271v1

核验四元数模型、幂等元生成与有限域中 130 个平面的 Plücker 权重等式。 **这是有限算例复核，不是全文形式化证明。**

## Run

~~~sh
python3 verify.py
~~~

Tested with CPython 3.12. No third-party packages, network access, arguments or input files are needed. The script checks its results internally and exits with a nonzero status on failure. See [expected.txt](expected.txt) for a sample run.

The script was developed with AI assistance. It checks selected calculations, not the complete proof. A passing run is not peer review or a journal verification result.

## Scope and source locations

* Section 2, “The determinant of the actual Plücker span”: the least weight of a nonzero component of a Plücker vector equals the intersection dimension with the weight-one subspace. We enumerate all 130 two-planes in a four-dimensional space over the field of three elements, using a canonical reduced basis, and compute both sides separately from matrix rank and the six exterior minors. This is a finite independent check of the linear-algebra identity, not a proof over arbitrary fields or of the Haar-average formula.
* Section 5, “The single-copy criterion,” especially “An abstract limitation at an anisotropic factor”: instantiate the quaternion division algebra over Q2 as Hamilton quaternions with basis 1,i,j,k. Verify the multiplication and opposite-algebra identities on rational matrices and enumerate all 3840 primitive four-tuples modulo 8 to show that the norm cannot vanish modulo 8. By scaling a putative Q2 zero of the norm to a primitive integral vector this certifies division in the example.
* For the eight-dimensional model V=D tensor F^2, compute the joint matrix commutants by exact rational elimination on 64 matrix-unit unknowns. For left quaternion multiplication and elementary GL2 matrices, the dimension is 4, with right quaternion multiplication giving the four independent solutions; adding right quaternion norm-one unit actions reduces the dimension to 1. Check the alternating norm-polarization tensor form on those generators and an explicit nonunit similitude of multiplier 6. Since the algebraic actions of the larger groups contain these generators and obey the displayed commutation relations, these calculations certify the stated commutant dimensions after scalar extension.
* Section 4, “Equivalence on the square,” and Section 5 idempotent argument: construct an actual graph projector on V plus V using right multiplication by i. Verify its idempotency, commutation with the N generators, and failure to commute with right multiplication by j. Independently generate the entire 16-dimensional M2(D^op) block using differences and products of idempotents, checking each explicit idempotent and the rank of the generated basis.

## Limitations

The theorem about arithmetic slopes and actual local cocharacters, the Kisin–Mocz geometric height/finiteness inputs, the unconditional general algebraic group arguments and the conditional automorphic comparison are not machine-verified by this finite certificate. The quaternion construction is abstract, not an actual abelian variety or a compatible system. The finite-field Plücker checks do not test p-adic geometry. No claim of formal proof verification or human peer review is made.

## Version

SHA-256 of the corresponding manuscript source as submitted to Hexagon:

    68c003529b227be5037f8035b59503e334cfca77c6ac59ca28dfd6f8200ee193
