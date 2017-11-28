The x64 branch supports Win32 and x64 builds on VS2013, VS2015, and VS2017. It also adds support for using <random> instead of rand(). The post-vs2013 branch has only the changes needed to compile for Win32 with VS2017. The arm64 branch is on top of the x64 branch and adds support for building ARM64 binaries (so far, completely untested).

To build with Visual Studio 2017, go to the "win" directory and run "build_top.bat".  It should build the included wxWidgets (by default; if WXWIN is set, it will use that directory instead), and Audacity.  If it can't find the Visual Studio build tools, it will open a browser window where they can be downloaded.  The "Build Tools for Visual Studio 2017" should be sufficient.  The relevant components needed by the build also must be installed.  They include the 10.0.16299.0 Windows 10 SDK for Desktop, the v141 C++ compiler, and the C++ compiler form ARM64.  Enabling the "Desktop development with C++" Workload should be enough for Win32 and x64.  The ARM64 tools can be found in the installer's "Individual Components" tab.

The build will respect the WXWIN environment variable if it exists, but will otherwise default to wxWidgets inside the audacity directory (from "win", it looks for "..\wxWidgets").  The following should be enough to download and compile everything:
```
git clone --recursive https://github.com/henricj/audacity.git
cd audacity\win
build_top.bat
```
The "git" command may need to be run from the "Git Bash", depending on how Git has been installed on the system.

After the build completes, there should be Debug and Release binaries for Win32 and x64 under win\build\bin.  If using the arm64 branch, there should also be binaries for ARM64.

There are also some options for building binaries that take advantage of Intel's SIMD instructions.  See top.proj for details.  For example, to build a x64 binary with AVX2 support, open a VS2017 command prompt (or run "VsDevCmd.bat" -arch=x64 -host_arch=x64"), go to the "win" directory, and run:
```
nuget restore audacity.sln
msbuild /m /t:Build /p:Configuration=Release;Platform=x64;Architecture=avx2 top.proj
```
"Architecture" can also be set to sse, sse2, or avx.  (Note that SSE2 is already on by default for x64.)

Binaries build for Win32 should work on XP SP2 and later.  Builds that include AVX or AVX2 require Windows 7 SP1 or later (the earlier versions of Windows do not support those extensions).  Othrewise, the binaries should run on Vista SP2 or later.