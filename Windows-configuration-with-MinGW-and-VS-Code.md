# Windows configuration with MinGW and VS Code

I will assume you have a 64-bits version of Windows.

## Download the SFML library

- Download SFML 2.5.1 [here](https://www.sfml-dev.org/download/sfml/2.5.1/).
  Take the version "*GCC 7.3.0 MinGW (SEH) - 64-bit*". 
- Extract it in a folder (for example, I put it in `C:\Users\Olivier\tools\SFML-2.5.1`).
- Add the `bin` subdirectory to your `PATH` (for example, I added `C:\Users\Olivier\tools\SFML-2.5.1\bin`
  to my `PATH`).

## Download and install MinGW

- Download MinGW [here](https://nuwen.net/mingw.html). Install it wherever you want (for example, I installed it in `C:\MinGW`).
- Add the `bin` subdirectory to your `PATH` (for example, I added `C:\MinGW\bin` to my `PATH`).
- To check that MinGW is correctly installed, open a command prompt and type `g++ --version`.

## Downloand and install CMake

- Download CMake [here](https://cmake.org/download/). Take the version
  "*Windows win64-x64 Installer*".
- During the installation, check the option to add the CMake command to your
  `PATH`.
- To check that CMake is correctly installed, open a command prompt and type
  `cmake --version`.

## Configuring VS Code

> This step is optionnal, but it will allow you to have autocompletion in
> VS Code.

- Install the C/C++ extension for VS Code [here](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools).
- In the OpMon project, create a `.vscode` directory (if it doesn't already
  exist) and create a file named `c_cpp.properties.json` in this directory (so
  it should look like `OpMon\.vscode\c_cpp_properties.json`).
- Here is an example `c_cpp_properties.json`. You should tweak this file
  according to your installation. Notably, the `9.2.0` in the paths should be
  modified according to your version of GCC.

```json
{
    "configurations": [
        {
            "browse": {
                "path": [
                    "${workspaceRoot}",
                    "C:\\MinGW\\include",
                    "C:\\MinGW\\lib\\gcc\\x86_64-w64-mingw32\\9.2.0\\include",
                    "C:\\MinGW\\lib\\gcc\\x86_64-w64-mingw32\\9.2.0\\include\\c++",
                    "C:\\MinGW\\lib\\gcc\\x86_64-w64-mingw32\\9.2.0\\include\\c++\\x86_64-w64-mingw32",
                    "C:\\MinGW\\x86_64-w64-mingw32\\include",
                    "C:\\Users\\Olivier\\tools\\SFML-2.5.1\\include"
                ]
            },
            "compilerPath": "C:\\MinGW\\bin\\g++.exe",
            "cppStandard": "c++17",
            "cStandard": "c11",
            "includePath": [
                "${workspaceRoot}",
                "C:\\MinGW\\include",
                "C:\\MinGW\\lib\\gcc\\x86_64-w64-mingw32\\9.2.0\\include",
                "C:\\MinGW\\lib\\gcc\\x86_64-w64-mingw32\\9.2.0\\include\\c++",
                "C:\\MinGW\\lib\\gcc\\x86_64-w64-mingw32\\9.2.0\\include\\c++\\x86_64-w64-mingw32",
                "C:\\MinGW\\x86_64-w64-mingw32\\include",
                "C:\\Users\\Olivier\\tools\\SFML-2.5.1\\include"
            ],
            "intelliSenseMode": "gcc-x64",
            "name": "OpMon"
        }
    ],
    "version": 4
}
```

> IntelliSense mays give you the following warning:
> `IntelliSense: PCH warning: cannot find a suitable header stop location.  An intellisense PCH file was not generated.`
> In that case, you can try to add the parameter `"C_Cpp.intelliSenseCacheSize": 0`
> in VS Code settings.

## Compiling

- Download OpMon source, and run CMake within the project directory:

  ```
  cmake . -G "MinGW Makefiles"
  ```

  or

  ```
  cmake . -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Debug
  ```

  if you want a debug build.
- Run the following command to compile:

  ```
  cmake --build .
  ```

- Copy the `GameData` directory right next to the generated executable (so in
  `OpMon/bin/release`).
- You can now launch the game.
