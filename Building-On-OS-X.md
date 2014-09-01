If you want to compile Trillek on OS X, your system should be running OS X 10.9 Mavericks or later.  You will need to have installed the Command Line Tools and a recent Xcode.  Both can be downloaded from the [Apple Developer Website](https://developer.apple.com/downloads).  

Before you can build Trillek, you'll first need to install the dependencies separately.  Using a package manager, such as [MacPorts](http://macports.org), is recommended.

If MacPorts is present, you can use the following commands to install CMake, GLM, GLFW3, libogg, libvorbis, and Lua:

	sudo port install cmake
	sudo port install glm
	sudo port install glfw
	sudo port install libogg
	sudo port install libvorbis
	sudo port install lua

The current Macports version of Bullet does not include all of the libraries Trillek depends on.  You will need to compile Bullet manually.

	svn checkout http://bullet.googlecode.com/svn/trunk/ bullet-read-only
	cd bullet-read-only
	cmake . -G "Unix Makefiles" -DCMAKE_OSX_ARCHITECTURES='i386;x86_64' -DBUILD_DEMOS=OFF \
        -DUSE_DOUBLE_PRECISION=ON
	make -j10 && sudo make install 

ALURE is not available in MacPorts and must be downloaded from the [ALURE website](http://kcat.strangesoft.net/alure.html).  Follow the instructions under the **Source Install** section.

RapidJSON is a header-only library avaiable [here](https://github.com/miloyip/rapidjson).  Clone or download the repository and copy the contents of the `include` directory into one of `/usr/include` or `/usr/local/include`.

The final library, LuaWrapper, is also a header-only library avaiable on [bitbucket](https://bitbucket.org/alexames/luawrapper/src).  Clone or download the repository and copy the contents into one of `/usr/include/luawrapper` or `/usr/local/include/luawrapper`, creating the `luawrapper` directory as necessary.

Once all the dependencies are installed, you can build Trillek.

```sh
mkdir build/
cd build/
cmake ..
make
```

Assets
===

Before running Trillek, you must move/copy the `assets` folder into the built product(s) directory.  This will be `build/bin` if you followed the above instructions.

Running
===

The binary(s) are written to `build/bin`.

You must launch Trillek from a shell in the build directory.  Launching Trillek using the Finder will not set the working directory correctly.

Xcode
===
On OS X, CMake can generate an Xcode project for Trillek.

```sh
mkdir build/
cd build/
cmake .. -G Xcode
```

You must change the current scheme to Trillek_Standalone by clicking on the scheme popup menu and selecting Trillek_Standalone.  You can also change the working directory used when Trillek is started by Xcode.  Select Edit Scheme from the scheme popup menu, switch to the Options tab, check the box next to Working Directory, and enter the path to the Trillek assets folder in the text field.