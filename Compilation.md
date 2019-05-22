## Windows
* [With CMAKE](https://github.com/cyrioncentori/OpMon/wiki/CMake-Windows-Compilation)
* [With Visual Studio](https://github.com/cyrioncentori/OpMon/wiki/Visual-Studio-Compilation)
* You do not want to compile ? Versions are compiled every week for you [here](https://github.com/cyrioncentori/Site-OpMon/tree/develop/opmon-unstable) Bad Link
* [With Code::Blocks] TBD
## GNU/Linux
### All GNU/Linux distributions :
* Install the dependencies according to your GNU/Linux system, [click here](https://github.com/cyrioncentori/OpMon/wiki/Dependencies) to show the dependencies.
* Download the [OpMon repository](https://github.com/cyrioncentori/OpMon/archive/develop.zip)
* Extract!

* Create `bin` folder (in the `OpMon-develop` folder) and in the `bin` folder, create a `Release` folder
* Open a terminal in the `OpMon-develop` folder and type :
* `./build-and-run.sh`<br/>
 If it doesn't work, type :<br/>
`cmake .` <br/>
`make` <br/>
`cp -r data bin/Release/`<br/>
`cd bin/Release` <br/>
`./opmon` <br/>
If there is a problem :
####We answer 24 hours a day on this [discord](https://discord.gg/XwyKFzh)

### openSUSE Installation :

openSUSE users can add games repos and install OpMon like this:

   `zypper ar -f obs://games games` <br/>
   `zypper ref` <br/>
   `zypper in opmon` <br/>

   rpms can currently be downloaded [here](https://build.opensuse.org/package/binaries/games/opmon/openSUSE_Leap_15.0)

   Here you can see recipe to build the rpm [Here (Github)](https://github.com/OpMonTeam/OpMon/blob/develop/installers/rpm/opmon.spec)
   or [here (OpenSUSE)](https://build.opensuse.org/package/show/games/opmon)

  _by jubalh_

## Mac OS
 __Please fix me ! (suggest us your modifications on the [discord](https://discord.gg/XwyKFzh))__
* Install [SFML](https://www.sfml-dev.org/download.php) (click on SFML 2.x.x  then on Download in the mac section) and  [CMake](https://www.youtube.com/watch?v=sK4sVg4SRsg) for macOS.
* Install OpMon dependancies (gcc, libstdc++, [smpeg librairy](https://brewinstall.org/Install-smpeg-on-Mac-with-Brew/))
* Download OpMon [here.](https://github.com/cyrioncentori/OpMon/archive/develop.zip)
* Generate a Makefile to compile with CMake : `cmake`
* Compile OpMon : `make`
* Copy the `data` folder in which `opmon` executable file is located.
* Start OpMon! :+1: 