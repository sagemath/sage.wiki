These are the work-in-progress release notes for the upcoming 10.5 release (2024). Contributions are welcome!

For the current stable version, see the [Sage 10.4 Release Tour](https://github.com/sagemath/sage/wiki/Sage-10.4-Release-Tour).

# Package upgrades

`ecm` 7.0.6 https://github.com/sagemath/sage/pull/38344, https://github.com/sagemath/sage/pull/38345

`fpylll` 0.6.1 [#38231](https://github.com/sagemath/sage/pull/38231)

`libffi` 3.4.6 https://github.com/sagemath/sage/pull/38308

## Optional packages

`mathics` https://github.com/sagemath/sage/pull/37395

# Development tools


# Modularization

Binary wheels are now built also for `musllinux` platforms and the `aarch64` architecture. [#38272](https://github.com/sagemath/sage/pull/38272)

# Deprecations

Global imports:
- `GroupExp_Class`, `GroupExpElement`, `GroupSemidirectProductElement` https://github.com/sagemath/sage/pull/38238

`is_...` functions:
- `is_ChowCycle`, `is_CohomologyClass`, `is_Divisor`, `is_ToricDivisor` https://github.com/sagemath/sage/pull/38277
- `is_Infinite` https://github.com/sagemath/sage/pull/38278
- `is_SymmetricFunction` https://github.com/sagemath/sage/pull/38279
- `is_AlphabeticStringMonoidElement`, `is_BinaryStringMonoidElement`, `is_HexadecimalStringMonoidElement`, `is_OctalStringMonoidElement`, `is_Radix64StringMonoidElement`, `is_StringMonoidElement` https://github.com/sagemath/sage/pull/38280
- `is_Ring` https://github.com/sagemath/sage/pull/38288


# Configuration changes

`configure` now checks that the build directory is on a normal writable file system. https://github.com/sagemath/sage/pull/38256

