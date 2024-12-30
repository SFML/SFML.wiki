## x64

```
cmake -S . -B build-vs2022-64 -G "Visual Studio 17 2022" -A x64 -DBUILD_SHARED_LIBS=ON -DCMAKE_INSTALL_PREFIX=D:/Programming/C++/Contrib/SFML/install-vs2022-64
cmake --build build-vs2022-64 --config debug --target install -j 8
cmake --build build-vs2022-64 --config release --target install -j 8

cmake -S . -B build-vs2022-64 -G "Visual Studio 17 2022" -A x64 -DBUILD_SHARED_LIBS=OFF -DCMAKE_INSTALL_PREFIX=D:/Programming/C++/Contrib/SFML/install-vs2022-64
cmake --build build-vs2022-64 --config debug --target install -j 8

cmake -S . -B build-vs2022-64 -G "Visual Studio 17 2022" -A x64 -DBUILD_SHARED_LIBS=OFF -DCMAKE_INSTALL_PREFIX=D:/Programming/C++/Contrib/SFML/install-vs2022-64 -DSFML_BUILD_EXAMPLES=ON -DSFML_BUILD_DOC=ON
cmake --build build-vs2022-64 --config release --target doc -j 8
cmake --build build-vs2022-64 --config release --target install -j 8

cd install-vs2022-64
mkdir doc
mv ./share/doc/SFML/html ./doc
mv ./share/doc/SFML/SFML.tag ./doc
rm -r ./share
rm -r ./lib/Release
cp -r ../examples ./examples
rm ./examples/CMakeLists.txt
rm ./examples/**/CMakeLists.txt
rm -r ./examples/include
rm ./examples/**/*.h
rm ./examples/**/*.hpp
cp ../build-vs2022-64/bin/Release/*.exe ./examples
```

## x86

```
cmake -S . -B build-vs2022-32 -G "Visual Studio 17 2022" -A Win32 -DBUILD_SHARED_LIBS=ON -DCMAKE_INSTALL_PREFIX=D:/Programming/C++/Contrib/SFML/install-vs2022-32
cmake --build build-vs2022-32 --config debug --target install -j 8
cmake --build build-vs2022-32 --config release --target install -j 8

cmake -S . -B build-vs2022-32 -G "Visual Studio 17 2022" -A Win32 -DBUILD_SHARED_LIBS=OFF -DCMAKE_INSTALL_PREFIX=D:/Programming/C++/Contrib/SFML/install-vs2022-32
cmake --build build-vs2022-32 --config debug --target install -j 8

cmake -S . -B build-vs2022-32 -G "Visual Studio 17 2022" -A Win32 -DBUILD_SHARED_LIBS=OFF -DCMAKE_INSTALL_PREFIX=D:/Programming/C++/Contrib/SFML/install-vs2022-32 -DSFML_BUILD_EXAMPLES=ON -DSFML_BUILD_DOC=ON
cmake --build build-vs2022-32 --config release --target doc -j 8
cmake --build build-vs2022-32 --config release --target install -j 8


cd install-vs2022-32
mkdir doc
mv ./share/doc/SFML/html ./doc
mv ./share/doc/SFML/SFML.tag ./doc
rm -r ./share
rm -r ./lib/Release
cp -r ../examples ./examples
rm ./examples/CMakeLists.txt
rm ./examples/**/CMakeLists.txt
rm -r ./examples/include
rm ./examples/**/*.h
rm ./examples/**/*.hpp
cp ../build-vs2022-32/bin/Release/*.exe ./examples

```