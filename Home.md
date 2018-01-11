# Audacity on Visual Studio 2017

The default [x64 branch](https://github.com/henricj/audacity/tree/x64) supports Win32 (x86) and x64 builds on VS2013, VS2015, and VS2017. It also uses [&lt;random&gt;](http://www.cplusplus.com/reference/random/) instead of [rand()](http://www.cplusplus.com/reference/cstdlib/rand/)(Microsoft's implementation is [broken](https://channel9.msdn.com/Events/GoingNative/2013/rand-Considered-Harmful), but can't be changed for backwards compatibility reasons).  [White Gaussian noise](https://en.wikipedia.org/wiki/Additive_white_Gaussian_noise) functions "snd-whiteg" and "noiseg" have been added to [Nyquist](https://www.cs.cmu.edu/~music/music.software.html) that work like the white uniform noise functions "snd-white" and "noise," respectively. An option has been added to the Noise effect to let one to choose between a [uniform](https://en.wikipedia.org/wiki/Uniform_distribution_(continuous)) or [Gaussian (normal)](https://en.wikipedia.org/wiki/Normal_distribution) distribution when generating the output.

The [post-vs2013 branch](https://github.com/henricj/audacity/tree/post-vs2013) has the minimum changes needed to compile for Win32 with VS2017. The [arm64 branch](https://github.com/henricj/audacity/tree/arm64) is on top of the x64 branch and adds support for building ARM64 binaries (binaries are produced, but have never been tested since no Windows on ARM hardware is available).

The VS2017 builds use a [fork](https://github.com/henricj/wxWidgets/tree/audacity30) of [Audacity's wxWidgets](https://github.com/audacity/wxWidgets) through a "wxWidgets" submodule in the root of the Audacity tree.  There is also an [arm64 branch](https://github.com/henricj/wxWidgets/tree/arm64) on top of the [audacity30 branch](https://github.com/henricj/wxWidgets/tree/audacity30) with the changes needed to build for ARM64.

## CI Builds
### AppVeyor
[![Build status](https://ci.appveyor.com/api/projects/status/acbs8m3vavu51yeu/branch/x64?svg=true)](https://ci.appveyor.com/project/henricj/audacity/branch/x64) x64

[![Build status](https://ci.appveyor.com/api/projects/status/4fdw8hf8ca6ktofd/branch/master?svg=true)](https://ci.appveyor.com/project/henricj/audacity-n5suy/branch/master) master

[![Build status](https://ci.appveyor.com/api/projects/status/4fdw8hf8ca6ktofd/branch/post-vs2013?svg=true)](https://ci.appveyor.com/project/henricj/audacity-n5suy/branch/post-vs2013) post-vs2013

### Travis
[![Build Status](https://travis-ci.org/henricj/audacity.svg?branch=x64)](https://travis-ci.org/henricj/audacity) x64

[![Build Status](https://travis-ci.org/henricj/audacity.svg?branch=master)](https://travis-ci.org/henricj/audacity) master

***

[AppVeyor](https://www.appveyor.com/) is set up to do [CI](https://en.wikipedia.org/wiki/Continuous_integration) builds for Windows, so if the point is only to get a binary without making any local changes, then executables can be found here: https://ci.appveyor.com/projects

The most interesting one is probably going to be the one with the VS2017, x64 branch builds: https://ci.appveyor.com/project/henricj/audacity/history

The FPU and SSE2 builds for Win32 should run on Windows XP SP2 and later.  The x64 builds require Windows Vista SP2 or later.  AVX and AVX2 builds require Windows 7 SP1 or later.

Recent builds include mod-script-pipe and a [LAME MP3](http://lame.sourceforge.net/) DLL (built from [henricj/lame](https://github.com/henricj/lame)); both are built with the same compiler and compiler options as the main binary.

Builds for ARM64 are available, but have never been tested due to a lack of Windows on ARM hardware:
https://ci.appveyor.com/project/henricj/audacity-gmix1/history

Select a recent [build](https://ci.appveyor.com/project/henricj/audacity/build/1.0.253), then click the job of most interest, say [x64/avx2](https://ci.appveyor.com/project/henricj/audacity/build/1.0.253/job/wokbin1cyji15y8s).  There is an "[Artifacts](https://ci.appveyor.com/project/henricj/audacity/build/1.0.253/job/wokbin1cyji15y8s/artifacts)" tab with the actual [zip file](https://ci.appveyor.com/api/buildjobs/wokbin1cyji15y8s/artifacts/win%2Fbuild%2Faudacity-x64_avx2-1.0.253-2687437394a2c6a113be22db448d13c59d1c5d94-Visual%20Studio%202017.zip) containing the executable furthest to the right.

If the official nightly builds aren't working for some reason, nearly the same thing can be found under the "[audacity master](https://ci.appveyor.com/project/henricj/audacity-n5suy/history)" CI project.  Since several different branches are built by "audacity master", look for the ones that actually say "master" in the column that indicates the build's branch (that's the second column with the tiny light-gray over white text).

The same builds can be reached through GitHub's [commit log](https://github.com/henricj/audacity/commits/x64).  Click the little green checkmark next to the latest commit and follow the AppVeyor link to that commit's build (the Travis link goes to a build for Linux).

## Building Locally

To build with [Visual Studio 2017](https://www.visualstudio.com/downloads/), go to the "[win](https://github.com/henricj/audacity/tree/x64/win)" directory and run "[build_top.bat](https://github.com/henricj/audacity/blob/x64/win/build_top.bat)".  It should build both wxWidgets and Audacity.  If it can't find the Visual Studio build tools, it will open a browser window where they can be downloaded.  The "Build Tools for Visual Studio 2017" should be sufficient.  The relevant components needed by the build also must be installed.  They include the 10.0.16299.0 Windows 10 SDK for Desktop, the v141 C++ compiler, and the C++ compiler form ARM64.  Enabling the "Desktop development with C++" Workload should be enough for Win32 and x64.  The ARM64 tools can be found in the installer's "Individual Components" tab.

The build will respect the WXWIN environment variable if it exists, but will otherwise default to wxWidgets inside the Audacity directory (from "win", it looks for "..\external\wxWidgets").  The following should be enough to download and compile everything:
```
git clone --recursive https://github.com/henricj/audacity.git
cd audacity\win
build_top.bat
```
The "git" command may need to be run from the "Git Bash", depending on how Git has been installed on the system.

After the build completes, there should be Debug and Release binaries for Win32 and x64 under win\build\bin.  If using the arm64 branch, there should also be binaries for ARM64 (Windows on ARM).

There are also some options for building binaries that take advantage of Intel's SIMD instructions.  See [top.proj](https://github.com/henricj/audacity/blob/x64/win/top.proj) for details.  For example, to build a x64 binary with AVX2 support, open a VS2017 command prompt (or run "VsDevCmd.bat" -arch=x64 -host_arch=x64"), go to the "win" directory, and run:
```
nuget restore audacity.sln
msbuild /m /t:Build /p:Configuration=Release;Platform=x64;Architecture=avx2 top.proj
```
"Architecture" can be set to fpu, sse, sse2, avx, or avx2.  Note that SSE2 is already enabled for x64, so neither sse nor sse2 have any effect on x64.

Binaries build for Win32 with FPU, SSE, and SSE2 should work on XP SP2 and later.  Builds that include AVX or AVX2 require Windows 7 SP1 or later (the earlier versions of Windows do not support those extensions).  All other binaries should run on Vista SP2 or later.