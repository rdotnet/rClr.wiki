## Prerequisites

- The build process is currently set up for Linux or Windows. Other platforms are being investigated.
- A recent version of R. R 3.0 or above is recommended as this is currently used for development and tests.
- Preferably, set your Path environmental variable to include the path to R.exe (architecture specific)
building R packages on windows requires RTools, downloadable for instance from the page R for windows. Information on building R packages on Windows and RTools can be found in http://www.stats.uwo.ca/faculty/murdoch/software/compilingDLLs
- A recent .NET framework SDK; this document uses the version 4.0. Recent .NET SDK seem to have been bundled with the Windows SDK, for Windows 7 http://www.microsoft.com/en-au/download/details.aspx?id=8279.

Contrary to instructions given in prior versions of this document, cygwin as such is NOT recommended; rely on RTools solely. I have nothing against cygwin, use it, love it, but some very weird stuff was going on on some machines for the rClr build.

## Steps

This section was documented from a _clean slate_ If you are sure you have all the prerequisites, you may skip down to the later sections dealing with building rClr itself.

### Setup on Windows

Building R packages on Windows can be a difficult endeavour. This section captures the setup performed on a Windows 7 machine, a relatively clean slate. It is reproduced in the hope that this is useful; however blindly following the following screen captures may not lead to a working build environment, depending on the prior setup on your machine, notably depending on the cygwin packges you have and the environment variables you have. Please read the instructions at R for windows.

### Installing RTools

Depending on whether you have cygwin already installed or not, you will have a choice to install the cygwin DLL from RTools or not.

![rtools_001](https://user-images.githubusercontent.com/20511/31660895-3d5520ea-b339-11e7-9285-2db4bf58eba8.PNG)

![rtools_002](https://user-images.githubusercontent.com/20511/31660896-3d7173bc-b339-11e7-85e0-dd83a8ed11bc.PNG)

![rtools_003](https://user-images.githubusercontent.com/20511/31660898-3d8de196-b339-11e7-97fe-ee963f601235.PNG)

![rtools_004](https://user-images.githubusercontent.com/20511/31660899-3da8f508-b339-11e7-999f-3073d92bf7ad.PNG)

![rtools_005](https://user-images.githubusercontent.com/20511/31660900-3dc67ab0-b339-11e7-8112-af84c4d722a1.PNG)

You may want to check that the version of gcc used is that of RTools. If building against Microsoft .NET, gcc is currently not used, but if you choose to build against Mono, gcc is the compiler used, and depending on what you have from your cygwin install it may wall be troublesome for the R package compilation.

![rtools_006](https://user-images.githubusercontent.com/20511/31660902-3df68e1c-b339-11e7-8e47-134fbf45b031.PNG)

### Installing MiKTeX

For reference if this helps:

![miktex001](https://user-images.githubusercontent.com/20511/31661007-8c693702-b339-11e7-991a-1b5813d718f6.PNG)

![miktex002](https://user-images.githubusercontent.com/20511/31661009-8cb5011e-b339-11e7-86c9-470f0cd601c8.PNG)

![miktex003](https://user-images.githubusercontent.com/20511/31661011-8cd1e8ec-b339-11e7-8549-3ae30d8c5a00.PNG)

## Setup on Linux

It is recommended that you set up your R environment such that you can install additional packages to a directory in your home directory, otherwise you will likely need root priviledges. You can set up a `.Renviron` file in your home directory containing the line `R_LIBS=~/R` and other potential settings.
The practice is drawn from the courses on R package development in http://courses.had.co.nz/11-csiro.

    rClr.h:31:62: fatal error: glib-2.0/glib/gtypes.h: No such file or directory
    compilation terminated.

installing libgtk2.0 to try to get `gtypes.h`

## Building rClr

Clone the rClr (r2Clr) repository, as per the instructions provided by the Codeplex site.

As of September 2013, the package building process tries to adapt to the local machine as much as feasible.

- open a windows command prompt (start-run `cmd`)
- go to the subdirectory packages, in which you should find the folder for the rClr

![005](https://user-images.githubusercontent.com/20511/31661097-cdbbf5c8-b339-11e7-98a2-83b54c3e936b.PNG)

As of September 2013 the following commands should be enough to build and install:

```
set R="c:\Program Files\R\R-3.0.1\bin\x64\R.exe"

:: use this to build in debug mode
:: set BuildConfiguration=Debug
:: set MonoBuildConfiguration=MonoInstallDebug

set BuildConfiguration=Release
set MonoBuildConfiguration=MonoInstall

%R% CMD check rClr
%R% CMD REMOVE rClr
%R% CMD INSTALL rClr
```

The end of a successful build and installation should look like the following screen capture;

![003](https://user-images.githubusercontent.com/20511/31661096-cd7e153c-b339-11e7-8d4c-4b7ba7365081.PNG)

If for some reasons the paths needed for `rClr.props` failed to be found, you are likely to meed the following problem:

![compile001](https://user-images.githubusercontent.com/20511/31661182-19242256-b33a-11e7-812e-2b62f18412a3.PNG)

A common issue is also that you need to create library files (`.lib`). The configure script should however have taken care of that.

![compile002](https://user-images.githubusercontent.com/20511/31661185-195c370e-b33a-11e7-8431-88be0130977f.PNG)

You may use the batch file `rebuildRlibExports.cmd` under the build folder, to facilitate the generation process.

![compile003](https://user-images.githubusercontent.com/20511/31661186-1978757c-b33a-11e7-8c01-0fceb402161e.PNG)

![compile004](https://user-images.githubusercontent.com/20511/31661187-19947dee-b33a-11e7-8517-0d5b443e481c.PNG)

A successful build and install:

![compile005](https://user-images.githubusercontent.com/20511/31661188-19b93652-b33a-11e7-9505-7f9e581dc19f.PNG)

## Generating the package documentation

The latest version package devtools tries to rebuild the package to document the R functions; however it forces the use of gcc, and overrides the use of Makefile.win. Pending issue.

The package documentation generation currently works on Linux. This is a stop-gap solution.

For reference, current issues with the documentation process on Windows:

![compile006](https://user-images.githubusercontent.com/20511/31661251-545da5d6-b33a-11e7-9d0a-28717113afdf.PNG)

![compile007](https://user-images.githubusercontent.com/20511/31661252-547ee2d2-b33a-11e7-9242-a98a5535543f.PNG)

## Building on Windows against Mono

Mono is currently distributed for Windows only as a 32bits application. 

Makefile: show how to specify MonoDebugInstall as a target. Explain that it is only 32 bits then.

![monowin_001](https://user-images.githubusercontent.com/20511/31661305-7f3efcb4-b33a-11e7-84a6-0a1ae1ff4888.PNG)

![monowin_002](https://user-images.githubusercontent.com/20511/31661306-7f59f0a0-b33a-11e7-9a10-2232cb218b30.PNG)

![monowin_003](https://user-images.githubusercontent.com/20511/31661307-7f7224c2-b33a-11e7-8d7e-9716733056ab.PNG)

![monowin_004](https://user-images.githubusercontent.com/20511/31661308-7f8f74a0-b33a-11e7-8449-8640ddbdabe1.PNG)

![monowin_005](https://user-images.githubusercontent.com/20511/31661309-7fc08144-b33a-11e7-9fb6-8e0db2809fb9.PNG)
