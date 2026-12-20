[Sage 11.0](https://github.com/sagemath/sage/releases/tag/11.0) was released on MMMM ddd, YYYY.

A total of XXX people were involved as authors or reviewers of code contributions to Sage 11.0.

Here is an overview of some of the main changes in this version.


## Graph theory

- [#43041](https://github.com/sagemath/sage/pull/43041) exposes the [networkx](https://networkx.org) implementation of the [VF2++](https://networkx.org/documentation/stable/reference/algorithms/isomorphism.vf2.html) algorithm for induced subgraphs

- [#43090](https://github.com/sagemath/sage/pull/43090) adds methods to compute the modular-width and the quotient graph of the [modular decomposition](https://en.wikipedia.org/wiki/Modular_decomposition) of a graph

- Methods for computing the edge connectivity of a (di)graph and finding edge-disjoint spanning trees/arborescences now accept graphs with multiple edges and loops ([#42838](https://github.com/sagemath/sage/pull/42838), [#42846](https://github.com/sagemath/sage/pull/42846), [#43154](https://github.com/sagemath/sage/pull/43154), [#43160](https://github.com/sagemath/sage/pull/43160))

- Some progresses have been made towards the long term effort ([#13112](https://github.com/sagemath/sage/issues/13112)) of unifying the management of edge weights ([#42839](https://github.com/sagemath/sage/pull/42839), [#42983](https://github.com/sagemath/sage/pull/42983), [#42905](https://github.com/sagemath/sage/pull/42905), [#43199](https://github.com/sagemath/sage/pull/43199))

## Package upgrades and deprecations

- We now use [networkx](https://networkx.org) version 3.7 ([#42835](https://github.com/sagemath/sage/pull/42835))

- The GLPK linear programming solver has been deprecated ([#42802](https://github.com/sagemath/sage/pull/42802)). The default solver is now [HiGHS](https://highs.dev).

