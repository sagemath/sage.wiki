These are the work-in-progress release notes for the 10.10 release. Contributions are welcome! 

For the current stable version, see the [Sage 10.9 Release Tour](https://github.com/sagemath/sage/wiki/Sage-10.9-Release-Tour).

## Combinatorics

### Growth Diagrams and Dual Graded Graphs

Growth diagrams now have a dedicated LaTeX method, which supports arbitrary edge and vertex labels.  Moreover, the testsuite now checks that the implemented forward and backward rules respect the basic invariants, which makes it even easier to add new growth diagrams.  Finally, the growth diagrams due to Stephanie van Willigenburg, *Dual graphs from noncommutative and quasisymmetric Schur functions*, have been added to the library. [#41764](https://github.com/sagemath/sage/pull/41764), [#42079](https://github.com/sagemath/sage/pull/42079)

## Matroids

The method `is_quaternary` is now available. A matroid is quaternary (i.e., $\text{GF}(4)$-representable) if and only if it has no minor isomorphic to any of the matroids $U_{2, 6}$, $U_{4, 6}$, $P_6$, $F_7^-$, $(F_7^-)^*$, $P_8$, and $P_8^=$. [#42305](https://github.com/sagemath/sage/pull/42305)
