Basic list to document breaking changes in SFML 3, so we can write a sort of upgrade guide before release.

- C++11 / C++14 / C++17 features
- CMake components use a starting capital letter (e.g. `find_package(SFML 3.0.0 REQUIRED COMPONENTS Graphics)`): [#1947](https://github.com/SFML/SFML/pull/1947)
- CMake targets use the `SFML` namespace (e.g. `target_link_libraries(app PRIVATE SFML::Graphics)`): [#1947](https://github.com/SFML/SFML/pull/1947)
- `SFML_DEPRECATED` replaced with `[[deprecated]]`: [#1858](https://github.com/SFML/SFML/pull/1858)
  - `sf::PrimitiveType::Quads` was removed: [#1886](https://github.com/SFML/SFML/pull/1886)
- `(float, float)` parameters replaced with `sf::Vector2f`: [#1942](https://github.com/SFML/SFML/pull/1942) [#1948](https://github.com/SFML/SFML/pull/1948)
- `std::filesystem` used for file path parameters: [#1964](https://github.com/SFML/SFML/pull/1964)
- `float` rotations replaced with `sf::Angle`: [#1969](https://github.com/SFML/SFML/pull/1969)