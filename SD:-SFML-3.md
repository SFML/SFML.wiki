## Introduction
This page should help aggregate some of the open work points, especially when it's easily lost in the forum or among various other issues.
It should also aid as a guide to stay focused on prio #1 and #2 topics, instead of running after the shiny #3 features.
Prio #3 features should essentially be considered out-of-scope until everything in #1 and #2 are tackled.

## Overview
- [Roadmap](https://en.sfml-dev.org/forums/index.php?topic=24372.0)
- [GitHub Project](https://github.com/SFML/SFML/projects/7)
- [GitHub Milestone](https://github.com/SFML/SFML/milestone/13)

## Priorities
- Priorities #1
	- C++17 Support
	- Deprecations
- Priorities #2
	- API Breaking Changes
	- Testing
- Priorities #3
	- Non API Breaking Changes

## Open Work
### Priorities #1
- Move semantics
	- 📝 Create an [overview section](https://github.com/SFML/SFML/wiki/SD%3A-CPP-17-Support#move-semantics)
	- [Audio Module](https://github.com/SFML/SFML/pull/2011) (Draft)
	- [sf::Shader](https://github.com/SFML/SFML/pull/1676) (Outdated)
	- [`sf::WindowBase` & `sf::Window`](https://github.com/SFML/SFML/pull/1685) (Closed)
	- [`sf::WindowBase` & `sf::Window`](https://github.com/SFML/SFML/pull/1681) (Closed)
- Scoped Enums
	- 📝 Create an [overview section](https://github.com/SFML/SFML/wiki/SD%3A-CPP-17-Support#scoped-enumerations)
	- [Network Module](https://github.com/SFML/SFML/pull/2131) (Ready)
	- [`sf::PrimitiveType`](https://github.com/SFML/SFML/pull/1726) (Closed)
- Error Handling
	- 📝 Continue [Solution Design](https://github.com/SFML/SFML/wiki/SD%3A-Error-Handling) weighing pros and cons
	- [Ongoing discussion](https://github.com/SFML/SFML/issues/2139)
	- [Forum thread on assertions](https://en.sfml-dev.org/forums/index.php?topic=19427)
	- [Forum thread on logging discussion](https://en.sfml-dev.org/forums/index.php?topic=19282)
	- [Forum thread on why SFML doesn't use exceptions](https://en.sfml-dev.org/forums/index.php?topic=5228)
	- [Exceptions in SFML 3](https://en.sfml-dev.org/forums/index.php?topic=13240)
- Additional C++17 Improvements?
	- 📝 Define additional SFML API improvements using C++11/14/17 features in the [Solution Design](https://github.com/SFML/SFML/wiki/SD%3A-CPP-17-Support)
	- [Improve `sf::Time` interoperability with `<chrono>`](https://github.com/SFML/SFML/pull/2133)
- Improve Dependency Management
	- 📝 Document the trade-offs by the different options
	- [Forum thread discussion](https://en.sfml-dev.org/forums/index.php?topic=25053.0)
	- [GitHub issue discussion](https://github.com/SFML/SFML/issues/2079)
- Improve Documentation
	- Create official "Getting Started" pages for Android & iOS
	- Create an official "Getting Started" page with CMake alone (consider the [CMake SFML Project Template](https://github.com/eXpl0it3r/cmake-sfml-project))
	- Update all tutorials to use modern C++ paradigms
	- Consider enhancing tutorials with new features since their original creation

### Priorities #2
- Window States & Styles
	- 📝 Finalize the [Solution Design](https://github.com/SFML/SFML/wiki/SD%3A-States-and-Styles)
	- [Forum thread](https://en.sfml-dev.org/forums/index.php?topic=23578.0)
	- [Relevant discussion on GitHub](https://github.com/SFML/SFML/issues/744)
	- [Reference Implementation](https://github.com/Foaly/SFML/tree/feature/window_state)
- WaitEvent Cancellation Token?
	- 📝 Document alternative APIs and whether they are breaking or not
	- [Forum discussion](https://en.sfml-dev.org/forums/index.php?topic=18264.msg131394#msg131394)
- Revisit sf::Font <-> sf::Text <-> sf::Texture Friendship
	- 📝 Document alternative APIs
	- [Forum discussion](https://en.sfml-dev.org/forums/index.php?topic=14019.0)
	- [Original pull request](https://github.com/SFML/SFML/pull/769)
	- [Merged pull request](https://github.com/SFML/SFML/pull/1345)
- Increase test coverage as much as possible
	- See the [SFML Test Strategy](https://en.sfml-dev.org/forums/index.php?topic=24355.0)
	- See the [Codecov](https://app.codecov.io/gh/SFML/SFML) report
	- Investigate Integration Test support, see [TGUI's implementation](https://github.com/texus/TGUI/blob/0.10/tests/Tests.hpp)
- Overhaul `sf::IpAddress`
	- [Feature discussion](https://github.com/SFML/SFML/issues/2138)
	- [Pull request](https://github.com/SFML/SFML/pull/2145) (Open)
- Multiple Rendering Backends
	- 📝 Document the different possibilities and approaches, especially consider necessary API changes to lay the ground work, maybe the implementation can be done for SFML 3.1 then?
	- [Pull request](https://github.com/SFML/SFML/pull/1585) (Draft)

### Priorities #3
- [`sf::LineShape`](https://github.com/SFML/SFML/pull/2063)
- [Pausable `sf::Clock`](https://github.com/SFML/SFML/pull/2004)
- [Get Monitor / Screen Information](https://github.com/SFML/SFML/issues/2136)
- [Support text formatting of common types](https://github.com/SFML/SFML/issues/2128)
- [Support GamePad Mapping DB](https://github.com/SFML/SFML/issues/1950)
- [OpenAL Effects](https://github.com/SFML/SFML/pull/1708)
- [Opus Codec Support](https://github.com/SFML/SFML/pull/1708)