# Changelog
All notable changes to this project will be documented in this file.
Funcky.Lexer adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Funcky.Lexer 3.0.0

* Breaking: depends on Funcky 4.0, whose `Option<T>` is part of the public API.
* Breaking: targets `net11.0`, `net10.0` and `net8.0`; `net5.0` is no longer supported.

## Funcky.Lexer 2.0.0

* Performance improved by a factor of 500.
* Breaking: removed the `ILinePositionCalculator` interface and everything related. (The cost of the abstraction was too high.)
