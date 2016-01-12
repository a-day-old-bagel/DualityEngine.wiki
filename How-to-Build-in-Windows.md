The CURRENT WORK IN PROGRESS (as of JAN 12 2016) method for compiling and running Duality in Windows is something like the following (this changes all the time)

1. Clone the windows branch of the repository

2. Create a visual studio project with cmake:
In the root CMakeLists.txt there are two lines that read:
set(CMAKE_PREFIX_PATH ${CMAKE_PREFIX_PATH} [some include directories])
set(CMAKE_LIBRARY_PATH ${CMAKE_LIBRARY_PATH} [some lib directories])
Uncomment these and replace [some include directories] with paths to your SDL, GLEW, and freetype library directories.
Replace [some lib directories] with paths to your SDL, GLEW, and freetype include directories.
Use the directories already specified as examples.

3. From the command line, navigate to DualityEngine directory.
Create a folder named build and navigate to it using the command line.
Make sure you have CMake installed and run the following command from the command line:
cmake -G "Visual Studio 14 2015" (or whatever VS version you have)
This should produce visual studio files in the build directory

4. Start up the solution in Visual Studio and go into the project properties.
under C/C++ -> General add your glew include directory to "additional include directories."
if anything else is missing it will let you know.  Sometimes these include directories do not translate over to the VS project for some reason.

5. Copy four dlls to build/Debug (assuming you're running the debug configuration in VS):
freetype6.dll, zlib1.dll, glew32.dll, SDL2.dll
These dlls should all be in the library directories for freetype, GLEW, and SDL respectively.
For me (adayoldbagel) only the x86 (Win32) versions of the dlls worked.  The x64 ones didn't work.

6. Move the Assets folder from the root directory into build

7. Try to build and run with VS.  Hope for miracles.