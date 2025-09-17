This page serves both as a way to document the release process and as a way to show the current situation, while offering potential improvements in the process.

## Release Check List

- [ ] Update SFML version
    - [ ] In [CMake](https://github.com/SFML/SFML/blob/master/CMakeLists.txt#L32)
    - [ ] Mark it as official release in [CMake](https://github.com/SFML/SFML/blob/master/CMakeLists.txt#L34)
    - [ ] In the [config header](https://github.com/SFML/SFML/blob/master/include/SFML/Config.hpp#L31)
    - [ ] Mark it as official release in the [config header](https://github.com/SFML/SFML/blob/master/include/SFML/Config.hpp#L34)
    - [ ] In the [find_package example](https://github.com/SFML/SFML/blob/master/cmake/SFMLConfig.cmake.in#L16)
    - [ ] In the [info.plist](https://github.com/SFML/SFML/blob/master/examples/assets/info.plist#L20)
- [ ] Update the changelog
    - [ ] In the [repository](https://github.com/SFML/SFML/blob/master/changelog.md)
    - [ ] On the [website](https://github.com/SFML/SFML-Website/blob/master/pages/development/changelog.md)
- [ ] Update the website
    - [ ] Update the documentation
        - [ ] Create a new [doxygen script](https://github.com/SFML/SFML-Website/tree/master/documentation/priv)
        - [ ] Generate new HTML documentation
        - [ ] Apply the [CSS overrides](https://github.com/SFML/SFML-Website/tree/master/documentation/priv/to_override)
        - [ ] Adjust the [documentation links](https://github.com/SFML/SFML-Website/blob/master/learn.php)
        - [ ] Update the latest version ([EN](https://github.com/SFML/SFML-Website/blob/master/documentation/header.php) / [FR](https://github.com/SFML/SFML-Website/blob/master/documentation/header-fr.php))
    - [ ] Update the tutorials
        - [ ] Duplicate the existing tutorial folder and rename for the new version
        - [ ] Adjust the [tutorial links](https://github.com/SFML/SFML-Website/blob/master/learn.php)
        - [ ] Update the latest version ([EN](https://github.com/SFML/SFML-Website/blob/master/tutorials/header.php) / [FR](https://github.com/SFML/SFML-Website/blob/master/tutorials/header-fr.php))
        - [ ] Write new tutorials?!
    - [ ] Update the downloads
        - [ ] Upload the new binaries
        - [ ] Duplicate the existing download folder and rename for the new version
        - [ ] Add or remove new or old compilers on the new [download page](https://github.com/SFML/SFML-Website/tree/master/download/sfml)
        - [ ] Adjust the file sizes on the new download page
        - [ ] Update the old version pages ([EN](https://github.com/SFML/SFML-Website/blob/master/download/sfml/old-versions.php) / [FR](https://github.com/SFML/SFML-Website/blob/master/download/sfml/old-versions-fr.php))
    - [ ] Adjust [rewrite rules](https://github.com/SFML/SFML-Website/blob/master/.htaccess) to point to the latest version
- [ ] GitHub Updates
    - [ ] [Tag the version](https://github.com/SFML/SFML/tags) in git
    - [ ] Create a new [GitHub release](https://github.com/SFML/SFML/releases)
    - [ ] Close the open project
    - [ ] Close the open milestone
- [ ] General Updates
    - [ ] Contact package maintainers as soon as a new tag is created
    - [ ] Create a new [forum thread](https://en.sfml-dev.org/forums/index.php?topic=24667.0)
    - [ ] Update the existing [forum thread](https://en.sfml-dev.org/forums/index.php?topic=76.15)
    - [ ] [Tweet](https://twitter.com/sfmldev) about the new version
    - [ ] Write a post on [Fosstodon](https://fosstodon.org/@sfml) about the new version
    - [ ] Write a post on [Bluesky](https://bsky.app/profile/sfml.bsky.social) about the new version
    - [ ] Post about the new version on Reddit (r/sfml & r/cpp)
    - [ ] at-everyone in Discord for the new release
    - [ ] Update IRC channel description (boxbox)
    - [ ] Update Slack channel description (cpplang)
- [ ] Post Release
    - [ ] Mark it as non-official release in [CMake](https://github.com/SFML/SFML/blob/master/CMakeLists.txt#L31)
    - [ ] Mark it as non-official release in the [config header](https://github.com/SFML/SFML/blob/master/include/SFML/Config.hpp#L34)

## Potential Improvements

### Simplify the website updates

Instead of having to edit various pages, the pages should automatically detect the available versions.

- Documentation / Tutorials
    - Detect the latest version and link it at the top
    - List all other versions at the bottom
    - ➡️ No need to manually edit the learn page
- Download page
    - Detect the latest version and link it at the top
    - List all other versions on the Old Version page
    - Parse the files and automatically add the file sizes (caching!)
- Generate the changelog HTML from the Markdown file (already done partially)

### Static Page Generator

Do everything mentioned above, but instead of serving stuff via dynamic PHP code, generate static pages before hand and serve those.

- One file for tutorials that didn't change across versions
- Super fast performance
- Potential to host on secondary sources (like GitHub pages) in case of maintenance
- Tutorial downloads for offline usage

See also: https://github.com/SFML/SFML-Website/issues/171

### Release Builds

Have specific rule set just for release builds, would make it as easy as clicking a button to create new releasable SFML packages.

This would most likely require changing either libs that we usually package or the currently running builds to be more similar to the usual release packages.

### Needs To Be Done

- Writing changelog
- Git magic (tagging / branching)
- Promotions

## CSFML Release Check List

- [ ] Update the [build tooling](https://github.com/SFML/CSFML/blob/master/tools/nuget/README.md)
  - [ ] Check if there are newer, compatible [Docker image versions](https://github.com/SFML/CSFML/blob/master/tools/nuget/build.docker.ps1)
- [ ] Update the version
  - [ ] in the [CMakeLists.txt](https://github.com/SFML/CSFML/blob/master/CMakeLists.txt#L16)
  - [ ] in the [Config.h header](https://github.com/SFML/CSFML/blob/master/include/SFML/Config.h#L32-L34)
  - [ ] in the [CSFML.csproj](https://github.com/SFML/CSFML/blob/master/tools/nuget/CSFML/CSFML.csproj#L10) for the NuGet release

## SFML.Net Release Check List

- [ ] Update the version
  - [ ] in the [SFML.NuGet.props](https://github.com/SFML/SFML.Net/blob/master/SFML.NuGet.props#L8)
  - [ ] in the examples
    - [ ] [netcore](https://github.com/SFML/SFML.Net/blob/master/examples/netcore/netcore.csproj#L6)
    - [ ] [opengl](https://github.com/SFML/SFML.Net/blob/master/examples/opengl/opengl.csproj#L9)
    - [ ] [shader](https://github.com/SFML/SFML.Net/blob/master/examples/shader/shader.csproj#L9)
    - [ ] [sound](https://github.com/SFML/SFML.Net/blob/master/examples/sound/sound.csproj#L9)
    - [ ] [sound_capture](https://github.com/SFML/SFML.Net/blob/master/examples/sound_capture/sound_capture.csproj#L9)
    - [ ] [visualbasic](https://github.com/SFML/SFML.Net/blob/master/examples/visualbasic/visualbasic.vbproj#L10)
    - [ ] [window](https://github.com/SFML/SFML.Net/blob/master/examples/window/window.csproj#L9)
- [ ] Run clean & rebuild in Release mode
- [ ] Testing - Using a local NuGet source
  - [ ] macOS - To ensure the correct configuration between CSFML and SFML.Net
  - [ ] Windows
- [ ] Tag release commit
- [ ] Ensure that only one set of `*.nupkg` exist in `bin/Release`
- [ ] Run `PushNuGet.ps1` or `pushnuget.sh` and provide the NuGet API key as parameter
- [ ] Create a [GitHub Release](https://github.com/SFML/SFML.Net/releases)
- [ ] Update the website
  - [ ] [English](https://github.com/SFML/SFML-Website/blob/master/download/sfml.net/index.php)
  - [ ] [French](https://github.com/SFML/SFML-Website/blob/master/download/sfml.net/index-fr.php)
- [ ] Update the binding page
  - [ ] [English](https://github.com/SFML/SFML-Website/blob/master/download/bindings.php)
  - [ ] [French](https://github.com/SFML/SFML-Website/blob/master/download/bindings-fr.php)