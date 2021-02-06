The [main goal of SFML 3](https://en.sfml-dev.org/forums/index.php?topic=24372.0) is to bring C++17 support to SFML. Since C++03 the language has evolved *a lot*, as such this solution design tries to cover as many potential API specific improvements as possible.

**Notices**

- This is not about how SFML's internal code can be refactored, but about topics that have a direct effect on the public SFML API.
- If you want to discuss any of the mentioned or missing topics in-depth, please check for existing threads or open a new one on [the forum](https://en.sfml-dev.org/forums/index.php?board=45.0)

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

- [General Topics](#general-topics)
  - [C++ Standard](#c-standard)
  - [CMake Changes](#cmake-changes)
- [C++ Features](#c-features)
  - [Move Semantics](#move-semantics)
  - [Threads, Mutex & Locks](#threads-mutex--locks)
  - [Chronos](#chronos)
  - [NonCopyable Class](#noncopyable-class)

## General Topics

### C++ Standard

**Decision:** SFML 3 will use C++17

Many years ago, the original proposal focused on supporting C++11 and maybe C++14, but given the past time and adding the time until SFML 3 is released, the argument is a lot stronger for supporting C++17.

**Cons**

- Surveys from last year (2019) [[1]](https://www.jetbrains.com/lp/devecosystem-2019/cpp/)[[2]](https://usingstdcpp.org/2019/05/12/report-from-using-stdcpp-2019/) only show a C++17 adoption of 10-30%
- Some platforms may not be supported anymore

**Pros**

- By the time SFML 3 is released, the C++11 and C++14 will already feel very dated
- The C++17 standard brings lot more options to *modernize* the API
- Android and iOS already support C++17

See also [the forum thread](https://en.sfml-dev.org/forums/index.php?topic=21571.0)

### CMake Changes

- The new standard can be platform and toolchain independently requested with `set(CMAKE_CXX_STANDARD 17)`
- There shouldn't be any additional changes required

## C++ Features

### Move Semantics

See also [the forum thread](https://en.sfml-dev.org/forums/index.php?topic=27116.0)

### Threads, Mutex & Locks

See also [the forum thread](https://en.sfml-dev.org/forums/index.php?topic=21662.0)

### Chronos

See also [the forum thread](https://en.sfml-dev.org/forums/index.php?topic=21639.0)

### NonCopyable Class

See also [the forum thread](https://en.sfml-dev.org/forums/index.php?topic=21781.0)

### Enum Class

*TBD*

**Examples**

- `sf::Keyboard::Key`
- `sf::Keyboard::Scancode`