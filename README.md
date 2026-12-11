# C++ Modules 05–09 · Curriculum index

[What the repository actually stores](#what-the-repository-actually-stores) · [Inspect the recorded module commits](#inspect-the-recorded-module-commits) · [Technical scope](#technical-scope)

> **Checkout status**  
> The five module entries are Git links. This repository has no `.gitmodules` file mapping those links to remotes, so a normal clone does not contain the exercise sources.

| Module | Subject |
| :-- | :-- |
| 05 | Exceptions |
| 06 | Casts |
| 07 | Templates |
| 08 | Containers, iterators, and algorithms |
| 09 | Choosing and using STL containers |

To inspect the recorded entries in a local clone, run `git ls-tree HEAD`. An entry with mode `160000` records a commit in another repository.

For browsable source and a first build, open [C++ Modules 00–04](https://github.com/sel-jama/cppModules_v0).

## What the repository actually stores

A Git link uses mode `160000` to record another repository’s commit. It differs from a directory containing source blobs. Each module path here has such an entry, but the parent has no mapping from module paths to remote URLs.

Consequently, `git clone --recurse-submodules` cannot reconstruct these exercise sources from this checkout alone. Compilation commands would require locating the original module repositories and their matching commits first. The public tree can accurately serve as a curriculum index until those references are restored.

## Inspect the recorded module commits

~~~sh
git clone https://github.com/sel-jama/cppModules_v1.git
cd cppModules_v1
git ls-tree HEAD
~~~

Expect five module entries with mode `160000` alongside the documentation. The recorded hashes identify the intended revisions. They do not supply the absent source objects or prove a module’s implementation details.

## Technical scope

Modules 05–09 cover exceptions, C++ casts, templates, iterator/container usage, and STL-based problem solving. This table identifies the curriculum associated with the module names. Exercise-specific features, dependencies, output examples, and compiler flags cannot be verified from the available tree. [The earlier module collection](https://github.com/sel-jama/cppModules_v0) contains normal source directories with inspectable Makefiles and drivers.
