The [main goal of SFML 3](https://en.sfml-dev.org/forums/index.php?topic=24372.0) is to bring C++17 support to SFML. Since C++03 the language has evolved *a lot*, as such this solution design tries to cover as many potential API specific improvements as possible. Note: This is not about how SFML's internal code can be refactored, but about topics that have a direct effect on the public SFML API.

# Current Situation

SFML is already over 13 years old and as such was born before C++11 was a thing. For SFML 2 it was decided to stick to the current C++03 standard used. Unfortunately the development of SFML has stagnated quite a bit and the release of the next major version is been delayed for many years.
The situation is being rather critical, as pretty much every project out there is using at least C++11 and many are already on C++17 waiting for complete tooling support for C++20. The major pain point with regards to the API is the missing move semantic.

# Target Situation

As mentioned, the focus is on the API level and not the SFML-internal refactorings.

There are multiple levels when it comes to the different feature discussions:

- Required: API changes that are expected to properly operate and integrate with other code
- Standardized: The feature was added to the standard, as such is obsolete and should be removed
- Modernized: The new standards offer new API design possibilities
- Helper: While the standard or SFML provides an API, for usability and the most common cases, a helper would be useful

## Table of Contents

- General Topics
  - CMake Changes
  - NonCopyable Class
- C++ Features
  - Move Semantics
  - Threads, Mutex & Locks
  - Chronos

## General Topics

### CMake Changes

### NonCopyable Class

## C++ Features

### Move Sematics

### Threads, Mutex & Lokcs

### Chronos