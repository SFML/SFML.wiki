Basic list to document breaking changes in SFML 3, so we can write a sort of upgrade guide before release.

- C++11 / C++14 / C++17 features
- `SFML_DEPRECATED` replaced with `[[deprecated]]`: [#1858](https://github.com/SFML/SFML/pull/1858)
- `(float, float)` parameters replaced with `sf::Vector2f` #1942