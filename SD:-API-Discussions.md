This Solution Design collects API Discussions / Ideas on how to improve SFML with new APIs.

## Current Situation

`sf::ContextSettings` expects a certain valid combination of properties for its pixel format.

## Target Situation

- New API that returns valid combinations for the user to choose from
- Allows the user to implement their own fallback methods
- Potential: Availability / validation check API