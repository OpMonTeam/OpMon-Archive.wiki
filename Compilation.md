## Windows
* Download SFML [here](https://www.sfml-dev.org/download.php) (Take the GCC 6 32 bits version)
* Extract in a folder
* Add `lib` and `include` folder of SFML in the Windows path :<br/>
`set PATH=%PATH%;C:\_where_is_the_folder\SFML\lib` <br/>
`set PATH=%PATH%;C:\_where_is_the_folder\SFML\include`<br/>
To see if the folder is in the Path, type in CMD : `path`
---------------------------------------------------------------------
* Download MinGW (with a link below in the SFML download page)
* Extract
* Add the `bin` folder of MinGW in the Windows path :<br/>
`set PATH=%PATH%;C:\where_is_the_folder\mingw32\bin`
----------------------------------------------------------------------
* Download and install cmake
* In the cmake installation, don't forget to check "Add CMake to the system PATH"
* If this is not work, type in CMD: `set PATH=%PATH%;C:\Program Files\CMake\bin`
* Download OpMon [here](https://github.com/cyrioncentori/OpMon/archive/master.zip)
* Extract
* Go to the OpMon folder
* Copy what you can find in `installers/windows` in `bin/Release`
* Copy the `data` folder in `bin/Release`
* Open CMD in this folder and type :
* `cmake . -G "MinGW Makefiles"`
* `mingw32-make`
### You do not want to compile ? Versions are compiled every week for you [here](https://github.com/cyrioncentori/Site-OpMon/tree/master/opmon-unstable)
## GNU/Linux
* Install the dependencies according to your GNU/Linux system, [click here](https://github.com/cyrioncentori/OpMon/wiki/Dependencies) to show the dependencies
* Download the [OpMon repository](https://github.com/cyrioncentori/OpMon/archive/master.zip)
* Extract
* Open a terminal in the `OpMon-master` folder and type :
* `./build-and-run.sh`<br/>
 If it doesn't work, type :<br/>
`cmake .` <br/>
`make` <br/>
`cp -r data bin/Release/`<br/>
`cd bin/Release` <br/>
`./opmon` <br/>
If there is a problem :
We answer 24 hours a day on this [discord](https://discord.gg/XwyKFzh)
## Mac OS
#### Please fix me ! (we propose your modifications on the [discord](https://discord.gg/XwyKFzh) )
* Install [SFML](https://www.sfml-dev.org/download.php) (click on SFML 2.x.x  then on Download in the mac section) and  [CMake](https://www.youtube.com/watch?v=sK4sVg4SRsg) for macOS
* Install OpMon dependancies (gcc, libstdc++, [smpeg librairy](https://brewinstall.org/Install-smpeg-on-Mac-with-Brew/))
* Download OpMon [here](https://github.com/cyrioncentori/OpMon/archive/master.zip)
* Generate a Makefile to compile
* Compile OpMon
* Copy the `data` folder where the `opmon` executable file is
* Start OpMon