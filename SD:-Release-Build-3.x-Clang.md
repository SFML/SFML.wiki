- Download old SDKs: https://github.com/phracker/MacOSX-SDKs
- Copy to `/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs`

## arm64

```
#!/bin/sh

sourcedir=SFML-3
builddir="/Users/sfml/Desktop/Release/$sourcedir"
installdir="/Users/sfml/Desktop/Release/Install-3"
installdirframeworks="/Users/sfml/Desktop/Release/Install-3-Frameworks"
package="SFML-3.0.0"
packagedir="/Users/sfml/Desktop/Release/$package"
packagename="SFML-3.0.0-macOS-clang-arm64.tar.gz"

rm -rf "$builddir"
rm -rf "$installdir"
rm -rf "$packagedir"
rm -f "$packagename"

git clone https://github.com/SFML/SFML.git --branch 3.0.0 --depth 1 $sourcedir

pushd $sourcedir

cmake -G"Unix Makefiles" \
      -DBUILD_SHARED_LIBS=ON \
      -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_INSTALL_PREFIX=$installdir \
      -DCMAKE_OSX_ARCHITECTURES=arm64 \
      -DCMAKE_OSX_DEPLOYMENT_TARGET=11.3 \
      -DCMAKE_OSX_SYSROOT=/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX11.3.sdk/ \
      -DSFML_INSTALL_XCODE_TEMPLATES=ON \
      -DSFML_BUILD_DOC=ON \
      -DSFML_BUILD_EXAMPLES=ON \
      -DSFML_BUILD_FRAMEWORKS=OFF \
      -S . \
      -B build

cmake --build ./build --target doc
cmake --build ./build --target install -j8

cmake -G"Unix Makefiles" \
      -DBUILD_SHARED_LIBS=ON \
      -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_INSTALL_PREFIX=$installdirframeworks \
      -DCMAKE_OSX_ARCHITECTURES=arm64 \
      -DCMAKE_OSX_DEPLOYMENT_TARGET=11.3 \
      -DCMAKE_OSX_SYSROOT=/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX11.3.sdk/ \
      -DSFML_INSTALL_XCODE_TEMPLATES=OFF \
      -DSFML_BUILD_DOC=OFF \
      -DSFML_BUILD_EXAMPLES=OFF \
      -DSFML_BUILD_FRAMEWORKS=ON \
      -S . \
      -B build

cmake --build ./build --target install -j8

popd

mkdir "$packagedir"
cp -R "$installdir/share/doc/SFML/readme.md" "$packagedir"
cp -R "$installdir/share/doc/SFML/license.md" "$packagedir"
cp -R "$builddir/changelog.md" "$packagedir"

mkdir "$packagedir/doc"
cp -R "$installdir/share/doc/SFML/html" "$packagedir/doc"
cp -R "$installdir/share/doc/SFML/SFML.tag" "$packagedir/doc"

mkdir "$packagedir/templates"
cp -R "/Library/Developer/Xcode/Templates/SFML" "$packagedir/templates"

mkdir "$packagedir/include"
cp -R "$installdir/include/SFML" "$packagedir/include/"

mkdir "$packagedir/lib"
cp -R "$installdir/lib" "$packagedir/"

mkdir "$packagedir/Frameworks"
cp -R $installdirframeworks/*.framework "$packagedir/Frameworks/"

mkdir "$packagedir/examples"
cp -R "$builddir/examples/" "$packagedir/examples"
rm -r "$packagedir/examples/X11"
rm -r "$packagedir/examples/android"
rm -r "$packagedir/examples/raw_input"
rm -r "$packagedir/examples/win32"
cp -R "$builddir/build/bin/cocoa.app" "$packagedir/examples/cocoa/"
cp -R "$builddir/build/bin/event_handling" "$packagedir/examples/event_handling/"
cp -R "$builddir/build/bin/ftp" "$packagedir/examples/ftp/"
cp -R "$builddir/build/bin/island" "$packagedir/examples/island/"
cp -R "$builddir/build/bin/joystick" "$packagedir/examples/joystick/"
cp -R "$builddir/build/bin/keyboard" "$packagedir/examples/keyboard/"
cp -R "$builddir/build/bin/opengl" "$packagedir/examples/opengl/"
cp -R "$builddir/build/bin/shader" "$packagedir/examples/shader/"
cp -R "$builddir/build/bin/sockets" "$packagedir/examples/sockets/"
cp -R "$builddir/build/bin/sound" "$packagedir/examples/sound/"
cp -R "$builddir/build/bin/sound-capture" "$packagedir/examples/sound_capture/"
cp -R "$builddir/build/bin/sound-effects" "$packagedir/examples/sound_effects/"
cp -R "$builddir/build/bin/stencil" "$packagedir/examples/stencil/"
cp -R "$builddir/build/bin/tennis" "$packagedir/examples/tennis/"
cp -R "$builddir/build/bin/voip" "$packagedir/examples/voip/"
cp -R "$builddir/build/bin/vulkan" "$packagedir/examples/vulkan/"
cp -R "$builddir/build/bin/window" "$packagedir/examples/window/"
find "$packagedir/examples" -name "*.txt" -delete
rm -r "$packagedir/examples/include"
rm "$packagedir/examples/island/stb_perlin.h"
rm "$packagedir/examples/vulkan/vulkan.h"

find "$packagedir" -regex '.*/\.DS_Store' -delete
find "$packagedir" -regex '.*/*\.swp' -delete
find "$packagedir" -regex '.*/*~' -delete

chown -R sfml:staff "$packagedir"
tar -zcvf "$packagename" "$package"
```

## x64

```
#!/bin/sh

sourcedir=SFML-3
builddir="/Users/sfml/Desktop/Release/$sourcedir"
installdir="/Users/sfml/Desktop/Release/Install-3"
installdirframeworks="/Users/sfml/Desktop/Release/Install-3-Frameworks"
package="SFML-3.0.0"
packagedir="/Users/sfml/Desktop/Release/$package"
packagename="SFML-3.0.0-macOS-clang-64-bit.tar.gz"

rm -rf "$builddir"
rm -rf "$installdir"
rm -rf "$packagedir"
rm -f "$packagename"

git clone https://github.com/SFML/SFML.git --branch 3.0.0 --depth 1 $sourcedir

pushd $sourcedir

cmake -G"Unix Makefiles" \
      -DBUILD_SHARED_LIBS=ON \
      -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_INSTALL_PREFIX=$installdir \
      -DCMAKE_OSX_ARCHITECTURES=x86_64 \
      -DCMAKE_OSX_DEPLOYMENT_TARGET=11.3 \
      -DCMAKE_OSX_SYSROOT=/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX11.3.sdk/ \
      -DSFML_INSTALL_XCODE_TEMPLATES=ON \
      -DSFML_BUILD_DOC=ON \
      -DSFML_BUILD_EXAMPLES=ON \
      -DSFML_BUILD_FRAMEWORKS=OFF \
      -S . \
      -B build

cmake --build ./build --target doc
cmake --build ./build --target install -j8

cmake -G"Unix Makefiles" \
      -DBUILD_SHARED_LIBS=ON \
      -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_INSTALL_PREFIX=$installdirframeworks \
      -DCMAKE_OSX_ARCHITECTURES=x86_64 \
      -DCMAKE_OSX_DEPLOYMENT_TARGET=11.3 \
      -DCMAKE_OSX_SYSROOT=/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX11.3.sdk/ \
      -DSFML_INSTALL_XCODE_TEMPLATES=OFF \
      -DSFML_BUILD_DOC=OFF \
      -DSFML_BUILD_EXAMPLES=OFF \
      -DSFML_BUILD_FRAMEWORKS=ON \
      -S . \
      -B build

cmake --build ./build --target install -j8

popd

mkdir "$packagedir"
cp -R "$installdir/share/doc/SFML/readme.md" "$packagedir"
cp -R "$installdir/share/doc/SFML/license.md" "$packagedir"
cp -R "$builddir/changelog.md" "$packagedir"

mkdir "$packagedir/doc"
cp -R "$installdir/share/doc/SFML/html" "$packagedir/doc"
cp -R "$installdir/share/doc/SFML/SFML.tag" "$packagedir/doc"

mkdir "$packagedir/templates"
cp -R "/Library/Developer/Xcode/Templates/SFML" "$packagedir/templates"

mkdir "$packagedir/include"
cp -R "$installdir/include/SFML" "$packagedir/include/"

mkdir "$packagedir/lib"
cp -R "$installdir/lib" "$packagedir/"

mkdir "$packagedir/Frameworks"
cp -R $installdirframeworks/*.framework "$packagedir/Frameworks/"

mkdir "$packagedir/examples"
cp -R "$builddir/examples/" "$packagedir/examples"
rm -r "$packagedir/examples/X11"
rm -r "$packagedir/examples/android"
rm -r "$packagedir/examples/raw_input"
rm -r "$packagedir/examples/win32"
cp -R "$builddir/build/bin/cocoa.app" "$packagedir/examples/cocoa/"
cp -R "$builddir/build/bin/event_handling" "$packagedir/examples/event_handling/"
cp -R "$builddir/build/bin/ftp" "$packagedir/examples/ftp/"
cp -R "$builddir/build/bin/island" "$packagedir/examples/island/"
cp -R "$builddir/build/bin/joystick" "$packagedir/examples/joystick/"
cp -R "$builddir/build/bin/keyboard" "$packagedir/examples/keyboard/"
cp -R "$builddir/build/bin/opengl" "$packagedir/examples/opengl/"
cp -R "$builddir/build/bin/shader" "$packagedir/examples/shader/"
cp -R "$builddir/build/bin/sockets" "$packagedir/examples/sockets/"
cp -R "$builddir/build/bin/sound" "$packagedir/examples/sound/"
cp -R "$builddir/build/bin/sound-capture" "$packagedir/examples/sound_capture/"
cp -R "$builddir/build/bin/sound-effects" "$packagedir/examples/sound_effects/"
cp -R "$builddir/build/bin/stencil" "$packagedir/examples/stencil/"
cp -R "$builddir/build/bin/tennis" "$packagedir/examples/tennis/"
cp -R "$builddir/build/bin/voip" "$packagedir/examples/voip/"
cp -R "$builddir/build/bin/vulkan" "$packagedir/examples/vulkan/"
cp -R "$builddir/build/bin/window" "$packagedir/examples/window/"
find "$packagedir/examples" -name "*.txt" -delete
rm -r "$packagedir/examples/include"
rm "$packagedir/examples/island/stb_perlin.h"
rm "$packagedir/examples/vulkan/vulkan.h"

find "$packagedir" -regex '.*/\.DS_Store' -delete
find "$packagedir" -regex '.*/*\.swp' -delete
find "$packagedir" -regex '.*/*~' -delete

chown -R sfml:staff "$packagedir"
tar -zcvf "$packagename" "$package"
```