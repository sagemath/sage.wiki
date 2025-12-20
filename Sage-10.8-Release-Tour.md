[Sage 10.8](https://github.com/sagemath/sage/releases/tag/10.8) was released on December 19, 2025. This is the current stable release.

### Naming conventions

Methods returning the number of objects are now consistently named `number_of_*`, or, in exceptional cases, `n_*`. For example, we now have `number_of_spanning_trees` and `n_vertices`. [#40935](https://github.com/sagemath/sage/issues/40935)

Proposal: Methods returning a calculated count should be named `*_count`, for example, `triangles_count` or `linear_intervals_count`.